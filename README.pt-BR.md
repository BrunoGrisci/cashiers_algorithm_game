# Cashier's Algorithm Game

<p align="right">
  <a href="README.md">English</a> |
  <strong>Português (Brasil)</strong>
</p>

Cashier's Algorithm Game é um jogo educacional web para praticar e ensinar o problema de troco por meio de cenários interativos. O jogador atende clientes compondo valores exatos com moedas ou selos, enquanto compara estratégias algorítmicas (Guloso e Programação Dinâmica) com visualização passo a passo.

🔗 Demonstração ao vivo: https://brunogrisci.github.io/cashiers  
🔗 Repositório no GitHub: https://github.com/BrunoGrisci/cashiers_algorithm_game

![Visão do Cashier's Algorithm Game](overview.png)

---


## Funcionalidades

- Jogabilidade interativa de caixa/correios com fila de clientes, pontuação e rastreamento de erros.
- Dois modos de algoritmo: Guloso e Programação Dinâmica.
- Execução passo a passo do algoritmo com controles `Run` e `Auto-Run`.
- Velocidade de execução ajustável (`0.5x`, `1.0x`, `2.0x`, `5.0x`, `10x`).
- Visualização de tabela/vetor da Programação Dinâmica durante a execução.
- Visualização da bandeja/caixa sincronizada com as ações do algoritmo.
- Interface bilíngue (Inglês/Português).
- Interface responsiva com tela inicial e fluxo de fim de jogo.

## Objetivos pedagógicos

- Demonstrar o problema de troco em um formato concreto e interativo.
- Contrastar comportamento de escolha local (Guloso) com subestrutura ótima/memoização (PD).
- Tornar os estados do algoritmo explícitos por meio de variáveis, laços e atualizações de estruturas de dados.
- Ajudar estudantes a conectar passos de pseudocódigo aos efeitos reais da execução na interface.
- Incentivar a análise de soluções ótimas e não ótimas em sistemas canônicos e não canônicos.

## Stack tecnológica

- HTML5
- CSS3 (estilos e animações customizados)
- JavaScript Vanilla (ES6+)

## Créditos

Desenvolvido por Prof. Bruno Iochins Grisci  
Departamento de Informática Teórica  
Instituto de Informática – Universidade Federal do Rio Grande do Sul (UFRGS)  
🔗 https://brunogrisci.github.io/  
🔗 https://www.inf.ufrgs.br/site/  
🔗 https://www.ufrgs.br/site/

## Nota de desenvolvimento

Esta ferramenta web foi criada com a assistência de IA Generativa (GPT-5.3-Codex).

## Referências

**Referência principal**  
Slides de aula que acompanham o livro *Algorithm Design*, de Jon Kleinberg e Éva Tardos: https://en.wikipedia.org/wiki/Change-making_problem

**Outras referências**
- Cai, Xuan. *Canonical coin systems for change-making problems.* 2009 Ninth International Conference on Hybrid Intelligent Systems. Vol. 1. IEEE, 2009.
- Change-making problem (Wikipedia): https://en.wikipedia.org/wiki/Change-making_problem

## Licença

Este projeto está licenciado sob a MIT License.  
Você pode usar, modificar e redistribuir para fins acadêmicos e educacionais, desde que a devida atribuição seja mantida.  
Consulte o arquivo LICENSE para detalhes.

## Citação

Se você usar esta ferramenta em trabalhos acadêmicos (artigos, teses, relatórios técnicos ou material didático), cite como:

Grici, Bruno Iochins. *Cashier's Algorithm Game*. Ferramenta educacional web, 2026. Disponível em: https://github.com/BrunoGrisci/cashiers_algorithm_game

```bibtex
@misc{grisci_cashiers_algorithm_game_2026,
  author       = {Bruno Iochins Grisci},
  title        = {Cashier's Algorithm Game},
  year         = {2026},
  howpublished = {\url{https://github.com/BrunoGrisci/cashiers_algorithm_game}},
  note         = {Educational web tool}
}
```

## Veja também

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
