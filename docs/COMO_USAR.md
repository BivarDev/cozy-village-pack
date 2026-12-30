# Como usar o Cozy Village Pack

## 1. Qual arquivo usar

| Pasta | Use quando |
|---|---|
| `gltf/` | **Recomendado para jogos.** Um arquivo por asset, com rig e animações. Usa as texturas de `textures/`. |
| `fbx/` | Seu motor ou programa trabalha melhor com FBX. Mesmos assets, medidas e animações. |
| `glb/` | Você quer uma categoria inteira em um arquivo só, com as texturas dentro (sem animações). |
| `environments/` | Você quer um ambiente pronto em um arquivo só, com as texturas dentro. |
| `blend/` | Você quer editar no Blender ou arrastar os assets pelo Navegador de Assets. |
| `textures/` | Todas as texturas em PNG, as 4 estações e 3 céus de 360 graus. |

**Mantenha `gltf/`, `fbx/` e `textures/` lado a lado**, como vieram no pacote. Os arquivos procuram as texturas em `../../textures/`.

## 2. Padrões do pack

- **Escala:** 1 unidade = 1 metro. As portas têm cerca de 1,10 × 2,05 m.
- **Grade:** 2 m. Terreno, cercas, decks e paredes encaixam nela.
- **Origem:** centro da base do objeto. Nas ferramentas (`tool_`), a origem fica na empunhadura, com o cabo para cima, pronta para prender na mão do personagem.
- **Frente:** +Z em glTF e Godot, −Y no Blender.
- **Nomes:** `categoria_tipo_variação`, em inglês e minúsculas. Exemplo: `tree_oak_a`.

### Materiais

São 3 materiais para todos os objetos e 6 para o terreno.

| Material | Onde aparece | Tamanho da textura |
|---|---|---|
| `cozy_atlas` | Casas, móveis, comidas, ferramentas e tudo que é feito por pessoas | 4096 × 4096 |
| `cozy_nature` | Plantas e animais. É o material que muda com a estação | 4096 × 2048 |
| `cozy_fx` | Fogo, fumaça, vidro, jatos de água e espuma. É transparente | 2048 × 2048 |
| `terrain_grass`, `_dirt`, `_sand`, `_stone`, `_cliff`, `_water` | Terreno. A textura se repete a cada 2 m | 1024 × 1024 |

Cada material tem estes mapas:

| Final do nome | Conteúdo |
|---|---|
| (nenhum) | Cor |
| `_normal` | Relevo, no padrão OpenGL (Y+) |
| `_orm` | Vermelho = oclusão, verde = rugosidade, azul = metal |
| `_emission` | Brilho de fogo, janelas e lâmpadas (só `cozy_atlas` e `cozy_fx`) |

**A cor dos vértices faz parte do visual.** Ela multiplica a textura: escurece os cantos com uma sombra suave e pinta os tecidos (almofadas, cortinas, toldos, tapetes). Se os tecidos aparecerem todos bege, o seu material está ignorando essa cor. Veja como ligar na seção do seu motor.

## 3. Godot 4

**O caminho mais completo é usar a pasta `cozy_pack` do projeto de demonstração (`godot_demo`).** Ela já traz os assets, os materiais compartilhados, a água, o capim e a troca de estação:

1. Copie `godot_demo/cozy_pack` para a raiz do seu projeto, de modo que ela fique em `res://cozy_pack`.
2. Em *Configurações do Projeto → Globais*, adicione `res://cozy_pack/import/estacoes.gd` com o nome `Estacoes`.
3. Em *Configurações do Projeto → Importação*, coloque `res://cozy_pack/import/cozy_post_import.gd` como script de importação das cenas 3D. Ele liga os materiais compartilhados e cria a colisão dos ambientes.

| Recurso | Como usar |
|---|---|
| Trocar de estação | `Estacoes.aplicar("winter")`. Valores: `summer`, `autumn`, `winter`, `spring` |
| Capim vivo | Adicione um nó `CozyGrass` e aponte *Terreno* para o chão. Ele nasce só na grama, balança com o vento e foge de casas e caminhos |
| Terreno por texto | Adicione um nó `CozyTerrain` e desenhe o mapa com letras (seção 8) |
| Água | O material `terrain_water` faz reflexo, refração e espuma na beira. A colisão dela fica na camada de física 2 |
| Dia, tarde e noite | Veja `godot_demo/demo/cenario.gd`: ele monta céu, sol, neblina e as luzes de cada objeto |

**Só os modelos, sem scripts:** copie `gltf/` e `textures/` para o seu projeto. O Godot importa sozinho, com cores e animações.

