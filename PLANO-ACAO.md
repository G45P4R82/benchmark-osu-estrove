# Plano de Acao: Benchmark Estrove no Cluster Verde

## Objetivo

Construir uma implementacao em Estrove equivalente aos testes `osu_latency` e
`osu_bw`, executa-la em dois notebooks do cluster Verde e compara-la com o OSU
Micro-Benchmarks sob as mesmas condicoes.

O resultado deve distinguir claramente:

- Estrove contra OSU;
- nativo contra container;
- TCP via Wi-Fi entre notebooks;
- resultado valido contra falha de infraestrutura;
- cluster Verde/Kubernetes contra os resultados originais do CENAPAD/PBS.

## Estado Atual

- O contexto Kubernetes `verde-k3s` esta acessivel.
- O cluster tem nos `Ready` e `NotReady`; apenas nos `Ready` poderao ser usados.
- O benchmark original foi feito para PBS, nao Kubernetes.
- Nao ha MPI Operator instalado no cluster.
- O Verde e um cluster k3s de notebooks antigos ligados por Wi-Fi, sem
  InfiniBand/RDMA.
- A documentacao da Estrove confirma `foreign namespace`, `Ptr(T)`, `ref` e
  chamadas diretas a codigo C.
- A Estrove nao oferece uma API MPI documentada em `std`; MPI devera ser
  declarado via FFI C ou por um shim pequeno.

## Orcamento, cronograma e autorizacoes

Cada fase tem um teto de tempo. Passado o teto, parar, registrar o que
falta e decidir entre continuar, cortar escopo ou abandonar o cenario.

```text
Fase 0  Protocolo                         0.5 dia
Fase 1  Inventario Verde                  1   dia
Fase 2  TCP sobre Wi-Fi validado          1   dia
Fase 3  Baseline OSU                      2   dias   (bloqueante)
Fase 4  Modelo de execucao distribuida    2   dias
Fase 5  Toolchain Estrove                 1   dia
Fase 6  Integracao Estrove/C/MPI          3   dias
Fase 7  Benchmark Estrove                 2   dias
Fase 8  Testes incrementais               2   dias
Fase 9  Execucao comparativa              2   dias
Fase 10 Heterogeneidade (contem Fase 9)   -
Fase 11 Analise e relatorio               2   dias
```

Teto total: 18.5 dias uteis. Se o acumulado passar de 25 dias, parar e
reavaliar objetivo.

Criterios de abandono por fase:

- Fase 3 e bloqueante: sem baseline OSU rodando, nao faz sentido
  seguir para Estrove;
- Fase 6 tem 3 dias no shim C antes de considerar FFI direta;
- Fase 9 exige ao menos UM par comparavel (OSU vs Estrove no mesmo
  `network_mode`); se nem isso sair, relatorio descreve apenas OSU.

Cadeia de autorizacoes, por acao e quem concede (preencher nomes antes
de qualquer execucao):

```text
Acao                                              Quem autoriza
---------------------------------------------------------------
Criar namespace dedicado no verde-k3s             <admin cluster>
Criar Job com hostNetwork: true                   <admin cluster>
Instalar MPI Operator (cluster-wide)              <admin cluster>
Publicar imagens no registry usado pelo cluster   <admin cluster>
Publicar relatorio final e dados                  <responsavel projeto>
```

Nenhuma acao dessa tabela comeca sem o "sim" explicito registrado no
log do projeto (data, pessoa, escopo).

## Fase 0: Fixar o protocolo

Definir e registrar antes de qualquer medicao:

- dois processos MPI, um por no, sempre em nos distintos (um unico no
  usaria shared memory e nao TCP);
- pelo menos 10 repeticoes por cenario, cada uma uma execucao separada
  do binario (nao reaproveitar processo); 30 se o tempo permitir;
- warmup de 10 iteracoes, descartadas antes das medidas;
- 100 iteracoes medidas por tamanho na latencia;
- para banda, janela de 64 mensagens nao-bloqueantes (ver Fase 7), 100
  janelas por tamanho;
