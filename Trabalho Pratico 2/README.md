# Trabalho Prático 2 — Compilador de Linguagem Imperativa (PLY)

Compilador para uma linguagem de programação imperativa simples, desenvolvido com os módulos **Lex** e **Yacc** do [PLY](https://www.dabeaz.com/ply/) (Python), no âmbito da unidade curricular de **Processamento de Linguagens e Compiladores, Ciências da Coputação 2023**.

O compilador traduz programas escritos na linguagem definida para pseudo-código Assembly, executável na [Máquina Virtual EWVM](https://ewvm.epl.di.uminho.pt/).

## Funcionalidades da linguagem

- Declaração de variáveis inteiras (`inteiro x`, `inteiro x = 1`, `inteiro x = y`).
- Operações aritméticas: `+`, `-`, `*`, `/`, `%`.
- Operações relacionais e lógicas: `>`, `<`, `>=`, `<=`, `==`, `~=`, `&&`, `||`, `~` (negação).
- Atribuições, incluindo leitura do standard input (`x = <<`).
- Escrita no standard output (`>> x`) e impressão de frases (`print ( palavras )`).
- Estruturas de seleção `if ... then ... end` / `if ... then ... else ... end`.
- Ciclos `while ... do ... end`, com suporte a aninhamento.
- Definição e invocação de subprogramas sem parâmetros, com retorno de um inteiro ou de uma variável (`nome() (define nome ... return x)`).

## Ficheiros

| Ficheiro | Descrição |
|---|---|
| `lextrabalho.py` | Analisador léxico (Lex) — define os tokens da linguagem. |
| `yacctrabalho.py` | Analisador sintático e gerador de código (Yacc) — o compilador em si. |
| `Gramatica.txt` | Gramática independente de contexto usada como base. |
| `input1.txt` … `input5.txt` | Programas de exemplo na linguagem, correspondentes aos 5 testes do relatório. |
| `Relatorio.pdf` | Relatório de desenvolvimento. |

O relatório completo com a gramática, as decisões de desenho e as regras de tradução para Assembly explicadas em detalhe pode ser consultado em `Relatorio.pdf`.

## Elaborado por:

- Bruno Miguel Fernandes Araújo (a97509)
- Bruna Micaela Rodrigues Araújo (a84914)
- Filipe José Silva Castro (a96156)
