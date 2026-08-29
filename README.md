# Tipos de Interfaces de Usuário

Site estático da disciplina **Métodos de Interação Humano-Computador (MIHC)** — 4º semestre
do curso de Análise e Desenvolvimento de Sistemas, IFRR — Campus Boa Vista.
Professor: Ricardo Jacaúna. Autor: Denym Andrade Queiroz.

Aborda os sete tipos de interface: GUI, CLI, menu, toque, voz, formulário e linguagem natural.

## Estrutura

```
index.html          capa institucional + cards dos 7 tópicos
gui.html            01. Interface Gráfica
cli.html            02. Linha de Comando
menu.html           03. Orientada por Menu
touch.html          04. Interface de Toque
vui.html            05. Interface de Voz
formulario.html     06. Baseada em Formulário
nui.html            07. Linguagem Natural
referencias.html    todas as fontes em ABNT
css/style.css       folha de estilo única
img/                imagens
```

## Antes de publicar: trocar as imagens

Os arquivos em `img/` são provisórios. Substitua:

| Arquivo | O que colocar |
|---|---|
| `img/logo-ifrr.svg` | logo oficial do IFRR |
| `img/autor.svg` | sua foto |
| `img/01-gui.svg` … `img/07-nui.svg` | imagem representativa de cada tópico |

Se o arquivo novo tiver outra extensão (`.jpg`, `.webp`), ajuste o `src` na página
correspondente e mantenha o `alt` já escrito — ele descreve a imagem esperada.

Depois de trocar cada imagem, atualize o crédito na `<figcaption>`:

```html
<figcaption><b>Figura 01</b> — Interface Gráfica do Usuário (GUI)<br>
Foto de Fulano de Tal. Fonte: Unsplash, licença livre.</figcaption>
```

Use imagens de licença livre (Unsplash, Pexels, Wikimedia Commons) e comprima
para WebP antes de subir — o critério de eficiência de desempenho da ISO/IEC 25010
avalia o peso das páginas.

## Publicar no GitHub Pages

```bash
git init
git add .
git commit -m "feat: site sobre tipos de interfaces de usuário"
git branch -M main
git remote add origin https://github.com/denym123/tipos-de-interfaces.git
git push -u origin main
```

No GitHub: **Settings → Pages → Source: Deploy from a branch → main / (root) → Save**.

URL final: `https://denym123.github.io/tipos-de-interfaces/`

## Decisões de acessibilidade (WCAG 2.1)

- Fonte base de **24px (1.5rem)** com entrelinha 1.6.
- Contraste mínimo de 4,5:1 em todo texto; cores de cada tópico verificadas sobre branco.
- Cor nunca é o único indicador: cada tópico tem nome, símbolo e rótulo de modo de entrada;
  vantagens e limitações usam os marcadores textuais `[+]` e `[−]`.
- Link "Pular para o conteúdo principal" como primeiro elemento focável.
- `:focus-visible` com contorno de 4px em todos os elementos interativos.
- Estrutura semântica: `header`, `nav`, `main`, `article`, `section`, `figure`,
  `figcaption`, `footer`; um único `h1` por página e hierarquia de títulos sem saltos.
- `alt` descritivo em todas as imagens de conteúdo; símbolos decorativos com `aria-hidden="true"`.
- Página atual do menu marcada com `aria-current="page"` (visual e programaticamente).
- `prefers-reduced-motion` respeitado.

## Verificação antes de entregar

- [ ] Lighthouse (Chrome DevTools) — meta: 100 em Acessibilidade
- [ ] Navegar o site inteiro só com Tab e Enter
- [ ] Validador HTML do W3C: https://validator.w3.org/
- [ ] Testar em tela de celular (DevTools → modo responsivo)
- [ ] Conferir se todas as imagens têm crédito na legenda
