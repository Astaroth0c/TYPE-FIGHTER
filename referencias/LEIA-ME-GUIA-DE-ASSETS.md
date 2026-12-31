# CAMBIRA FIGHTERS — GUIA DE PRODUÇÃO DE ASSETS

Este documento orienta qualquer gerador de imagens, artista ou pessoa que produza artes para o jogo Cambira Fighters.

## 1. Objetivo
Transformar as fotografias e imagens de referência já existentes no repositório em personagens, animações, cenários e efeitos próprios de um jogo de luta arcade 2D.

**Não substituir as pessoas por lutadores genéricos.** Preservar a identidade reconhecível de cada pessoa, suas características físicas, cabelo, barba, roupa e acessórios importantes.

## 2. Referências existentes
- Consultar as pastas de referência já existentes antes de gerar qualquer arte.
- **Kadu:** usar obrigatoriamente as imagens de Kadu_assets/ como referência visual do personagem Kadu.
- Robinho: consultar Robinho_Assets/.
- Shadow: consultar Shadow assets/.
- Consultar também as imagens de cenários e demais referências existentes.
- Não presumir que uma imagem com nome aleatório representa uma pose específica. Abrir e analisar visualmente as referências antes de escolher quais usar.
- As imagens originais são fontes de referência: não sobrescrever, apagar, recortar destrutivamente nem substituir os arquivos enviados. Salvar artes derivadas em pastas próprias.

## 3. Identidade visual obrigatória
- Todas as artes devem pertencer ao mesmo universo visual: jogo de luta arcade 2D, acabamento profissional.
- Vista lateral de combate (side view), salvo quando a arte pedir retrato ou tela de apresentação.
- Contorno, iluminação, sombras e nível de detalhe consistentes.
- Rosto, cabelo, barba, roupas, calçados e acessórios consistentes com a referência.
- Proporções corporais coerentes entre todos os frames; paleta consistente por personagem.
- Não adicionar armas, tatuagens, músculos, acessórios ou características que não estejam nas referências ou no conceito aprovado.
- Não inserir texto, marca d'água, logotipo ou cenário dentro de sprites de personagem.
- Não misturar pixel art, anime, 3D realista e cartoon infantil entre personagens. Seguir a direção de arte já estabelecida no jogo.

## 4. Regra fundamental: animação não é pose única
**Nunca entregar apenas uma imagem estática quando o pedido for uma animação.** Cada movimento deve conter vários frames diferentes, mostrando a evolução temporal completa da ação. Poses quase iguais ou repetidas não contam como animação válida.

Cada sequência deve mostrar: pose inicial; preparação/antecipação; execução progressiva; ponto de maior extensão ou impacto; recuperação; posição final coerente para o próximo movimento. Os frames devem mudar de verdade a posição dos braços, pernas, tronco, cabeça e centro de gravidade conforme a ação.

## 5. Especificação dos spritesheets
- PNG com fundo transparente e canal alpha.
- Um personagem por spritesheet; um movimento por spritesheet.
- Quadros de dimensões idênticas e grade regular.
- Personagem inteiro em cada quadro, sem cortar mãos, pés ou cabeça.
- Escala constante e linha dos pés alinhada quando aplicável.
- Espaçamento uniforme; ordem da esquerda para a direita e de cima para baixo.
- Sem números, textos, setas, legendas, bordas ou divisórias desenhadas.
- Não incluir efeitos de impacto no sprite principal se eles puderem ser produzidos como FX separados.
- Se o gerador não conseguir criar sequência coerente em uma imagem, gerar cada frame individualmente com a mesma referência e enquadramento e montar o spritesheet depois. É preferível uma sequência correta montada posteriormente a um spritesheet com poses repetidas ou inconsistentes.

## 6. Lista de animações por personagem
### Movimentação
- idle/guarda; andar para frente; andar para trás; corrida; agachar; levantar; pulo vertical; pulo para frente; pulo para trás; aterrissagem.
### Socos
- soco fraco; soco médio; soco forte; soco baixo; soco alto; sequência de dois socos; sequência de três socos; uppercut; soco carregado.
### Chutes
- chute fraco; chute médio; chute forte; chute baixo; chute alto; chute frontal; chute lateral; chute giratório; chute voador; rasteira.
### Defesa e evasão
- bloqueio alto; bloqueio baixo; esquiva para frente; esquiva para trás; contra-ataque; recuperação após bloqueio.
### Dano e reações
- receber golpe leve; receber golpe forte; ser empurrado para trás; ser lançado para cima; atordoamento; queda; quique no chão; levantar após queda; nocaute.
### Especiais
- preparação/carregamento; execução; projétil ou efeito lançado; impacto; recuperação; super golpe completo.
### Apresentação
- entrada na arena; provocação; pose de vitória; pose de derrota; comemoração; retrato de seleção.
Nem todo personagem precisa ter os mesmos golpes. Movimentos e especiais devem refletir a personalidade e o conceito daquele lutador.