As animações que terminam em `_loop` já entram em repetição e perdem o sufixo: `walk_loop` vira `walk`.

## 4. Unity

- **glTF:** instale o pacote *glTFast* (`com.unity.cloud.gltfast`) pelo Package Manager e copie `gltf/` e `textures/` para `Assets/`.
- **FBX:** copie `fbx/` e `textures/`. Cor, relevo e brilho já vêm ligados. O mapa `_orm` precisa ser ligado à mão.
- **Tecidos bege:** o material *URP/Lit* ignora a cor dos vértices. Crie um Shader Graph simples que multiplica *Base Map* por *Vertex Color*.
- Ligue as duas faces (*Render Face: Both*) em `cozy_atlas` e `cozy_nature`.
- Marque *Loop Time* nas animações que terminam em `_loop`.

## 5. Unreal Engine

- Importe os `.gltf` ou os `.fbx` com escala 1.
- Nos mapas `_normal`, ligue *Flip Green Channel*, porque o Unreal usa o padrão DirectX.
- Nos mapas `_orm`, desligue *sRGB*.
- **Tecidos bege:** no material, multiplique a textura de cor pelo nó *Vertex Color*.
- Ligue *Two Sided* em `cozy_atlas` e `cozy_nature`.
- Crie uma Material Instance com a textura de `cozy_nature` como parâmetro. Assim a troca de estação vira uma mudança só.

## 6. Blender

Abra `blend/cozy_village_pack.blend`. O arquivo tem 13 cenas, que você troca no seletor do canto superior direito:

| Cena | Conteúdo |
|---|---|
| `catalogo` | Todos os assets, separados por categoria |
| `village`, `island`, `forest_camp`, `house_interior` | Os quatro ambientes de dia |
| Os mesmos nomes com `_sunset` e `_night` | Fim de tarde e noite, com as luzes acesas |

Cada cena já vem com câmera, luz e céu. Aperte `0` no teclado numérico para olhar pela câmera e `F12` para gerar a imagem.

Para arrastar os assets para os seus projetos, com miniaturas:

1. Abra *Edit → Preferences → File Paths → Asset Libraries* e clique em *+*.
2. Escolha a pasta `blend` do pacote.
3. Abra o *Asset Browser*. As categorias aparecem em `Cozy Village`.

Os assets com rig entram como coleção e os outros como objeto. Para mexer na rig depois de arrastar, desmarque *Instance* no painel que aparece no canto da tela.

As animações ficam em faixas NLA desligadas. Selecione o objeto `nome_rig`, abra o editor *Nonlinear Animation* e ligue a faixa que quiser ver.

Para mudar a estação, troque a imagem dos materiais `cozy_nature` e `terrain_grass`. As imagens das quatro estações já estão dentro do arquivo.

## 7. Estações do ano

Troque duas texturas e o cenário inteiro muda:

| Material | Verão | Primavera | Outono | Inverno |
|---|---|---|---|---|
| `cozy_nature` | `cozy_nature_summer` | `cozy_nature_spring` | `cozy_nature_autumn` | `cozy_nature_winter` |
| `terrain_grass` | `terrain_grass_summer` | `terrain_grass_spring` | `terrain_grass_autumn` | `terrain_grass_winter` |

As outras texturas continuam as mesmas nas quatro estações.

## 8. Kit de terreno

O terreno é montado com peças de 2 × 2 m. Pense em um papel quadriculado em que você pinta os **cantos** dos quadrados. A peça certa para cada quadrado depende dos seus 4 cantos:

| Cantos iguais | Peça |
|---|---|
| 4 do mesmo tipo | `ground_` |
| 2 vizinhos de cada tipo | `_edge` |
| 1 canto diferente, grama em 3 | `_corner_out` |
| 1 canto de grama, o outro tipo em 3 | `_corner_in` |
| Cantos opostos iguais | `_diagonal` |

Em `shore_`, a areia faz o papel da grama. Em `cliff_`, `_corner_out` tem 1 canto alto e `_corner_in` tem 3.

| Família | Encontro |
|---|---|
| `path_` | grama e terra |
| `plaza_` | grama e pedra |
| `beach_` | grama e areia |
| `bank_` | grama e água |
| `shore_` | areia e água |
| `cliff_` | degrau de 2 m (`cliff_edge` tem 3 desenhos, para o paredão não se repetir) |
| `waterfall_l`, `_mid`, `_r` | rio descendo um degrau |
| `river_mouth_l`, `_r` | rio chegando na praia |

Regras de encaixe:

