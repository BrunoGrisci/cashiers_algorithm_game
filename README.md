# Cashier's Algorithm Game

<p align="right">
  <strong>English</strong> |
  <a href="README.pt-BR.md">Português (Brasil)</a>
</p>

Cashier's Algorithm Game is an educational web game for practicing and teaching the change-making problem through interactive scenarios. Players serve customers by composing exact values with coins or stamps, while comparing algorithmic strategies (Greedy and Dynamic Programming) in a step-by-step visual way.

🔗 Live demo: https://brunogrisci.github.io/cashiers  
🔗 GitHub repository: https://github.com/BrunoGrisci/cashiers_algorithm_game

![Overview of the Cashier's Algorithm Game](overview.png)

---

## Features

- Interactive cashier/post-office gameplay with customer queue, scoring, and mistake tracking.
- Two algorithm modes: Greedy and Dynamic Programming.
- Step-by-step algorithm execution with `Run` and `Auto-Run` controls.
- Adjustable execution speed (`0.5x`, `1.0x`, `2.0x`, `5.0x`, `10x`).
- Dynamic Programming table/vector visualization during execution.
- Tray/register visualization synchronized with algorithm actions.
- Bilingual interface support (English/Portuguese).
- Responsive UI with start screen and game-over flow.

## Pedagogical goals

- Demonstrate the change-making problem in a concrete, interactive format.
- Contrast local-choice behavior (Greedy) with optimal substructure/memoization (DP).
- Make algorithm states explicit through variables, loops, and data-structure updates.
- Help students connect pseudocode steps to real execution effects in the interface.
- Encourage analysis of optimal vs. non-optimal solutions in canonical/non-canonical systems.

## Tech stack

- HTML5
- CSS3 (custom styling and animations)
- Vanilla JavaScript (ES6+)

## Credits

Developed by Prof. Bruno Iochins Grisci  
Departamento de Informática Teórica  
Instituto de Informática – Universidade Federal do Rio Grande do Sul (UFRGS)  
🔗 https://brunogrisci.github.io/  
🔗 https://www.inf.ufrgs.br/site/  
🔗 https://www.ufrgs.br/site/

## Development note

This webtool was created with the assistance of Generative AI (GPT-5.3-Codex).

## References

**Main reference**  
Lecture slides accompanying the textbook *Algorithm Design* by Jon Kleinberg and Éva Tardos: https://en.wikipedia.org/wiki/Change-making_problem

**Other references**
- Cai, Xuan. *Canonical coin systems for change-making problems.* 2009 Ninth International Conference on Hybrid Intelligent Systems. Vol. 1. IEEE, 2009.
- Change-making problem (Wikipedia): https://en.wikipedia.org/wiki/Change-making_problem

## License

This project is licensed under the MIT License.  
You are free to use, modify, and redistribute it for academic and educational purposes, provided proper attribution is given.  
See the LICENSE file for details.

## Citation

If you use this tool in academic work (papers, theses, technical reports, or teaching material), please cite it as:

Grici, Bruno Iochins. *Cashier's Algorithm Game*. Web educational tool, 2026. Available at: https://github.com/BrunoGrisci/cashiers_algorithm_game

```bibtex
@misc{grisci_cashiers_algorithm_game_2026,
  author       = {Bruno Iochins Grisci},
  title        = {Cashier's Algorithm Game},
  year         = {2026},
  howpublished = {\url{https://github.com/BrunoGrisci/cashiers_algorithm_game}},
  note         = {Educational web tool}
}
```

## See also

**Projeto e Análise de Algoritmos (INF05027/INF05028)**  
Repository: https://github.com/BrunoGrisci/projeto-e-analise-de-algoritmos  
Repositório de códigos e exemplos para as disciplinas INF05027 – Projeto e Análise de Algoritmos I e INF05028 – Projeto e Análise de Algoritmos II do Instituto de Informática da UFRGS. O objetivo é concentrar implementações didáticas, exercícios e variações de algoritmos vistos em aula, facilitando o uso por diferentes alunos e professores ao longo do tempo.

**Fundamentos de Algoritmos - Racket/Scheme**  
Repository: https://github.com/BrunoGrisci/fundamentos-de-algoritmos-racket  
Este repositório contém códigos, exemplos e exercícios para a disciplina INF05008 - FUNDAMENTOS DE ALGORITMOS, ministrada no Instituto de Informática da Universidade Federal do Rio Grande do Sul (UFRGS).

**TM → PCP Domino Generator (tm2pcp)**  
Webtool: https://brunogrisci.github.io/tm2pcp  
Repository: https://github.com/BrunoGrisci/tm2pcp-webtool  
tm2pcp builds PCP/MPCP domino sets from Turing Machines (encoding executions as dominoes). The exported `.csv` can be imported directly into `pcp2cfg` to generate the corresponding CFG and explore ambiguity via derivations and trees.

**PCP → CFG Ambiguity webtool**  
Web app: https://brunogrisci.github.io/pcp2cfg  
Repository: https://github.com/BrunoGrisci/pcp2cfg-webtool  
This companion tool turns PCP domino sets into context-free grammars to explore ambiguity. Export your dominoes from `tm2pcp` as CSV and load them in `pcp2cfg` to continue the analysis on the resulting grammar and its ambiguous derivations.