- ladder de tamanhos fixo em potencias de 2: 1, 2, 4, 8, 16, 32, 64,
  128, 256, 512, 1024, 2048, 4096, 8192, 16384, 32768, 65536, 131072,
  262144, 524288, 1048576 (1 MiB);
- extensao para 4 MiB somente se a estabilidade for aceitavel; 64 MiB
  NAO sera executado em Wi-Fi (retransmissao e cauda dominam o sinal);
- nivel de thread MPI fixo e igual nos dois lados: `MPI_THREAD_SINGLE`,
  via `MPI_Init_thread`;
- mesma afinidade, mesmos nos e mesmos recursos para todas as
  implementacoes; se afinidade exigir `CAP_SYS_NICE`, documentar;
- relogio monotonicamente crescente; usar `MPI_Wtime` dos dois lados;
  medir sempre round-trip no rank 0 (meia-viagem reportada = tempo/2,
  ver Fase 7);
- payload verificavel: nos warmups, byte de posicao `i` = `i & 0xff`;
  conferir no receptor; descartar rodada se checksum divergir;
- toda execucao via Job do k3s (`kubectl apply -f job.yaml`), um Job
  por cenario; sem acesso aos hosts;
- formato CSV comum a OSU e Estrove.

Formato de resultado:

```text
timestamp_iso,run_id,implementation,mpi_impl,mpi_version,osu_version,
estrove_version,benchmark,transport,network_mode,size_bytes,
repetition,iteration,latency_us,bandwidth_mb_s,node_a,node_b,
node_a_rssi_dbm,node_b_rssi_dbm,node_a_load1,node_b_load1,
node_a_ac,node_b_ac,tcp_retrans_delta,valid,invalid_reason
```

`network_mode` assume `host` ou `pod`. `valid=false` exige
`invalid_reason` preenchido (ver Fase 10). Campos como `rssi` ou `ac`
ficam em branco quando a interface Wi-Fi nao esta visivel ao
container, e nao invalidam a rodada por isso.

## Fase 1: Inventario do Verde

Construir um diagnostico executado em pod ou job temporario, sem modificar
nos nem workloads existentes. Registrar:

- nos `Ready`, CPU (modelo, geracao, frequencia nominal e atual),
  memoria, arquitetura (confirmar `amd64` em todos; se houver `arm64`,
  parar e replanejar), kernel, firmware Wi-Fi;
- runtime de container;
- MPICH (escolha fixa; Open MPI nao sera usado para manter a
  comparacao controlada), versao exata e provider ativo;
- `mpiexec` e `hydra_pmi_proxy`;
- Singularity/Apptainer (apenas para registro, nao sera usado);
- interfaces Wi-Fi, SSID, canal, largura, enderecos dos notebooks;
- MTU da interface Wi-Fi e da interface do CNI; qual CNI o k3s usa
  (provavelmente flannel VXLAN); overhead de encapsulamento esperado;
- latencia ICMP p50/p95/p99, perda e retransmissoes TCP entre os nos,
  em pelo menos 60 s de amostra;
- sincronizacao de relogio: estado do NTP/chrony, offset entre os dois
  nos (apenas para registro; o benchmark usa `MPI_Wtime` de um unico
  lado);
- conectividade bidirecional entre dois nos, incluindo portas que o
  Hydra/PMI usa;
- workloads concorrentes e disponibilidade de CPU (`load1`, `load5`);
- governador de CPU atual (apenas registrar);
- permissoes para criar Jobs, volumes e `hostNetwork`.

Saidas:

```text
results/environment/verde-inventory.txt
results/environment/verde-network.txt
results/environment/verde-runtime.txt
```

Nao fazer `cordon`, `drain`, reinicializacao ou interrupcao de workloads sem
autorizacao explicita.

## Fase 2: Fixar TCP sobre Wi-Fi

O benchmark sera exclusivamente TCP sobre Wi-Fi. Nao usaremos UCX, OFED,
InfiniBand, RDMA, `mlx5` ou dispositivos privilegiados.

Precisamos registrar se o TCP passa por:

- rede do host ou overlay do CNI;
- `hostNetwork` ou rede normal de pod;
- endereco privado, NAT ou tunelamento;
- um ou mais saltos sem fio entre os notebooks.

