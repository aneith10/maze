# Labirinto

Jogo de labirinto para navegador, em um único arquivo HTML, sem dependências.

## Como jogar

- Clique no ponto **verde** para começar o nível.
- Mova o mouse pelo labirinto até o ponto **amarelo**.
- Se encostar em uma parede, você volta ao início e precisa clicar no ponto verde de novo.
- Cada nível concluído gera um labirinto novo, maior e mais difícil.
- Nível, tentativas (zeram ao passar de fase) e melhor nível aparecem no topo.

O labirinto é gerado aleatoriamente a cada nível (algoritmo de backtracking).

## Como rodar localmente

Basta abrir o arquivo `maze_game.html` no navegador.

## Como publicar

### Netlify Drop (mais rápido)

1. Acesse https://app.netlify.com/drop
2. Arraste o `maze_game.html` para a área indicada
3. Você recebe um link público na hora

### GitHub Pages

1. Crie um repositório no GitHub e envie o `maze_game.html`
2. Vá em **Settings → Pages**
3. Em **Source**, escolha "Deploy from a branch", branch `main`, pasta `/ (root)` e clique em **Save**
4. O jogo ficará em `https://SEU-USUARIO.github.io/SEU-REPO/maze_game.html`
