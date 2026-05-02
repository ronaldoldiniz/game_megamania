# 🚀 MEGAMANIA — Space Shooter

Um jogo de tiro espacial (*shmup*) de tela fixa inspirado no clássico **Megamania** do Atari 2600.  
Desenvolvido em HTML5 puro com Canvas 2D e Web Audio API — sem dependências externas.

## 🎮 Como Jogar

Abra o arquivo `index.html` diretamente no navegador (não precisa de servidor).

### Controles

| Tecla | Ação |
|---|---|
| `←` / `→` ou `A` / `D` | Mover a nave |
| `Espaço` | Atirar |
| `Z` | Tiro automático (liga/desliga) |

### Objetivo

- Destrua **todas as ondas de inimigos** para avançar de nível
- A **barra de energia** diminui constantemente — esvaziou, perde uma vida
- Eliminar uma onda completa **reabastece a energia**
- A cada nível a velocidade dos inimigos aumenta

## 👾 Ondas de Inimigos

| Nível | Inimigo |
|---|---|
| 1 | 🍔 Hambúrgueres Voadores |
| 2 | 🍪 Bolachas / Biscoitos |
| 3 | 👔 Ferros de Passar |
| 4 | 🎀 Gravatas Borboleta |
| 5 | 💎 Diamantes |
| 6+ | Ciclo reinicia com velocidade maior |

## ✨ Características

- **Pixel Art 8-bit** — sprites desenhados em código, estilo CRT com scanlines
- **Efeitos Sonoros** — gerados por Web Audio API (laser, explosão, alerta de energia, jingle de nível)
- **Física com Delta Time** — velocidade uniforme independente do FPS do navegador
- **Partículas** — explosões com partículas coloridas por tipo de inimigo
- **Fundo estrelado** com paralaxe

## 🛠️ Tecnologias

- HTML5 Canvas 2D
- JavaScript (ES6+) — sem frameworks
- Web Audio API — áudio gerado proceduralmente
- CSS3

## 📁 Estrutura

```
game_megamania/
└── index.html   # Jogo completo em arquivo único
```

## 🕹️ Jogar Online

Acesse diretamente via GitHub Pages:  
👉 **https://ronaldoldiniz.github.io/game_megamania/**

---

*Inspirado no clássico Megamania (Activision, 1982) para Atari 2600.*
