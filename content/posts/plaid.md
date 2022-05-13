+++
author = "Me"
title = "Plaid"
date = 2018-07-23
description = "A summary of a game submitted for the Adelaide game jam."
tags = [
    "Javascript",
    "Game",
    "Team"
]
categories = [
    "Projects",
    "Software",
    "Game"
]
series = ["Projects"]
aliases = ["migrate-from-jekyl"]
+++
{{< notice note >}}
This game can be played [here](https://wfosterhall.github.io/Plaid/).
{{< /notice >}}

{{< figure src="/images/plaid/home.png" caption="Plaid, the Game" >}}

Plaid was a game created by myself and [@reubenjamesbishop](https://github.com/reubenjamesbishop) over a week in 2018 for the Adelaide University Game-Jam.
In the game you play as a lumberjack trying to climb a beanstalk while navigating a maze.
This was a very fun project and won the Peoples Choice category.

{{< figure src="/images/plaid/level1.png" caption="Plaid Home" >}}

The beanstalk acts as the transport to the next level, where each level is randomly generated and increases in size slightly.

{{< figure src="/images/plaid/level2.png" caption="Plaid Level 1" >}}

At the start of game you have 15 action points, these can be used to cut trees and reach the beanstalk on the other side of the map.
At any point you can jump off the level, respawning at the bottom with a refilled action points bar.

The overall aim of the game is to reach the highest level with the limited number of action points and most money collected.

{{< figure src="/images/plaid/level3.png" caption="Plaid Level 3" >}}

The game features infinite procedurally generated levels and randomised clouds.
The game was programmed entirely in javascript, running on threeJS and models were created and textured in blender.

Some insight into our experience and planning for this project can be gained from some comments taken from the main js file.

```js
// refactor probably everything

//lots of variables here
```

The game and source code can be found below.

[Play Plaid](https://wfosterhall.github.io/Plaid/)

[Plaid Source](https://github.com/reubenjamesbishop/Plaid)

{{< figure src="/images/plaid/level21.png" caption="Plaid Level 21 (I changed the level number using the console, I doubt anyone could get this far)." >}}
