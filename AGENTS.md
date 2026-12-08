# AGENTS.md: contexto do projeto (TCC do Pedro: fuzzer para o RS5)

Este repositório é um fork (`origin`/`fam` = github.com/FHaggs/RS5) do **RS5**
(`upstream` = github.com/gaph-pucrs/RS5), processador RISC-V do GAPH/PUCRS. Em cima dele o Pedro
constrói um **fuzzer diferencial** (TCC em Ciência da Computação, orientador Angelo Elias Dal
Zotto). O texto do TCC está em `latex/`. O usuário escreve em português; responda em português.

## 1. O RS5 (alvo)

- Pipeline em ordem de **4 estágios** em SystemVerilog: `fetch` → `decode` → `execute` →
  `retire` (com `mem_access`), CSRs em `rtl/CSRBank.sv`, topo `rtl/RS5.sv`, tipos em `rtl/RS5_pkg.sv`.
- RV32I + Zicsr sempre; opcionais: M/Zmmul, A/Zalrsc/Zaamo, C/Zcb, Zicond, Zihpm, Zkne, Zknh,
  Zbkb, Xkyber, Zve32x, Xosvm. Modos M e U, exceções, interrupções (PLIC e mtimer opcionais).
- Parâmetros de microarquitetura: `BRANCHPRED` (predição estática no decode), `FORWARDING`,
  `IQUEUE_SIZE`, e no testbench `DUALPORT_MEM`, `DELAY_CYCLES` (latência da memória de dados → `stall`).
- Multiplicador e divisor multiciclo (`hold`); o divisor tem estados idle/init/calc/sign.
- Validação upstream: `app/riscv-tests` e RISCOF (`riscof/`, Sail como referência, Verilator como DUT).
- **O fuzzer não edita o RTL**: as sondas entram por `bind RS5 ...` em `riscof/riscof_tb.sv`.

## 2. Branches e onde está cada coisa

- `tcc-writing` (atual na escrita do TCC): contém tudo de `cov-tests` + `latex/`.
- `cov-tests`: código do fuzzer e resultados. `report-fuzzer`: notas de pesquisa antigas
  (`pesquisa.md`, `fontes.md`, `bins.md`, `report.md`).
- `riscof-avoid-recompile`: origem do **PR #72** upstream (já mergeado em 2026-10-01): os
  endereços da assinatura/tohost viraram plusargs, então o modelo Verilator é compilado uma vez só.
  É a "primeira contribuição" do TCC e o que torna o fuzzer viável (dezenas de ms por programa).
- O Pedro troca de branch pela IDE: **confira `git branch --show-current` antes de editar.**
- Commit/push só quando pedido.

## 3. Ambiente (máquina do GAPH)

```sh
source riscof/fuzzer/env.sh   # module load verilator/5.052 riscv64-elf/14.2.0 sail-riscv/0.7 + gcc-toolset-15
cd riscof                     # o fuzzer roda a partir de riscof/, com --work-dir absoluto
```

- Sem `env.sh` as ferramentas não estão no PATH; ele já faz o `source` de `/usr/share/Modules/init/bash`
  (sem isso, `module` não existe em scripts bash e o experimento falha em silêncio).
- Máquina compartilhada com 112 threads (EPYC 7453): use muitos casos em paralelo, mas `-j` moderado por rodada.
- **Não há TeX, matplotlib nem node.** Figuras são SVG escritos à mão → `rsvg-convert -f pdf`.
  O LaTeX não pode ser compilado aqui: verifique chaves, `%`, `\label`/`\cref` por script e diga isso.

## 4. O fuzzer (`riscof/fuzzer/`)

Leia `riscof/fuzzer/README.md` (arquitetura, opções, saídas) e `riscof/fuzzer/FONTES.md`
(definição exata de cada fonte de realimentação). Resumo:

