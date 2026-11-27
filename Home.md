# Wiki — kansho (Embedded Hoeffding Tree in C11)

Bem-vindo à Wiki oficial do **kansho** (簡樹, *árvore simples*), uma implementação ultraleve de **Hoeffding Trees (`VFDT`, `HAT`, `VFDT-R` / `FIMT-DD` e `HAT-R`)**, detectores de mudança de conceito (**`ADWIN2`**) e **Aprendizado Federado Embarcado (`Fed-Forest` & `Fed-VFDT`)** em **C11 puro**, projetada para aprendizado incremental (*online/streaming*) e inferência em tempo real em microcontroladores e sistemas embarcados com forte restrição de memória (**$\le 1\text{ MB}$ de RAM**, escalável para **$< 10\text{ KB}$**, com **zero `malloc`/`free`**).

---

## Índice de Páginas da Wiki

### 1. Guias Práticos e Referência de Uso
- **[Exemplos e Receitas da API](Exemplos-e-Receitas-API)**
  Exemplos completos comentados em C11 para Classificação (`VFDT`), Adaptação a *Concept Drift* (`HAT` + `ADWIN2`), Regressão Contínua (`VFDT-R` / `HAT-R`), Atributos Mistos (Numéricos + Categóricos) com valores ausentes (`NaN`), Serialização Binária para Flash/EEPROM (`ht_tree_save` / `ht_tree_load`) e Aprendizado Federado.
- **[Aprendizado Federado (`Fed-Forest` & `Fed-VFDT`)](Aprendizado-Federado)**
  Guia completo da **`v0.5.0`**: Modo 1 (`Fed-Forest` com compactação BFS e votação ponderada), Modo 2 (`Fed-VFDT` Coordenado via consenso `QUORUM`/`MAJORITY`/`MERIT` e `Stats-Merge` exato em Non-IID extremo), protocolo binário `HFED` com CRC32, recuperação de *stragglers* e resultados multi-cliente.
- **[Referência de Parâmetros e Macros](Referencia-de-Parametros-e-Macros)**
  Tabelas detalhadas de todos os hiperparâmetros em runtime (`ht_config_params_t` e `ht_adwin_config_t`), macros de compilação (`core/ht_config.h`), fórmulas de dimensionamento em bytes e perfis de compilação prontos por categoria de microcontrolador.
- **[Orçamento de Memória e Cross-Compilation](Orcamento-de-Memoria-e-Cross-Compilation)**
  Consumo medido em Flash/ROM (`.text` em `arm-none-eabi-gcc` e `xtensa-esp32-elf-gcc`), tamanho do modelo serializado (`.bin`) por quantidade de nós, consumo de RAM volátil e flags recomendadas de compilação para Linux Embarcado e ARM Cortex-M / ESP32.

### 2. Internals, Arquitetura e Engenharia
- **[Arquitetura e Fluxogramas](Arquitetura-e-Fluxogramas)**
  Por que Hoeffding Tree no lugar do CART, decisões de design em baixo nível, alocador determinístico *Slab/Pool* livre de ponteiros (`uint16_t`) e fluxogramas Mermaid completos (roteamento iterativo, ciclo *Test-Then-Train*, avaliação do *Hoeffding Bound*, reciclagem de memória e substituição de subárvores no `HAT`/`HAT-R`).
- **[Origem: River, Scikit-Learn e Originalidade](Origem-River-Scikit-Learn-e-Originalidade)**
  Genealogia técnica e matriz comparativa tripla: o que foi extraído da teoria de streaming do River (`online-ml/river`), o que veio do design de dados e otimização numérica do Scikit-Learn (`sklearn.tree`), e as inovações originais da biblioteca (zero `malloc`, separação topologia/estado, reciclagem imediata e serialização 16-bit).
