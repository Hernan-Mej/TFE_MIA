# Resultados para la memoria
Ejecución: completo · generado 2026-12-07 15:41

## Resumen por configuración
| bench    | config   |   acc_mean |   acc_std |   em_mean |   em_std |   f1_mean |   f1_std |   f_ref_mean |   f_ref_std |   f_ctx_mean |   f_ctx_std |   alucinacion_mean |   alucinacion_std |   latencia_s_mediana |   latencia_s_p90 |
|:---------|:---------|-----------:|----------:|----------:|---------:|----------:|---------:|-------------:|------------:|-------------:|------------:|-------------------:|------------------:|---------------------:|-----------------:|
| frames   | B0       |     0.0933 |    0.0014 |    0.0708 |   0.0014 |    0.1281 |   0.0007 |       0.4219 |      0.0048 |     nan      |    nan      |             0.5781 |            0.0048 |               3.9813 |           7.1453 |
| frames   | FC       |     0.1917 |    0.0029 |    0.1392 |   0.0029 |    0.2129 |   0.0009 |       0.587  |      0.0089 |       0.5717 |      0.0102 |             0.413  |            0.0089 |              10.3808 |          14.2806 |
| frames   | FT       |     0.0858 |    0.0101 |    0.0483 |   0.0058 |    0.1463 |   0.0094 |       0.2414 |      0.0205 |     nan      |    nan      |             0.7586 |            0.0205 |               3.1132 |           4.5995 |
| frames   | OR       |     0.2533 |    0.0029 |    0.1825 |   0      |    0.2846 |   0.002  |       0.7472 |      0.0024 |       0.7344 |      0.0043 |             0.2528 |            0.0024 |               4.1213 |           6.3655 |
| frames   | RAG      |     0.1925 |    0.0025 |    0.1367 |   0.0014 |    0.2283 |   0.0025 |       0.7149 |      0.0042 |       0.7168 |      0.0047 |             0.2851 |            0.0042 |               4.2783 |           7.9903 |
| hotpotqa | B0       |     0.242  |    0.002  |    0.242  |   0.002  |    0.3151 |   0.0021 |       0.4062 |      0.0026 |     nan      |    nan      |             0.5938 |            0.0026 |               3.3585 |           4.3408 |
| hotpotqa | FC       |     0.4793 |    0.0061 |    0.4793 |   0.0061 |    0.5862 |   0.0034 |       0.7231 |      0.0094 |       0.8637 |      0.0084 |             0.2769 |            0.0094 |               8.6137 |          10.6214 |
| hotpotqa | FT       |     0.25   |    0.002  |    0.25   |   0.002  |    0.3567 |   0.0036 |       0.4321 |      0.003  |     nan      |    nan      |             0.5679 |            0.003  |               2.3666 |           3.0539 |
| hotpotqa | OR       |     0.6527 |    0.0012 |    0.6527 |   0.0012 |    0.7841 |   0.0004 |       0.8338 |      0.0008 |       0.9463 |      0.001  |             0.1662 |            0.0008 |               2.9881 |           3.9298 |
| hotpotqa | RAG      |     0.516  |    0.002  |    0.516  |   0.002  |    0.6329 |   0.0016 |       0.7591 |      0.0024 |       0.9381 |      0.001  |             0.2409 |            0.0024 |               3.3324 |           4.179  |

