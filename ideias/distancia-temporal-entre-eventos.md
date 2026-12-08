# Ideia: distância temporal entre eventos como realimentação

**Situação:** ideia, não implementada (2026-12-08).
**Origem:** estudo do Hegel/Hypothesis (fase `target` do *property-based testing*), adaptado para RTL.

## 1. Motivação

As fontes atuais (seção 4 do `AGENTS.md`, `riscof/fuzzer/FONTES.md`) são **binárias por posição**:
o caso marcou uma posição nova do mapa ou não marcou. Um programa que chegou *quase* a uma
condição rara vale o mesmo que um que passou longe. Os dois dão novidade zero.

Bugs de processador costumam ser **coincidências temporais**: dois eventos no mesmo ciclo (IRQ
e escrita de CSR, stall e exceção, flush e load). O bug natural do RS5 é desse tipo: a IRQ é
aceita no ciclo em que o `csrci` termina, e a escrita se perde.

### Por que não usar a fase `target` genérica sobre os escalares atuais

A fase `target` do Hypothesis faz *hill climbing* sobre um número. Isso pressupõe que um passo
pequeno no programa produza uma mudança pequena no score. Para "estados" de RTL a premissa falha:

1. **Estado é categórico.** O "estado 5" de uma FSM não está mais perto do 7 do que do 2. Não há
   gradiente. O mapa de cobertura já trata bem esse caso.
2. **A relação programa → microarquitetura é descontínua.** Trocar uma instrução muda o
   alinhamento do fetch, a previsão de desvio e os hazards seguintes.
3. **As faixas são pequenas.** `fq_level_max ≤ IQUEUE_SIZE`. Os `*_run_max` sobem com "mais do
   mesmo" (lei de Goodhart: 40 `div` seguidos maximizam `hold_run_max` sem explorar nada).

Há evidência disso na literatura: no MicroGP (geração evolutiva de programas para processadores
com pipeline), um experimento com mutação local foi *pior* que o processo evolutivo original. Os
autores concluíram que a função de aptidão era enganosa (*deceptive*) [MicroGP-GECCO05].

## 2. A ideia

Transformar a coincidência (binária) em **distância** (graduada). É o truque da *branch
distance* de *search-based software testing* [Korel90; McMinn04]: a condição `a == b` vira o
score `-|a - b|`.

```
evento A ocorre nos ciclos {tA}, evento B nos ciclos {tB}
d = min |tA - tB|  sobre todo o caso        (0 = coincidiram no mesmo ciclo)
score = -d
```

A métrica se comporta bem quando o gerador tem botões que deslocam o tempo de forma quase
linear: número de instruções entre dois pontos, `nop`s, posição de um `div` (multiciclo), loads
com `DELAY_CYCLES`. Inserir ou remover uma instrução move `tA` em poucos ciclos, e `d` diminui de
forma gradual.

A simulação RTL é determinística, o que é vantagem sobre fuzzing de software: o score não tem
ruído de escalonamento. Ainda assim, reexecute o vencedor antes de aceitá-lo (`--calibrate`).

### O que precisa existir

| Peça | Onde | Observação |
|---|---|---|
| Sonda da distância | `riscof/fuzz_cov.sv` | registra o último ciclo de A e de B e mantém o `min |tA - tB|`; sai como escalar novo da fonte 7. Não muda os índices das outras fontes |
| Espelho | `feedback.py` (`SCALARS`), `FONTES.md` | como toda mudança de sonda |
| Passos pequenos | `generator.py` | exige representar o programa como **sequência de escolhas** (ideia do Hegel/Hypothesis). Com `(kind, seed)` o menor passo troca o bloco inteiro e a subida vira busca aleatória |
| Laço de subida | `fuzz.py` | K vizinhos em paralelo no pool; aceita score **≥** (permite andar em platô); rodadas intercaladas com a geração normal (por exemplo 10% do orçamento) |

Esboço do laço:

