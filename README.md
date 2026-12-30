# Placar do Pontinho

Placar para o jogo de baralho Pontinho, com as regras da casa: coringa 20, ás 15, K 13, Q 12, J 11 e as demais cartas valem o número.

É um site estático de duas páginas, o placar (`index.html`) e as regras (`regras/index.html`), sem build e sem servidor. As partidas ficam guardadas no navegador de cada aparelho (`localStorage`).

## Modo mesa

O cartão **Modo mesa**, na tela Inicial e no alto do Placar, mostra a partida em tela cheia para um tablet que todos na mesa veem, deitado ou em pé: uma faixa por jogador, todas as rodadas, quem deu as cartas e as batidas como cartas brancas. O botão **Gráfico** abre os pontos a cada rodada por cima. É só para ver; as rodadas continuam sendo lançadas no placar. Para usar o tablet com o lançamento em outro aparelho, ligue o placar ao vivo, entre no tablet com o código e abra o modo mesa.

## Publicar no GitHub Pages

O deploy é feito pelo workflow `.github/workflows/deploy.yml`, o mesmo do repositório `eduardoccz.github.io`: a cada push no branch `main`, o GitHub Actions publica o site.

Na primeira vez:

1. No repositório, abra Settings > Pages e, em Source, selecione **GitHub Actions**.
2. Em Custom domain, informe `pontinho.cazangi.com`.
3. No DNS do domínio, crie um registro CNAME com nome `pontinho` apontando para `eduardoccz.github.io`.
4. Quando o certificado estiver pronto, marque Enforce HTTPS.

## Arquivos

- `index.html`: o placar (estilos e código juntos).
- `regras/index.html`: as regras da casa, com exemplos em cartas, no endereço `/regras/`. O botão de imprimir gera a folha A4 frente e verso.
- `regras.html`: só redireciona o endereço antigo para `/regras/`.
- `logo.webp`: o emblema do Pontinho, usado nas duas páginas.
- `manifest.webmanifest`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`: ícones e dados para "Adicionar à tela inicial".
- `favicon.png`: ícone da aba do navegador.
- `og.jpg`: imagem que aparece quando o link é compartilhado.
- `icon.svg`: ícone antigo, que não é mais usado.
- `CNAME`: o domínio personalizado.
- `.nojekyll`: faz o GitHub Pages servir os arquivos como estão, caso o deploy seja feito por branch.
- `.github/workflows/deploy.yml`: deploy automático pelo GitHub Actions.
