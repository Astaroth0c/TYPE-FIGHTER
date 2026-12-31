# 🎨 CAMBIRA FIGHTERS — Especificação de Arte, Áudio e Personagens

Documento de referência para produzir os próximos assets. Seguindo estas medidas, o jogo
consome tudo automaticamente (sem mexer em código, só registrando o personagem na tabela `CHARS`).

---

## 1. Template padrão de personagem (obrigatório)

Todas as folhas de sprites seguem o **mesmo grid** do Robinho:

| Item | Valor |
|---|---|
| Célula (frame) | **300 × 224 px** |
| Grade | organizada por linhas (uma animação por linha) |
| Fundo | **transparente** (PNG-24, sem fundo branco/colorido) |
| Direção | personagem virado para a **direita** (o jogo espelha para a esquerda) |
| Pés | encostados na **base da célula** (margem máx. 2 px abaixo dos pés) |
| Centro horizontal | personagem centrado na célula (±10 px), mesmo em soco/chute (o braço pode invadir a célula vizinha **visualmente**, mas não o cadastro) |
| Altura do personagem em idle | **190–210 px** dentro da célula → fica com ~275 px na tela (38% da altura), igual para todos |
| Largura máx. do corpo em idle | até ~160 px |

> ⚠️ O sprite da Sombra usa células 180×150 — funciona, mas limita detalhe. Recomendo
> regenerá-la no grid 300×224 padrão em uma futura v2 (o jogo aceita qualquer célula via
> config, mas o padrão único facilita a proporção entre personagens).

### Escala de referência (o que o jogo faz hoje)

| Personagem | Altura do conteúdo | Escala aplicada | Altura na tela |
|---|---|---|---|
| Robinho | 199 px | 1.41 | ~277 px |
| Sombra Ninja | 143 px | 1.95 | ~277 px |

Regra: **todos os personagens devem ter a mesma altura visual (~277 px)**. Se o sprite
tiver 200 px de altura → escala 1.39; se tiver 140 px → escala 1.98. Basta me informar
a altura real do idle que eu calibro.

### Frames por personagem

**Mínimo para ficar jogável (v1):**

| Animação | Frames | Observação |
|---|---|---|
| idle | 2–4 | 1 frame funciona (o jogo adiciona respiração automática), mas 2–4 valorizam |
| andar (walk) | 2–4 | hoje todos "deslizam" no pose de idle |
| soco (punch) | 3–4 | 1º = preparação, 2º = impacto, 3º/4º = retorno |
| chute (kick) | 3–4 | idem |
| apanhar (hit) | 1–2 | reação ao dano |
| KO (derrota) | 2–3 | último frame = caído no chão (pode ser deitado, ~82 px de altura) |
| vitória (win) | 2–5 | loop comemorativo |
| especial | 4–5 | último frame solta o projétil |
| projétil | 3 | 3 frames de mesma dimensão, ex. 344×209 cada |

**Recomendado (v2, polimento):**

| Animação | Frames | Observação |
|---|---|---|
| agachar (crouch) | 1 | altura visual ~60% do idle; hoje agachar só reduz a hitbox |
| pulo (jump) | 1–2 | subida/descida |
| defender (guard) | 1 | pose de bloqueio com braços cruzados |
| entrada (intro) | 2 | antes do "LUTEM!" |

### Checklist por personagem (status atual)

**ROBINHO** — folha 1500×1344 (5×6, célula 300×224):
- ✅ idle (1 frame), soco (4), chute (4), especial (5), vitória (5), KO (3)
- ❌ falta: andar, agachar, pulo, apanhar (hit), defender, entrada
- ⚠️ idle tem 1 frame apenas — se as colunas 2–4 da linha do idle forem regeridas, o jogo passa a animar sozinho

**SOMBRA NINJA** — folha 1080×300 (6×2, célula 180×150):
- ✅ idle (2), soco (3), chute (3), especial (3), apanhar (1), KO (1), vitória (1), defender (1)
- ❌ falta: andar, agachar, pulo, KO em 2–3 frames, vitória em 2+ frames
- ⚠️ sem sprite de reação "hit" do próprio Robinho — hoje ele pisca branco e recua

**Retratos** (usados no HUD e na seleção): PNG **256×256**, rosto centralizado ocupando
~80% do quadro, fundo simples. Atuais: `portrait.png` (Robinho) e `portrait-enemy.png` (Sombra).

---

## 2. Barras de HP / dano e de especial (como criar)

### Como o jogo desenha hoje (canvas, sem PNG)

- **HP**: paralelogramo inclinado 440×22 px com gradiente (verde p/ jogador, vermelho p/ IA)
- **Rastro de dano**: camada branca que mostra o HP "recente" (`hpShow`) e desce suavemente até o HP real — isso é a "barra de dano" clássica de fighting game e já está implementada
- **Especial**: barra 317×9 px abaixo da de HP, enche ao acertar/apanhar; quando chega a 100%, **pisca com contorno branco** indicando que o especial está pronto

### Se quiser barra desenhada (PNG art) — dimensões exatas

| Arquivo | Dimensão | Conteúdo |
|---|---|---|
| `hud/hp-frame.png` | **460 × 26** | moldura/fundo da barra (furos transparentes onde entra o preenchimento) |
| `hud/hp-fill.png` | **440 × 22** | preenchimento horizontal cheio (o jogo corta a largura conforme o HP) |
| `hud/en-fill.png` | **320 × 11** | preenchimento da barra de especial |
| `hud/timer-frame.png` | **120 × 56** | moldura do cronômetro central (opcional) |