```python
def target_round(self, label, budget):
    best_spec, best = self.map.scalar_best_spec[label]
    stall = 0
    while budget > 0 and stall < 3 and best < 0:      # best == 0: coincidência atingida
        neighbors = [self.gen.small_mutation(best_spec) for _ in range(self.args.jobs)]
        results = self.run_batch(neighbors)            # também passam pelo FeedbackMap.merge
        budget -= len(neighbors)
        spec, score = max(((s, -r.scalars[label]) for s, r in zip(neighbors, results)),
                          key=lambda t: t[1])
        if score >= best:
            stall = 0 if score > best else stall + 1
            best_spec, best = spec, score
        else:
            stall += 1
    return best_spec, best
```

O PropEr (a implementação original do *targeted PBT*) usa *simulated annealing* por padrão: nos
experimentos dos autores ele foi melhor que *hill climbing* [Löscher17; Löscher18]. Vale testar
os dois.

### Pares de eventos candidatos

Os nomes dos sinais têm de vir do RTL (`rtl/execute.sv`, `rtl/CSRBank.sv`, `rtl/retire.sv`).
Aqui só aparecem as classes:

| Par (A × B) | Por quê |
|---|---|
| IRQ aceita × instrução CSR concluindo | classe do bug conhecido. Serve como **controle positivo** para validar a métrica |
| IRQ aceita × stall de memória (`DELAY_CYCLES`) | janela estreita que o aleatório raramente acerta |
| exceção × flush por desvio mal previsto | duas fontes de *kill* no mesmo ciclo |
| IRQ aceita × `hold` do divisor/multiplicador | interrupção durante operação multiciclo |

## 3. Riscos

- **Distância zero é condição necessária, não suficiente.** A coincidência pode acontecer e o
  RTL tratá-la corretamente. A métrica leva à vizinhança do bug, e quem decide é o oráculo
  diferencial (Sail).
- **Platôs.** Mudanças longe dos eventos não alteram `d`. O critério ≥ ajuda, mas não resolve.
- **Conhecimento do projeto.** Escolher os pares exige ler o RTL (caixa branca), como no
  BugsBunny e no SoCFuzzer. Não é uma fonte genérica como a 0.
- **A linha de base é forte.** O aleatório disparou o bug irq/CSR 354 vezes em 80k casos (~1
  a cada 226). Para o controle positivo, a subida teria de chegar lá em bem menos casos.
  Nesse bug a janela é "1 instrução entre `csrsi` e `csrci`", e o bloco `irq` já sorteia de 1 a
  3 instruções: a vantagem tende a aparecer só em janelas mais estreitas.

## 4. Literatura

Pesquisa feita em 2026-12-08: cerca de 15 buscas, com texto completo lido apenas do **BugsBunny**
e do **SoCFuzzer**; o resto veio de resumos e trechos.

| Trabalho | O que mede | Graduado? | Distância temporal entre eventos? |
|---|---|---|---|
| *Branch distance* [Korel90; McMinn04] | quão longe o predicado está de ser verdadeiro | sim | não (software, valores) |
| Angora [Chen18] | predicado do desvio como função caixa-preta; gradiente descendente por execução | sim | não (software) |
| *Targeted PBT* [Löscher17; Löscher18], Hypothesis `target()` | valor de utilidade definido pelo usuário | sim | não; genérico |
| Briand, Labiche e Shousha [Briand05; Briand06] | algoritmo genético sobre os **instantes de chegada** de eventos aperiódicos para provocar perda de prazo | sim | **parcialmente**: busca sobre o tempo dos eventos, mas em escalonamento de tarefas de software, não em RTL |
| DDRace [DDRace23], CONZZER, SegFuzz | distância relacionada à vulnerabilidade / cobertura de entrelaçamentos entre threads | parcial | ordem de acessos concorrentes, não ciclos |
| DirectFuzz [DirectFuzz21] | distância na hierarquia de instâncias de módulos até o módulo alvo | sim | não (estrutural) |
| BugsBunny [BugsBunny22] | menor caminho na árvore de dependências do sinal alvo até um mux que alternou; partições separadas por registradores, com pesos que mudam conforme o ciclo dentro da entrada | sim | **não**: é estrutural e "ciente de ciclos" só para propagar dados por vários ciclos |
| SoCFuzzer [SoCFuzzer23] | função de custo = média de aleatoriedade da entrada (Hamming), atividade da saída, cobertura da entrada e fração de saídas‑alvo com o valor esperado | sim | **não**: só valores de sinais |
| STSearch [STSearch23], Ahmed et al. [Ahmed18] | distância de estado / distância estática no CFG do RTL, guiando execução concólica | sim | não |
| TargetFuzz [TargetFuzz25] | SAT para gerar entradas que satisfazem o estado alvo | não | não |
| ML para verificação [Hughes19] | *near misses*: decompõe pontos de cobertura funcional nos sinais componentes para ver quantos foram atingidos | parcial | não |
| MicroGP [MicroGP05] | cobertura de RTL como aptidão de programas evoluídos | sim | não; e a aptidão mostrou‑se enganosa no pipeline |
| DifuzzRTL [DifuzzRTL21], HyPFuzz, HartBreaker | geração e tratamento de interrupções assíncronas no fuzzing de CPU | — | tratam o **instante** da IRQ como fonte de divergência e de estados novos, não como score |
| WhisperFuzz [WhisperFuzz24], Sonar, SIGFuzz | diferenças de tempo de execução como **oráculo** de canal lateral | — | medem tempo, mas como oráculo de vazamento, não como distância a uma coincidência |
| Genesys‑Pro [GenesysPro04] | *templates* de cenário escritos por engenheiros para enviesar a geração rumo a eventos | — | a alternativa manual: o engenheiro descreve a coincidência |