## Pruebas pareadas (Holm)
| bench    | metrica   | A   | B   |   n |   dif_A_menos_B |   ic95_inf |   ic95_sup |      p | prueba    |   p_holm |   mediana_A |   mediana_B |
|:---------|:----------|:----|:----|----:|----------------:|-----------:|-----------:|-------:|:----------|---------:|------------:|------------:|
| hotpotqa | acc       | B0  | RAG | 500 |         -0.274  |    -0.32   |    -0.228  | 0      | McNemar   |   0      |    nan      |    nan      |
| hotpotqa | acc       | B0  | FT  | 500 |         -0.01   |    -0.042  |     0.024  | 0.6301 | McNemar   |   0.6301 |    nan      |    nan      |
| hotpotqa | acc       | B0  | FC  | 500 |         -0.236  |    -0.282  |    -0.19   | 0      | McNemar   |   0      |    nan      |    nan      |
| hotpotqa | acc       | B0  | OR  | 500 |         -0.41   |    -0.458  |    -0.364  | 0      | McNemar   |   0      |    nan      |    nan      |
| hotpotqa | acc       | RAG | FT  | 500 |          0.264  |     0.218  |     0.31   | 0      | McNemar   |   0      |    nan      |    nan      |
| hotpotqa | acc       | RAG | FC  | 500 |          0.038  |    -0.002  |     0.076  | 0.079  | McNemar   |   0.158  |    nan      |    nan      |
| hotpotqa | acc       | RAG | OR  | 500 |         -0.136  |    -0.174  |    -0.098  | 0      | McNemar   |   0      |    nan      |    nan      |
| hotpotqa | acc       | FT  | FC  | 500 |         -0.226  |    -0.272  |    -0.182  | 0      | McNemar   |   0      |    nan      |    nan      |
| hotpotqa | acc       | FT  | OR  | 500 |         -0.4    |    -0.446  |    -0.356  | 0      | McNemar   |   0      |    nan      |    nan      |
| hotpotqa | acc       | FC  | OR  | 500 |         -0.174  |    -0.214  |    -0.134  | 0      | McNemar   |   0      |    nan      |    nan      |
| hotpotqa | f1        | B0  | RAG | 500 |         -0.3177 |    -0.3621 |    -0.2747 | 0      | bootstrap |   0      |    nan      |    nan      |
| hotpotqa | f1        | B0  | FT  | 500 |         -0.0415 |    -0.0706 |    -0.0121 | 0.0062 | bootstrap |   0.0124 |    nan      |    nan      |
| hotpotqa | f1        | B0  | FC  | 500 |         -0.271  |    -0.3155 |    -0.2283 | 0      | bootstrap |   0      |    nan      |    nan      |
| hotpotqa | f1        | B0  | OR  | 500 |         -0.469  |    -0.5125 |    -0.4261 | 0      | bootstrap |   0      |    nan      |    nan      |
| hotpotqa | f1        | RAG | FT  | 500 |          0.2762 |     0.232  |     0.3213 | 0      | bootstrap |   0      |    nan      |    nan      |
| hotpotqa | f1        | RAG | FC  | 500 |          0.0467 |     0.0077 |     0.0849 | 0.022  | bootstrap |   0.022  |    nan      |    nan      |
| hotpotqa | f1        | RAG | OR  | 500 |         -0.1512 |    -0.1883 |    -0.1149 | 0      | bootstrap |   0      |    nan      |    nan      |
| hotpotqa | f1        | FT  | FC  | 500 |         -0.2295 |    -0.2721 |    -0.1868 | 0      | bootstrap |   0      |    nan      |    nan      |
| hotpotqa | f1        | FT  | OR  | 500 |         -0.4274 |    -0.4692 |    -0.3862 | 0      | bootstrap |   0      |    nan      |    nan      |
| hotpotqa | f1        | FC  | OR  | 500 |         -0.1979 |    -0.2363 |    -0.1596 | 0      | bootstrap |   0      |    nan      |    nan      |
| hotpotqa | f_ref     | B0  | RAG | 499 |         -0.3531 |    -0.3989 |    -0.3067 | 0      | bootstrap |   0      |    nan      |    nan      |
| hotpotqa | f_ref     | B0  | FT  | 499 |         -0.0267 |    -0.0673 |     0.0135 | 0.1824 | bootstrap |   0.1824 |    nan      |    nan      |
| hotpotqa | f_ref     | B0  | FC  | 499 |         -0.317  |    -0.3592 |    -0.2747 | 0      | bootstrap |   0      |    nan      |    nan      |
| hotpotqa | f_ref     | B0  | OR  | 499 |         -0.4273 |    -0.4684 |    -0.3845 | 0      | bootstrap |   0      |    nan      |    nan      |
| hotpotqa | f_ref     | RAG | FT  | 500 |          0.327  |     0.2797 |     0.3739 | 0      | bootstrap |   0      |    nan      |    nan      |
| hotpotqa | f_ref     | RAG | FC  | 500 |          0.0359 |    -0.0007 |     0.0744 | 0.0538 | bootstrap |   0.1076 |    nan      |    nan      |
| hotpotqa | f_ref     | RAG | OR  | 500 |         -0.0748 |    -0.1119 |    -0.0373 | 0      | bootstrap |   0      |    nan      |    nan      |
| hotpotqa | f_ref     | FT  | FC  | 500 |         -0.291  |    -0.3361 |    -0.2461 | 0      | bootstrap |   0      |    nan      |    nan      |
| hotpotqa | f_ref     | FT  | OR  | 500 |         -0.4017 |    -0.445  |    -0.357  | 0      | bootstrap |   0      |    nan      |    nan      |
| hotpotqa | f_ref     | FC  | OR  | 500 |         -0.1107 |    -0.1484 |    -0.0741 | 0      | bootstrap |   0      |    nan      |    nan      |
| hotpotqa | f_ctx     | RAG | FC  | 500 |          0.0744 |     0.0462 |     0.1021 | 0      | bootstrap |   0      |    nan      |    nan      |
| hotpotqa | f_ctx     | RAG | OR  | 500 |         -0.0082 |    -0.0306 |     0.0143 | 0.4914 | bootstrap |   0.4914 |    nan      |    nan      |
| hotpotqa | f_ctx     | FC  | OR  | 500 |         -0.0826 |    -0.1095 |    -0.0559 | 0      | bootstrap |   0      |    nan      |    nan      |
| frames   | acc       | B0  | RAG | 400 |         -0.1    |    -0.1375 |    -0.06   | 0      | McNemar   |   0      |    nan      |    nan      |
| frames   | acc       | B0  | FT  | 400 |          0.0125 |    -0.015  |     0.0425 | 0.4862 | McNemar   |   0.9725 |    nan      |    nan      |
| frames   | acc       | B0  | FC  | 400 |         -0.0975 |    -0.135  |    -0.0575 | 0      | McNemar   |   0      |    nan      |    nan      |
| frames   | acc       | B0  | OR  | 400 |         -0.1625 |    -0.205  |    -0.12   | 0      | McNemar   |   0      |    nan      |    nan      |
| frames   | acc       | RAG | FT  | 400 |          0.1125 |     0.0725 |     0.1525 | 0      | McNemar   |   0      |    nan      |    nan      |
| frames   | acc       | RAG | FC  | 400 |          0.0025 |    -0.0325 |     0.0375 | 1      | McNemar   |   1      |    nan      |    nan      |
| frames   | acc       | RAG | OR  | 400 |         -0.0625 |    -0.09   |    -0.0375 | 0      | McNemar   |   0.0001 |    nan      |    nan      |
| frames   | acc       | FT  | FC  | 400 |         -0.11   |    -0.1475 |    -0.0725 | 0      | McNemar   |   0      |    nan      |    nan      |
| frames   | acc       | FT  | OR  | 400 |         -0.175  |    -0.2175 |    -0.1325 | 0      | McNemar   |   0      |    nan      |    nan      |
| frames   | acc       | FC  | OR  | 400 |         -0.065  |    -0.105  |    -0.025  | 0.0032 | McNemar   |   0.0096 |    nan      |    nan      |
| frames   | f1        | B0  | RAG | 400 |         -0.1002 |    -0.1383 |    -0.0618 | 0      | bootstrap |   0      |    nan      |    nan      |
| frames   | f1        | B0  | FT  | 400 |         -0.0181 |    -0.0446 |     0.0092 | 0.1808 | bootstrap |   0.3616 |    nan      |    nan      |
| frames   | f1        | B0  | FC  | 400 |         -0.0848 |    -0.1211 |    -0.0491 | 0      | bootstrap |   0      |    nan      |    nan      |
| frames   | f1        | B0  | OR  | 400 |         -0.1565 |    -0.1973 |    -0.1149 | 0      | bootstrap |   0      |    nan      |    nan      |
| frames   | f1        | RAG | FT  | 400 |          0.0821 |     0.044  |     0.1198 | 0      | bootstrap |   0      |    nan      |    nan      |
| frames   | f1        | RAG | FC  | 400 |          0.0154 |    -0.0185 |     0.0493 | 0.366  | bootstrap |   0.366  |    nan      |    nan      |
| frames   | f1        | RAG | OR  | 400 |         -0.0563 |    -0.0801 |    -0.0335 | 0      | bootstrap |   0      |    nan      |    nan      |
| frames   | f1        | FT  | FC  | 400 |         -0.0666 |    -0.1031 |    -0.0306 | 0      | bootstrap |   0      |    nan      |    nan      |
| frames   | f1        | FT  | OR  | 400 |         -0.1384 |    -0.1799 |    -0.0974 | 0      | bootstrap |   0      |    nan      |    nan      |
| frames   | f1        | FC  | OR  | 400 |         -0.0717 |    -0.1081 |    -0.0356 | 0      | bootstrap |   0      |    nan      |    nan      |
| frames   | f_ref     | B0  | RAG | 396 |         -0.2937 |    -0.3388 |    -0.2474 | 0      | bootstrap |   0      |    nan      |    nan      |
| frames   | f_ref     | B0  | FT  | 399 |          0.1812 |     0.1389 |     0.2231 | 0      | bootstrap |   0      |    nan      |    nan      |
| frames   | f_ref     | B0  | FC  | 398 |         -0.1658 |    -0.2131 |    -0.1186 | 0      | bootstrap |   0      |    nan      |    nan      |
| frames   | f_ref     | B0  | OR  | 399 |         -0.3234 |    -0.371  |    -0.2769 | 0      | bootstrap |   0      |    nan      |    nan      |
| frames   | f_ref     | RAG | FT  | 397 |          0.4765 |     0.4356 |     0.5167 | 0      | bootstrap |   0      |    nan      |    nan      |
| frames   | f_ref     | RAG | FC  | 396 |          0.1254 |     0.0812 |     0.1694 | 0      | bootstrap |   0      |    nan      |    nan      |
| frames   | f_ref     | RAG | OR  | 397 |         -0.0329 |    -0.0622 |    -0.0047 | 0.0226 | bootstrap |   0.0226 |    nan      |    nan      |
| frames   | f_ref     | FT  | FC  | 399 |         -0.3466 |    -0.3898 |    -0.3031 | 0      | bootstrap |   0      |    nan      |    nan      |
| frames   | f_ref     | FT  | OR  | 400 |         -0.5058 |    -0.5449 |    -0.4668 | 0      | bootstrap |   0      |    nan      |    nan      |
| frames   | f_ref     | FC  | OR  | 399 |         -0.1597 |    -0.2029 |    -0.116  | 0      | bootstrap |   0      |    nan      |    nan      |
| frames   | f_ctx     | RAG | FC  | 400 |          0.1465 |     0.1028 |     0.1911 | 0      | bootstrap |   0      |    nan      |    nan      |
| frames   | f_ctx     | RAG | OR  | 399 |         -0.0183 |    -0.0454 |     0.0086 | 0.1812 | bootstrap |   0.1812 |    nan      |    nan      |
| frames   | f_ctx     | FC  | OR  | 399 |         -0.1651 |    -0.2079 |    -0.1223 | 0      | bootstrap |   0      |    nan      |    nan      |
| hotpotqa | latencia  | B0  | RAG | 100 |        nan      |   nan      |   nan      | 0.4682 | nan       |   0.4682 |      3.3585 |      3.3324 |
| hotpotqa | latencia  | B0  | FT  | 100 |        nan      |   nan      |   nan      | 0      | nan       |   0      |      3.3585 |      2.3666 |
| hotpotqa | latencia  | B0  | FC  | 100 |        nan      |   nan      |   nan      | 0      | nan       |   0      |      3.3585 |      8.6137 |
| hotpotqa | latencia  | B0  | OR  | 100 |        nan      |   nan      |   nan      | 0      | nan       |   0      |      3.3585 |      2.9881 |
| hotpotqa | latencia  | RAG | FT  | 100 |        nan      |   nan      |   nan      | 0      | nan       |   0      |      3.3324 |      2.3666 |
| hotpotqa | latencia  | RAG | FC  | 100 |        nan      |   nan      |   nan      | 0      | nan       |   0      |      3.3324 |      8.6137 |
| hotpotqa | latencia  | RAG | OR  | 100 |        nan      |   nan      |   nan      | 0      | nan       |   0      |      3.3324 |      2.9881 |
| hotpotqa | latencia  | FT  | FC  | 100 |        nan      |   nan      |   nan      | 0      | nan       |   0      |      2.3666 |      8.6137 |
| hotpotqa | latencia  | FT  | OR  | 100 |        nan      |   nan      |   nan      | 0      | nan       |   0      |      2.3666 |      2.9881 |
| hotpotqa | latencia  | FC  | OR  | 100 |        nan      |   nan      |   nan      | 0      | nan       |   0      |      8.6137 |      2.9881 |
| frames   | latencia  | B0  | RAG | 100 |        nan      |   nan      |   nan      | 0.0461 | nan       |   0.0923 |      3.9813 |      4.2783 |
| frames   | latencia  | B0  | FT  | 100 |        nan      |   nan      |   nan      | 0      | nan       |   0      |      3.9813 |      3.1132 |
| frames   | latencia  | B0  | FC  | 100 |        nan      |   nan      |   nan      | 0      | nan       |   0      |      3.9813 |     10.3808 |
| frames   | latencia  | B0  | OR  | 100 |        nan      |   nan      |   nan      | 0.4132 | nan       |   0.4132 |      3.9813 |      4.1213 |
| frames   | latencia  | RAG | FT  | 100 |        nan      |   nan      |   nan      | 0      | nan       |   0      |      4.2783 |      3.1132 |
| frames   | latencia  | RAG | FC  | 100 |        nan      |   nan      |   nan      | 0      | nan       |   0      |      4.2783 |     10.3808 |
| frames   | latencia  | RAG | OR  | 100 |        nan      |   nan      |   nan      | 0      | nan       |   0      |      4.2783 |      4.1213 |
| frames   | latencia  | FT  | FC  | 100 |        nan      |   nan      |   nan      | 0      | nan       |   0      |      3.1132 |     10.3808 |
| frames   | latencia  | FT  | OR  | 100 |        nan      |   nan      |   nan      | 0      | nan       |   0      |      3.1132 |      4.1213 |
| frames   | latencia  | FC  | OR  | 100 |        nan      |   nan      |   nan      | 0      | nan       |   0      |     10.3808 |      4.1213 |