O primeiro experimento usara `hostNetwork: true`, para evitar misturar o
overhead do overlay do k3s com o overhead do Wi-Fi. A rede normal de pod sera
medida depois como um cenario separado, com MTU anotada em ambos os casos.

Verificacao obrigatoria antes de qualquer medida valer, tudo feito
de dentro do container do Job:

- confirmar que MPI NAO caiu em shared memory nem self-channel; usar
  `MPIR_CVAR_CH4_OFI_ENABLE_SHM_SEND=0` e `MPICH_CH4_NM_PROVIDER=tcp`;
  registrar provider confirmado no log;
- validar com `ss -tnpi` dentro do pod mostrando sockets abertos entre
  os IPs dos ranks; sem essa confirmacao a rodada e invalida;
- registrar MTU visto pelo container (`ip -s link`) e se houve
  fragmentacao.

O overhead do overlay sera estimado comparando as duas rodadas
(`host` vs `pod`), nao assumido.

A infraestrutura Wi-Fi do Verde e tratada como dada: nao mexeremos em
AP, canal, SSID, power-save do radio ou governador de CPU dos
notebooks. A variabilidade que isso introduz vira rastreada por
observacao (RSSI, retransmissao, load1, ver Fase 10), nao controlada.

## Fase 3: Baseline OSU no Kubernetes

Preparar uma imagem reproduzivel, publicada por digest, contendo:

- sistema base aprovado, versao travada;
- compilador C, versao travada;
- MPICH em versao exata (ex. 4.2.x) compilada com `--with-device=ch4:ofi`
  ou `ch4:netmod=tcp`, sem shared memory habilitada por default;
- OSU Micro-Benchmarks em versao exata (verificar release disponivel
  no momento da compilacao; registrar hash do tarball);
- ferramentas de diagnostico (`ss`, `iproute2`, `tcpdump`, `iw`,
  `ethtool`, `chrony`).

Distribuicao da imagem no cluster:

- publicar em registry acessivel pelos nos, OU
- importar com `k3s ctr images import` em ambos os nos a partir do
  mesmo tarball; registrar digest em ambos.

Fazer `osu_bw` e `osu_latency` funcionarem primeiro. Validar:

- processos em nos diferentes (confirmar via `hostname` dentro de cada
  rank);
- transporte confirmado como TCP (ver Fase 2);
- ladder de tamanhos da Fase 0;
- pelo menos 10 repeticoes completas;
- logs completos, comandos registrados e `env | sort` capturado.

O baseline OSU e obrigatorio. Sem ele, nao ha comparacao confiavel com
Estrove. O resultado sera descrito como benchmark MPI/TCP sobre Wi-Fi em
notebooks, nao como benchmark de supercomputador ou InfiniBand.

## Fase 4: Modelo de execucao distribuida

O cluster nao possui MPI Operator. Escolher uma opcao antes de construir os
benchmarks:

### Opcao preferida: MPI Operator

Instalar um operador aprovado e executar um `MPIJob`, se houver autorizacao
para recursos cluster-wide.

### Opcao alternativa: launcher proprio

Criar um pod launcher e dois pods workers, com:

- StatefulSet + Service headless para nomes DNS estaveis
  (`worker-0.<svc>`, `worker-1.<svc>`), com `nodeSelector` fixando um
  pod por notebook;
- `hostNetwork: true` como ponto de partida, para isolar o overlay;
- bootstrap MPI via SSH: sshd rodando nos workers, par de chaves
  injetado por Secret, launcher chama `mpiexec -launcher ssh -hosts
  worker-0,worker-1 -n 2 ./programa`;
- portas da faixa Hydra PMI abertas entre workers (`MPIR_CVAR_CH4_OFI_...`
  e `HYDRA_HOST_FILE` registrados);
- `securityContext` com `SYS_NICE` se afinidade for exigida; caso o
  cluster recuse, afinidade sera registrada como "nao aplicavel" nos
  quatro cenarios da Fase 9 (igualdade e o que importa);
- PersistentVolume ou hostPath documentado para logs e resultados.