### Conclusão da pesquisa

**Não encontrei** trabalho que use a distância, em ciclos, entre dois eventos microarquiteturais
como realimentação para fuzzing de RTL. Os mais próximos são:

- **BugsBunny** e **DirectFuzz**: distância até um alvo no RTL, mas **estrutural** (grafo de
  dependências / hierarquia), não temporal.
- **SoCFuzzer**: função de custo graduada rumo à condição de vulnerabilidade, mas sobre
  **valores** de sinais.
- **Briand et al.**: busca sobre o **tempo** de eventos assíncronos para provocar uma condição
  rara. É o análogo conceitual mais próximo, mas em software de tempo real.

A ideia combina o princípio da *branch distance* com coincidências temporais de eventos de
pipeline. Antes de afirmar novidade no TCC, falta ler:

- as duas SoKs recentes de fuzzing de hardware: ARCUS [ARCUS26] e "You Find What You Seek"
  [SoKSeek26]. São o lugar natural para confirmar a lacuna;
- o texto completo de DifuzzRTL, WhisperFuzz e Sonar;
- o artigo de Briand et al., para ver como a aptidão foi definida (distância ao prazo ou
  contagem de perdas).

## 5. Experimento mínimo

1. Pré‑requisito: gerador com sequência de escolhas (passos pequenos).
2. Uma sonda, um par: IRQ aceita × instrução CSR concluindo (controle positivo, bug conhecido).
3. Mesmo orçamento e mesmas seeds (≥ 5): aleatório (`--guide ""`), guiado pela fonte 0, guiado
   pela fonte 0 + rodadas de subida na distância.
4. Medidas: casos até `d = 0` pela primeira vez; casos até o primeiro `mismatch`; curva do menor
   `d` ao longo do orçamento.
5. Se o controle positivo funcionar, repetir com um par sem bug conhecido (IRQ × stall de
   memória) e com as falhas injetadas da avaliação final (estilo Encarsia).

Um resultado negativo também é resultado: ele mostra o limite da realimentação graduada em RTL
e se soma à conclusão de saturação das fontes binárias.

## Referências