## Coste
| bench    | config   |   uc_fijo |   uc_var_por_pregunta |   tok_in_medio |   tok_out_medio |   uc_var_sin_lotes |   C_1000 |   C_10000 |   C_100000 |   C_1000000 |
|:---------|:---------|----------:|----------------------:|---------------:|----------------:|-------------------:|---------:|----------:|-----------:|------------:|
| hotpotqa | B0       |    0      |                0.0002 |         130.65 |         71.9187 |             0.002  |   0.2047 |    0.2047 |     0.2047 |      0.2047 |
| hotpotqa | RAG      |    0.0164 |                0.0004 |         949.42 |         51.6973 |             0.0016 |   0.3786 |    0.3639 |     0.3624 |      0.3622 |
| hotpotqa | FT       |    4.7607 |                0.0001 |         130.65 |         39.45   |             0.0012 |   4.8765 |    0.5919 |     0.1634 |      0.1206 |
| hotpotqa | FC       |    0.0164 |                0.0007 |        2917.05 |        131.208  |             0.0042 |   0.7055 |    0.6908 |     0.6893 |      0.6892 |
| hotpotqa | OR       |  nan      |                0.0003 |         369.39 |         50.2453 |             0.0014 |   0.2994 |    0.2994 |     0.2994 |      0.2994 |
| frames   | B0       |    0      |                0.0002 |         143.6  |         95.9967 |             0.0027 |   0.2047 |    0.2047 |     0.2047 |      0.2047 |
| frames   | RAG      |    0.0406 |                0.0004 |        1702.55 |         74.17   |             0.0027 |   0.4028 |    0.3663 |     0.3626 |      0.3623 |
| frames   | FT       |   12.6766 |                0.0001 |         143.6  |         52.9433 |             0.0016 |  12.7925 |    1.3835 |     0.2426 |      0.1285 |
| frames   | FC       |    0.0406 |                0.0007 |        4616.4  |        168.428  |             0.0054 |   0.7298 |    0.6932 |     0.6896 |      0.6892 |
| frames   | OR       |  nan      |                0.0003 |        1672.06 |         71.1625 |             0.0024 |   0.2994 |    0.2994 |     0.2994 |      0.2994 |

