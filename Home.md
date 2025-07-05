<HTML><HEAD></HEAD><BODY>
<h1>📘 Lógica de Programação</h1>
<p>Este wiki foi criado com base no repositório que compartilha estudos sobre lógica de programação utilizando Python. Abaixo estão os principais tópicos abordados:</p>
<h2>🐍 Introdução ao Python</h2>
<ul>
<li><a href="https://memoria.ifrn.edu.br/bitstream/handle/1044/2090/EBOOK%20-%20INTRODU%C3%87%C3%83O%20A%20PYTHON%20%28EDITORA%20IFRN%29.pdf?sequence=1&amp;isAllowed=y">Ebook - Introdução ao Python - Editora IFRN</a></li>
<li>Verifique se você já tem o Python instalado:
<pre><code class="language-bash">python --version
</code></pre>
</li>
<li>Se não estiver instalado, siga o <a href="https://www.python.org/downloads/">guia de instalação oficial</a></li>
</ul>
<h2>🧑‍💻 Ambientes de Programação</h2>
<h3>IDLE</h3>
<ul>
<li>Interface gráfica simples incluída na instalação do Python</li>
<li>Recursos: editor com realce, execução interativa, histórico de comandos, autocompletar, debug</li>
</ul>
<h3>PyCharm</h3>
<ul>
<li>IDE avançada desenvolvida pela JetBrains</li>
<li>Ideal para projetos maiores com recursos robustos de desenvolvimento</li>
</ul>
<h2>📦 Variáveis e Tipos de Dados</h2>
<ul>
<li>Sem declaração explícita de tipo</li>
<li>Tipos: <code>int</code>, <code>float</code>, <code>str</code>, <code>list</code>, <code>dict</code> etc.</li>
<li>Regras de nomeação:
<ul>
<li>Não iniciar com número</li>
<li>Case sensitive (ex: <code>valor</code> ≠ <code>Valor</code>)</li>
</ul>
</li>
</ul>
<h2>➕ Expressões em Python</h2>
<h3>Aritméticas</h3>
<ul>
<li>Operadores: <code>+</code>, <code>-</code>, <code>*</code>, <code>/</code>, <code>//</code>, <code>%</code>, <code>**</code></li>
<li>Precedência: <code>**</code> &gt; <code>* / // %</code> &gt; <code>+ -</code></li>
</ul>
<h3>Lógicas</h3>
<ul>
<li>Operadores: <code>and</code>, <code>or</code>, <code>not</code></li>
<li>Resultado: <code>True</code> ou <code>False</code></li>
</ul>
<h3>Relacionais</h3>
<ul>
<li>Operadores: <code>==</code>, <code>!=</code>, <code>&gt;</code>, <code>&lt;</code>, <code>&gt;=</code>, <code>&lt;=</code></li>
</ul>
<h2>🔀 Controle de Fluxo</h2>
<ul>
<li><code>if</code>, <code>elif</code>, <code>else</code>: decisões condicionais</li>
<li><code>for</code>: iteração sobre sequência</li>
<li><code>while</code>: repete enquanto condição for verdadeira</li>
<li><code>break</code> / <code>continue</code>: controle de loops</li>
</ul>
<h2>🎨 Cores no Terminal (ANSI)</h2>

