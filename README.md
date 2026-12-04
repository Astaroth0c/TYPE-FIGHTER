# ⌨️ TYPE FIGHTER

Jogo de digitação estilo arcade de luta. Digite as palavras para atacar a Sombra Ninja antes que o tempo acabe!

## ▶ Como jogar AGORA (sem merge, sem instalar nada)

**Opção 1 — arquivo único (funciona offline):**

1. Abra a aba **Files changed** do [Pull Request #1](https://github.com/Astaroth0c/TYPE-FIGHTER/pull/1)
2. Clique no arquivo **`demo.html`** e depois no botão **⤓ Download** (canto superior direito do visualizador)
3. Dê dois cliques no arquivo baixado — ele abre no navegador com todas as imagens embutidas

Link direto para download: [demo.html (raw)](https://raw.githubusercontent.com/Astaroth0c/TYPE-FIGHTER/vibe/sprites-arcade-visual-a62f3e/demo.html)

**Opção 2 — link jogável permanente (GitHub Pages, só precisa ativar 1 vez):**

1. No repositório: **Settings → Pages** (menu lateral)
2. Em **Build and deployment → Source**, escolha **Deploy from a branch**
3. Em **Branch**, selecione `vibe/sprites-arcade-visual-a62f3e` + pasta `/ (root)` e clique em **Save**
4. Em ~1 minuto o jogo fica disponível em `https://astaroth0c.github.io/TYPE-FIGHTER/` — e cada push novo nesse branch atualiza o jogo automaticamente, sem precisar de merge

## 🎮 Controles

- Digite a palavra mostrada na arena para atacar
- Combo a cada 5 acertos libera o **golpe especial de fogo**
- Erros dão espaço para a Shadow contra-atacar com sua bola de fogo

## 📁 Estrutura

- `index.html` — o jogo completo
- `demo.html` — versão single-file (assets em base64) para testar sem servidor
- `assets/` — sprites, arenas, retratos, logo, efeitos
