# Consulmatte

Site institucional da Consulmatte — consultoria em erva-mate.

## Arquivos

- `index.html` — página principal (publicada pelo GitHub Pages).
- `support.js` — runtime usado pelo HTML exportado (referenciado como `./support.js`).
- `assets/` — imagens fixas do site (ex.: `assets/matheus.png`).
- `uploads/` — imagens do bloco Instagram.

Versões alternativas do mesmo conteúdo ficam em `Consulmatte-bundle.html`, `Consulmatte-export.dc.html` e `Consulmatte.dc.html`.

## Publicar no GitHub Pages

1. Suba o repositório no GitHub (instruções abaixo).
2. No repositório: **Settings → Pages**.
3. Em *Source*, selecione **Deploy from a branch**, branch **main** e pasta **/(root)**.
4. Salve. O GitHub Pages publica em `https://<seu-usuario>.github.io/<seu-repo>/`.

## Caminhos

Todos os caminhos de `assets/` e `uploads/` são **relativos** à raiz do repositório (ex.: `assets/matheus.png`, sem barra inicial e sem `C:/...`). É assim que precisa estar para funcionar no GitHub Pages.