## 7. Quantidade de frames sugerida
| Animação | Frames sugeridos |
|---|---:|
| Idle | 6–8 |
| Caminhada | 6–8 |
| Corrida | 8 |
| Soco fraco | 4–5 |
| Soco médio | 5–7 |
| Soco forte | 7–9 |
| Chute fraco | 4–5 |
| Chute médio | 5–7 |
| Chute forte | 7–9 |
| Pulo | 8–10 |
| Queda | 5–8 |
| Especial | 10–16 |
| Vitória/derrota | 8–12 |

Os números são metas iniciais, não uma obrigação de repetir frames. A quantidade final deve ser definida pela fluidez da ação.

## 8. Efeitos visuais separados
Criar FX em arquivos próprios, preferencialmente PNG transparente: impacto pequeno/médio/forte; faíscas; rastros de soco e chute; poeira; fumaça; fogo; energia carregada; projéteis; explosões; flash de impacto; aura; efeito de super golpe. Os FX devem ser compatíveis com escala e direção dos personagens. Não usar efeitos para esconder frames ruins.

## 9. Cenários de Cambira
Usar as fotografias reais enviadas como referência dos locais. Recriar o lugar em arte de jogo, preservando elementos arquitetônicos e visuais que permitam reconhecê-lo.
- Possíveis cenários: praça; Avenida Brasil; igreja e entorno; ruas comerciais; fachadas de estabelecimentos; paisagens e estradas rurais; outros pontos de referência da cidade.
- Cenários horizontais, adequados à câmera lateral de luta, com área livre para os personagens e elementos de fundo organizados em planos.
- Não inventar monumentos ou brasões como identidade oficial do jogo. Símbolos municipais, se usados, devem aparecer apenas quando fizerem parte da referência real do local e forem apropriados à cena — nunca substituir o logotipo próprio de Cambira Fighters.

## 10. Nomeação dos arquivos
Usar nomes simples, sem espaços e sem acentos. Exemplo de organização:

```text
characters/
  kadu/
    portraits/
      kadu-select.png
      kadu-face.png
    animations/
      kadu-idle.png
      kadu-walk-forward.png
      kadu-walk-backward.png
      kadu-punch-light.png
      kadu-punch-medium.png
      kadu-punch-heavy.png
      kadu-kick-light.png
      kadu-kick-medium.png
      kadu-kick-heavy.png
      kadu-jump.png
      kadu-special-01.png
      kadu-hit-reaction.png
      kadu-knockdown.png
      kadu-victory.png
      kadu-defeat.png
```

Aplicar o mesmo padrão aos demais personagens, trocando o identificador.

## 11. Controle de qualidade
Reprovar e corrigir o asset se: o personagem não se parece com a referência; rosto, cabelo, barba ou roupa mudam entre frames; existem frames repetidos sem motivo; o movimento não mostra preparação, execução e recuperação; o personagem muda de tamanho sem intenção; partes do corpo são cortadas; o fundo não é transparente quando deveria; o spritesheet mistura movimentos; a grade ou ordem é ambígua; ou o estilo não combina com os demais lutadores.

## 12. Prompt-base para o gerador
> Crie um spritesheet de animação completo para Cambira Fighters, um jogo de luta arcade 2D. Use as imagens de referência fornecidas para preservar fielmente a identidade do personagem [PERSONAGEM]. Gere a animação [MOVIMENTO] com [QUANTIDADE] frames realmente diferentes, em sequência temporal contínua. Mostre preparação, execução, ponto máximo do movimento e recuperação. Não gere uma pose única, não repita quadros e não crie variações aleatórias do personagem. Preserve rigorosamente rosto, cabelo, barba, roupa, calçados, acessórios, proporções e paleta de cores em todos os frames. Vista lateral de luta, personagem inteiro visível, escala constante, pés alinhados, fundo transparente, PNG, grade uniforme, leitura da esquerda para a direita e de cima para baixo. Sem texto, números, molduras, divisórias, marca d'água ou elementos extras. O resultado deve ser utilizável como animação real em um jogo, não uma folha de conceitos.

## 13. Regra final
A prioridade é qualidade e consistência, não quantidade de imagens. Não considerar um movimento concluído até que os frames formem uma animação reconhecível e utilizável. Manter fotografias e imagens originais intactas e separar referências, artes geradas, spritesheets aprovados e assets já integrados ao jogo.