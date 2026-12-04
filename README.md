# 🥊 TYPE FIGHTER

Jogo de luta convencional estilo arcade: **Robinho vs Sombra Ninja**, melhor de 3 rounds, com barra de energia, contador PPM (golpes por minuto) e especial de fogo. Feito com Canvas 2D puro — sem bibliotecas, sem build.

## ▶ Como jogar AGORA (sem merge, sem instalar nada)

**Opção 1 — link jogável permanente (GitHub Pages):**

- `https://astaroth0c.github.io/TYPE-FIGHTER/` — cada push novo no branch atualiza o jogo automaticamente

**Opção 2 — arquivo único (funciona offline):**

1. Abra a aba **Files changed** do [Pull Request #1](https://github.com/Astaroth0c/TYPE-FIGHTER/pull/1)
2. Clique no arquivo **`demo.html`** e depois no botão **⤓ Download**
3. Dê dois cliques no arquivo baixado — abre no navegador com todas as imagens embutidas

Link direto para download: [demo.html (raw)](https://raw.githubusercontent.com/Astaroth0c/TYPE-FIGHTER/vibe/sprites-arcade-visual-a62f3e/demo.html)

## 🎮 Controles

| Ação | Teclado | Controle / Joystick |
|---|---|---|
| Mover | ← → ou A D | D-pad / analógico |
| Saltar | ↑ ou W | A / Cruz |
| Agachar (desvia da bola de fogo) | ↓ ou S | Analógico ↓ / D-pad ↓ |
| Defender | segurar para trás | LB / RB (R1 / L1) |
| Soco | J ou Z | X / Quadrado |
| Chute | K ou X | B / Círculo |
| Especial de fogo (barra cheia) | L ou C | Y / Triângulo |
| Pausar | ESC | — |
| Iniciar / Revanche | ENTER | Start / Options |

## 🎭 Seleção de lutadores

Tela de seleção com grade para **20 personagens** (5×4). Robinho e Sombra Ninja estão
jogáveis — o lutador que você não escolher vira a IA. Os demais slots ficam reservados
("EM BREVE") aguardando os sprites do template. Especificação completa para criar novos
personagens, barras, efeitos e áudio: **[docs/ESPECIFICACAO-ARTE.md](docs/ESPECIFICACAO-ARTE.md)**.

## 🥋 Regras

- Melhor de **3 rounds** de **60 segundos**; quem zerar o HP do oponente leva o round (ou quem tiver mais HP no tempo)
- **Energia** enche ao acertar e ao apanhar; com a barra cheia (pisca), solte o **especial de fogo**
- **Defender** (segurar para trás) reduz o dano a 20% (chip damage)
- **Agachar** faz a bola de fogo passar por cima
- IA da Sombra fica mais rápida e agressiva a cada round; a energia carrega entre rounds

## 📁 Estrutura

- `index.html` — o jogo completo (engine Canvas 2D, HUD, IA, gamepad)
- `demo.html` — versão single-file (assets em base64) para testar sem servidor
- `assets/` — sprites (Robinho, Sombra Ninja), arenas, retratos, logo, efeitos