Nao assumir que `mpiexec` funcionara entre pods sem validar o processo de
bootstrap: smoke test da Fase 8, passo 6.

## Fase 5: Toolchain Estrove

Criar uma imagem de build para `linux/amd64` (mesma arquitetura
confirmada em TODOS os nos na Fase 1) com:

- EPM em versao exata, com digest registrado;
- compilador Estrove em versao exata;
- `std` e `std-extra` fixados por commit/tag;
- formatador e diagnosticos Estrove;
- compilador C em versao exata, igual ao da imagem do OSU;
- MESMO MPICH da imagem OSU, mesma versao, mesmas flags de build;
- ferramentas de link.

Plano B explicito: se a FFI direta da Estrove nao suportar passagem
de buffers grandes ou das constantes MPI (`MPI_COMM_WORLD`,
`MPI_BYTE`, `MPI_STATUS_IGNORE`) de forma estavel, o benchmark
Estrove sera construido sobre o shim C descrito na Fase 6 e isso sera
declarado no relatorio. Se nem o shim funcionar, abandonar o cenario
Estrove e concluir apenas com OSU, registrando o motivo.

Criar o projeto:

```text
estrove-mpi-benchmark/
  project.est
  project.lock
  src/main/main.est
  src/main/benchmark.est
  src/main/timing.est
  src/tests/
  native/mpi_shim.c
  native/mpi_shim.h
  container/
  k8s/
  scripts/
  results/
```

O projeto deve ser compilado sempre com:

```text
epm build --warnings
epm test
```

APIs Estrove e MPI devem ser confirmadas no compilador ou nos fontes antes de
serem usadas. Nao inventar assinaturas.

## Fase 6: Integracao Estrove/C/MPI

Comecar com uma funcao C minima para provar o ABI:

```c
int benchmark_add(int a, int b);
```

Depois testar, nesta ordem:

1. declaracao `foreign namespace`;
2. chamada de funcao C;
3. passagem de inteiros;
4. passagem de ponteiro e tamanho;
5. retorno de codigo de erro;
6. `MPI_Init_thread` com `MPI_THREAD_SINGLE` e `MPI_Finalize`;
7. `MPI_Comm_rank` e `MPI_Comm_size`;
8. `MPI_Barrier`;
9. `MPI_Send` e `MPI_Recv` com buffer pequeno;
10. `MPI_Send`/`MPI_Recv` com buffer de 1 MiB e checksum de payload;
11. `MPI_Isend`, `MPI_Irecv`, `MPI_Waitall` (exigidos pela banda, Fase 7);
12. `MPI_Wtime`.

Preferir inicialmente um shim C pequeno para esconder `MPI_Comm`,
`MPI_Status`, constantes e detalhes de ponteiros. Se a FFI direta for estavel
e segura, reduzir o shim e declarar MPI diretamente na Estrove.

O wrapper deve definir claramente:

- quem possui o buffer;
- quem pode altera-lo;
- tamanho em bytes;
- codigo de erro;
- comportamento de `MPI_Finalize`;
- tratamento de falhas.

## Fase 7: Implementar o benchmark Estrove

Replicar EXATAMENTE as convencoes do OSU, nao uma aproximacao.

### Latencia (equivalente ao `osu_latency`)

- ping-pong bloqueante: rank 0 faz `MPI_Send` + `MPI_Recv`; rank 1
  faz `MPI_Recv` + `MPI_Send`;
- medir no rank 0 com `MPI_Wtime` o tempo total de 100 round-trips
  por tamanho;
- latencia reportada = `(t_fim - t_ini) / (2 * 100)`, em microsegundos
  (meia-viagem, igual OSU);
- 10 iteracoes de warmup antes das 100 medidas, descartadas;
- repetir para cada tamanho do ladder (Fase 0);
- registrar cada iteracao individual no CSV (nao apenas a media),
  para permitir mediana e caudas na Fase 11.

### Largura de banda (equivalente ao `osu_bw`)

NAO usar `MPI_Send`/`MPI_Recv` em loop. OSU usa janela nao-bloqueante
pipelined:

