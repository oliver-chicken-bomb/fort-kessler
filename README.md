# Fort Kessler 🧟 Design Decisions & Iteration

Fort Kessler is a first-person zombie shooter set on a military base that went silent after an outbreak. You parachute in at night, fight through five areas, kill the boss at the end of each one and try to get out alive.

Fort Kessler started as a prompt. I asked for a prompt for a zombie shooter with waves, upgrades, a lobby and new guns, and I asked Claude to ask me questions every time I sent a message. Most of the game came out of my answers to those questions.

---

## 🪖 It started with a list of answers

The first questions asked what kind of game I wanted. I kept my answers short.

> Military base, as dark and realistic as possible, blood splatter and dismemberment.

> Solo only. Radio messages and notes scattered around the base explaining how the outbreak started. No Easter egg.

Claude asked about the flashlight, and I said it should stay on forever.

I also picked three difficulties: **Recruit**, **Veteran** and **Hardcore**. Hardcore has no HUD and no health regeneration, so you play without an ammo counter or a health bar and keep track in your head.

Then I asked for the game to open with a cutscene of you jumping out of a helicopter into the base. I didn't know yet that a helicopter would also end the game.

---

## 🪙 Coins should be hard to get

In the first version, I earned coins too fast. I wanted each coin to mean something, so I changed the rules.

> Make it so you get coins much harder. You only gain coins for beating areas. But still reward coins for advancing to a new area, a one-time reward for the first time you reach it.

| Area | Coins for clearing it | One-time bonus for reaching it |
| --- | ---: | ---: |
| Barracks | 20 | — |
| Courtyard | 35 | 30 |
| Motor Pool | 50 | 50 |
| Command Center | 70 | 70 |
| Underground Lab | 120 | 100 |

I also sent you straight back to the lobby when you die. Then I added a Shop where you spend your coins on guns, so you can start the next run with something better than a pistol.

I knew how I wanted the Shop to look: a picture of each gun, the name at the bottom, the price on the right and your coins in the top right corner next to a coin logo.

Now a death ends your run, and you keep only the coins you earned before it.

---

## 🔫 Only one gun gets to one-shot

Once I could buy better guns, the better guns started deleting everything. I made a rule.

> Make it so no guns except for the best one can one-shot.

The best gun is the XR-7 Prototype, a laser rifle that costs 400 coins. The other guns do at most about half a zombie's health in one shot, no matter how strong they are.

I also kept the kick at the same strength whatever gun you carry, and I removed the gun crates. You have to buy a better starting gun with coins you earned.

Later I gave every gun infinite ammo, which sounds like it goes the other way. **You still have to reload, but you never run out.** With infinite ammo, the Max Ammo power-up had no job left, so I took it out. I took out the nuke too.

---

## ⚖️ Bosses take the same damage, except from the laser

I noticed the guns did less damage to bosses than to normal zombies. I didn't like that. If my shotgun does a certain amount of damage to a zombie, it should do that same amount to the boss.

> Make it so whatever damage it does to the basic enemy is what it does to everyone else.

Bosses still have way more health, so you need more shots to bring one down.

Later I made one exception. The XR-7 laser does a quarter of its damage to bosses.

| One XR-7 shot (body) | Damage |
| --- | ---: |
| Basic zombie | 120 |
| Colonel Graves | 30 |
| Sergeant Kane | 30 |
| Subject Zero | 30 |

The laser still wipes out zombies, but you can't use it to skip the boss fights.

---

## 🧟 I brought my own monsters

At first I had zombies made out of simple shapes. I wanted them to look real, so I started bringing in my own 3D models. First came the map, then Subject 17 for the normal zombies, then the bosses: Kane, Subject Zero, Graves, the Mechanic, the Alpha and the hounds.

Next I had to decide how each one attacks. I asked for the zombies to swing their arms and **alternate arms** when they attack. At a window, they rip the boards off with both arms and hop over the ledge to get in.

For the bosses I said:

> Take as long as you need and make them as smooth, realistic and detailed as possible.

Later I asked if the special zombies looked realistic. Their gas masks were boxes. I gave them real gear: a rubber gas mask with lenses and a filter on the side, a vest full of dynamite with wires running to a detonator, and armor plates with pouches and a helmet with a face shield.

I also swapped in my own gun models, and I replaced the blocky rectangle arms with gloved hands that hold the gun. You see a real leg in a combat boot when you kick.

The boot gets bloodier with each zombie you kick. It starts clean at the beginning of a match, so by the end of a long run you can tell how many zombies you've been kicking.

---

## 🦵 Shoot the legs, and it crawls

I wanted the gore to change how the fight works.

- Shoot one leg off and the zombie slows down and hops.
- Shoot both legs off and it falls and crawls.
- Shoot an arm and it falls off.
- Shoot the head and it explodes.

Then I thought about places a crawling zombie could go that a standing one can't.

> If they're crawling on the ground, they can crawl under things, like the tail of a helicopter or a table.

Later I added bunk beds to that list.

Shooting the legs now comes with a tradeoff. A crawler moves slower, but it can come at you from under the beds while you're looking the other way.

