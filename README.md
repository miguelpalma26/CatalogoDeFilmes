# 🎬 Catálogo de Filmes 2026

Projeto web desenvolvido com **HTML5 semântico** e **CSS3**, apresentando um catálogo interativo de grandes lançamentos e estreias do cinema de 2026. A página reúne cartazes em alta definição, trailers oficiais incorporados, elenco principal, sinopses, datas de lançamento e players de narração em áudio.

---

## 📁 Estrutura do Projeto

```text
CatalogoDeFilmes/
├── DOC/
│   ├── proj_catalogo_filmes.txt
│   └── swap.txt
├── src/
│   ├── audio/
│   │   ├── narracao_duna.mp3
│   │   ├── narracao_homem-aranha.mp3
│   │   ├── narracao_odisseia.mp3
│   │   └── narracao_rocky.mp3
│   ├── CSS/
│   │   ├── global.css
│   │   └── reset.css
│   ├── img/
│   │   ├── cartaz_aodisseia.webp
│   │   ├── cartaz_duna3.webp
│   │   ├── cartaz_rocky.webp
│   │   └── cartaz_um_novo_dia.webp
│   └── index.html
├── package.json
└── README.md

```

---

## ✨ Funcionalidades e Recursos

* **HTML Semântico:** Organização estrutural clara utilizando `<header>`, `<main>`, `<table>`, `<caption>`, `<thead>`, `<tbody>` e `<footer>`.
* **Multimídia Integrada:**
  * Pôsteres otimizados em formato `.webp` com efeito suave de escala (`transform: scale`) ao passar o mouse.
  * Trailers oficiais incorporados diretamente via `<iframe>` do YouTube.
  * Players nativos de `<audio>` com narração das sinopses de cada obra.
* **Duas Seções Temáticas:**
  * **Filmes em Destaque:** Tabela com paleta escura cinematográfica para os principais títulos.
  * **Fique Ligado:** Tabela com paleta clara editorial em tons de índigo/lavanda para destacar os próximos lançamentos.

---

## 🎥 Filmes Catalogados

### Filmes em Destaque
| Filme | Lançamento | Elenco Principal |
| :--- | :---: | :--- |
| **Homem-Aranha: Um Novo Dia** *(Spider-Man: Brand New Day)* | 29/07/2026 | Tom Holland, Zendaya, Jacob Batalon, Jon Bernthal, Mark Ruffalo, Sadie Sink |
| **Eu sou o Rocky** *(I Play Rocky)* | 19/11/2026 | Anthony Ippolito, AnnaSophia Robb, Matt Dillon, Stephan James, Toby Kebbell |
| **A Odisseia** *(The Odyssey)* | 16/07/2026 | Matt Damon, Tom Holland, Anne Hathaway, Robert Pattinson, Zendaya |

### Fique Ligado
| Filme | Lançamento | Elenco Principal |
| :--- | :---: | :--- |
| **Duna: Parte Três** *(Dune: Part Three)* | 15/12/2026 | Timothée Chalamet, Zendaya, Jason Momoa, Robert Pattinson, Florence Pugh, Anya Taylor-Joy, Rebecca Ferguson |

---

## 🎨 Identidade Visual e Paleta de Cores

* **Tipografia:** [Poppins](https://fonts.google.com/specimen/Poppins) (Google Fonts) aplicada em toda a interface.
* **Cabeçalho (`<header>`):**
  * Título Principal: Fundo `#131722` | Texto `#F8FAFC`
  * Subtítulo: Fundo `#94A3B8` | Texto `#1E293B`
* **Tabela 1 — Filmes em Destaque (Tema Escuro):**
  * Título (`caption`): Fundo `#161B26` | Texto `#F8FAFC`
  * Cabeçalho (`thead`): Fundo `#1E293B` | Texto `#F8FAFC`
  * Linhas alternadas: `#11151E` e `#151A24` (Hover: `#1C2333`)
  * Textos: Título `#FFFFFF`, Sinopse `#CBD5E1`, Elenco e Data `#94A3B8`
* **Tabela 2 — Fique Ligado (Tema Claro Editorial):**
  * Título (`caption`): Fundo `#312E81` | Texto `#FFFFFF`
  * Cabeçalho (`thead`): Fundo `#EEF2FF` | Texto `#312E81`
  * Linhas alternadas: `#FFFFFF` e `#F8FAFC` (Hover: `#EEF2FF`)
  * Bordas: `#C7D2FE`
  * Textos: Título `#0F172A`, Sinopse `#334155`, Elenco `#475569`, Data `#312E81`

---

## 🚀 Como Executar o Projeto

1. Clone ou baixe este repositório para a sua máquina.
2. Abra a pasta `CatalogoDeFilmes` no **Visual Studio Code**.
3. Navegue até `src/index.html` e abra o arquivo no navegador (ou utilize a extensão **Live Server** para visualização em tempo real).