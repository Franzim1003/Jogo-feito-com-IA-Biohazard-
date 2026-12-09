# BIOHAZARD: PROTOCOL 3D

Jogo de terror e sobrevivência (*survival horror*) em primeira pessoa, rodando 100% no navegador, com motor 3D em WebGL puro — sem engines ou bibliotecas externas. Inspirado nos jogos clássicos de Resident Evil do PS2.

## Enredo

Um surto viral tomou o complexo mansão-laboratório Setor 7. Você deve atravessar 5 setores interconectados — Saguão Principal, Hospital (Ala Médica), Arsenal, Corredor de Contenção e Laboratório Subterrâneo — gerenciando 8 slots de inventário, combinando ervas para cura e encadeando combos de pontuação no estilo *The Mercenaries*.

## Como rodar

Não precisa de instalação, build ou servidor: basta abrir `index.html` em qualquer navegador moderno (Chrome, Edge ou Firefox).

## Controles

| Tecla | Ação |
|---|---|
| `W A S D` | Mover |
| `Mouse` | Olhar / mirar lanterna |
| `Clique esquerdo` | Atirar / golpe de faca |
| `Clique direito` (segurar) | Focar mira (1s = crítico 3x) |
| `Shift` | Correr (consome fôlego) |
| `Espaço` | Soltar quando agarrado por zumbi |
| `Q` | Giro rápido 180° |
| `R` | Recarregar |
| `E` | Interagir (portas, itens, baús) |
| `1`–`4` | Trocar de arma |
| `Tab` / `I` | Inventário (8 slots) |
| `Esc` | Pausa |
| `M` | Mutar som |

## Estrutura do projeto

```
biohazard-protocol-3d/
├── README.md
└── index.html   # jogo inteiro: HTML, CSS e JS (WebGL) num único arquivo autocontido
```

O jogo é intencionalmente um único arquivo autocontido, sem dependências externas e sem passo de build — todas as texturas são geradas por código via Canvas 2D em tempo de execução (não há imagens externas).

## Status atual

**Já implementado**
- Motor 3D em WebGL (raycasting próprio) com lanterna dinâmica
- 5 fases, inventário, combinação de ervas, chaves, arquivos de lore
- Inimigos: Zumbi, Cão Mutante, Hunter e o chefe Proto-Tyrant
- HUD estilo PS2 (status/ECG, pontuação Mercenaries, combo)
- Zumbis e armas com texturas/sombreamento (substituindo os blocos de cor sólida originais)
- Baús de Loot (um na Fase 1 e um na Fase 2) com munição, erva ou bateria de lanterna

**Pendente**
- Câmera em terceira pessoa (estilo Resident Evil): exige reestruturar o motor para posicionar a câmera atrás do jogador e desenhar um modelo do personagem. Ainda não iniciado.
