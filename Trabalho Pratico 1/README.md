# Trabalho Prático 1 — Expressões Regulares em Python

Dois exercícios desenvolvidos no âmbito da unidade curricular de **Processamento de Linguagens e Compiladores** (Grupo-6), focados na utilização de expressões regulares em Python.

1. [Conversor CSV → JSON](#1-conversor-csv--json)
2. [Classificador de Poemas e Prosa](#2-classificador-de-poemas-e-prosa)

Consultar `trabalho.pdf` para o relatório completo, com a explicação detalhada do raciocínio e das expressões regulares utilizadas.

## Estrutura da pasta

```
.
├── conversor.py
├── alunos.csv
├── alunos2.csv
├── alunos3.csv
├── poema.py
├── poema1.txt
├── trabalho.pdf
└── README.md
```

---

## 1. Conversor CSV → JSON

Converte um ficheiro `.csv` num ficheiro `.json`. O cabeçalho do CSV define a estrutura de cada campo:

- **Campo simples**: `Nome` → guardado como string.
- **Lista de tamanho fixo**: `Notas{5}` → guarda os 5 valores seguintes como lista.
- **Lista com intervalo**: `Notas{3,5}` → aceita entre 3 e 5 valores.
- **Função de agregação**: `Notas{5}::media` → aplica a função (`sum`, `soma`, `media`, `min`, `max`, `moda`, `mediana`, `ord`) à lista e guarda o resultado em vez da lista completa.
- **Filtro por expressão regular**: ao indicar uma expressão regular depois do nome do ficheiro, só as linhas que a satisfazem são convertidas.

### Como usar

```bash
python3 conversor.py
```

Input pedido (sem extensão `.csv`, que é acrescentada automaticamente):

```
>> nome_do_ficheiro
```

ou, para filtrar linhas com uma expressão regular:

```
>> nome_do_ficheiro expressao_regular
```

### Exemplo

Ficheiro `alunos.csv`:

```
Número,Nome,Curso,Notas{5},,,,,
3162,Cândido Faísca,Teatro,12,13,14,15,16
```

Com `>> alunos`, gera `alunos.json`:

```json
[
	{
		"Número": "3162",
		"Nome": "Cândido Faísca",
		"Curso": "Teatro",
		"Notas": [12,13,14,15,16]
	},
	...
]
```

`alunos3.csv` demonstra listas com intervalo (`{3,5}`) e valores em falta.

---

## 2. Classificador de Poemas e Prosa

Analisa um ficheiro de texto e identifica se é um poema ou um texto em prosa, extraindo várias características.

Para qualquer texto, calcula:

- **Número de palavras**.
- **Palavra com mais ocorrências** e quantas vezes aparece.
- **Tipo de texto**: Poema (mais do que uma estrofe, separadas por linha em branco) ou Prosa.

Se for um poema, analisa ainda:

- **Número de estrofes** e o **tipo de cada uma** (Monástico, Dístico, Terceto, Quarteto, Quintilha, Sextilha, Septilha).
- **Deteção de soneto** (4 estrofes, sendo 2 quartetos e 2 tercetos).
- **Tipos de rima** (considerando que dois versos rimam quando os 2 últimos caracteres da última palavra coincidem): Emparelhada (AABB), Interpolada (ABBA), Alternada (ABAB) e versos sem rima.

### Como usar

```bash
python3 poema.py
```

Input pedido (sem extensão `.txt`):

```
>> nome_do_ficheiro
```

O resultado é escrito em `Resultado.txt`.

### Exemplo

O ficheiro `poema1.txt` incluído não tem linha em branco a separar estrofes, pelo que é classificado como **Prosa**. Para testar a análise de rimas, estrofes e deteção de soneto, usa um ficheiro com várias estrofes separadas por `\n\n`.

### Limitações conhecidas

- A deteção de rima é puramente lexical (últimos 2 caracteres da última palavra), o que pode gerar falsos positivos/negativos — não é possível detetar rima fonética apenas com expressões regulares.
- O tipo de estrofe só está definido até 7 versos (Septilha).

---

## Autores

- Bruno Miguel Fernandes Araújo (a97509)
- Bruna Micaela Rodrigues Araújo (a84914)
- Filipe José Silva Castro (a96156)

Grupo-6, Licenciatura em Ciências da Computação, 2022.
