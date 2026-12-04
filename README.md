# Desenvolvimento de Interface

Repositório de atividades práticas da disciplina **Desenvolvimento de Interface** do curso de Análise e Desenvolvimento de Sistemas (ADS).

Os materiais reunem exercícios de HTML, CSS, JavaScript, frameworks front-end, calculadoras, formulários, responsividade e portfólios pessoais. O projeto foi desenvolvido por **Hiago Figueiredo** como registro das aulas e laboratórios realizados.

## Conteúdo do repositório

- Estruturação de páginas com HTML5.
- Estilização com CSS3 e Bootstrap.
- Interatividade com JavaScript puro e Vue.js.
- Manipulação de elementos e eventos no navegador.
- Variáveis, tipos de dados e operadores JavaScript.
- Validação de entradas e cálculos de média.
- Exercícios organizados por aula e laboratório.
- Portfólios com filtros, cards e layouts responsivos.
- Materiais didáticos e exercícios em PDF/Markdown.

## Estrutura das pastas

```text
Desenvolvimento_Interface-/
├── FrameworkCSS/
├── JavaScript/
├── portifolio/
├── projetosweb/
├── LICENSE
├── Portfolio_TI_HTML_CSS_JS (1) (1).html
└── README.md
```

### `FrameworkCSS`

Atividade sobre frameworks CSS e integração entre HTML, Bootstrap e Vue.js.

| Arquivo | Descrição |
|---|---|
| `index.html` | Calculadora de média construída com Bootstrap e Vue 3. |
| `readme.md` | Referência breve sobre Bootstrap. |
| `Material_Estudante_Unidade_6_CEUB.md` | Material didático da Unidade 6. |
| `Unidade_6_Calculadora_de_Media_Laboratorio.pdf` | Exercício em formato PDF. |
| `Media.png` | Evidência visual da atividade. |

A calculadora recebe duas notas de 0 a 10, calcula a média aritmética e informa **Aprovado** a partir da média 7 ou **Em recuperação** abaixo desse valor.

### `JavaScript`

Materiais da introdução à linguagem JavaScript.

| Conteúdo | Descrição |
|---|---|
| `Atividades_desenvolvimento/` | Pasta reservada para atividades de desenvolvimento. |
| `Material_Estudante_JavaScript_Aula01_CEUB (1).md` | Conteúdo completo da Aula 1: introdução, variáveis, tipos e operadores. |
| `Material_Estudante_JavaScript_Aula01_CEUB.pdf` | Versão em PDF do material da aula. |
| `Lista_Exercicios_Console_JavaScript_Aula01_CEUB.pdf` | Lista de exercícios para prática no console. |

Os principais conceitos abordados são:

- Declaração com `let` e `const`.
- Tipos `string`, `number`, `boolean`, `undefined` e `null`.
- Operadores aritméticos, de atribuição, comparação e lógicos.
- Uso de `console.log()` e `typeof`.
- Captura de elementos com `document.getElementById()`.
- Conversão de valores com `Number()`.
- Eventos com `addEventListener()`.
- Validação de formulários e cálculo de médias.

### `projetosweb`

Conjunto de exercícios práticos organizados por aulas.

#### Aula 01 — JavaScript

- **Lab01-Aula01:** exemplo básico de JavaScript.
- **Lab02-Aula01:** calculadora de operações com HTML, CSS e JavaScript.
- **Lab03-Aula01:** calculadora de média.
- **Script:** exemplo de integração entre `index.html` e `script.js`.

Cada laboratório possui arquivos da interface e capturas de tela demonstrando o funcionamento.

#### Aula 02 — JavaScript

- **Lab01-aula02:** verificação de idade com validação e estrutura condicional.
- **Lab02-aula02:** atividade de cálculo de média.

#### Aula 03 — JavaScript

- Recebimento do nome e das notas do usuário.
- Cálculo da média.
- Apresentação dinâmica do resultado.

#### Minha primeira página

Primeira atividade prática com:

- Estrutura básica em HTML.
- Arquivo externo de estilo CSS.
- Arquivo externo JavaScript.

### `portifolio`

Versões da atividade de portfólio de TI.

| Arquivo | Descrição |
|---|---|
| `Portfolio_TI_HTML_CSS_JS (1).html` | Portfólio responsivo criado com HTML, CSS Grid e JavaScript puro. |
| `Portfolio_TI_Bootstrap_Vue.html` | Portfólio criado com Bootstrap e Vue 3. |
| `Unidade_7_Material_Estudante_Portfolio_TI_CEUB.pdf` | Material didático da Unidade 7. |
| `Unidade_7_JavaScript_CEUB_PrincipaisBibliotecas.pdf` | Material sobre principais bibliotecas JavaScript. |

Os portfólios apresentam projetos classificados em:

- **Web**
- **Dados**
- **Automação**

Eles permitem combinar busca por texto e filtro por categoria, além de limpar os filtros e exibir a quantidade de projetos encontrados.

### Arquivo principal de portfólio

Na raiz do repositório existe a página `Portfolio_TI_HTML_CSS_JS (1) (1).html`, personalizada para **Hiago Figueiredo**. Essa versão utiliza:

- HTML semântico.
- CSS Grid.
- Media queries.
- JavaScript puro.
- Busca normalizada sem diferenciação de acentos e maiúsculas.
- Filtros por categoria.
- Estilos de foco para acessibilidade.

## Tecnologias utilizadas

- HTML5
- CSS3
- JavaScript
- Bootstrap 5.3
- Vue 3
- CSS Grid
- Media Queries
- Git e GitHub

## Como executar

Não é necessário instalar dependências para a maioria dos projetos.

1. Faça o download ou clone deste repositório:

```bash
git clone https://github.com/hiagof0707/Desenvolvimento_Interface-.git
```

2. Entre na pasta:

```bash
cd Desenvolvimento_Interface-
```

3. Abra o arquivo desejado no navegador:

- `FameworkCSS/index.html`
- `portifolio/Portfolio_TI_HTML_CSS_JS (1) (1).html`
- `portifolio/Portfolio_TI_HTML_CSS_JS (1).html`
- `portifolio/Portfolio_TI_Bootstrap_Vue.html`
- Qualquer pasta contendo `index.html` em `projetosweb`

Também é possível utilizar a extensão **Live Server** no Visual Studio Code para abrir os projetos em um servidor local.

> Os projetos que usam Bootstrap ou Vue carregam bibliotecas pela CDN. Portanto, é necessário estar conectado à internet para visualizar esses recursos.

## Objetivos de aprendizagem

- Estruturar páginas com HTML semântico.
- Aplicar estilos responsivos com CSS e Bootstrap.
- Capturar e validar dados informados pelo usuário.
- Manipular elementos da página com JavaScript.
- Usar variáveis, operadores e estruturas condicionais.
- Realizar cálculos e apresentar resultados dinamicamente.
- Trabalhar com eventos e atualizar interfaces.
- Organizar projetos em pastas e manter documentação no GitHub.
- Comparar JavaScript puro, Bootstrap e Vue.js.

## Observações

Alguns nomes de arquivos contêm espaços, acentuação ou letras maiúsculas. Ao clonar ou compartilhar o repositório, mantenha os nomes originais para evitar referências quebradas.

Há versões demonstrativas e arquivos duplicados que representam etapas, referências ou alternativas de implementação usadas durante as atividades.

## Autor

**Hiago Figueiredo**

- GitHub: [@hiagof0707](https://github.com/hiagof0707)
- Repositório: [Desenvolvimento_Interface-](https://github.com/hiagof0707/Desenvolvimento_Interface-)
