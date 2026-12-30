# Relatório parcial — OSU em cluster Verde (rede de pod)

**Data da rodada:** 2026-12-29 19:26:57 UTC
**Run ID:** `20261229T192657Z`
**Cenário:** OSU `mpich-4.2.3` + `osu-micro-benchmarks-7.4`, 2 processos MPI em nós distintos, rede normal de pod (CNI do k3s), transporte TCP sobre Wi-Fi.
**Imagem:** `docker.io/srmarinho/verde-benchmark@sha256:4c0abaaf9ed1af6fad91dad6758d0d698ad7313efceb0519394b083548d6221a`
**Nós:** rank 0 em `verde002 (100.121.241.59)`, rank 1 em `verde007 (100.65.93.61)`.

## Status de execução

| Benchmark     | Reps completas | Faixa de tamanhos válida | Observação |
|---------------|---------------:|--------------------------|------------|
| `osu_latency` | 10 / 10        | 1 B – 1 048 576 B        | Todas as reps terminaram |
| `osu_bw`      | 0 / 10         | 1 B – 32 768 B (parcial) | rep1 abortou em 65 536 B com `OFI poll failed (Input/output error)` no `MPI_Waitall` (janela de 64 `MPI_Isend`). `mpiexec` ficou travado após o abort, impedindo as reps 2-10 |

**Falha de banda em uma linha:** com janela de 64 mensagens não-bloqueantes, acima de 32 KB o completion queue do libfabric/OFI sobre TCP dá erro de I/O — compatível com retransmissão alta no Wi-Fi. Fase 10 do plano classifica a rep1 como inválida (`invalid_reason=partial-rep1-aborted-after-32768-OFI-error`).

## Latência — estatísticas sobre 10 repetições

Latência de meia-viagem em µs (média aritmética reportada pelo OSU por repetição, estatísticas aqui sobre essas médias).

| size_bytes |  n |    min_us |     p5_us |    p50_us |   mean_us |    p95_us |    p99_us |    max_us |  iqr_us | stdev_us |
|------------|----|-----------|-----------|-----------|-----------|-----------|-----------|-----------|---------|----------|
|          1 | 10 |   1966.43 |   1999.38 |   2191.89 |   2254.88 |   2599.43 |   2634.29 |   2643.01 |  211.10 |   205.07 |
|          2 | 10 |   1784.25 |   1868.55 |   2119.39 |   2262.36 |   3044.09 |   3269.25 |   3325.54 |  264.71 |   424.05 |
|          4 | 10 |   1938.35 |   1951.49 |   2151.59 |   2174.94 |   2398.64 |   2411.32 |   2414.49 |  200.64 |   154.12 |
|          8 | 10 |   1879.85 |   1909.18 |   2163.01 |   2349.55 |   3305.61 |   3361.45 |   3375.41 |  272.92 |   493.55 |
|         16 | 10 |   2044.65 |   2058.93 |   2168.89 |   2391.09 |   3268.48 |   3393.43 |   3424.67 |  316.09 |   452.17 |
|         32 | 10 |   1877.27 |   1898.40 |   2262.32 |   2638.54 |   3911.95 |   4290.19 |   4384.75 |  890.11 |   750.62 |
|         64 | 10 |   1998.39 |   2057.81 |   2207.94 |   2560.20 |   4006.54 |   4009.94 |   4010.79 |  236.40 |   730.41 |
|        128 | 10 |   1948.36 |   1950.70 |   2184.39 |   2346.21 |   3258.26 |   3298.42 |   3308.46 |  288.59 |   469.59 |
|        256 | 10 |   1971.11 |   2027.18 |   2375.42 |   2533.72 |   3288.40 |   3319.62 |   3327.42 |  783.91 |   476.33 |
|        512 | 10 |   2045.72 |   2052.66 |   2277.48 |   2332.62 |   2713.64 |   2805.15 |   2828.03 |  307.69 |   235.72 |
|       1024 | 10 |   2252.19 |   2282.79 |   2448.94 |   2538.45 |   3006.40 |   3129.38 |   3160.12 |  321.51 |   267.69 |
|       2048 | 10 |   2403.45 |   2416.93 |   2783.19 |   2796.04 |   3232.52 |   3378.74 |   3415.30 |  360.74 |   291.15 |
|       4096 | 10 |   2882.21 |   2899.89 |   3006.43 |   3182.69 |   3926.55 |   4258.97 |   4342.07 |  244.55 |   415.80 |
|       8192 | 10 |   3539.58 |   3599.37 |   3887.49 |   3979.47 |   4663.00 |   5050.08 |   5146.85 |  292.28 |   422.31 |
|      16384 | 10 |   5174.53 |   5248.29 |   5474.27 |   5542.65 |   6036.13 |   6121.67 |   6143.05 |  190.60 |   269.95 |
|      32768 | 10 |   7610.30 |   7784.85 |   8612.18 |   8488.62 |   9017.31 |   9062.61 |   9073.93 |  578.33 |   434.65 |
|      65536 | 10 |  12393.40 |  12430.33 |  13587.95 |  13550.50 |  14515.67 |  14580.34 |  14596.51 | 1414.62 |   789.45 |
|     131072 | 10 |  21366.76 |  22050.21 |  23841.36 |  23893.00 |  25631.58 |  25983.13 |  26071.02 | 1363.41 |  1237.78 |
|     262144 | 10 |  40757.30 |  40948.04 |  43815.58 |  44535.76 |  48825.37 |  49053.29 |  49110.27 | 4467.10 |  2829.37 |
|     524288 | 10 |  74707.96 |  74747.10 |  81472.20 |  81702.75 |  88328.87 |  89071.31 |  89256.92 | 4447.04 |  4489.16 |
|    1048576 | 10 | 145947.36 | 146433.45 | 154243.07 | 156214.57 | 168413.95 | 168521.04 | 168547.81 | 9281.26 |  7573.79 |