---

## 🧱 No invisible walls

The helicopter in the courtyard had a huge invisible box around it. You'd stop walking way before you touched it.

> Make it so there's no invisible barrier around the helicopter or any obstacles. It's just if you run into it, you stop. Also make it so you can jump over obstacles.

Now each part of the helicopter blocks you only where it sits. You can walk under the rotor blades, jump onto a table and jump over sandbags.

The watchtower in the courtyard had the opposite problem. You could walk right through its legs and ladder. I made those solid too, but I didn't want you climbing up there and camping on top. You can't phase through it, and you can't climb it either.

The zombies used to get stuck on obstacles, so I asked for them to walk around.

---

## 🛏️ The pillows were still floating

The bunk beds took more back-and-forth than anything else in the game.

I wanted bosses to smash through small stuff instead of walking around it, with the pieces flying everywhere. Then I noticed that when a boss smashed a bunk bed, anything on top of it stayed in the air.

> Anything left that would be floating would fall. But not like a sturdy pole that is left standing.

Papers should glide down. Pillows should drop. A post still standing on the floor should stay up.

Then I realized the boss broke only the parts of the bed it touched. A boss running into a bed should knock the whole thing down.

> Make sure that the boss still knocks down all of the bed mattress and bed frame. But if a pillow were left, it would just fall to the ground and not fly away.

I tested it with Kane, and the pillows still floated. The game remembered where everything used to be. When both bunks broke, the top pillow could land on the spot where the bottom pillow *had been* before it fell. Once Claude fixed that, I added a little squish so the pillows flatten when they hit the floor and puff back up.

During that testing I also caught Kane charging into beds when I stood far away. I made a rule for that too. **Kane charges straight at you.** If a bed is in the way, he goes through the bed.

---

## 🔍 "Don't change any code. Just scan it."

Bodies kept floating after I killed them. I asked for a fix, and they still floated.

The next time, I asked for a scan instead.

> Don't change any code, just scan it for the problem, because the bodies don't drop to the floor still.

The scan found the cause. If the shot that killed a zombie also blew off its last leg, the game treated the body as a crawler already lying on the ground. In fact it was a torso standing upright in the air with no legs under it. The grenade launcher did this all the time.

Once we knew the cause, the fix took one line.

The guns had a similar bug. After a few matches, each gun I held looked like the grenade launcher. It fired like the right gun but looked wrong. The game left the last match's gun in my hands and drew it on top of the new one.

---

## 🐺 The Courtyard gets its own way in

In most areas, zombies break the boards on the windows and climb through. I wanted the Courtyard to play differently.

> In the courtyard, the zombies and hounds get in by climbing over the wall, and the Alpha gets in by breaking a big hole in the wall.

The Alpha, the Courtyard boss, was already a giant hound. Now you hear it hit the other side of the wall three times while dust falls, and then the wall blows inward and it jumps through.

The hole stays for the rest of the match with rubble piled in it, and the rubble sits too high to jump, so you can't escape that way.

---

## 🌲 The base was floating in the air

During the helicopter cutscene, I noticed the base sat in empty space.

> Make it be a forest with tall pine trees, so the base isn't just floating on thin air.

Now a forest surrounds the base, with pine trees, a fence, a dirt road leading out and a sign at the gate. I ended up using that road for the ending.

---

## 🚁 The rescue that doesn't work

In the first version, the game ended with a helicopter landing in the courtyard. Then I changed it.

> When you beat the game, you climb up a ladder to the roof where there's a helicopter pad, and then a helicopter comes and saves you. But when you're flying away, a zombie soldier with an RPG shoots your helicopter and makes it crash into the forest.

I used my own helicopter model, the Ridge 407, and my own zombie soldier, the Revenant.

I watched the first version and wrote down what was wrong.

- The Revenant folded in half when he aimed, and the rocket slid out of the launcher before he fired. I wanted him to stand still and keep the rocket in the tube until he shot.
- The helicopter crashed right next to him, which makes no sense if he shot it from far away.
- Behind the crash, the forest ended at a gray wall.

Now he lets the helicopter fly right over him, then turns and shoots it in the tail as it flies away. It spins down and crashes over a hundred meters down the road, with trees all the way back to the horizon.

The screen fades to black and says **SIGNAL LOST**. Command keeps calling the radio.

> Reaper Two-One, do you copy?

---

## 🎮 Looking back

The game made me want to know what happens next.

You survive the base, kill Subject Zero and get on the helicopter. Then you end up in the middle of a forest with a hurt pilot, and the thing that shot you down is still out there.

I started planning a sequel called **Reaper Down**. You and the pilot are stuck at the crash site, and you follow a trail through the forest to five places to get the parts to fix the helicopter: fuel from an abandoned gas station, scrap metal from a factory, a tail rotor from a logging camp, a radio from a ranger station and a battery from a dam. The Revenant is the last boss.

I changed the coins, guns, gore, collision and pillows in Fort Kessler, but the ending was my biggest decision. I spent the whole game helping you escape the base, and then I had the Revenant shoot your helicopter down.