| Arquivo | Papel |
|---|---|
| `fuzz.py` | CLI, pool de processos, merge do feedback, log, salvar casos |
| `runner.py` | worker: gcc → ELF → RS5 (Verilator, `+FUZZ_COV`/`+FUZZ_SRC`) → Sail → compara assinaturas → lê sondas e `coverage.dat` |
| `generator.py` | `SimpleGenerator` (blocos + corpus + mutação) e o antigo `PlaceholderGenerator` |
| `program.py` | `Program` e o template `.S` compatível com RISCOF (tratador de trap opcional) |
| `feedback.py` | modelos das fontes (tabelas espelhadas de `fuzz_cov.sv`), `FeedbackMap`, novidade/energia |
| `../fuzz_cov.sv` | sondas `fuzz_pipe_probe` (fontes 0, 6, 7) e `fuzz_csr_probe` (fonte 1) |
| `feedback_report.py`, `saturation_report.py`, `coverage_report.py` | relatórios (Markdown + SVG) |
| `probe_check.py`, `repro_irq_race.py` | programas dirigidos para validar sondas e reproduzir o bug |
| `toolchain.py`, `../rs5/rs5_verilator.py` | caminhos, build do modelo (compartilhado com o plugin RISCOF) |

Fluxo: o processo principal gera um `Program`, um worker roda o caso de ponta a ponta (em
`/dev/shm`), devolve hits pequenos; o principal faz o merge no mapa estilo AFL (contadores de 8
bits, buckets, virgin bits, uma região por fonte) e chama `generator.feedback()`. Status de caso:
`pass`, `mismatch`, `dut_timeout`, `hang`, `compile_error`, `error`. Casos com novidade ou falha
viram suíte RISCOF (`make fuzz-riscof` repete). Configuração padrão do fuzzer: `DELAY_CYCLES=2`.

**Fontes** (`--record` grava, `--guide` decide corpus/energia, `--guide ""` = controle sem realimentação):

| # | Nome | O que é |
|---|---|---|
| 0 | `pipe_edges` | arestas entre instantâneos de 40 bits do pipeline, com duração; 2^16 posições. Fonte principal |
| 1 | `csr_trans` | transições do estado de controle dos CSRs por evento (estilo ProcessorFuzz); 2^12. Complementar |
| 2 | `verilator` | cobertura de linha do Verilator (exige build `--coverage`; `--no-verilator-cov` desliga) |
| 3 | `pipe_coarse` | derivada da 0 em Python, instantâneo de 20 bits só com eventos |
| 6 | `bins` | 64 condições nomeadas escritas à mão; só diagnóstico do gerador |
| 7 | `scalars` | máximos por caso (não é cobertura) |

Qualquer mudança nos campos do instantâneo muda todos os índices: mapas só se comparam com o
mesmo `fuzz_cov.sv`. Mudou um lado (`fuzz_cov.sv`), mude o espelho em `feedback.py` e o `FONTES.md`.

**Gerador** (`SimpleGenerator`): programa = lista de blocos `(kind, seed)` + seeds de registradores
e memória; cada bloco renderiza com seu próprio `Random(seed)`. Tipos: `alu mem muldiv branch loop
jump csr mix`; com `--traps` também `trap irq umode`. Mutação (80% fixo quando há corpus):
`point insert delete swap splice data`, todas sobre blocos inteiros. Os blocos são **sintéticos**.

### Invariantes do gerador (quebrar = falsos mismatches)

- `x31` é a base de `fuzz_mem` (dentro da assinatura); com `--traps`, `x28..x30` são do tratador.
- Sem `--traps` nada pode gerar exceção (vira hang) e todo acesso é alinhado; laços sempre finitos.
- O corpo entra depois do pré-processador: sem `#define`/`#include`/`//`; comentários com `#`.
- Nunca deixe chegar à assinatura: valores de contadores; `mstatus`/`mie` sem máscara
  (`_CSR_MASKED`); com traps, `mepc` (depende de onde a IRQ foi aceita) e `mtval` (instrução
  ilegal: RS5 grava a instrução, Sail grava 0).
- Diferenças conhecidas RS5 × Sail que **não são bugs**: MTIP=1 desde o reset no RS5, mas no Sail
  só após o primeiro tique do CLINT (instrução 100; testes dirigidos precisam de ~128 `nop` antes);
  o mapa do CLINT do testbench difere do Sail (dispare o timer só via `mie`/`mstatus`); CSR
  desconhecido lê 0 no RS5 e gera trap no Sail. Uma classe nova de mismatch só é bug candidato
  depois de descartar essas.

## 5. Resultados já obtidos (não re-derivar; citar com a força certa)

Relatórios na raiz: `plano_feedback.md` (plano, experimentos X0–X5), `relatorio_fontes.md`,
`relatorio_fontes_2.md`, `relatorio_fontes_3.md` (tem seção de correção). Dados e scripts de
repetição em `riscof/fuzzer/results/<data>-<nome>/`.