**Leitura rápida:**

- Piso de latência consistente em torno de **2 ms** para mensagens pequenas (1 B a 1 KB). Esse é o custo dominante do RTT sobre Wi-Fi + overlay do k3s, não do tamanho da mensagem.
- Variabilidade (`stdev` e `iqr`) grande em todos os tamanhos: `stdev` entre ~300 e ~2 800 µs; esperado para Wi-Fi.
- Crescimento aproximadamente linear a partir de 16 KB: mediana sobe de ~5 ms (16 KB) para ~148 ms (1 MiB) — ~29× para 64× mais bytes, consistente com janela de rede saturada.
- Com apenas 10 repetições, p95/p99 ainda são ruidosos (Fase 0 fala em 10+ como mínimo). Para o relatório final recomenda-se 30 reps.

## Largura de banda — dado único (inválido)

Só rep1 tem saída, e foi abortada. Tabela crua, sem agregação possível:

| size_bytes | bw_mb_s_rep1 |
|------------|--------------|
|          1 |         0.01 |
|          2 |         0.02 |
|          4 |         0.03 |
|          8 |         0.07 |
|         16 |         0.13 |
|         32 |         0.26 |
|         64 |         0.49 |
|        128 |         0.85 |
|        256 |         1.24 |
|        512 |         2.37 |
|       1024 |         2.87 |
|       2048 |         4.47 |
|       4096 |         5.51 |
|       8192 |         6.01 |
|      16384 |         6.06 |
|      32768 |         6.64 |

Esses valores não compõem comparação com Estrove porque: (a) uma única amostra, (b) a rodada abortou no tamanho seguinte, violando o critério de validade. São registrados para diagnóstico, não para análise.

## Arquivos gerados

- `results.csv` — CSV longo por iteração (campos da Fase 0 do plano).
- `latency-stats.csv` — estatísticas por tamanho para a latência.
- `launcher.log`, `20261229T192657Z.log` — logs crus.
- `osu_latency-20261229T192657Z-rep{1..10}.out` — saídas cruas do OSU.
- `osu_bw-20261229T192657Z-rep1.out` — saída crua parcial da banda.

## Próximos passos sugeridos

1. Re-rodar apenas `osu_bw` com teto em 32 KB para fechar as 10 reps nesse intervalo.
2. Para tamanhos grandes, trocar o provider do MPICH: rebuildar a imagem com `--with-device=ch3:nemesis:tcp` (sem libfabric), ou setar `FI_PROVIDER=sockets` em vez de `tcp`. O erro de CQ é típico do provider `tcp` do libfabric quando o socket perde pacotes.
3. Depois rodar o cenário `hostNetwork` (precisa rebuild da imagem com sshd em porta 2222 por causa do conflito com o sshd do host).
4. Começar a trilha Estrove (Fases 5–7) para ter o par comparável.
