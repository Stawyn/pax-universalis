![Pax Universalis · Multiplayer strategy on Roblox](.github/readme/pax.svg)

**[Play Pax Universalis on Roblox ↗](https://www.roblox.com/games/85783232671414/Pax-Universalis)**

It’s **1444**. You lead a nation alongside other players. An alliance might buy you time to strengthen your economy, but your neighbors have plans of their own.

Pax Universalis is a multiplayer grand strategy game about diplomacy, the economy and the choices players make together. Its [original Roblox page](https://www.roblox.com/games/136936677436130/CHECK-DESC) passed **145,000 visits** before the game moved to its current listing.

## My work on the team

I work in **Luau** on unit movement and simulation performance. A useful way to understand the problem is to watch a unit change direction.

| Question | Engineering decision |
| :--- | :--- |
| Where is the unit? | The server tracks its position in the simulation. |
| Which way should it face? | I separated visual rotation from the position calculation so turning can happen on screen independently. |
| How much data does each player need? | I tested ways to reduce the simulation updates sent to each player. |

This repository is the public project page. The game source and Roblox Studio project remain private.

<details>
<summary><strong>Em português</strong></summary>

No **Pax Universalis**, você assume uma nação em 1444, negocia alianças com outros jogadores e administra a economia. A página original ultrapassou **145 mil visitas** antes da mudança de endereço.

Na equipe, trabalhei na movimentação das unidades em Luau. Separei a rotação visual do cálculo de posição no servidor e testei formas de reduzir os dados enviados para cada jogador. [Abrir a página atual do jogo](https://www.roblox.com/games/85783232671414/Pax-Universalis).

</details>

---

[João Victor Brandini](https://github.com/Stawyn) · [LinkedIn](https://www.linkedin.com/in/joaovictorbrandini/)