- ~1,8 milhão de programas em três campanhas (rodadas de 8.000 e de 200.000), configuração
  RV32IM+Zicsr+Zihpm, M/U, BRANCHPRED=1, FORWARDING=1, IQUEUE_SIZE=2, DELAY_CYCLES=2.
- Saturação (200k, Chao1): fonte 0 ~18,5k arestas alcançáveis sem traps / ~35,3k com traps, não
  satura em 200k; fonte 1 ~600/~1000 (saturada); fonte 3 ~880/~3000; bins 31/49 de 64 (15
  inalcançáveis pelo gerador); Verilator 1052 pontos, 99% em <300 casos.
- Guiado (`--guide 0`) vs aleatório: 66% das arestas do aleatório em 1k, 76% em 8k, 86% em 50k,
  92% em 200k. **Nunca supera** no orçamento medido. Não escreva que o guiado "supera" o aleatório
  nem que alcança estados que o aleatório não alcança; diga que a distância diminui com o orçamento.
  Compare arestas exclusivas sempre contra a mesma referência.
- O gerador pesa mais que a fonte: `--traps` levou as arestas de 16.536 para 30.736.
- **Bug natural (2026-10-23, ainda não reportado upstream)**: `csrs mie,0x80; csrsi mstatus,8;
  <1 instrução>; csrci mstatus,8`: o RS5 aceita a IRQ de timer no ciclo em que o `csrci` termina e
  a escrita em `mstatus` se perde (MIE fica 1, no Sail 0). Todos os 354 mismatches em 80k casos com
  traps têm essa causa. Reproduzir: `python3 riscof/fuzzer/repro_irq_race.py --trace`. A rodada
  guiada por CSRs (fonte 1) disparou 4× mais que as aleatórias.
- PR #72 (tempo da suíte de 62 testes): CPU 728–775 s → 80 s; o ganho em tempo de relógio depende
  do número de núcleos. Sempre cite tempo de CPU ou o número de núcleos junto com o ganho.
- Rodadas longas: `--no-verilator-cov --no-log-hits --no-suite`; aumentar o mapa da fonte 0 para
  2^18 antes da próxima rodada longa.

## 6. O TCC (`latex/`)

- Classe `tcc.cls` (PUCRS), `main.tex` inclui `introducao`, `background` (que faz `\input` de
  `relacionados`), `previous` (trabalho prévio/experimentos), `cronograma`. Bib em `tcc.bib`, estilo `apalike`.
- Objetivos O1–O9 em `introducao.tex` (`\label{obj:N}`); atividades A1–A8 em `cronograma.tex`
  (lista `atividades`, labels `atv:*`). Situação: O1, O5, O8 atingidos; O3, O4, O6, O9 parciais;
  O2 (corpus de blocos de aplicações reais) e O7 (campanhas em várias configurações) não iniciados.
  TCC II: jan–jun 2027.
- Convenções de escrita:
  - pt-BR conciso, sem prolixidade, no formato das seções vizinhas. Trabalhos relacionados: três
    parágrafos (o que é, mecanismo, relação com este trabalho).
  - `\citep{}` com entradas BibTeX completas copiadas da página da editora, incluindo `note={\url{}}`.
  - Termos estrangeiros em `\textit{}`. Números em pt-BR (30.736; 0,38\%). Use "realimentação" para feedback.
  - Quando o Pedro deixa um roteiro em texto puro no `.tex` (vem das reuniões com o orientador),
    siga-o e mantenha-o como comentário ao substituir.
  - Afirme só o que os dados sustentam e aponte quando o roteiro diz mais do que os dados.
  - Se ele não sabe o que concluir, proponha o conteúdo antes de escrever.
  - Sobre extensões da ISA, escreva "extensões suportadas pelo gerador"; não prometa extensões
    específicas nem número de falhas injetadas sem ele dizer.
- Avaliação final prevista: tempo até detectar falhas injetadas (uma por vez, como no Encarsia),
  curvas ao longo do orçamento, geração aleatória como linha de base sempre.

## 7. Próximos passos de engenharia (do README do fuzzer e do cronograma)

Corpus de blocos de aplicações reais (O2) → mutação dentro do bloco: renomear registradores, mudar
operandos, reordenar, mudar dependências, preservando o controle (O3) → proporção gerar/mutar
adaptativa (O4) → varredura automática de configurações (O6/O7) → falhas injetadas e avaliação (O9).
Desempenho: o custo dominante por caso é gcc/as/ld; depois, a inicialização de RS5 e Sail.