## Equilibrio FT
| bench    | FT_frente_a   |   N_equilibrio |
|:---------|:--------------|---------------:|
| hotpotqa | RAG           |       19255    |
| hotpotqa | FC            |        8274.76 |
| frames   | RAG           |       51283.8  |
| frames   | FC            |       22039    |

## Comportamiento FC
| bench    |   llamadas_media |   sin_busqueda |   formato_valido |
|:---------|-----------------:|---------------:|-----------------:|
| frames   |           2.96   |          0.01  |           0.9525 |
| hotpotqa |           2.9793 |          0.002 |           0.9907 |

## Exactitud por tipo
| bench    | tipo                 |    B0 |    FC |    FT |    OR |   RAG |   n_preguntas |
|:---------|:---------------------|------:|------:|------:|------:|------:|--------------:|
| frames   | Multiple constraints | 0.09  | 0.277 | 0.094 | 0.358 | 0.27  |           159 |
| frames   | Numerical reasoning  | 0.077 | 0.07  | 0.061 | 0.122 | 0.087 |           142 |
| frames   | Post processing      | 0.143 | 0.19  | 0.095 | 0.286 | 0.286 |             7 |
| frames   | Tabular reasoning    | 0.132 | 0.211 | 0.118 | 0.279 | 0.221 |            68 |
| frames   | Temporal reasoning   | 0.083 | 0.292 | 0.083 | 0.25  | 0.194 |            24 |
| hotpotqa | bridge               | 0.162 | 0.454 | 0.183 | 0.648 | 0.485 |           400 |
| hotpotqa | comparison           | 0.56  | 0.58  | 0.517 | 0.67  | 0.64  |           100 |