- Entre dois tipos de caminho (terra e pedra, por exemplo) sempre passa um canto de grama. As exceções são areia com água e a foz do rio.
- Entre dois degraus deixe pelo menos uma peça inteira de distância.
- Caminhos terminam um canto antes do paredão. Cubra a ponta com `path_patch_oval` ou `path_patch_round`.
- Para áreas grandes e lisas, use as peças `_10m`.

**No Godot não precisa montar peça por peça:** adicione um nó `CozyTerrain` e desenhe o mapa em texto. Cada letra é um canto:

```
. grama   p terra   s pedra   b areia   w água
G P S W   as mesmas superfícies, um degrau acima
H Q X     grama, terra e água, dois degraus acima
```

O exemplo pronto está em `godot_demo/demo/terreno_por_texto.tscn`.

Em outros motores, peças giradas podem mostrar uma emenda leve na textura. Nos ambientes prontos e no material de terreno do Godot isso já está resolvido.

## 9. Peças que se ligam

- **Rampas e escadas** (`ramp_`, `stairs_`): mesma posição e rotação da peça `cliff_edge` que elas sobem. Têm 4 m de comprimento e 2 m de altura. Para o personagem subir sem travar, **use uma rampa lisa como colisão**, não os degraus.
- **Pontes** (`bridge_`): 4 m de comprimento, para rios de um canto de largura.
- **Decks** (`dock_`): peças de 2 m. A ponta livre de `dock_end` é a que tem a boia.
- **Cercas** (`fence_`): cada peça tem poste em uma ponta só, para as peças seguintes encaixarem. Feche a última com `fence_log_post` ou `fence_picket_post`.
- **Praça** (`plaza_round`): raio de 3,8 m, apoiada sobre um chão de terra.
- **Paredes** (`room_wall_`): 2 m de largura. O lado decorado é a frente. Para uma divisória, coloque duas paredes de costas, com 0,32 m entre as frentes.
- **Tetos** (`room_ceiling_`): peças de 2 m que fecham o cômodo por cima. Em jogos com câmera de cima, deixe sem teto.

## 10. Ambientes

| Arquivo | Conteúdo |
|---|---|
| `village`, `island`, `forest_camp`, `house_interior` | O ambiente completo, com a animação `ambient_loop` de 10 s (água, bichos, fogo, moinho) |
| `_base` | Só o terreno, as pontes e as escadas, ou o piso e as paredes. É o coringa para você decorar |
| `_backdrop` | As colinas e árvores do horizonte. Coloque na mesma posição do ambiente |

Dentro de cada ambiente, os objetos têm o nome do asset e um número: `village_tree_oak_a_03`. Assim fica fácil achar, trocar ou apagar.

## 11. Desempenho

- Poucos materiais: o motor consegue agrupar os desenhos.
- Os ambientes repetem as mesmas malhas, então a memória fica baixa mesmo com centenas de objetos.
- Os modelos são detalhados. Em cenas grandes, ligue os níveis de detalhe automáticos do seu motor. No Godot eles já são criados na importação.
- Na demo em Godot, a 1600 × 900 em uma placa RX 580, os ambientes externos rodam entre 74 e 94 quadros por segundo.
- Para ganhar velocidade no Godot: diminua *Tufos por m²* no `CozyGrass` ou coloque *Reflexo da cena* em 0 no material `terrain_water`.

## 12. Problemas comuns

| O que aparece | Como resolver |
|---|---|
| Modelo branco ou rosa | As texturas não foram encontradas. Deixe `textures/` ao lado de `gltf/` ou `fbx/`. |
| Tecidos todos bege | O material ignora a cor dos vértices. Veja a seção do seu motor. |
| Folhas e toldos somem de um lado | Ligue as duas faces em `cozy_atlas` e `cozy_nature`. |
| Fogo e fumaça com fundo sólido | Ligue a transparência no material `cozy_fx`. |
| Animação toca uma vez e para | Ligue a repetição nas animações que terminam em `_loop`. |
| Blocos pretos na tela no Godot | Em algumas placas AMD, MSAA 4x junto com SSAO causa isso. Use SMAA. |

## 13. O que foi testado

| Onde | O que foi conferido |
|---|---|
| **Godot 4.8** | Os 295 arquivos glTF, os 295 FBX e os 21 GLB importam com o mesmo tamanho, o mesmo número de triângulos, texturas e cores. As 82 animações funcionam em glTF e em FBX. |
| **Demo no Godot** | Um teste automático andou, nadou, subiu escadas, atravessou pontes, abriu objetos e entrou nas casas. As 106 verificações deram certo. |
| **Blender 5.2** | O arquivo `.blend` abre com as 13 cenas, as texturas e os 284 assets na biblioteca. |
| **Unity e Unreal** | Ainda não foram testados. As instruções seguem o padrão desses motores. Se algo não funcionar, avise. |