Estilo | Código ANSI
-- | --
Vermelho | \033[31m
Verde | \033[32m
Amarelo | \033[33m
Negrito | \033[1m
Sublinhado | \033[4m
Reset format | \033[0m


<h2>🔁 Repetição - While e For</h2>
<ul>
<li><code>while</code>: repete enquanto condição for <code>True</code></li>
<li><code>for</code>: percorre listas, strings, etc.
<pre><code class="language-python">for i in range(0, 10, 2):
    print(i)
</code></pre>
</li>
</ul>
<h2>📊 Estruturas de Dados</h2>
<h3>Listas</h3>
<ul>
<li>Sequência mutável de elementos</li>
<li>Ex:
<pre><code class="language-python">lista = [1, 2, 3]
</code></pre>
</li>
</ul>
<h3>Tuplas</h3>
<ul>
<li>Imutáveis, ideais para dados heterogêneos
<pre><code class="language-python">tupla = (1, 'abc', 3.14)
</code></pre>
</li>
</ul>
<h3>Sets</h3>
<ul>
<li>Coleções sem duplicidade
<pre><code class="language-python">s = {1, 2, 3}
</code></pre>
</li>
</ul>
<h3>Dicionários</h3>
<ul>
<li>Pares chave-valor
<pre><code class="language-python">aluno = {'nome': 'João', 'idade': 20}
</code></pre>
</li>
</ul>
<h2>📚 Modularização e Funções</h2>
<ul>
<li>Modularizar = dividir o código em partes reutilizáveis</li>
<li>Escopos:
<ul>
<li>Local: dentro da função</li>
<li>Global: acessível em todo o programa</li>
</ul>
</li>
<li>Parâmetros:
<ul>
<li>Por valor: tipos imutáveis</li>
<li>Por referência: tipos mutáveis</li>
</ul>
</li>
</ul>
<h2>📦 Bibliotecas</h2>
<ul>
<li><strong>Padrão</strong>: já vêm com o Python</li>
<li><strong>Terceiros</strong>: instalam com <code>pip install</code></li>
<li>Criar sua própria biblioteca:
<ul>
<li>Organize os módulos em uma pasta</li>
<li>Crie o <code>setup.py</code> com as informações do pacote</li>
</ul>
</li>
</ul>
<hr />
<p>Se quiser, posso criar as páginas wiki separadas para cada tópico e sugerir uma estrutura de navegação. Quer que eu faça isso? 😄</p>
<!--EndFragment --></BODY></HTML>Claro, Marcondes! Aqui está a conversão do conteúdo do seu arquivo `README.md` para o **formato wiki do GitHub**, que utiliza Markdown estruturado especialmente para documentação clara e colaborativa:

---

# 📘 Lógica de Programação

Este wiki foi criado com base no repositório que compartilha estudos sobre lógica de programação utilizando Python. Abaixo estão os principais tópicos abordados:

## 🐍 Introdução ao Python

- [[Ebook - Introdução ao Python - Editora IFRN](https://memoria.ifrn.edu.br/bitstream/handle/1044/2090/EBOOK%20-%20INTRODU%C3%87%C3%83O%20A%20PYTHON%20%28EDITORA%20IFRN%29.pdf?sequence=1&isAllowed=y)](https://memoria.ifrn.edu.br/bitstream/handle/1044/2090/EBOOK%20-%20INTRODU%C3%87%C3%83O%20A%20PYTHON%20%28EDITORA%20IFRN%29.pdf?sequence=1&isAllowed=y)
- Verifique se você já tem o Python instalado:
  ```bash
  python --version
  ```
- Se não estiver instalado, siga o [[guia de instalação oficial](https://www.python.org/downloads/)](https://www.python.org/downloads/)

## 🧑‍💻 Ambientes de Programação

### IDLE
- Interface gráfica simples incluída na instalação do Python
- Recursos: editor com realce, execução interativa, histórico de comandos, autocompletar, debug

### PyCharm
- IDE avançada desenvolvida pela JetBrains
- Ideal para projetos maiores com recursos robustos de desenvolvimento

## 📦 Variáveis e Tipos de Dados

- Sem declaração explícita de tipo
- Tipos: `int`, `float`, `str`, `list`, `dict` etc.
- Regras de nomeação:
  - Não iniciar com número
  - Case sensitive (ex: `valor` ≠ `Valor`)

## ➕ Expressões em Python

### Aritméticas
- Operadores: `+`, `-`, `*`, `/`, `//`, `%`, `**`
- Precedência: `**` > `* / // %` > `+ -`

### Lógicas
- Operadores: `and`, `or`, `not`
- Resultado: `True` ou `False`

### Relacionais
- Operadores: `==`, `!=`, `>`, `<`, `>=`, `<=`

## 🔀 Controle de Fluxo

- `if`, `elif`, `else`: decisões condicionais
- `for`: iteração sobre sequência
- `while`: repete enquanto condição for verdadeira
- `break` / `continue`: controle de loops

## 🎨 Cores no Terminal (ANSI)

| Estilo       | Código ANSI  |
|--------------|--------------|
| Vermelho     | `\033[31m`   |
| Verde        | `\033[32m`   |
| Amarelo      | `\033[33m`   |
| Negrito      | `\033[1m`    |
| Sublinhado   | `\033[4m`    |
| Reset format | `\033[0m`    |

## 🔁 Repetição - While e For

- `while`: repete enquanto condição for `True`
- `for`: percorre listas, strings, etc.
  ```python
  for i in range(0, 10, 2):
      print(i)
  ```

## 📊 Estruturas de Dados

### Listas
- Sequência mutável de elementos
- Ex:
  ```python
  lista = [1, 2, 3]
  ```

### Tuplas
- Imutáveis, ideais para dados heterogêneos
  ```python
  tupla = (1, 'abc', 3.14)
  ```

### Sets
- Coleções sem duplicidade
  ```python
  s = {1, 2, 3}
  ```

### Dicionários
- Pares chave-valor
  ```python
  aluno = {'nome': 'João', 'idade': 20}
  ```

## 📚 Modularização e Funções

- Modularizar = dividir o código em partes reutilizáveis
- Escopos:
  - Local: dentro da função
  - Global: acessível em todo o programa
- Parâmetros:
  - Por valor: tipos imutáveis
  - Por referência: tipos mutáveis

## 📦 Bibliotecas

- **Padrão**: já vêm com o Python
- **Terceiros**: instalam com `pip install`
- Criar sua própria biblioteca:
  - Organize os módulos em uma pasta
  - Crie o `setup.py` com as informações do pacote

---

Se quiser, posso criar as páginas wiki separadas para cada tópico e sugerir uma estrutura de navegação. Quer que eu faça isso? 😄