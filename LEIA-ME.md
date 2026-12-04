# Site VR Produções — como colocar no ar

## Antes de publicar
Abra `index.html` num editor de texto e troque:
- `55SEUNUMERO` (aparece 2 vezes) pelo WhatsApp da empresa, só números, com 55 + DDD. Ex.: `5512999998888`
- Os `href="#"` de INSTAGRAM e VIMEO pelos links dos perfis.
- Confira se o e-mail `vrproducoessjc@gmail.com` é o que deve aparecer no site.

## Publicar grátis no GitHub Pages
1. Entre em github.com com a conta **VRCodeWorks**.
2. Clique em **New repository**. Nome: `vr-producoes` (ou outro). Deixe **Public**. Clique em **Create repository**.
3. Na página do repositório, clique em **uploading an existing file**.
4. Arraste o `index.html` e a pasta `img` inteira. Clique em **Commit changes**.
5. Vá em **Settings › Pages**. Em *Source*, escolha **Deploy from a branch**, branch **main**, pasta **/ (root)**. Clique em **Save**.
6. Em 1 ou 2 minutos o site fica no ar em `https://vrcodeworks.github.io/vr-producoes/`.

Para atualizar depois: suba os arquivos novos no mesmo repositório (eles substituem os antigos).

## Usar um domínio próprio (ex.: vrproducoes.com.br)
1. Registre o domínio em **registro.br** (cerca de R$ 40 por ano).
2. No registro.br, em **DNS** do domínio, crie:
   - 4 registros **A** para o domínio principal, apontando para: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - 1 registro **CNAME** para `www` apontando para `vrcodeworks.github.io`
3. No GitHub, em **Settings › Pages › Custom domain**, digite o domínio e salve. Quando aparecer a opção, marque **Enforce HTTPS**.
4. A propagação do DNS pode levar algumas horas.

## Arquivos
- `index.html` — o site inteiro (texto, estilos e efeitos)
- `img/` — logo, ícones e as fotos (já reduzidas para carregar rápido)
