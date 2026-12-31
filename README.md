# 🥊 CAMBIRA FIGHTERS

**Jogo de luta arcade estilo Street Fighter**, em HTML5/Canvas 2D, ambientado na cidade real de **Cambira – PR**. Roda 100% no navegador — sem instalação.

▶️ **Jogue agora:** https://astaroth0c.github.io/TYPE-FIGHTER/ (GitHub Pages)
📦 **Demo offline autocontida:** `demo.html` (todos os assets embutidos — funciona abrindo o arquivo direto)

---

## 🎮 Lutadores

| Lutador | Estilo | Especial |
|---|---|---|
| **ROBINHO** | Lutador completo (corre, anda, pula, agacha, defende, combo encadeável e dano animados) | Bola de fogo + **combo de 3 golpes** |
| **KADU** | Baixista brigão (jaqueta de couro) | **SONIC BASS BLAST** (onda sônica verde) |
| **SOMBRA NINJA** | Ninja ágil | Bola de fogo |

+ **17 slots reservados** na tela de seleção (grade 5×4, 20 vagas) para os próximos personagens — template em `docs/ESPECIFICACAO-ARTE.md`.

O lutador que você não escolher vira o oponente controlado pela IA — todos os personagens são jogáveis.

## 🕹️ Controles (teclado ou controle)

| Ação | Teclado | Controle (Gamepad API) |
|---|---|---|
| Mover | ← → ou A D | D-pad / analógico |
| Pular | ↑ ou W | A / Cruz |
| Agachar (desvia de projéteis) | ↓ ou S | Baixo no D-pad |
| Defender | segurar **para trás** | RB / LB / R1 / L1 |
| Soco | J ou Z | X / Quadrado |
| Chute | K ou X | B / Círculo |
| **Especial** (barra cheia) | L ou C | Y / Triângulo |
| Pausar | ESC | — |
| Confirmar / iniciar | ENTER | Start / Options |

## ⚔️ Mecânicas

- **Melhor de 3 rounds**, 60 segundos cada (quem tiver mais vida vence no tempo).
- **Barra de energia** por lutador: enche ao acertar e apanhar; com 100%, solte o especial.
- **Barra de vida** com "fantasma" branco de dano (o dano recente aparece antes de assentar).
- **PPM** — golpes por minuto ao vivo, como nos jogos de ritmo.
- **Defesa** reduz o dano a 20% (chip damage); **agachar** passa por baixo de projéteis.
- **Apresentação de entrada** no round 1 (Robinho faz sua entrada animada)
- **Combate com peso**: hitstop nos impactos, tremor de tela nos golpes fortes e contador de **COMBO ×N**
- **Corrida**: segure a direção do oponente para correr (mais rápido que andar)
- **Combo encadeável**: soco → soco rapidamente encadeia gancho e giro/chute (até 3 golpes)
- **Barra de GUARD**: defender gasta guarda; se zerar, **QUEBRA DE GUARDA!** (você fica aberto por um instante)
- **HUD arcade**: vida com cor por faixa (verde/amarelo/vermelho) e contador numérico, guarda, super segmentado e PPM por lutador
- **9 arenas reais de Cambira**: Calçadão (2), Igreja (2), Avenida (2), Portal e Posto do Carlinhos (rodizam a cada round).
- IA com dificuldade progressiva por round (bloqueia, recua, pula e usa especial).

## 🗂️ Estrutura

```
index.html    → jogo completo (engine Canvas 2D)
demo.html     → versão standalone (assets embutidos em base64)
assets/       → sprites, retratos, projéteis e arenas
docs/ESPECIFICACAO-ARTE.md → template/spec para criar novos personagens
Kadu_assets/, Robinho_Assets/, "Cambira Fighters/Cambira"/ → fontes originais (referência)
referencias/LEIA-ME-GUIA-DE-ASSETS.md → guia de produção de arte
```

## ➕ Como adicionar um novo lutador

1. Gere as folhas de sprites seguindo `docs/ESPECIFICACAO-ARTE.md` (idle, walk, punch, kick, jump, special, hit, ko, win — fundo verde/branco uniforme).
2. Monte a folha em grade com células de tamanho fixo, pés ancorados na base, virado para a direita.
3. Adicione a entrada em `CHARS` no `index.html` (id, nome, sheet, cor, hitbox, alcance e projétil próprio se houver).
4. Rode o jogo e teste na tela de seleção — o fallback de animações cuida do resto.

## 🛠️ Tech

- Canvas 2D, 1280×720, `requestAnimationFrame` com delta-time limitado.
- Entrada unificada teclado + gamepad (polling por frame com detecção de borda).
- Áudio sintetizado via Web Audio API (sem arquivos externos).
- Sem dependências — um único `index.html` + assets.

---
Feito com 💙 para Cambira – Paraná – Brasil 🇧🇷