## Presupuesto consumido
| etapa                  |   horas |   uc_estimadas |
|:-----------------------|--------:|---------------:|
| 1_subconjuntos         |    0.01 |           0.01 |
| 2_corpus               |    0.25 |           0.42 |
| 3_indices              |    0.03 |           0.06 |
| 4_sinteticos           |    2.64 |           4.51 |
| 4b_datasets_ft         |    0.01 |           0.02 |
| 5_qlora_frames_s13     |    3.76 |           6.43 |
| 5_qlora_frames_s2026   |    6.4  |          10.94 |
| 5_qlora_frames_s42     |    6.42 |          10.97 |
| 5_qlora_hotpotqa_s13   |    2.02 |           3.46 |
| 5_qlora_hotpotqa_s2026 |    2.02 |           3.46 |
| 5_qlora_hotpotqa_s42   |    2.02 |           3.46 |
| 6_inferencia           |    2.75 |           4.7  |
| 7_latencia             |    1.47 |           2.52 |
| 8_juez                 |    2.93 |           5.01 |
| 9_analisis             |    0    |           0    |

## kappa.json
```json
{}
```

## pareto.json
```json
{
  "hotpotqa": {
    "no_dominadas": [
      "B0",
      "FT",
      "RAG"
    ],
    "dominadas": [
      "FC"
    ]
  },
  "frames": {
    "no_dominadas": [
      "B0",
      "FT",
      "RAG"
    ],
    "dominadas": [
      "FC"
    ]
  }
}
```

