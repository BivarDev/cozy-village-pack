# Cozy Village: direção de arte e especificação

Primeira coleção do estúdio (Cozy Living / Cozy Village). Inspirada na *linguagem* dos jogos cozy, com Animal Crossing como principal influência. Todos os modelos e texturas são originais, criados do zero para este pack.

## A ideia

**Formas de brinquedo, materiais de verdade.** As silhuetas são redondas e acolhedoras, mas a madeira tem veio, a pedra tem poros, o tecido tem trama e a pena tem camada. É o visual de um jogo cozy de geração atual.

## O que aprendemos com as referências

| Observação | Como aplicamos |
|---|---|
| Formas curtas e arredondadas, com leitura clara de longe | Peças robustas, curvas lisas e quinas sempre arredondadas |
| Materiais que dá vontade de tocar | Mapas de relevo, rugosidade e metal em todos os objetos |
| Copas feitas de folhas sobrepostas, claras no topo e escuras embaixo | Folhas em geometria real, com sombra suave entre as camadas |
| Bichos simpáticos, mas com corpo de bicho | Patos com fileiras de penas, carpas com escamas, borboletas com nervuras nas asas |
| Água que convida a olhar | Transparente na beira, funda no meio, com reflexo, espuma e luz dançando no fundo |
| Pequenas histórias nos objetos | Livros, vasinhos, cestos e plaquinhas nos móveis e nas casas |

## O que não fazemos

- Não reproduzimos modelos, personagens, ícones, logotipos ou padrões de Animal Crossing.
- Não copiamos as casas das imagens de referência: elas orientam proporção e material, não o desenho.

## Movimento

As animações seguem o comportamento real. O pato anda balançando o corpo, abre as asas, bate rápido e vai desacelerando até fechar. Depois de nadar, sacode a cabeça para tirar a água, primeiro depressa e depois devagar. Tudo começa e termina em pose de repouso, para emendar uma ação na outra.

## Regras técnicas

- **Escala:** 1 unidade = 1 metro. Portas com cerca de 2 m, para servir a personagem chibi ou realista.
- **Grade:** 2 m. Terreno, cercas, caminhos e paredes encaixam nela.
- **Origem:** centro da base do objeto, apoiado em Z = 0 (Y = 0 no glTF).
- **Materiais:** `cozy_atlas` (feito por pessoas), `cozy_nature` (plantas e animais) e `cozy_fx` (fogo, vidro e água em movimento). O terreno usa materiais próprios que se repetem.
- **Estações:** `summer`, `spring`, `autumn` e `winter`. Trocar a textura das plantas e a da grama muda o pack inteiro.
- **Rigs:** malha com pesos por osso (skin), para funcionar em Godot, Unity e Unreal.
- **Formatos:** `.gltf` com textura compartilhada, `.fbx`, `.blend` e ambientes completos em `.glb`.

## Paleta

Madeiras mel e nogueira, creme quente nas paredes, telhados em terracota, azul-acinzentado e verde-sálvia, folhagem do verde-limão ao verde-azulado. As sombras puxam para ameixa e as luzes para creme, nunca para preto ou branco puros.

## Acabamento

- **Sombras de contato:** cada malha traz uma sombra suave na cor dos vértices, nos cantos e entre as folhas. Ela funciona em qualquer motor, mesmo sem efeitos de tela.
- **Fogo, janelas e lâmpadas:** cor mais escura no atlas e brilho no mapa de emissão. Assim a cor aparece de dia e de noite, sem estourar em branco.
- **Telhados:** sempre com telhas em geometria, porque a câmera dos jogos cozy olha de cima.
- **Costas dos objetos:** todas modeladas e pintadas. O jogador pode girar a câmera.
- **Terreno:** nenhuma peça termina em corte reto visível. Todo encontro entre dois pisos tem uma peça de transição.
