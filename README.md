
# Analisador da Linguagem TONTO

Projeto desenvolvido em Python 3 utilizando a biblioteca PLY. O programa faz a análise léxica, sintática e semântica de arquivos escritos na linguagem TONTO.

## Funcionalidades

O programa possui três etapas:

**Análise léxica**
- Identifica palavras reservadas, nomes, números e símbolos.
- Separa o código em tokens.
- Mostra erros quando encontra caracteres inválidos.

**Análise sintática**
- Verifica se o código segue as regras da linguagem TONTO.
- Reconhece pacotes, importações, classes e especializações.
- Reconhece atributos, enums, datatypes, relações e gensets.
- Informa a linha e a coluna quando encontra um erro sintático.

**Análise semântica**
- Verifica as declarações e as referências entre classes.
- Identifica problemas nas especializações e nos gensets.
- Procura padrões OntoUML, como Role, Subkind, Phase, RoleMixin, Relator e Mode.
- Mostra erros, avisos e sugestões de correção.
- Identifica padrões que estão incompletos.

## Requisitos

Para executar o programa, é necessário ter:

- Python 3 instalado.
- Biblioteca PLY instalada.

## Instalação

Abra o terminal na pasta do projeto e instale o PLY:

```bash
python3 -m pip install ply
```

## Como executar

Os comandos devem ser executados no terminal, dentro da pasta do projeto.

### Análise léxica

```bash
python3 lexer.py Pessoa.tonto
```

### Análise sintática

```bash
python3 parser.py Pessoa.tonto
```

O programa mostra as declarações reconhecidas no arquivo. Caso encontre um erro sintático, informa onde ele ocorreu.

### Análise semântica

```bash
python3 semantic.py Role_Pattern.tonto
```

Também é possível analisar vários arquivos de uma vez:

```bash
python3 semantic.py Role_Pattern.tonto Subkind_Pattern.tonto Phase_Pattern.tonto
```

Para testar outro arquivo, basta substituir o nome no comando.

## Resultado da análise semântica

Após a execução, o programa mostra um relatório dividido em:

1. **Padrões encontrados:** padrões que foram identificados no código.
2. **Erros e coerção:** problemas encontrados e possíveis correções.
3. **Padrões incompletos:** estruturas que precisam de outros elementos para completar o padrão.

No final, também é mostrado um resumo com a quantidade de padrões, erros, avisos e padrões incompletos.

## Arquivos principais

- `lexer.py`: responsável pela análise léxica.
- `parser.py`: responsável pela análise sintática.
- `semantic.py`: responsável pela análise semântica.
- Arquivos `.tonto`: códigos utilizados para testar o programa.

## Funcionamento

Primeiro, o lexer lê o código e identifica os tokens. Depois, o parser utiliza esses tokens para verificar se o arquivo segue a gramática da linguagem TONTO.

Se a análise sintática for concluída, o analisador semântico utiliza as informações reconhecidas para verificar o modelo e identificar possíveis problemas.

Os resultados são mostrados no terminal.