## Entrenamientos QLoRA
|    | adaptador         | bench    |   semilla | gpu   |   horas | reanudado   |   ejemplos |   tokens_epoca |   tok_por_s |   vram_max_gb |
|---:|:------------------|:---------|----------:|:------|--------:|:------------|-----------:|---------------:|------------:|--------------:|
|  0 | ft_hotpotqa_s13   | hotpotqa |        13 | L4    |   2.016 | False       |      19753 |        2400139 |     661.432 |         8.534 |
|  1 | ft_hotpotqa_s42   | hotpotqa |        42 | L4    |   2.014 | False       |      19753 |        2400139 |     662.041 |        11.68  |
|  2 | ft_hotpotqa_s2026 | hotpotqa |      2026 | L4    |   2.017 | False       |      19753 |        2400139 |     661.171 |        11.68  |
|  3 | ft_frames_s13     | frames   |        13 | L4    |   3.727 | True        |      49006 |        7672423 |     nan     |         8.871 |
|  4 | ft_frames_s42     | frames   |        42 | L4    |   6.399 | False       |      49006 |        7672423 |     666.092 |        11.763 |
|  5 | ft_frames_s2026   | frames   |      2026 | L4    |   6.381 | False       |      49006 |        7672423 |     668.036 |        11.763 |
