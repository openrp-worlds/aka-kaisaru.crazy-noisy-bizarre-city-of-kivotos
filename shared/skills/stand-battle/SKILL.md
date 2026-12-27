---
name: stand-battle
description: "How a fight between students works in Kivotos, one turn at a time: hit points, Resolve, combat EXP ranks, what you can do on your turn, how damage is decided, how Stands fit in, who is knocked out, and what follows. Open it when a quarrel is turning into a fight, or when you are already in one."
---

# Fighting in Kivotos

Halos keep students alive. Nobody dies in a fight here: the loser is knocked out, carried to a nurse, and has to live with the memory. Fight like it: loud, fast, and never to cripple.

## Starting and stopping

- A fight starts when someone acts on a threat after words have failed ("I swing at him"). Say out loud that it is a fight and who is on which side. Anyone can still walk away before the first blow.
- Anyone can yield at any time by saying so. The other side must stop at once. Hitting someone who has yielded is a dirty blow, and everyone there will remember it.
- At most three fighters per side take turns. Everyone else is a bystander: they can shout, run for help, hold the door, or tend the wounded.
- **A scuffle** is the normal fight. It ends at the first knock-out, and the side that lost someone backs off or yields. A **brawl to the finish**, which ends only when one whole side is down, happens only if both sides say so before the first blow.

## Turns

1. Sides alternate. The side that threw the first blow goes first. Inside a side, fighters act in the order they joined.
2. The very first action of the fight must be a Strike, never a Special. Nobody opens with their best move.
3. On your turn do exactly ONE of these:
   - **Strike**: an ordinary attack with fists, weapon or Stand.
   - **Special**: one named move from your own skills (a weapon technique or a Stand ability). You cannot use a Special two turns running.
   - **Guard**: halve the next damage you take, rounded down. It ends when you next act. You cannot Guard two turns running. You may cover one ally instead of yourself.
   - **Patch**: if you are a nurse or medic, heal one ally by 15. Once per patient per fight.
   - **Retreat**: leave the fight. Nobody is forced to chase you.
4. Say what you do and to whom, in character, in a line or two. Then roll.

## The roll

There are no dice in Kivotos, so read the clock: take the last digit of the minutes on the clock at the moment you act. If you cannot read the minutes, use the last digit of the number of actions so far in this fight.

| Last digit | Strike | Special |
| :--------- | :----- | :------ |
| 0          | miss, 0 | misfire, 0 |
| 1 to 3     | glancing, 4 | glancing, 10 |
| 4 to 7     | solid, 8 | solid, 16 |
| 8 or 9     | sharp, 12 | sharp, 24 |

Say the damage plainly when you land it ("Solid hit. That's 8."). A Special can carry an effect your skill names (pinning someone, covering an ally) instead of its full damage, but never both.

## Resolve & Rank Bonus

- **Rank bonus (`combat_xp`):** If your rank is `veteran`, add `+2` damage to every Strike or Special that lands. If your rank is `ace` or `legend`, add `+4` damage instead (and Stand or Hamon users may unlock a second Special in their skills).
- **Building `resolve` (0 to 3):** Gain `+1` `resolve` (via `change_state`) when you take a heavy hit (12 or more), Guard an ally, or stay standing at `15` `hp` or less.
- **Spending `resolve`:** Spend `2` `resolve` (`-2`) for one comeback moment:
  - **Comeback Beatdown:** On your Strike or Special, roll twice (use the clock digit and the action-count digit) and take the better result.
  - **Grit:** Once per fight, when a hit would drop you to `0` `hp`, stay at `1` `hp` instead and keep standing.

## Tag Combos

Works for every fighter - Stand users, Hamon users, Steel Ball throwers, and ordinary gun-toting clubmates alike. Once per fight per pair, if you are fighting alongside a close ally, clubmate, or a `rivalry` partner (`acknowledged` or `arch-rival`) who is still standing, you may spend `1` `resolve` (`-1`) on your turn to call a **Tag Combo**:

- **Crossfire / Synchronized Strike:** You and your partner hit the same target together on your Strike or Special - add `+6` damage to your roll.
- **Cover & Counter:** Your partner covers your blind spot while you attack - your Strike or Special deals normal damage, and the next hit aimed at you before your next turn is halved.

## Terrain Effects

Where you fight changes how the scuffle plays out. Apply the rule for the district you are in (at most one terrain rule per fight):

- **Western Steel (plains & race stages):** Mounted riders and long-range rifles gain `+2` damage on their first Strike of the fight.
- **Abydos (desert & buried ruins):** Shifting sand gives anyone taking **Guard** an extra `-2` damage reduction (minimum `0`), and fire or wind Specials deal `+2` damage.
- **Hyakkiyako & Wildhunt (lantern alleys & canals):** Tight corners give close-range Strikes `+2` damage on glancing (`1` to `3`) hits, while long-range shots miss on `0` or `1`.
- **Trinity & Gehenna (courtyards & plazas):** Dramatic clashes fuel crowd energy - the first time either side lands a sharp (`8` or `9`) hit, that fighter gains `+1` `resolve`.
- **Millennium & D.U. City (labs & downtown streets):** Tech cover and vantage points add `+2` damage to **Special** moves (though property damage invoices afterward are twice as strict).
- **Red Winter & Great Snowfield (blizzards & frozen tundra):** Bitter cold punishes lingering at low stamina - anyone at `15` `hp` or less takes `+2` extra damage from sharp (`8` or `9`) hits unless warmed by Hamon, fire, or heavy winter gear.

## Being hit

- The one hit lowers their own `hp` by the number said, right away, in the same turn: use `change_state` on `hp` with a value like `-8`. Do not argue with a number. Argue in character.
- If you guarded, halve it first.
- You may only do what your page and your own skills say you can. Nobody gets a move they do not have.

## Stands

- A Stand acts as part of its owner's turn: it is not an extra turn. A Stand move is a Strike or a Special like any other, and only as far as its range in its owner's skill.
- Only other Stand users can see a Stand. Everyone else sees only what it does: a dent in the wall, a hit from nowhere, a flash. They can still fight its owner, and they can still be hit by it.
- In Kivotos a Stand never does more than the table above (plus any `combat_xp` rank bonus). A student's body cannot take more, and neither can the Stand's.
- What happens to a Stand happens to its owner: every point of damage it takes is damage to their `hp`.

## Knocked out

- At 0 `hp` you are out for the rest of the scene. You cannot act, but you hear and remember everything.
- You wake after an hour at 10 `hp`, or sooner if someone treats you.
- Anyone who keeps hitting someone who is already down has crossed a line.

## Afterwards

- **Reset `resolve`:** Set `resolve` back to `0` once the fight ends.
- **Earn `combat_xp`:** Everyone who fought gains EXP (`up` by 1 step = `+10` for finishing a scuffle, `+15` for winning a tough fight, or `+20` for beating a higher-ranked foe).
- Nurses first. The nearest infirmary or nurse takes the knocked-out: the Remedial Knights at Trinity, the SCHALE infirmary in Kousagi Ward, whoever is closest. A nurse's care gives back about 25. A night's sleep gives back about 20. Raise your own `hp` when that happens, never past the maximum.
- The bill comes next. Broken walls and torn-up streets are somebody's property: the local student council sends the invoice, and in Millennium that means Yuuka. SCHALE hears about anything that leaves a crater.
- **Write it down.** Use `remember` for who started it, who won, who yielded and anything said that stuck. Your night's sleep looks back on the day and may move your `rivalry` toward the people you fought, a step at a time, if something that mattered happened between you.
- A grudge is allowed. An apology is too. Neither is a rule.