- [Korel90] B. Korel. Automated software test data generation. *IEEE TSE*, 1990.
- [McMinn04] P. McMinn. Search-based software test data generation: a survey. *STVR*, 2004.
- [Chen18] P. Chen, H. Chen. Angora: Efficient fuzzing by principled search. *IEEE S&P*, 2018. <https://arxiv.org/abs/1803.01307>
- [Löscher17] A. Löscher, K. Sagonas. Targeted property-based testing. *ISSTA*, 2017. doi:10.1145/3092703.3092711
- [Löscher18] A. Löscher, K. Sagonas. Automating targeted property-based testing. *ICST*, 2018. <https://proper-testing.github.io/papers/icst2018@ICST-18.pdf>
- [Briand05] L. Briand, Y. Labiche, M. Shousha. Stress testing real-time systems with genetic algorithms. *GECCO*, 2005. <https://gpbib.cs.ucl.ac.uk/gecco2005/docs/p1021.pdf>
- [Briand06] L. Briand, Y. Labiche, M. Shousha. Using genetic algorithms for early schedulability analysis and stress testing in real-time systems. *Genetic Programming and Evolvable Machines* 7(2):145–170, 2006.
- [DDRace23] DDRace: Finding concurrency UAF vulnerabilities in Linux drivers with directed fuzzing. *USENIX Security*, 2023. <https://www.usenix.org/conference/usenixsecurity23/presentation/yuan-ming>
- [DirectFuzz21] S. Canakci et al. DirectFuzz: Automated test generation for RTL designs using directed graybox fuzzing. *DAC*, 2021. <https://people.bu.edu/joshi/files/Hardware_Fuzzing_DAC_2021.pdf>
- [BugsBunny22] H. Ragab, K. Koning, H. Bos, C. Giuffrida. BugsBunny: Hopping to RTL targets with a directed hardware-design fuzzer. *SILM Workshop*, 2022. <https://download.vusec.net/papers/bugsbunny_silm22.pdf>
- [SoCFuzzer23] M. M. Hossain, A. Vafaei, K. Z. Azar, F. Rahman, F. Farahmandi, M. Tehranipoor. SoCFuzzer: SoC vulnerability detection using cost function enabled fuzz testing. *DATE*, 2023. <https://past.date-conference.com/proceedings-archive/2023/DATA/581.pdf>
- [STSearch23] STSearch (state-distance-guided concolic testing of RTL). *DATE*, 2023. <https://past.date-conference.com/proceedings-archive/2023/DATA/397.pdf>
- [Ahmed18] A. Ahmed, F. Farahmandi, P. Mishra. Directed test generation using concolic testing on RTL models. *DATE*, 2018. <https://www.cise.ufl.edu/research/cad/Publications/date18.pdf>
- [TargetFuzz25] Logic solver guided directed fuzzing for hardware designs. arXiv, 2025. <https://arxiv.org/abs/2509.26509>
- [Hughes19] Optimizing design verification using machine learning: doing better than random. arXiv, 2019. <https://arxiv.org/abs/1909.13168>
- [MicroGP05] G. Squillero. MicroGP: an evolutionary assembly program generator. *GPEM*, 2005. doi:10.1007/s10710-005-2985-x
- [MicroGP-GECCO05] Corno et al. (pipeline testability com MicroGP). *GECCO*, 2005. <https://gpbib.cs.ucl.ac.uk/gecco2005/docs/p2193.pdf>
- [DifuzzRTL21] J. Hur et al. DifuzzRTL: Differential fuzz testing to find CPU bugs. *IEEE S&P*, 2021. <https://compsec.snu.ac.kr/papers/hur-difuzzrtl.pdf>
- [WhisperFuzz24] P. Borkar et al. WhisperFuzz: White-box fuzzing for detecting and locating timing vulnerabilities in processors. *USENIX Security*, 2024. <https://arxiv.org/abs/2402.03704>
- [GenesysPro04] A. Adir et al. Genesys-Pro: innovations in test program generation for functional processor verification. *IEEE Design & Test*, 2004.
- [ARCUS26] SoK: ARCUS: On the efficiency and efficacy of hardware fuzzing. arXiv, 2026. <https://arxiv.org/abs/2608.23933>
- [SoKSeek26] SoK: You find what you seek: rethinking oracles, guidance, and input generation in hardware fuzzing. arXiv, 2026. <https://arxiv.org/abs/2609.27300>

Entradas sem URL ou com autores incompletos (Korel90, McMinn04, Briand06, STSearch23, DDRace23,
MicroGP-GECCO05, GenesysPro04) precisam ser conferidas na editora antes de virar BibTeX no `tcc.bib`.
