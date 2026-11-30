![ARS Espresso](https://github.com/ilbak/ars/blob/main/asset/2NUdKbg.png)
# ARS Espresso Tabletop
## v. 26.11
### [by Roberto "the Bak" Cananzi](https://www.ilbak.it)

---

The fast line. Only the three Attitudes for quick sessions and board games.

A roleplaying game is an activity in which each player portrays a character in a story for the sheer pleasure of roleplaying and crafting the best possible story together (the concept of *de interpretatio*: making choices driven by character portrayal rather than mere numerical game strategy). One player takes on the role of the **Magister**, author of the "plot" and referee of the game, guiding and narrating the unfolding story.

So that everything does not remain a mere flight of fancy, a game ruleset is used to define clear parameters and boundaries for in-game situations: each player thus becomes the keeper of their own rules and, above all, the keeper of the story.

**ARS** (*All-purpose Roleplaying System*) is dedicated to narrative play, deliberately light and accessible, favoring the players' enjoyment in creating more compelling and plausible stories. It is ideal for everyone—young and old alike—whether experienced in roleplaying games or not, and offers variants suited for both tabletop play and live-action events.

> **General Rounding Rule:** All fractional calculations are rounded **up**, with a **minimum of 1** where applicable (such as recovery through resting).

## Table of Contents

1. [The Character](#1-the-character)
2. [Attitudes and Tests (1d10)](#2-attitudes-and-tests-1d10)
3. [Equipment and Magic](#3-equipment-and-magic)
4. [Game Pace and Turns](#4-game-pace-and-turns)
5. [Quick Reference Table](#5-quick-reference-table)

## 1. The Character

Each player creates their character by distributing **10 Creation Points** among three **Attitudes** (minimum **1**, maximum **8**):

* **Corpus:** Physical strength, endurance, and melee attack.
* **Celeritas:** Speed, precision, tool use, and ranged attack.
* **Animus:** Knowledge, communication, perception, and magical arts.

> **Starting Tiers (optional for the Magister):** `5` Weak · `10` Normal · `15` Expert · `20` Heroic.

### Derived Values

* **Hit Points (Max HP):** $\text{Corpus} \times 2$. If HP drops below `0` (or is depleted according to the Magister's ruling), the character dies and exits the game.
* **Maximum Load:** Equal to the character's **Max HP** (maximum number of equipment items that can be carried).
* **Movement:** Equal to the **Celeritas** value (measured in **meters** per action).
* **Range:** Equal to $\text{Celeritas} \times 2$ (measured in **meters**).
* **Starting Deniers:** Equal to $\text{Animus} \times 1$.
* **Mana:** Equal to $\text{Animus} \times 3$ (total reserve of magical energy).

> **Example:** Rogar has **Corpus 5**, **Celeritas 3**, and **Animus 2**. He gets **10 Max HP**, maximum load **10**, Movement **3 meters**, Range **6 meters**, **2 starting deniers**, and **6 Mana**.

## 2. Attitudes and Tests (1d10)

When a character performs a risky or significant action (fighting, searching, using an item, casting a spell), they make an **Attitude test** by rolling **1d10**.

* **Success:** The roll is **equal to or lower than** the value of the Attitude used (including any bonuses from equipment or the action itself).
* **Positive Critical (`1`):** A roll of **1** is always an automatic success.
* **Negative Critical (`10`):** A roll of **10** is always a disastrous failure.
* **Margin of Success:** Upon success, the number of successes is given by:

$$
\text{Successes} = \text{Attitude Value (with bonuses)} - \text{1d10 Roll}
$$

### Applying Successes

* **Melee Combat:** Each success inflicts **1 point of damage** (subtracted first from the target's Armor and then from their HP).
* **Ranged Attacks:** Each meter beyond **Range** applies a **`-1` penalty** to the roll. Successes indicate the damage inflicted.
* **Search (Animus):** Successes indicate the radius in **meters** around the character within which clues, hidden details, or traps are detected.
* **Competitive Actions:** Between two characters directly opposing each other, the one who achieves more successes wins.
* **Cooperative Actions:** An assisting character may add **half of their successes** (or failures, rounded up) to those of the character performing the primary action.

## 3. Equipment and Magic

### Items, Bonuses, and Armor

* **Quick Value Rule:** Each item costs **1 denier** per **`+1` bonus** granted, **1 HP healed**, or **1 point of damage** inflicted (e.g., a sword that grants `+3` to attack with Corpus costs **3 deniers**). Starting deniers ($\text{Animus} \times 1$) can only buy basic items; more powerful or rare items are reserved for rewards, discoveries, or advanced merchants.
* **Attitude Bonuses:** Weapons and tools add a bonus to the associated Attitude **only** in actions related to their use. The total bonus gained from equipment **can never exceed** the base value of the boosted Attitude.
* **Equipment Actions:** **Drawing** or **sheathing** a weapon or tool costs **1 action**. Putting on, removing, or moving an item also requires **1 action**.
* **Armor:** Protections provide an **Armor** value (extra HP) that is depleted **before** the character's base HP.

### Quick Magic Rule

When a character uses a spell or magical art on the fly:

1. Declare how much **Mana** is spent (up to their current reserve) and roll **1d10** on **Animus** (with any applicable bonuses).
2. If the roll **succeeds**, the spell's effectiveness (damage, healing, bonus, duration in turns, or meters) equals **Successes achieved + Mana spent** (rounded up, minimum **1**).
3. If the roll **fails**, the spent Mana is still consumed and the spell fails to produce the desired effect (on a **critical `10`**, the Magister applies a negative consequence to the scene).

## 4. Game Pace and Turns

Turn order follows **Celeritas** from highest to lowest.

### Three Fixed Actions per Turn

Each character has **3 actions per turn** with fixed progressive penalties (cannot be saved for subsequent turns):

* **1st action:** `0` penalty
* **2nd action:** `-2` penalty
* **3rd action:** `-3` penalty

Moving (up to **Celeritas** meters) costs **1 action**; drawing or sheathing a weapon costs **1 action**.

### Resting

By sacrificing all **3 actions** of the turn, the character rests and recovers (rounded up, minimum **1** for each resource):

* **HP recovered:** $\text{Corpus} / 3$
* **Mana recovered:** $\text{Animus} / 3$

### End of the Game or Campaign

The adventure or session ends with the **death of the characters** or the **completion of the quest**.

## 5. Quick Reference Table

| Entry | Formula / Quick Rule |
| ----- | ----- |
| **Creation Points** | `10` base (`1–8` per Attitude: Corpus, Celeritas, Animus) |
| **Max HP / Max Load** | $\text{Corpus} \times 2$ / Equal to Max HP |
| **Movement / Range** | $\text{Celeritas}$ meters per action / $\text{Celeritas} \times 2$ meters |
| **Starting Deniers / Mana** | $\text{Animus} \times 1$ / $\text{Animus} \times 3$ |
| **Item Value** | `1` denier per `+1` bonus / `1` heal / `1` damage |
| **Test (1d10)** | $\le \text{Attitude + bonuses}$ (`1` = crit +, `10` = crit -) |
| **3 Turn Actions** | Fixed penalties: `0`, `-2`, `-3` (cannot be saved; order by Celeritas) |
| **Rest (3 actions)** | Recovers $\text{Corpus}/3$ HP and $\text{Animus}/3$ Mana (min. `1`, rounded up) |
| **Quick Magic** | Roll on Animus; effectiveness = $\text{Successes + Mana spent}$ |
