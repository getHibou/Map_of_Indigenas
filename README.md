# Mapas das Terras Indígenas — site para GitHub Pages

```
index.html                  página inicial com os dois mapas
terras-indigenas/           mapa interativo das 637 TIs (index.html + tis.json)
ice/                        mapa do Índice de Contato Externo (ICE)
.nojekyll                   desliga o Jekyll do GitHub (serve os arquivos como estão)
```

## Publicar (pelo site do GitHub, sem linha de comando)

1. Crie um repositório (ex.: `mapas-terras-indigenas`). Para usar Pages de graça, ele precisa ser **público**.
2. Em **Add file → Upload files**, arraste **o conteúdo** desta pasta (não a pasta em si),
   incluindo `.nojekyll`. Clique em **Commit changes**.
   - No Mac, `.nojekyll` fica oculto: aperte `Cmd + Shift + .` no Finder para ver.
3. Vá em **Settings → Pages**. Em *Build and deployment*, escolha
   **Deploy from a branch**, branch `main`, pasta `/ (root)`, e salve.
4. Em 1 a 2 minutos o site fica em `https://SEU_USUARIO.github.io/mapas-terras-indigenas/`.

## Publicar pela linha de comando

```bash
cd site
git init -b main
git add .
git commit -m "Mapas das Terras Indígenas"
git remote add origin https://github.com/SEU_USUARIO/mapas-terras-indigenas.git
git push -u origin main
```
Depois, faça o passo 3 acima.

## Testar no seu computador antes

O mapa novo carrega `tis.json` com `fetch`, que não funciona abrindo o arquivo
direto (`file://`). Rode um servidor local:

```bash
cd site
python -m http.server 8000
# abra http://localhost:8000
```

## Atualizar depois

Troque os arquivos (por exemplo, um `tis.json` novo gerado pelo pacote `dados_ti_ice`)
e faça um novo commit; o Pages republica sozinho.