- **[Versionamento, Releases e Roadmap](Versionamento-Releases-e-Roadmap)**
  Arquitetura de versionamento SemVer 2.0.0 em C11 (`VERSION`, `HT_VERSION_*`, `ht_version()`), checklist para publicação de tags e releases no GitHub, e lista de trabalhos futuros e extensões do projeto.

---

## Documentação Teórica e Relatórios no Repositório

Além das páginas desta Wiki, o repositório principal mantém notas matemáticas aprofundadas e relatórios de validação experimental:

### Notas de Estudo e Mapeamento Teórico (`docs/`)
- [`docs/01_hoeffding_tree_vfdt.md`](https://github.com/Julio-C-Oliveira/pessoal_minimal-decision-tree/blob/main/docs/01_hoeffding_tree_vfdt.md) — Fundamentos matemáticos do VFDT, *Hoeffding Bound*, *Gini*, *Information Gain* e *Promise Deactivation*.
- [`docs/02_attribute_observers.md`](https://github.com/Julio-C-Oliveira/pessoal_minimal-decision-tree/blob/main/docs/02_attribute_observers.md) — Observadores incrementais: Algoritmo de Welford Gaussiano, CDF Normal e tabelas nominais.
- [`docs/03_concept_drift_hat.md`](https://github.com/Julio-C-Oliveira/pessoal_minimal-decision-tree/blob/main/docs/03_concept_drift_hat.md) — *Hoeffding Adaptive Tree* (`HAT`), histograma exponencial `ADWIN2` e testes estatísticos de substituição de subárvores.
- [`docs/04_river_mapping.md`](https://github.com/Julio-C-Oliveira/pessoal_minimal-decision-tree/blob/main/docs/04_river_mapping.md) — Mapeamento de paridade algorítmica com o `online-ml/river`.
- [`docs/05_sklearn_architecture.md`](https://github.com/Julio-C-Oliveira/pessoal_minimal-decision-tree/blob/main/docs/05_sklearn_architecture.md) — Mapeamento de estruturas contíguas sem ponteiros inspirado em `sklearn/tree`.
- [`docs/06_implementation_plan.md`](https://github.com/Julio-C-Oliveira/pessoal_minimal-decision-tree/blob/main/docs/06_implementation_plan.md) — Plano de implementação persistente multi-chat (Fases 0 a 8 e 11 concluídas; roadmap `v0.7.0+`).
- [`docs/07_regression_trees_fimtdd.md`](https://github.com/Julio-C-Oliveira/pessoal_minimal-decision-tree/blob/main/docs/07_regression_trees_fimtdd.md) — Árvores de regressão incremental (`FIMT-DD` / `VFDT-R` e `HAT-R`), variância paralela de Chan e folhas lineares com SGD.
- [`docs/08_data_preprocessing_and_nonparametric.md`](https://github.com/Julio-C-Oliveira/pessoal_minimal-decision-tree/blob/main/docs/08_data_preprocessing_and_nonparametric.md) — Micro-pipelines embarcados zero-malloc (`libht_prep`), Hampel MAD, Ben-Haim & Tom-Tov e normalização SGD híbrida.
- [`docs/09_extreme_ram_optimization.md`](https://github.com/Julio-C-Oliveira/pessoal_minimal-decision-tree/blob/main/docs/09_extreme_ram_optimization.md) — Especificação de otimização extrema de SRAM (`ht_node_t` de 20 B, free-lists intrusivas e *Dynamic Feature Stride Slab*).
- [`docs/10_fixed_point_arithmetic.md`](https://github.com/Julio-C-Oliveira/pessoal_minimal-decision-tree/blob/main/docs/10_fixed_point_arithmetic.md) — Especificação e resultados da aritmética de ponto fixo **`Q16.16` Zero-Libm (`-DHT_USE_FIXED_POINT`, `v0.6.0`)**.
- [`docs/11_embedded_micro_ensembles.md`](https://github.com/Julio-C-Oliveira/pessoal_minimal-decision-tree/blob/main/docs/11_embedded_micro_ensembles.md) — Especificação futura de Micro-Ensembles (`< 100 KB` SRAM, `v0.7.0+`) e fundação compartilhada `ensemble/`.
- [`docs/12_welford_adaptive_sgd.md`](https://github.com/Julio-C-Oliveira/pessoal_minimal-decision-tree/blob/main/docs/12_welford_adaptive_sgd.md) — Análise de estabilidade numérica e aprimoramento do SGD adaptativo em folhas de regressão.
- [`docs/13_federated_learning.md`](https://github.com/Julio-C-Oliveira/pessoal_minimal-decision-tree/blob/main/docs/13_federated_learning.md) — Arquitetura do Aprendizado Federado Embarcado (`Fed-Forest`, `Fed-VFDT`, `HFED`, paridade com `paularaissa/project-vfdt`, resultados em 8 datasets e gates da `v0.5.0`).

### Suítes e Relatórios de Benchmark
- **Suíte Principal, Federada e Ponto Fixo ([`main_benchmark/`](https://github.com/Julio-C-Oliveira/pessoal_minimal-decision-tree/blob/main/main_benchmark/README.md)):**
  - [`main_benchmark/main_benchmark_report.md`](https://github.com/Julio-C-Oliveira/pessoal_minimal-decision-tree/blob/main/main_benchmark/main_benchmark_report.md) — Avaliação comparativa completa nos 8 datasets reais e sintéticos (Peak RSS, acurácia holdout/prequential, speedup e Tiers de memória).
  - [`main_benchmark/hyperparam_report.md`](https://github.com/Julio-C-Oliveira/pessoal_minimal-decision-tree/blob/main/main_benchmark/hyperparam_report.md) — Estudo de sensibilidade e curvas de Pareto de hiperparâmetros.
  - [`main_benchmark/federated_benchmark_report.md`](https://github.com/Julio-C-Oliveira/pessoal_minimal-decision-tree/blob/main/main_benchmark/federated_benchmark_report.md) — Avaliação multi-cliente federada (`Fed-Forest` & `Fed-VFDT`) nos 8 datasets em regime Non-IID (`Dirichlet α=0.3`) e IID ($K=10$, $\le 77{,}01\text{ KB}$ SRAM/cliente).
  - [`main_benchmark/fixed_point_benchmark_report.md`](https://github.com/Julio-C-Oliveira/pessoal_minimal-decision-tree/blob/main/main_benchmark/fixed_point_benchmark_report.md) — Paridade `Q16.16` Zero-Libm (`-DHT_USE_FIXED_POINT`) vs `float32` nos 8 datasets (High Tier e Tier 4).
  - [`main_benchmark/federated_fixed_point_report.md`](https://github.com/Julio-C-Oliveira/pessoal_minimal-decision-tree/blob/main/main_benchmark/federated_fixed_point_report.md) — Paridade federada `Q16.16` vs `float32` nos 8 datasets em Non-IID e IID (112 combinações).
- **Suíte Especializada de Paridade e Transporte ([`benchmarks/`](https://github.com/Julio-C-Oliveira/pessoal_minimal-decision-tree/blob/main/benchmarks/README.md)):**
  - [`benchmarks/benchmark_report.md`](https://github.com/Julio-C-Oliveira/pessoal_minimal-decision-tree/blob/main/benchmarks/benchmark_report.md) — Paridade de Classificação Estacionária (`VFDT` C11 vs River vs Scikit-Learn).
  - [`benchmarks/memory_benchmark_report.md`](https://github.com/Julio-C-Oliveira/pessoal_minimal-decision-tree/blob/main/benchmarks/memory_benchmark_report.md) — Escalonamento sob extrema restrição de RAM (Tier 256, Tier 8 e Tier 4 com *Promise Deactivation*).
  - [`benchmarks/drift_benchmark_report.md`](https://github.com/Julio-C-Oliveira/pessoal_minimal-decision-tree/blob/main/benchmarks/drift_benchmark_report.md) — Adaptação a *Concept Drift* (`HAT` C11 vs River `HAT` com ADWIN2).
  - [`benchmarks/regression_benchmark_report.md`](https://github.com/Julio-C-Oliveira/pessoal_minimal-decision-tree/blob/main/benchmarks/regression_benchmark_report.md) — Regressão Contínua e Drift (`VFDT-R` / `HAT-R` vs River `HTR` / `HATR` vs Scikit-Learn).
  - [`benchmarks/prep_benchmark_report.md`](https://github.com/Julio-C-Oliveira/pessoal_minimal-decision-tree/blob/main/benchmarks/prep_benchmark_report.md) — Micro-pipelines de pré-processamento (`libht_prep`), normalização Z-score SGD e observador de histograma vs River.
  - [`benchmarks/triple_benchmark_report.md`](https://github.com/Julio-C-Oliveira/pessoal_minimal-decision-tree/blob/main/benchmarks/triple_benchmark_report.md) — Benchmark Triplo no dataset MNIST e limites teóricos em dados não-tabulares.
  - [`benchmarks/fed_net/run_fed_net_tests.py`](https://github.com/Julio-C-Oliveira/pessoal_minimal-decision-tree/blob/main/benchmarks/fed_net/run_fed_net_tests.py) — Validação real multi-processo sobre sockets TCP POSIX (`make bench-fed-net`, 5/5 cenários com fragmentação e recuperação de *stragglers*).
- **Emulação Hardware-in-the-Loop em ESP32 e ARM Cortex-M3:**
  - [`emulation/esp32/esp32_emulation_report.md`](https://github.com/Julio-C-Oliveira/pessoal_minimal-decision-tree/blob/main/emulation/esp32/esp32_emulation_report.md) — Validação em firmware ESP-IDF FreeRTOS sob emulação QEMU Xtensa @ 240 MHz com cronometria de ciclos de clock e comprovação de 0 B de Heap dinâmico.
  - [`emulation/cortex-m3/cortex_m3_emulation_report.md`](https://github.com/Julio-C-Oliveira/pessoal_minimal-decision-tree/blob/main/emulation/cortex-m3/cortex_m3_emulation_report.md) — Validação bare-metal em TI Stellaris LM3S6965 (ARM Cortex-M3 @ 50 MHz, Tier 4 $\le 64\text{ KB}$ SRAM) sob QEMU com SysTick e 0 B de Heap dinâmico.
  - [`emulation/cortex-m3/cortex_m3_fixed_point_report.md`](https://github.com/Julio-C-Oliveira/pessoal_minimal-decision-tree/blob/main/emulation/cortex-m3/cortex_m3_fixed_point_report.md) — Comparativo bare-metal `float32` (`soft-fp`) vs `Q16.16` Zero-Libm em ARM Cortex-M3 @ 50 MHz (`-25,6%` Flash `.text`, `1,86×–4,48×` speedup SysTick, 0 símbolos `soft-fp`/`libm`).

---

## Como Sincronizar esta Pasta com a Aba Wiki do GitHub

O GitHub armazena a aba **Wiki** em um repositório Git independente (`pessoal_minimal-decision-tree.wiki.git`). Sempre que atualizar os arquivos em `wiki/`, você pode publicá-los na aba Wiki do GitHub com:

```bash
# 1. Clone o repositório da Wiki (apenas na primeira vez, após criar a 1ª página na interface web do GitHub)
git clone https://github.com/Julio-C-Oliveira/pessoal_minimal-decision-tree.wiki.git /tmp/mdt-wiki

# 2. Copie os arquivos markdown de wiki/ e envie para o GitHub
cp wiki/*.md /tmp/mdt-wiki/
cd /tmp/mdt-wiki
git add *.md
git commit -m "docs(wiki): sincroniza paginas da Wiki"
git push origin master
```
