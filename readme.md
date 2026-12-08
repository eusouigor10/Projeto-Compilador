# Compilador MiniC

Projeto desenvolvido em Python para a implementação de um compilador simplificado da linguagem **MiniC**, contemplando análise léxica, sintática e semântica, além da construção e visualização da Árvore Sintática Abstrata (AST).

## Arquitetura do Projeto

```text
.
├── main.py                 # Integração das etapas
├── leitor.py               # Leitura do código-fonte
├── lexico.py               # Análise léxica
├── sintatico.py            # Análise sintática e construção da AST
├── semantico.py            # Análise semântica
├── tabela_simbolos.py      # Tabela de símbolos
├── util.py                 # Tokens e definições da linguagem
├── visualizador_ast.py     # Visualização da AST
├── gramatica_minic.txt     # Gramática da MiniC
└── testes/                 # Arquivos de entrada
```

## Como Executar

**Pré-requisito:** Python 3.10 ou superior. Não são necessárias bibliotecas externas.

1. Clone o repositório:

   ```bash
   git clone https://github.com/eusouigor10/Projeto-Compilador.git
   ```

2. Acesse a pasta:

   ```bash
   cd Projeto-Compilador
   ```

3. Execute o compilador:

   ```bash
   python main.py
   ```

## Etapas de Compilação

**1. Análise Léxica**

Identifica os elementos do código-fonte, como palavras reservadas, identificadores, números, operadores e delimitadores, gerando uma sequência de tokens.

**2. Análise Sintática**

Verifica se a sequência de tokens respeita a gramática da MiniC, utilizando a técnica de descida recursiva.

**3. Construção da AST**

Constrói a Árvore Sintática Abstrata, representando a estrutura do programa por meio de nós específicos. A árvore também pode ser visualizada de forma hierárquica no terminal.

**4. Análise Semântica**

Verifica a consistência semântica do programa por meio de uma tabela de símbolos, que armazena as variáveis declaradas e seus respectivos tipos.

São verificadas:

- Declarações duplicadas e uso de variáveis não declaradas.
- Compatibilidade de tipos nas atribuições.
- Tipos dos operandos em expressões aritméticas, relacionais e lógicas.
- Condições booleanas nos comandos `if`.
- Uso correto dos comandos `read` e `write`.

Os erros semânticos são apresentados com mensagens descritivas e indicação da linha correspondente, sempre que possível.

## Autores

- Igor Gabriel Daré Grubisich
- Kauan Gomes Cardoso
