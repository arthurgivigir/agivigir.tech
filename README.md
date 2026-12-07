# agivigir.tech

Site pessoal de Arthur Givigir em uma página dividida: **Lado A** (podcaster) e **Lado B** (developer), com o rosto no meio como alça de um slider.

Site estático, sem framework, sem bundler e sem dependências: um script Node gera o HTML com CSS e JS embutidos.

## Comandos

```sh
npm run build        # gera dist/ (node scripts/build.mjs)
npm run dev          # build + servidor local em http://localhost:8080 com rebuild ao salvar (PORT muda a porta)
npm run episodes     # lê os RSS e atualiza content/episodes.json
npm run build:fresh  # episodes + build
```

Requer Node 20 ou superior (`.nvmrc` aponta para o 22).

## Estrutura

```
content/site.pt.json   textos e links em português (página padrão, /)
content/site.en.json   os mesmos campos em inglês (/en/)
content/episodes.json  últimos episódios, gerado por scripts/episodes.mjs (não editar à mão)
src/template.html      marcação, com chaves {{...}} para o conteúdo
src/styles.css         estilos (embutidos no HTML no build)
src/app.js             slider (embutido no <head>; sem JS, os dois lados ficam empilhados)
public/                imagens, favicon e og.png, copiados para dist/
scripts/build.mjs      build e servidor de desenvolvimento
scripts/episodes.mjs   lê os RSS do Bom dia Tech e do ADT
vercel.json            build e pasta de saída na Vercel
```

## Editando o conteúdo

Todo o texto fica nos dois JSON; mantenha os mesmos campos nos dois idiomas.

- **Status** de podcasts e projetos: `live`, `paused`, `wip`, `guest` ou `featured` (rótulos em `ui.status`).
- **App em destaque**: `"feature": true` no item de `dev.apps`.
- **App com mais de um link**: troque `url` + `cta` por `links` (lista de `label` e `url`); o cartão deixa de ser um link só e mostra um botão para cada.
- **Prévia de projeto web**: campo `thumb` na linha (imagem em `public/`).
- **Capa de podcast**: `"cover": null` usa a capa gerada (gradiente laranja + onda). Para usar uma imagem, coloque o arquivo em `public/` e troque por `"cover": { "src": "capa.webp", "alt": "...", "width": 600, "height": 600 }`.
- **Linhas** (`items` com `n`, `title`, `sub`, `note`): com `url` viram link; sem `url`, texto simples.
- Só são aceitos links `https://` e `mailto:`; o build falha se encontrar outro tipo ou uma imagem ausente em `public/`.

Os números dos podcasts têm data de referência no campo `pod.shows.note`.

## Episódios

As listas "Últimos episódios do Bom dia Tech" e "Últimas participações no ADT" vêm de `content/episodes.json`. O build não acessa a rede: quem lê os RSS é o `scripts/episodes.mjs`, que guarda os 5 episódios mais recentes de cada feed (no ADT, só os que citam Arthur Givigir). Se um feed falhar, a lista anterior daquele podcast é mantida.

## Deploy

O site é publicado pela Vercel a cada push. O `vercel.json` roda `scripts/episodes.mjs` e depois o build; se os RSS estiverem fora do ar, o deploy usa o `content/episodes.json` do repositório.

Para manter os episódios em dia, o workflow `.github/workflows/atualizar-episodios.yml` chama o deploy hook da Vercel todo dia às 07:00 e às sextas às 16:00 (Brasília). Ele precisa do secret `VERCEL_DEPLOY_HOOK` no repositório (Vercel → Settings → Git → Deploy Hooks).

### Configuração segura do deploy hook

1. No projeto certo da Vercel, confirme a **Production Branch**. Não presuma que é a mesma branch padrão do GitHub.
2. Em **Settings → Git → Deploy Hooks**, crie um hook para essa branch, por exemplo `atualizar-episodios`.
3. No repositório do GitHub, abra **Settings → Secrets and variables → Actions → New repository secret**. Salve a URL original como `VERCEL_DEPLOY_HOOK`. Cole-a só no campo do secret, nunca no código, em um PR, no chat ou no navegador para testar: abrir o link também pode disparar um deploy.
4. Aguarde a próxima execução automática e confira **Atualizar episódios** na aba **Actions** e o deploy correspondente na Vercel. Um disparo aceito não garante que o build terminou; confirme a lista no site quando o deploy estiver pronto.

O workflow roda apenas na branch padrão do GitHub, aceita somente o formato oficial de Deploy Hook da Vercel e não segue redirecionamentos. A URL funciona como uma credencial de deploy: se for exposta, revogue o hook na Vercel, gere outro e substitua o secret. Restrinja a escrita no repositório a pessoas de confiança.

Referências: [Deploy Hooks da Vercel](https://vercel.com/docs/deploy-hooks) e [secrets do GitHub Actions](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets).
