![ARS Espresso](https://github.com/ilbak/ars/blob/main/asset/2NUdKbg.png)
# ARS Espresso Tabletop
## v. 26.11
### [by Roberto "the Bak" Cananzi](https://www.ilbak.it)

---

The fast track. Just the three Attitudes for quick sessions and tabletop play.

A roleplaying game is an activity in which each player portrays a character in a story for the sheer pleasure of roleplaying and crafting the best possible story together (the concept of *de interpretatio*: making choices driven by character portrayal rather than mere numerical game strategy).
One player takes on the role of the **Magister**, author of the "plot" and referee of the game, guiding and narrating the unfolding story.

So that everything does not become a mere flight of fancy, a game ruleset is used to define clear parameters and boundaries for in-game situations: each player thus becomes the keeper of their own rules and, above all, the keeper of the story.

**ARS** (*All-purpose Roleplaying System*) is dedicated to narrative play, light and accessible, favoring the players' enjoyment in creating more compelling and plausible stories. It is ideal for everyone—young and old alike—whether experienced in roleplaying games or not, and offers variants suited for both tabletop play and live-action events.

> **Preparing the Experience:** Decide together with the Magister what kind of adventure you want to play, in which setting (fantasy, steampunk, cyberpunk?), and what kind of mood you enjoy (zany, ironic, epic?) to help them prepare the story.
> **General Rounding Rule:** All fractional calculations are rounded **up**, with a **minimum of 1** where applicable (such as recovery through resting).

## Table of Contents

1. [The Character](#1-the-character)
2. [Attitudes and Tests (1d10)](#2-attitudes-and-tests-1d10)
3. [Equipment and Magic](#3-equipment-and-magic)
4. [Game Pace and Turns](#4-game-pace-and-turns)
5. [Quick Reference Table](#5-quick-reference-table)

## 1. The Character

Each player creates their character by distributing **10 Creation Points** among three **Attitudes** (minimum **1**, maximum **8**):

- **Corpus:** Physical strength, endurance, and melee attack.
- **Celeritas:** Speed, precision, tool use, and ranged attack.
- **Animus:** Knowledge, communication, perception, and magical arts.

> **Starting Tiers (at the Magister's discretion):** `5` Weak · `10` Normal · `15` Expert · `20` Heroic.

### Derived Values

- **Hit Points (Max HP):** $\text{Corpus} \times 2$. If HP drops below `0` (or is depleted according to the Magister's ruling), the character dies and exits the game.
- **Maximum Load:** Equal to the character's **Max HP** (maximum number of equipment items that can be carried).
- **Movement:** Equal to the **Celeritas** value (measured in **meters** per action).
- **Range:** Equal to $\text{Celeritas} \times 2$ (measured in **meters**).
- **Starting Deniers:** Equal to $\text{Animus} \times 1$.
- **Mana:** Equal to $\text{Animus} \times 3$ (total reserve of magical energy).

> **Example:** Luca creates his character: *"Rogar is a warrior who lives by his wits and travels the world."* He notes on his sheet: **Corpus 5**, **Celeritas 3**, and **Animus 2**. He therefore gets **10 Max HP**, maximum load **10**, Movement **3 meters**, Range **6 meters**, **2 starting deniers**, and **6 Mana**.

## 2. Attitudes and Tests (1d10)

When a character performs a risky or significant action (fighting, searching, using an item, casting a spell), they make an **Attitude test** by rolling **the 10-sided die**.

- **Success:** The roll is **equal to or lower than** the value of the Attitude used (including any bonuses from equipment or the action itself).
- **Positive Critical (`1`):** A roll of **1** is always an automatic success.
- **Negative Critical (`10`):** A roll of **10** is always a disastrous failure.
- **Margin of Success:** Upon success, the number of successes is given by:

$$
\text{Successes} = \text{Attitude Value (with bonuses)} - \text{1d10 Roll}
$$

> **Difficulty Levels (at the Magister's discretion):** The Magister may optionally apply difficulty levels as bonuses or penalties to the test to reflect particularly favorable or unfavorable conditions for completing the action (`1` Weak · `3` Moderate · `5` Notable · `10` Complex). Using them is not required since the ruleset is already self-balanced, but they offer the Magister greater flexibility and customization.

### Applying Successes

- **Melee Combat:** Each success inflicts **1 point of damage** (subtracted first from the target's Armor and then from their HP).
- **Ranged Attacks:** Each meter beyond **Range** applies a **`-1` penalty** to the roll. Successes indicate the damage inflicted.
- **Search (Animus):** Successes indicate the radius in **meters** around the character within which clues, hidden details, or traps are detected.
- **Competitive Actions:** Between two characters directly opposing each other, the one who achieves more successes wins.
- **Cooperative Actions:** An assisting character may add **half of their successes** (or failures, rounded up) to those of the character performing the primary action.

> **Example:** Rogar uses his **Animus 2** Attitude to search around him. Luca rolls the die and gets `1`. Since `1` is lower than `2` (the value used), the action succeeds with **1 success** ($2 - 1 = 1$). Rogar thus detects clues, secrets, or traps within **1 meter** around himself.

## 3. Equipment and Magic

### Items, Bonuses, and Armor

- **Basic Value Rule:** Each item costs **1 denier** per **`+1` bonus** granted, **1 HP healed**, or **1 point of damage** inflicted (e.g., a sword that grants `+3` to attack with Corpus costs **3 deniers**). Starting deniers ($\text{Animus} \times 1$) can only buy basic items; more powerful or rare items are reserved for rewards, discoveries, or advanced merchants.
- **Attitude Bonuses:** Weapons and tools add a bonus to the associated Attitude **only** in actions related to their use. The total bonus gained from equipment **can never exceed** the base value of the boosted Attitude.
- **Equipment Actions:** **Drawing** or **sheathing** a weapon or tool costs **1 action**. Putting on, removing, or moving an item also requires **1 action**.
- **Armor:** Protections provide an **Armor** value (extra HP) that is depleted **before** the character's base HP.

> **Example:** Rogar has a sword that grants **+2** to attack (worth 2 deniers). Having **5** in the **Corpus** Attitude, once equipped he will have a value of **7** in melee attack tests. He performs an attack test against an enemy with **Armor 3**: the die rolls `2`, yielding **5 successes** ($7 - 2 = 5$), of which **3** are subtracted from the armor and **2** from the opponent's HP.

### Basic Magic Rule

When a character uses a spell or magical art on the fly:

1. Declare how much **Mana** is spent (up to their current reserve) and roll **1d10** on **Animus** (with any applicable bonuses).
2. If the roll **succeeds**, the spell's effectiveness (damage, healing, bonus, duration in turns, or meters) equals **Successes achieved + Mana spent** (rounded up, minimum **1**).
3. If the roll **fails**, the spent Mana is still consumed and the spell fails to produce the desired effect (on a **critical `10`**, the Magister applies a negative consequence to the scene).

## 4. Game Pace and Turns

The action order flows starting from the character with the highest **Celeritas** in descending order, down to the character with the lowest **Celeritas**.
The turn begins and ends with the Magister introducing the scene and narrating the ensuing consequences of the declared actions. Each player declares the actions their character performs during their turn: any significant activity counts as an **action**, such as moving, drawing or sheathing a weapon, attacking, searching, using an item, or interacting with the environment.

### Three Fixed Actions per Turn

Each character has **3 actions per turn** with fixed progressive penalties (cannot be saved for subsequent turns):

- **1st action:** `0` penalty
- **2nd action:** `-2` penalty
- **3rd action:** `-3` penalty

Moving (up to **Celeritas** meters) costs **1 action**; drawing or sheathing a weapon costs **1 action**.

> **Example:** Rogar is in combat (with his sword already drawn) and decides to use all 3 of his actions to attack: he will make his first melee attack test with a value of **7** (Corpus `5` + `2` sword bonus), his second action with a value of **5** ($7 - 2$), and his third action with a value of **4** ($7 - 3$). Had his sword been sheathed, he would have spent his first action drawing it, then attacked on his second action (value `5`) and third action (value `4`).

### Resting

By sacrificing all **3 actions** of the turn, the character rests and recovers (rounded up, minimum **1** for each resource):

- **HP recovered:** $\text{Corpus} / 3$
- **Mana recovered:** $\text{Animus} / 3$

### End of the Game or Campaign

The adventure or session ends with the **death of the characters** or the **completion of the quest**.

## 5. Quick Reference Table

| Entry | Formula / Quick Rule |
| :--- | :--- |
| **Creation Points** | `10` base (`1–8` per Attitude: Corpus, Celeritas, Animus) |
| **Max HP / Max Load** | $\text{Corpus} \times 2$ / Equal to Max HP |
| **Movement / Range** | $\text{Celeritas}$ meters per action / $\text{Celeritas} \times 2$ meters |
| **Starting Deniers / Mana** | $\text{Animus} \times 1$ / $\text{Animus} \times 3$ |
| **Item Value** | `1` denier per `+1` bonus / `1` heal / `1` damage |
| **Test (1d10)** | $\le \text{Attitude + bonuses}$ (`1` = crit +, `10` = crit -) |
| **3 Turn Actions** | Fixed penalties: `0`, `-2`, `-3` (cannot be saved; order by Celeritas) |
| **Rest (3 actions)** | Recovers $\text{Corpus}/3$ HP and $\text{Animus}/3$ Mana (min. `1`, rounded up) |
| **Basic Magic** | Roll on Animus; effectiveness = $\text{Successes + Mana spent}$ |
