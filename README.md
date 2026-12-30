# Verde Benchmark — crônica de um OSU sobre k3s em notebooks por Wi-Fi

Este repositório documenta a tentativa de rodar o **OSU Micro-Benchmarks** (`osu_latency` e `osu_bw`) sobre MPICH TCP em um cluster k3s caseiro (projeto *Verde*: notebooks ligados por Wi-Fi, enxergando-se via Tailscale), como passo prévio para comparar com uma implementação equivalente em [Estrove](https://estrove.com/pt/language).

Aqui não há "resultado de supercomputador". Há um **diário de obstáculos** — a maioria operacionais, cada um pequeno, todos entrando no caminho. E, no fim, duas rodadas com 10 repetições cada uma, para dois cenários de rede (`hostNetwork` e rede de pod).

## O que ficou pronto

- **[`PLANO-ACAO.md`](PLANO-ACAO.md)** — plano completo em 12 fases (protocolo, inventário, transporte, baseline OSU, modelo de execução, toolchain Estrove, FFI, benchmark, testes, execução comparativa, controle de heterogeneidade, análise).
- **[`images/osu/Dockerfile`](images/osu/Dockerfile)** — imagem reprodutível com MPICH 4.2.3 + OSU 7.4 compilados do fonte, sshd configurado para bootstrap do Hydra.
  Publicada em `docker.io/srmarinho/verde-benchmark:osu-mpich-4.2.3` (`sha256:4c0abaa…6221a`).
- **[`k8s/osu-podnet.yaml`](k8s/osu-podnet.yaml)** — Job + StatefulSet para o cenário *rede de pod* (CNI do k3s).
- **[`k8s/osu-podnet-bw-retry.yaml`](k8s/osu-podnet-bw-retry.yaml)** — retry do `osu_bw` com teto em 32 KB, `bash + pipefail`, e `timeout` em cada `mpiexec` (a rodada original travava, ver problema #9).
- **[`k8s/osu-hostnet.yaml`](k8s/osu-hostnet.yaml)** — cenário *hostNetwork* sem rebuild: sshd em porta 2222 e `~/.ssh/config` com `Port 2222` escrito pelo initContainer.
- **[`results/RELATORIO.md`](results/RELATORIO.md)** — relatório comparativo com estatísticas (mediana, p5/p95/p99, IQR) para os dois cenários.
- **[`results/results-all.csv`](results/results-all.csv)** / **[`stats-all.csv`](results/stats-all.csv)** — CSV longo por iteração e estatísticas agregadas.

## O que foi medido

Duas rodadas completas, mesmos binários (mesmo digest de imagem), mesmo MPICH, mesmas convenções de iteração/warmup:

| Cenário       | Rede                              | Nós                    | `osu_latency` | `osu_bw`         |
|---------------|-----------------------------------|------------------------|--------------:|-----------------:|
| `osu-podnet`  | Rede de pod (CNI do k3s + VXLAN)  | verde002 ↔ verde007/003 | 10/10, 1 B–1 MiB | 10/10, 1 B–32 KB |
| `osu-hostnet` | `hostNetwork` (sem CNI)           | verde002 ↔ verde003    | 10/10, 1 B–1 MiB | 10/10, 1 B–32 KB |

Observações que mudam a leitura dos números:

- Os IPs de host (`100.x.x.x`) são Tailscale — ou seja, o cenário `hostNetwork` **ainda passa por um overlay** (WireGuard), só não o do CNI. A diferença medida entre os dois cenários é o custo adicional do VXLAN do flannel por cima do Tailscale, não o custo total de todos os overlays.
- Teto do `osu_bw` em 32 KB foi uma decisão de projeto — acima disso o provider `tcp` do libfabric aborta com `OFI poll failed` durante `MPI_Waitall` (ver problema #8). Foi o mesmo teto para os dois cenários.
- Números completos em [`results/RELATORIO.md`](results/RELATORIO.md). Resumo: banda satura em ~7 MB/s nos dois cenários; latência de meia-viagem mediana vai de ~2 ms (pequenas) a ~150 ms (1 MiB) no pod e ~125 ms no host.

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

**Resolvido sem rebuild**: o sshd do container passa a rodar com `-p 2222` via `command` do k8s. O initContainer (que já estava copiando as chaves) também escreve `/root/.ssh/config` com `Port 2222`, para o cliente SSH do launcher saber qual porta usar. A imagem fica a mesma — só o YAML muda. `k8s/osu-hostnet.yaml` está completo e passou nos 20 reps.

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

### 11. `/bin/sh` da imagem é `dash`, não suporta `-o pipefail`

Ao tentar deixar o novo `run.sh` robusto contra `mpiexec` travado, coloquei `set -euo pipefail`. O container quebrou no primeiro `set`:

```
/etc/osu/run.sh: 2: set: Illegal option -o pipefail
```

Debian 12 slim usa `dash` como `/bin/sh`. Corrigido com `#!/usr/bin/env bash` e `command: ["/usr/bin/bash", "/etc/osu/run.sh"]`. Mais `timeout --signal=KILL --kill-after=10s 180s mpiexec ... || echo "rep $REP teve exit != 0; continuando"` em cada `mpiexec`, para que um rep travado não pare o loop.

### 12. StatefulSet com pod zumbi: DNS por pod não resolve até recreate forçado

Entre a rodada inicial e o retry do bw, o pod `worker-pod-1` ficou vivo mas sumiu do `Endpoints` do Service headless (só worker-pod-0 estava no `Endpoints`). O `getent hosts worker-pod-1.osu-workers-pod` retornava NXDOMAIN enquanto `worker-pod-0.osu-workers-pod` resolvia. O EndpointSlice tinha os dois IPs, mas o `Endpoints` legacy não — provável dessincronia entre controllers do k3s. `kubectl delete pod worker-pod-1 --force --grace-period=0` recriou o pod em outro nó e o DNS voltou. Lição: em iterações rápidas de StatefulSet, vale rodar um `kubectl get endpoints` antes de culpar o cliente SSH.

### 13. Tailscale é overlay invisível: `hostNetwork` não é "sem overlay"

Isso só ficou claro ao olhar os IPs do cluster depois da rodada do hostnet: todos os nós do Verde se falam por `100.x.x.x`, que é a faixa CGNAT do **Tailscale**. Então o cenário `hostNetwork` elimina o VXLAN do flannel do k3s, mas o tráfego continua passando por um túnel WireGuard do Tailscale antes de chegar ao Wi-Fi. Isso **não é um bug**, mas muda a leitura dos números: a diferença entre os dois cenários não é "sem overlay vs com overlay", é "só Tailscale vs Tailscale + VXLAN". A conclusão final precisa dizer isso explicitamente.

## O que **não** foi testado

- **Estrove** — fases 5 a 7 do plano. Nem começou. É o próximo marco.
- Comparação pareada OSU × Estrove — depende do anterior.
- Banda acima de 32 KB — depende de provider MPI mais tolerante (ex.: `FI_PROVIDER=sockets`, rebuild com `ch3:nemesis:tcp`) e/ou de link menos ruidoso.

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
