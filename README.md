# Trabalho Final — Padrões de Projeto (GoF) — ES2

Apresentação do padrão **Factory Method** contada como história, sem código.

- **Roteiro completo:** [`roteiro.md`](roteiro.md) — 15 slides, fala por fala, com tempos,
  perguntas prováveis e checklist.
- **Slides:** [`slides/factory-method.pdf`](slides/factory-method.pdf) — 15 slides, uma palavra cada.
- **Fonte dos slides:** [`slides/index.html`](slides/index.html) — ilustrações vetoriais em SVG.

## Regra dos slides

Cada slide tem no máximo **uma palavra** e mostra só a cena. O nome do padrão aparece apenas no
slide da revelação; o último slide é a exceção de créditos.

## Estrutura da história (6 momentos)

1. **Personagem e cenário** — Dona Cida e a Kombi do pastel.
2. **Problema** — a marca cresce e cada bairro quer um prato diferente.
3. **Tentativa ingênua** — um manual único que cresce até quebrar.
4. **Virada** — separar o procedimento fixo do prato que cada loja faz.
5. **Revelação** — Factory Method e a ligação de cada elemento.
6. **Moral** — onde aparece em software, quando vale e quando atrapalha.

## Integrantes

| Nome |
|---|
| Gustavo Halal |

## Como regerar o PDF

```bash
chrome --headless=new --no-pdf-header-footer \
  --print-to-pdf=slides/factory-method.pdf slides/index.html
```