- rank 0 posta `window=64` `MPI_Isend` do mesmo tamanho, chama
  `MPI_Waitall`, e espera um `MPI_Recv` curto de sincronizacao;
- rank 1 posta `window=64` `MPI_Irecv`, chama `MPI_Waitall`, e envia
  o `MPI_Send` curto de sincronizacao;
- repetir isso 100 vezes por tamanho (janela externa) dentro de uma
  unica medicao com `MPI_Wtime`;
- banda reportada = `(size * window * iters) / tempo`, em MB/s
  decimais (OSU usa 10^6, nao 2^20);
- 10 janelas de warmup, descartadas;
- janela, numero de iteracoes e base do MB nao mudam entre OSU e
  Estrove sem anotar isso no relatorio.

### Verificacao

- nos warmups, preencher buffer no rank 0 com byte `i & 0xff` e
  conferir no rank 1; falha invalida a rodada.

### Regras de ownership da Estrove

- buffers grandes nao devem ser copiados implicitamente;
- usar `inout` para alteracao no lugar;
- usar `sink` quando a funcao assumir ownership;
- usar `.dup()` somente quando uma segunda copia for intencional;
- nenhum emprestimo pode escapar da chamada.

## Fase 8: Testes incrementais

Executar nesta ordem:

1. programa Estrove local sem MPI;
2. chamada Estrove para o shim C;
3. inicializacao e finalizacao MPI;
4. comunicacao entre dois processos no mesmo pod;
5. comunicacao entre dois pods no mesmo no;
6. comunicacao entre dois notebooks por `hostNetwork`;
7. comunicacao entre dois notebooks pela rede normal de pod;
8. latencia Estrove contra `osu_latency`;
9. banda Estrove contra `osu_bw`;
10. repeticoes e tamanhos grandes;
11. execucao com container e transporte TCP.

Cada falha deve preservar o log completo, a versao das ferramentas e o
comando executado.

## Fase 9: Execucao comparativa

Definicao operacional de "nativo" e "container" num cluster k3s, onde
toda carga roda em pod:

- "nativo" = binario rodando em pod com `hostNetwork: true`, sem
  overlay do CNI; e a referencia mais proxima de execucao direta no
  no sem exigir instalacao fora do k3s;
- "container" = mesmo binario em pod na rede normal de pod, atraves
  do CNI (flannel VXLAN no k3s default);
- instalacao direta no host NAO sera feita, porque viola a restricao
  da Fase 1 de nao modificar nos; se o relatorio precisar de
  "nativo bare metal" de verdade, isso exige autorizacao explicita
  para instalar MPICH nos notebooks e passa a ser um 5o cenario, nao
  substituto dos acima.

Executar quatro cenarios:

```text
OSU hostNetwork
OSU rede de pod
Estrove hostNetwork
Estrove rede de pod
```

Todos devem usar:

- os mesmos dois nos (confirmar hostname por rank);
- os mesmos limites de recursos (`requests` e `limits` iguais);
- a mesma politica de afinidade (ou todos sem, se o cluster recusar
  `SYS_NICE`);
- o mesmo ladder de tamanhos da Fase 0;
- os mesmos warmups;
- as mesmas iteracoes e a mesma janela de banda (64);
- o mesmo transporte TCP confirmado (ver Fase 2);
- pelo menos 10 repeticoes validas por tamanho (ver Fase 10 para o que
  conta como valida).

Cada cenario e uma serie independente. Comparacoes cruzadas devem ser
feitas apenas entre OSU e Estrove DENTRO do mesmo `network_mode`.

## Fase 10: Observar a heterogeneidade dos notebooks

Nao vamos controlar AC, governador, power-save do Wi-Fi nem quem mais
esta na rede. A estrategia e observar e registrar, e invalidar
repeticoes quando o sinal observado mudar demais durante a rodada.

Cada rodada registra, tudo lido de dentro do pod (ver campos CSV da
Fase 0):

- modelo de CPU e frequencia observada antes e durante;
- memoria total e disponivel;
- `load1` antes e durante;
- RSSI, bit rate do link Wi-Fi em cada no, quando a interface for
  visivel ao container;
