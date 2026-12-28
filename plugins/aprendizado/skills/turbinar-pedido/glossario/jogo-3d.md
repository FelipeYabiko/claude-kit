# Glossário: jogo e 3D

Peso: quanto custa para o computador (leve, médio, pesado). É uma estimativa: meça no projeto.
"A confirmar" quer dizer que a linha veio de conhecimento geral, ainda sem fonte conferida.
A fonte confirma o que o termo faz. "Bom para" e "evite quando" são avaliação, para ajustar com o uso.
Números são ponto de partida para ajustar, não regra.

## Luz e material

| Termo | O que muda na tela | Bom para | Evite quando | Peso | Fonte | Visto em |
|---|---|---|---|---|---|---|
| HDRI / environment map | Luz e reflexos vêm de um céu ou ambiente de verdade | Quase toda cena realista, principalmente com metal | Visual chapado ou cartoon | leve a médio | [Three.js Journey](https://threejs-journey.com/lessons/realistic-render) | 2026-12 |
| Roughness map | Partes foscas e partes brilhantes na mesma superfície | Asfalto, madeira, metal usado | Estilo sem material realista | leve | [Three.js](https://threejs.org/docs/pages/MeshStandardMaterial.html) | 2026-12 |
| Normal map | Relevo aparente (poros, arranhões) sem mudar a forma | Superfície vista de perto | O contorno precisa mudar: ele só altera a luz | leve | [Three.js](https://threejs.org/docs/pages/MeshStandardMaterial.html) | 2026-12 |
| Ambient occlusion | Escurece cantos e contatos; objetos param de "flutuar" | Interiores, objetos no chão | Já há sombra pintada na textura | leve (mapa) a médio (na tela) | [Three.js](https://threejs.org/docs/pages/MeshStandardMaterial.html) | 2026-12 |
| Soft shadows | Borda da sombra macia | Luz do dia, interiores | Sol a pino, estilo gráfico | médio | a confirmar | |
| Tone mapping (ACES) | Claros e escuros como em câmera, sem estourar | Cena com luz forte ou HDRI | A cor da marca precisa sair exata | leve | [Three.js Journey](https://threejs-journey.com/lessons/realistic-render) | 2026-12 |
| Volumetric light / fog | Raios de luz e ar com névoa | Floresta, galpão, noite com farol | Celular fraco, cena já poluída | pesado | [Unreal](https://dev.epicgames.com/documentation/en-us/unreal-engine/volumetric-fog-in-unreal-engine) | 2026-12 |
| Planar reflection | Espelho fiel num plano | Um piso polido ou água parada em destaque | Várias superfícies: desenha a cena duas vezes | pesado | [Unreal](https://dev.epicgames.com/documentation/en-us/unreal-engine/planar-reflections-in-unreal-engine) | 2026-12 |
| Screen space reflections | Reflexo mais barato, com falhas nas bordas da tela | Chão molhado, vários reflexos | O reflexo é o centro da cena | médio | [Unreal](https://dev.epicgames.com/documentation/en-us/unreal-engine/planar-reflections-in-unreal-engine) | 2026-12 |
| Subsurface scattering | A luz entra e espalha por dentro do material | Pele, cera, folha, mármore | Cena sem nada disso | médio a pesado | [Wikipedia](https://en.wikipedia.org/wiki/Subsurface_scattering) | 2026-12 |
| Motion blur | Rastro no que se move rápido | Corrida, câmera rápida | Jogo de mira ou leitura; ofereça botão para desligar | médio | a confirmar | |
| Depth of field | Fundo desfocado, olho vai para o assunto | Cena de história, menu, foto | Durante o jogo, quando o jogador precisa ver longe | médio | a confirmar | |
| Color grade / LUT | Uma paleta única para o jogo todo | Dar clima no fim do trabalho | A luz de base ainda está errada | leve | [StudioBinder](https://studiobinder.com/blog/color-grading-vs-color-correction-process) | 2026-12 |

**Three.js:** `PCFSoftShadowMap` foi removido e cai no tipo padrão, que ficou mais macio. Muitos
tutoriais ainda mandam usar. Fonte: Three.js Journey, visto em 2026-12.

## Mundo e terreno

| Termo | O que muda na tela | Bom para | Evite quando | Peso | Fonte | Visto em |
|---|---|---|---|---|---|---|
| Procedural noise (Perlin) | Variação natural sem desenhar à mão | Terreno, nuvem, sujeira | Lugar que precisa ser reconhecível | leve a médio | [Book of Shaders](https://thebookofshaders.com/13/) | 2026-12 |
| fBm (camadas de noise) | Detalhe grande e pequeno juntos | Montanha, pedra | Sozinho, para vales: fica igual em todo canto | médio | [Terreno](https://aparis69.github.io/LearnProceduralGeneration/terrain/procedural/noise_for_terrains) | 2026-12 |
| Domain warping | Entorta o noise; menos cara de repetição | Rocha, mármore, erosão | Ainda não acertou o fBm | médio | [Book of Shaders](https://thebookofshaders.com/13/) | 2026-12 |
| LOD (nível de detalhe) | Longe fica simples; o jogo ganha fluidez | Mundo aberto | Cena pequena | alivia | [Wikipedia](https://en.wikipedia.org/wiki/Level_of_detail_(computer_graphics)) | 2026-12 |
| Instancing | Milhares de cópias (grama, pedra) sem travar | Vegetação, multidão | Cada objeto é único | alivia | [Three.js](https://threejs.org/docs/pages/InstancedMesh.html) | 2026-12 |

## Sensação de jogar (game feel)

| Termo | O que muda para quem joga | Bom para | Evite quando | Peso | Fonte | Visto em |
|---|---|---|---|---|---|---|
| Hit stop | Pausa mínima no impacto (poucos quadros); o golpe pesa | Luta, colisão | Todo toque: cansa | leve | [Cursa](https://cursa.app/en/article/game-feel-how-to-make-your-game-controls-feedback-and-movement-instantly-satisfying) | 2026-12 |
| Screen shake | A câmera treme conforme a força | Explosão, batida | Constante; ofereça botão para desligar | leve | [Cursa](https://cursa.app/en/article/game-feel-how-to-make-your-game-controls-feedback-and-movement-instantly-satisfying) | 2026-12 |
| Squash and stretch | O objeto estica no pulo e amassa na queda | Personagem estilizado | Visual realista | leve | [Wikipedia](https://en.wikipedia.org/wiki/Squash_and_stretch) | 2026-12 |
| Coyote time | Ainda dá para pular logo depois da beirada | Plataforma | Jogo sem pulo | leve | [Kinda Technical](https://kindatechnical.com/game-development/input-buffering-coyote-time-and-game-feel.html) | 2026-12 |
| Input buffering | O botão apertado um pouco antes conta | Plataforma, luta | Jogo por turnos | leve | [Kinda Technical](https://kindatechnical.com/game-development/input-buffering-coyote-time-and-game-feel.html) | 2026-12 |

## Histórico do Felipe

| Data | Projeto | Termo | Resultado | Motivo |
|---|---|---|---|---|
