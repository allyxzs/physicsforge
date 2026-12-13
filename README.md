# 🧲 PhysicsForge

![Versão](https://img.shields.io/badge/vers%C3%A3o-1.0.0-blue)
![Arquivo único](https://img.shields.io/badge/arquivo-%C3%BAnico-green)
![Dependências](https://img.shields.io/badge/depend%C3%AAncias-zero-brightgreen)
![Idioma](https://img.shields.io/badge/idioma-pt--BR-yellow)
![CI](https://github.com/allyxzs/physicsforge/actions/workflows/ci.yml/badge.svg)

**Editor e simulador de física 2D para jogos de plataforma**, direto no navegador: arquivo único, zero dependências, em pt-BR. Ajuste **gravidade, corrida, atrito, força do pulo, coyote time, buffer de pulo, altura variável, gravidade de queda, velocidade terminal, pulo duplo, dash e wall-jump** com sliders sincronizados, sinta o resultado na hora num **playground jogável** com a Lia, compare **medições teóricas × medidas na simulação** e exporte em **JSON, JavaScript e Markdown**.

👉 **Use agora:** https://allyxzs.github.io/physicsforge/

![Demonstração: a Lia no playground nas fases do pulo — no chão, subindo, perto do ápice e caindo — com o rastro da trajetória desenhado no cenário](assets/demo.gif)

## Capturas

![Playground jogável: a Lia perto do ápice do pulo com o rastro da trajetória, plataformas, moeda dourada, espinhos e a parede de wall-jump; ao lado, o HUD com velocidades, estado e FPS e o gráfico de velocidade vertical e altura](assets/print-playground.png)

![Parâmetros com sliders e números sincronizados (gravidade, gravidade de queda, velocidade terminal, corrida, acelerações, atrito) ao lado da tabela de medições teórico × medido: altura 144,4 px nos dois, ápice, tempo no ar, distância e terminal](assets/print-parametros.png)

![Gráfico ao vivo da velocidade vertical (verde-água) e da altura (âmbar) durante um pulo completo](assets/print-grafico.png)

## Como usar

1. **Comece pelo exemplo** — a página abre com **“Física de Aurel”**, um conjunto genérico de valores equilibrados (exemplo para brincar sem medo, **não é cânone** de nenhum jogo): gravidade 2000 px/s², pulo de 760 px/s que sobe **144,4 px (4,51 blocos de 32 px)**, coyote de 0,10 s, buffer de 0,12 s, pulo duplo, dash e wall-jump ligados.
2. **Jogue no playground** 🎮 — **setas ou WASD** movem, **Espaço ou Z** pula (soltar cedo corta o pulo), **Shift ou X** dá dash; no celular, os botões de toque fazem o mesmo. Tem plataformas, **parede alta** para wall-jump, **espinhos** que reiniciam a posição e uma **moeda** coletável. O HUD mostra velocidade X/Y, estado (**chão**, **ar**, **coyote**, **dash**), FPS, moedas e quedas; o gráfico desenha a **velocidade vertical** e a **altura** dos últimos ~4 s, e a trajetória fica como rastro no cenário.
3. **Ajuste os parâmetros** 🎚 — 15 sliders com número sincronizado + 3 liga/desliga (pulo duplo, dash, wall-jump), cada um com explicação. Tudo vale na hora no playground e nas medições, e fica salvo automaticamente no navegador.
4. **Confira as medições** 📏 — altura máxima (px e blocos), tempo até o ápice, tempo total no ar, distância horizontal correndo e velocidade terminal, **teórico por fórmulas × medido rodando a simulação determinística** (passo fixo de 1/240 s), lado a lado com a diferença e a tolerância declarada.
5. **Troque a sensação com presets** 🕹 — **Plataforma clássica**, **Flutuante**, **Pesado/preciso** (gravidade forte com coyote e buffer generosos) e **Lua**. Se você editou algo manualmente, a página **pede confirmação** antes de o preset descartar seus ajustes.
6. **Guarde conjuntos na biblioteca** 💾 — salve versões nomeadas neste navegador e recarregue quando quiser.
7. **Exporte e importe** ⬇ — **JSON do projeto** (para reimportar aqui), **JSON simples** de parâmetros, **código JavaScript** (constantes `PHYS` + passo de física comentado, pronto para adaptar ao seu jogo) e **tabela Markdown** com parâmetros e medições.

## Parâmetros explicados

Unidades: **px**, **px/s**, **px/s²** e **segundos**. Um bloco do cenário tem **32 px**.

| Parâmetro | O que faz |
|---|---|
| Gravidade | Aceleração que puxa para baixo. Alta = pulo curto e queda rápida; baixa = flutuante. |
| Gravidade de queda (multiplicador) | Multiplica a gravidade só caindo (`vy > 0`): subida flutuante, descida decidida. |
| Velocidade terminal | Teto da velocidade de queda — `vy` nunca passa dele. |
| Velocidade de corrida | Velocidade horizontal máxima sem dash. |
| Aceleração no chão / no ar | Quão rápido chega à velocidade de corrida no chão e quanto controle tem no ar. |
| Atrito | Desaceleração no chão sem apertar direção. Alto para na hora; 0 desliza para sempre. |
| Força do pulo | Velocidade vertical inicial. Altura teórica = `v²/(2g)`. |
| Coyote time | Janela após sair da borda em que o pulo ainda funciona. |
| Buffer de pulo | Apertar pular até esse tempo antes de pousar faz o pulo sair ao tocar o chão. |
| Altura variável (corte ao soltar) | Ao soltar o botão subindo, `vy` é multiplicado por esse valor uma vez. 1 = sem corte. |
| Pulo duplo + força | Um segundo pulo no ar, depois do primeiro pulo (não vale ao só cair da borda). |
| Dash + velocidade/duração/recarga | Impulso horizontal com a gravidade suspensa; distância ≈ velocidade × duração; a recarga conta depois que o dash termina. |
| Wall-jump | Pular encostado numa parede empurra para longe dela. |

## Medições: teórico × medido

O teórico usa as fórmulas clássicas (altura `v²/(2g)`, ápice `v/g`, queda com gravidade multiplicada e teto terminal, distância = velocidade de corrida × tempo no ar já correndo a toda). O medido roda a **mesma simulação do playground** em passo fixo de 1/240 s, pulo completo segurando o botão. Tolerância declarada: altura e distância dentro de **máx(4–6 px, 3%)**, tempos dentro de **0,03 s** e terminal exata — a diferença vem só da discretização do passo. No preset de Aurel: altura teórica **144,4 px** e medida **144,4 px**, ápice 0,380 s × 0,383 s, tempo no ar 0,681 s × 0,683 s, distância 217,9 px × 218,7 px, terminal 900 px/s exata.

## Limites honestos

- **Simulação simplificada AABB**: personagem é uma caixa (24×32 px) colidindo com plataformas retangulares, resolvida por eixo. **Sem rotação, sem corpos rígidos, sem empurrar objetos, sem plataformas móveis ou inclinadas.**
- Valores em **px/s** pensados para um bloco de 32 px; para outro tamanho de tile, escale os valores proporcionalmente.
- O pulo duplo só vale **depois do primeiro pulo** (cair da borda não libera o segundo pulo; o coyote cobre esse caso).
- Biblioteca e autosave vivem no **localStorage daquele navegador** (chave `physicsforge:v1`) — limpar os dados do site apaga os conjuntos salvos; exporte o JSON do projeto para guardar de verdade.
- “Física de Aurel” é um **exemplo genérico não-cânone**, só um ponto de partida equilibrado.
- O código JS exportado é um **passo de física de referência** comentado: as funções de colisão com o seu cenário (`colidirX`/`colidirY`) são suas.