- contadores TCP (`TcpRetransSegs`, `TcpLostRetransmit`) antes e
  depois (delta vai no CSV).

Criterios automaticos de invalidacao (`valid=false`, `invalid_reason`
preenchido):

- `load1` passou de 1.5x o valor pre-rodada em qualquer no;
- RSSI caiu mais de 6 dB em qualquer no, quando disponivel;
- `tcp_retrans_delta` acima de 0.5% dos segmentos enviados;
- transporte nao confirmado como TCP na janela de medida.

Repeticoes invalidas NAO entram em nenhum agregado. Se mais de 30% das
repeticoes de um tamanho forem invalidadas, o tamanho inteiro e
reportado como "nao conclusivo" e a rodada e reagendada.

## Fase 11: Analise

Adaptar os scripts do benchmark original para ler OSU e Estrove. Gerar:

- dados brutos imutaveis (CSV append-only com `valid` e `invalid_reason`);
- CSV normalizado, uma linha por iteracao;
- estatisticas por tamanho e por cenario, sobre as iteracoes validas
  (NAO usar media + desvio padrao como estatistica principal, porque
  latencia em Wi-Fi e cauda-pesada): mediana, p95, p99, IQR, minimo,
  maximo; media + desvio padrao reportados apenas para compatibilidade
  com o relatorio original;
- intervalos de confianca de 95% via bootstrap (10k reamostragens) sobre
  a mediana;
- graficos de latencia (mediana com banda p5-p95);
- graficos de largura de banda (mediana com banda p5-p95);
- diferenca percentual sempre contra o baseline declarado: `OSU
  hostNetwork` para comparacoes de linguagem; `hostNetwork` contra
  `rede de pod` da mesma implementacao para comparacoes de overlay;
- identificacao de outliers por IQR (Tukey 1.5x) alem do que foi
  invalidado na Fase 10;
- relatorio com transporte confirmado, versoes travadas, digests das
  imagens e ambiente capturado.

Separar no relatorio, com teste de diferenca por pares quando aplicavel:

- efeito da linguagem (OSU hostNetwork vs Estrove hostNetwork);
- efeito do MPI (nao separavel neste experimento porque MPICH e
  comum; registrar como constante controlada);
- efeito do container/overlay (hostNetwork vs rede de pod para cada
  implementacao);
- efeito do Wi-Fi (variancia entre repeticoes ao longo do tempo, mesmo
  cenario);
- efeito da carga concorrente do cluster (correlacao entre `load1` e
  latencia nas iteracoes validas).

## Criterios de conclusao

O experimento estara concluido quando:

- o inventario do Verde estiver preservado;
- o baseline OSU funcionar;
- o transporte estiver comprovado como TCP, verificado por `ss`/`tcpdump`;
- o wrapper C/MPI estiver testado, incluindo `MPI_Isend`/`Waitall`;
- o benchmark Estrove compilar e passar nos testes, incluindo checksum
  de payload;
- os quatro cenarios comparaveis executarem, ou as falhas estiverem
  documentadas;
- existirem pelo menos 10 repeticoes validas por tamanho em cada
  cenario, ou o tamanho estiver marcado como nao conclusivo;
- logs, comandos, imagens (por digest) e versoes estiverem registrados;
- os resultados puderem ser reproduzidos a partir dos digests e do CSV
  bruto, sem depender de estado manual;
- o relatorio declarar explicitamente que o transporte foi TCP sobre Wi-Fi
  e que a estatistica principal e mediana + IQR, nao media + desvio padrao.

## Primeira execucao autorizada

A primeira mudanca operacional deve ser somente o baseline TCP sobre Wi-Fi da
Fase 3. Em seguida, faremos o smoke test Estrove. A implementacao Estrove so
comeca depois que a comunicacao TCP entre dois notebooks estiver validada.

## Fontes

- Linguagem Estrove: https://estrove.com/pt/language
- Livro e referencia Estrove: https://estrove.com/pt/book
- Guia para agentes Estrove: https://estrove.com/download/agents/AGENTS.md
- Benchmark HPC/CENAPAD: https://github.com/G45P4R82/hpc-benchmark-cenapad