Regras de produção: preenchimento **da esquerda para a direita** (o jogo espelha para a IA);
cantos retos no lado que "escorre"; 2 px de folga entre moldura e preenchimento.

### Barra superior (topo da tela / HUD central)

Estrutura atual: retrato circular 54 px com anel colorido + nome (Orbitron 17 px) + barra de HP
+ barra de especial + PPM + cronômetro 40 px no centro + 2 pips de round por lado (círculos 14 px).
Para arte customizada, mandar um PNG único `hud/topbar.png` de **1280 × 120 px** com os espaços
dos retratos (círculos de 54 px em x=52 e x=1174) e do timer (centro) transparentes.

---

## 3. Efeitos visuais (combos e impacto)

| Efeito | Especificação | Status |
|---|---|---|
| Faísca de impacto | `impacto.png` 180×169 (1 frame, escala animada) → ideal: sequência de **3–5 frames de 256×256** | parcial |
| Número de combo | texto "×3" dourado flutuando sobre o oponente (fonte do jogo) — posso ativar | a ativar |
| Hitstop (congelamento) | pausa de 60–90 ms no frame do impacto | a ativar |
| Screen shake | 4–6 px por 120 ms em golpes fortes/KO | a ativar |
| Flash de KO | branco 80 ms + slow-motion 0.3 s | a ativar |
| Poeira de passos/pouso | 2–3 frames de 96×64, cinza translúcido | a criar |
| Rastro do projétil | 3 frames extras de rastro (344×209) | a criar |

---

## 4. Áudio (SFX e músicas)

### Formato
- **SFX**: `.ogg` ou `.mp3`, **mono**, 44.1 kHz, pico −6 dB, duração 0.08–0.6 s
- **Músicas**: `.ogg` (loop), **estéreo**, 44.1 kHz, pico −9 dB, 45–120 s com loop limpo (sem fade no final)

### Lista de SFX (nomes de arquivo)

| Arquivo | Descrição | Duração |
|---|---|---|
| `sfx/punch.wav`→ogg | soco acerta | 0.12 s |
| `sfx/kick.ogg` | chute acerta (mais grave) | 0.15 s |
| `sfx/hurt.ogg` | personagem apanhando (voz/grunt) | 0.2 s |
| `sfx/block.ogg` | bloqueio (metálico) | 0.1 s |
| `sfx/fire.ogg` | lança bola de fogo | 0.3 s |
| `sfx/fire-hit.ogg` | bola de fogo explode | 0.35 s |
| `sfx/jump.ogg` | pulo | 0.12 s |
| `sfx/land.ogg` | pouso | 0.1 s |
| `sfx/ko.ogg` | impacto de K.O. | 0.6 s |
| `sfx/round.ogg` | "ROUND X" gongo | 0.8 s |
| `sfx/fight.ogg` | "LUTEM!" | 0.5 s |
| `sfx/select-move.ogg` | navegação na seleção | 0.06 s |
| `sfx/select-ok.ogg` | confirmar personagem | 0.2 s |
| `sfx/energy-full.ogg` | barra de especial enche | 0.25 s |

### Músicas

| Arquivo | Uso | Loop |
|---|---|---|
| `music/menu.ogg` | menu + seleção | sim |
| `music/arena-1.ogg` … `arena-4.ogg` | uma por arena | sim |
| `music/victory.ogg` | vitória | não (stinger ~8 s) |
| `music/defeat.ogg` | derrota | não (stinger ~8 s) |

> Hoje o som é sintetizado no navegador (WebAudio beeps) — funciona em qualquer lugar e
> mantém o jogo leve. Assim que os arquivos forem enviados, troco os beeps pelos SFX
> reais mantendo o toggle "SOM: ON/OFF".

---

## 5. Tela de seleção (20 personagens)

**Já implementada** neste build:

- Grade **5 × 4 = 20 slots** (slot 190×132 px, folga de 10 px), fundo da arena escurecido
- Navegação: setas/WASD, **J/ENTER** confirma, **ESC** volta; no controle: D-pad + A
- Slot jogável: retrato circular 84 px com anel na cor do personagem + nome + "DISPONÍVEL"
- Slot reservado: "?" + "EM BREVE" (aguardando os sprites do template acima)
- O lutador que você **não** escolher vira a IA (já testado: escolher a Sombra faz o Robinho ser controlado pelo CPU)

### Para adicionar um novo personagem à grade, envie:

1. **Folha de sprites** no template da seção 1 (mínimo v1)
2. **Retrato 256×256**
3. **Nome** (até 14 caracteres) e **cor temática** (hex)
4. Opcional: SFX de voz (2–3 grunts) e projétil próprio

Com isso eu registro na tabela `CHARS` e o personagem entra jogável na grade, no HUD
(retrato, nome, cor das barras/pips) e na IA.

---

## 6. Arenas

| Item | Especificação |
|---|---|
| Dimensão | **1264 × 848** (ou qualquer ~3:2; o jogo faz cover em 1280×720) |
| Conteúdo | cenário **sem personagens, sem teclado, sem texto de UI** |
| Chão | área plana nos ~11% inferiores (os pés dos lutadores ficam a 644/720 da altura) |
| Nomes | TEMPLO NEON, JARDIM SAGRADO, JARDIM NEON (aguardando arte limpa), PAGODE ORBITAL |

> ⚠️ `arena-1.jpg` atual é uma troca de paleta do Jardim Sagrado porque a original tinha o
> teclado queimado na imagem. Arte limpa substitui na hora.
