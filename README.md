# astra-agi

Página estática de apresentação da **Astra AGI** (astra-agi.com): um texto curto de abertura ("Introducing Astra—your
co-pilot.") com efeito de brilho, fundo animado e um link de contato no rodapé. A página é em inglês.

## Recap (2025)

- **05/01/2025:** primeiro e único commit ("fiat lux"), com a página inteira: `index.html` e `style.css`.

**Estado:** parado, sem commits desde 05/01/2025. Histórico em [`CHANGELOG.md`](CHANGELOG.md).

## Stack

- HTML e CSS puros, sem build e sem JavaScript.
- Fonte Poppins pelo Google Fonts.
- O brilho do título é um filtro SVG (`feGaussianBlur` em camadas) aplicado por CSS.

## Como rodar

Não há dependências. Abra o `index.html` no navegador, ou sirva a pasta com qualquer servidor estático, por exemplo:

```bash
python3 -m http.server 8000   # http://localhost:8000
```

## Arquivos

| Arquivo | O quê |
| --- | --- |
| `index.html` | o texto, o filtro SVG do brilho e o rodapé |
| `style.css` | layout centralizado, tamanho da fonte proporcional à tela, animação de entrada e fundo |
