# Trabalho Prático 2 — Compilador de Linguagem Imperativa (PLY)

Compilador para uma linguagem de programação imperativa simples, desenvolvido com os módulos **Lex** e **Yacc** do [PLY](https://www.dabeaz.com/ply/) (Python), no âmbito da unidade curricular de **Processamento de Linguagens e Compiladores** (Grupo-6).

O compilador traduz programas escritos na linguagem definida para pseudo-código Assembly, executável na [Máquina Virtual EWVM](https://ewvm.epl.di.uminho.pt/).

Consultar `plc21TP2gr06-3.pdf` para o relatório completo, com a gramática, as decisões de desenho e as regras de tradução para Assembly explicadas em detalhe.

## Funcionalidades da linguagem

- Declaração de variáveis inteiras (`inteiro x`, `inteiro x = 1`, `inteiro x = y`).
- Operações aritméticas: `+`, `-`, `*`, `/`, `%`.
- Operações relacionais e lógicas: `>`, `<`, `>=`, `<=`, `==`, `~=`, `&&`, `||`, `~` (negação).
- Atribuições, incluindo leitura do standard input (`x = <<`).
- Escrita no standard output (`>> x`) e impressão de frases (`print ( palavras )`).
- Estruturas de seleção `if ... then ... end` / `if ... then ... else ... end`.
- Ciclos `while ... do ... end`, com suporte a aninhamento.
- Definição e invocação de subprogramas sem parâmetros, com retorno de um inteiro ou de uma variável (`nome() (define nome ... return x)`).

### Exemplo

```
inteiro a = 1
inteiro b = 3
inteiro c

c = /(+(a,b),2)
>> c
```

gera o seguinte Assembly:

```
PUSHI 1
PUSHI 3
PUSHI 0
START
PUSHG 0
PUSHG 1
ADD
PUSHI 2
DIV
STOREG 2
PUSHG 2
WRITEI
PUSHS "\n"
WRITES
STOP
```

## Como usar

```bash
python3 yacctrabalho.py ficheiro_input.txt [ficheiro_output.txt]
```

- Se o ficheiro de output for indicado, o Assembly gerado é escrito nesse ficheiro.
- Caso contrário, é impresso diretamente no standard output.

O Assembly resultante pode ser corrido na [Máquina Virtual EWVM](https://ewvm.epl.di.uminho.pt/).

## Ficheiros

| Ficheiro | Descrição |
|---|---|
| `lextrabalho.py` | Analisador léxico (Lex) — define os tokens da linguagem. |
| `yacctrabalho.py` | Analisador sintático e gerador de código (Yacc) — o compilador em si. |
| `Gramatica.txt` | Gramática independente de contexto usada como base. |
| `input1.txt` … `input5.txt` | Programas de exemplo na linguagem, correspondentes aos 5 testes do relatório. |
| `plc21TP2gr06-3.pdf` | Relatório de desenvolvimento. |

**Não incluídos no repositório** (gerados automaticamente ao correr o programa, específicos de cada máquina): `__pycache__/`, `parser.out`, `parsetab.py`.

## Autores

- Bruno Miguel Fernandes Araújo (a97509)
- Bruna Micaela Rodrigues Araújo (a84914)
- Filipe José Silva Castro (a96156)

Grupo-6, Licenciatura em Ciências da Computação, 2023.
