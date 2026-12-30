# Verde Benchmark — crônica de um OSU sobre k3s em notebooks por Wi-Fi

Este repositório documenta a tentativa de rodar o **OSU Micro-Benchmarks** (`osu_latency` e `osu_bw`) sobre MPICH TCP em um cluster k3s caseiro (projeto *Verde*: notebooks ligados por Wi-Fi), como passo prévio para comparar com uma implementação equivalente em [Estrove](https://estrove.com/pt/language).

Aqui não há "resultado de supercomputador". Há um **diário de obstáculos** — a maioria operacionais, cada um pequeno, todos entrando no caminho.

## O que ficou pronto

- **[`PLANO-ACAO.md`](PLANO-ACAO.md)** — plano completo em 12 fases (protocolo, inventário, transporte, baseline OSU, modelo de execução, toolchain Estrove, FFI, benchmark, testes, execução comparativa, controle de heterogeneidade, análise).
- **[`images/osu/Dockerfile`](images/osu/Dockerfile)** — imagem reprodutível com MPICH 4.2.3 + OSU 7.4 compilados do fonte, sshd configurado para bootstrap do Hydra.
  Publicada em `docker.io/srmarinho/verde-benchmark:osu-mpich-4.2.3` (`sha256:4c0abaa…6221a`).
- **[`k8s/osu-podnet.yaml`](k8s/osu-podnet.yaml)** — Job + StatefulSet para o cenário *rede de pod* (CNI overlay). Funciona ponta a ponta.
- **[`k8s/osu-hostnet.yaml`](k8s/osu-hostnet.yaml)** — espelho para *hostNetwork*. **Ainda não funciona:** precisa rebuild da imagem com sshd em porta não-22 (ver problema #3).
- **[`results/osu-podnet/`](results/osu-podnet)** — logs crus, CSV normalizado, estatísticas e relatório ([`RELATORIO.md`](results/osu-podnet/RELATORIO.md)).

## O que foi medido

Uma rodada de **OSU rede de pod** em dois nós distintos (`verde002` e `verde007`), com transporte MPICH/TCP sobre Wi-Fi.

| Benchmark     | Reps completas | Faixa de tamanhos        |
|---------------|---------------:|--------------------------|
| `osu_latency` |        10 / 10 | 1 B – 1 MiB              |
| `osu_bw`      |         0 / 10 | 1 B – 32 KB (1 rep parcial) |

Latência mediana sobe de ~2 ms (mensagens pequenas) para ~148 ms (1 MiB). Banda não gerou dado válido (ver problema #8). Números completos em [`results/osu-podnet/RELATORIO.md`](results/osu-podnet/RELATORIO.md).

## Os problemas que apareceram, na ordem em que apareceram

Cada item foi um ponto onde parei, diagnostiquei e corrigi. Alguns eu deveria ter previsto; outros são especificidades de rodar MPI em um ambiente cujo projeto não é esse.

### 1. Contexto kubectl errado silencioso

Comecei fazendo `kubectl get nodes` sem checar o contexto, e saí querendo aplicar no primeiro cluster que respondesse. O contexto ativo era `tvbox-k3s`, não `verde-k3s`. Lição óbvia em retrospecto: `kubectl config current-context` **antes** de qualquer `apply`.

### 2. StatefulSet sobe pods em série, não em paralelo

Default do StatefulSet é `podManagementPolicy: OrderedReady` — o pod-1 só começa a ser criado depois que o pod-0 fica `Ready`. Com imagem de 347 MB sobre Wi-Fi, isso dobra a espera. Correção: `podManagementPolicy: Parallel`. É imutável depois de criado, então precisa delete + recreate.

### 3. `hostNetwork: true` + sshd na porta 22

Como `hostNetwork` compartilha o namespace de rede do host, o `sshd` do container compete com o `sshd` do próprio laptop hospedeiro. Erro na cara:

```
Bind to port 22 on 0.0.0.0 failed: Address already in use.
```

Correção exige rebuild da imagem com sshd em porta alternativa (p.ex. 2222) **e** configuração do cliente SSH para usar essa porta no FQDN dos workers. Por enquanto, o cenário hostNetwork está pendente — pivotei para o cenário rede de pod, que não tem esse conflito.

### 4. Secret volume monta `/root/.ssh` como `drwxrwxrwt`

Mesmo com `defaultMode: 0400`, o **diretório** do mount do Secret vem com permissões abertas. O sshd recusa:

```
Authentication refused: bad ownership or modes for directory /root/.ssh
```

Solução sem rebuild: usar **initContainer** para copiar os arquivos do Secret para um `emptyDir` com `chmod 700`:

```yaml
initContainers:
  - name: setup-ssh
    command: ["sh", "-c"]
    args:
      - |
        cp /mnt/mpi-ssh/* /root/.ssh/
        chmod 700 /root/.ssh
        chmod 600 /root/.ssh/authorized_keys /root/.ssh/id_ed25519
```

### 5. Nome do pod ≠ nome do rank no hostfile

Minha primeira versão do `hostfile` tinha `worker-0.osu-workers`, mas o StatefulSet chamado `worker-pod` gera pods chamados `worker-pod-0`. O DNS do headless Service bate com o nome do pod, não um alias — então `ssh: Could not resolve hostname worker-0.osu-workers-pod`. Pequeno, mas custa tempo e um reapply.

### 6. Hydra PMI tenta conectar de volta no launcher

O `mpiexec` do MPICH roda o Hydra, que spawna um `hydra_pmi_proxy` em cada worker. Esse proxy **conecta de volta** no launcher via hostname para transportar PMI. Com o launcher sendo um `Job`, o nome do pod é aleatório (`osu-launcher-pod-r275w`) e o worker não consegue resolver:

```
[proxy:0@worker-pod-0] unable to get host address for osu-launcher-pod-r275w
```

Solução: dar DNS estável ao launcher com `hostname: launcher` + `subdomain: osu-launcher-pod-svc` no spec e criar um Service headless casando por label.

### 7. Search domain DNS não cobre o subdomain do launcher

Mesmo com o launcher tendo hostname `launcher` e um Service, o worker continuava não resolvendo `launcher` — porque os search domains default (`bench-osu.svc.cluster.local`, `svc.cluster.local`, `cluster.local`) não incluem o subdomain `osu-launcher-pod-svc.bench-osu.svc.cluster.local`. Correção: `dnsConfig.searches` explícito no spec dos workers.

### 8. MPICH + libfabric TCP → `OFI poll failed` acima de ~32 KB

Com `--with-device=ch4:ofi` e provider TCP do libfabric, o `osu_bw` (janela de 64 `MPI_Isend` + `MPI_Waitall`) começou a dar:

```
Abort(405459087) on node 0: Fatal error in internal_Waitall
MPIDI_OFI_handle_cq_error: OFI poll failed (Input/output error)
```

a partir de ~65 KB de mensagem individual. Causa prática: completion queue do libfabric sobre TCP não aguenta bem retransmissão alta no Wi-Fi. Caminhos de correção (nenhum ainda testado):

- `FI_PROVIDER=sockets` em vez de `tcp`
- Rebuild do MPICH com `--with-device=ch3:nemesis:tcp` (sem libfabric)
- Reduzir o teto de tamanho do bw (`-m 1:32768`)

### 9. `mpiexec` trava depois do abort, sem exit code

Depois do abort no rank 0, o `mpiexec` não retornou. O Hydra ficou aguardando resposta que não veio e o processo principal do `run.sh` ficou parado dentro de um `mpiexec | tee | tee`. Como `set -e` em pipeline só captura o status do último comando (o `tee`), o script não detectou o erro **e** também não avançou para a próxima iteração do loop — porque o processo estava literalmente vivo esperando.

Resultado prático: 9 reps de `osu_bw` nunca rodaram. Para a próxima rodada: `set -o pipefail` + `timeout` em cada `mpiexec`.

### 10. `kubectl wait --for=condition=complete --timeout=3600s` sai com exit 0 no timeout

`kubectl wait` com timeout atingido retornou exit code 0 em vez de 1, mascarando o fato de que o Job continuava `Running`. Levei um ciclo de checagem para notar que o pod ainda estava ativo.

## O que **não** foi testado

- Cenário **OSU hostNetwork** (depende do rebuild da imagem com sshd em outra porta — ver problema #3).
- **Estrove** — fases 5 a 7 do plano. Nem começou. É o próximo marco.
- Comparação pareada OSU × Estrove — depende de todos os anteriores.

## Reproduzir a rodada de rede de pod

Pré-requisitos: `kubectl` apontando para um cluster k3s multi-nó (ao menos 2 nós `Ready`), acesso ao Docker Hub ou outro registry para baixar a imagem, e OpenSSH no cliente.

```bash
# namespace
kubectl create namespace bench-osu

# chaves SSH para o bootstrap do Hydra
ssh-keygen -t ed25519 -f /tmp/mpi_id -N '' -C verde-benchmark
kubectl -n bench-osu create secret generic mpi-ssh \
  --from-file=id_ed25519=/tmp/mpi_id \
  --from-file=id_ed25519.pub=/tmp/mpi_id.pub \
  --from-file=authorized_keys=/tmp/mpi_id.pub

# apply
kubectl apply -f k8s/osu-podnet.yaml

# acompanhar
kubectl -n bench-osu logs -f job/osu-launcher-pod

# puxar resultados ao fim
POD=$(kubectl -n bench-osu get pods -l job-name=osu-launcher-pod \
      -o jsonpath='{.items[0].metadata.name}')
kubectl -n bench-osu cp "$POD:/results" ./results/osu-podnet/ -c launcher
```

## Licença

Benchmark código e manifests: MIT. OSU Micro-Benchmarks tem [sua própria licença](https://mvapich.cse.ohio-state.edu/benchmarks/). MPICH tem [a dele](https://www.mpich.org/about/license/).
