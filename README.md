# Dragon Emperor IV: The Eternal War

Playable demo of Taiyo's fictional 1997 strategy RPG for the Taiyo Vision 32-bit system.

A miniature war-table kingdom drops into stereoscopic battles of 400 vs 400 sprite soldiers on a 144x80 battlefield, drawn as instanced sprite batches. View it in mono, red/cyan, side-by-side or cross-eye stereo on a desktop, or in WebXR on a Meta Quest (open the GitHub Pages link in the Quest Browser and press Enter VR).

New players get an nine-page **How to play** guide when they press Start, covering the war table, match-ups, orders, magic, duels, spoils and the view controls. Every page lists both keyboard and Quest 2 controls, with a controller diagram that lights up the buttons that page uses (the Quest list comes first when opened in the Quest browser). It can be skipped, the "Don't show this at start" choice is remembered, and it can be reopened from **How to play** on the title screen. It works on desktop and in VR.

## Tactical rules (the game since Build 127)

As of Build 127 Tactical is simply how the game plays: the title-screen toggle is gone and every battle and war uses these rules, single player and multiplayer alike. The classic rules are still in the code (Build 126 and the build-119 branch play them) but are no longer offered.

**Squads.** Each army is split into up to eight squads, each with its own **cohesion** (blue bar) and **morale** (green/gold/red bar), shown on a marker above it. The marker letter shows its state: `!` wavering, `X` routing, `>` charge at full speed, `~` re-forming, `H` hidden, `.` an order on its way.
- Cohesion falls with casualties, flank and rear blows, broken charges, spells and formation changes, and recovers out of contact (faster near the general). A disordered squad hits softer and takes more damage.
- Morale falls with losses, low cohesion, being surrounded and nearby routs, and recovers out of contact and near the general. Below 35 a squad **wavers** (slower, hits softer); held below 12 for 1.5 s it **routs** and runs, and every friendly squad nearby loses heart. A general close by halves that shock and can **rally** a routing squad once if he reaches it within a few seconds. Army morale is now the average of its squads.
- **Leadership:** a general steadies squads within about 11-15 units (more at higher level, less when wounded). A wounded or distant general also makes orders slower to arrive.

**Combat.**
- **Facing and flanks:** each squad faces its nearest enemy squad, and in melee it turns only slowly. Blows from the side do +25% (+40% against a Wedge, +15% against Spread, +10% against Knights) and from behind +50%, and both shred cohesion and morale. A Square has no flanks.
- **Frontage:** only the soldiers who can reach an enemy fight; a fourth attacker on the same man adds little (a third in a narrow pass). Outnumbering the enemy locally adds up to +35%.
- **Charges:** a squad on Charge builds momentum over distance (cavalry, knights and dragonriders up to full power over 12 units, others half as much over 20). The first impact hits much harder and staggers the target. Woods, bog and fords stop momentum building, halting wastes it, and a flank blow or a Thunder Lance bolt breaks it. A charge into the front of a Square breaks: the attackers lose cohesion and fall back for 4 s to recover, and the computer remembers not to try it again for a while. Cavalry wheel away after a few seconds of melee and charge again.
- **Formations:** Line fights at full frontage (+10%); Wedge hits harder when charging but its flanks are exposed; Square stops charges but is slow; Spread halves spell damage but suffers against concentrated attacks (+20-30%). Changing formation now takes about 3-7 s (less for a high-level general and steady troops), during which squads lose cohesion and take 15% more damage. You can't change again until it is done.
- **Match-ups are conditional:** spears only beat horse when they are steady and facing the charge; horse only rides down archers, mages and monks with momentum or from the flank; archers only beat infantry at range.
- **Troop behaviour:** archers suppress what they hit (slower, shakier) and step back from melee unless ordered to Charge; mages' bolts disorder; dragonriders frighten; knights resist disorder; ranged troops shooting downhill reach further and hit harder.
- **Spells:** every spell hit costs cohesion and morale. Starfall and Ash Rain do extra damage to packed formations; Ash Rain leaves burning ground for 6 s; Arrow Storm suppresses; Thunder Lance breaks charges; Dragon's Breath scatters squads from the flames; Eclipse doubles the enemy's order delay and halves how far the computer can see.
- **Concealment:** a squad standing still in woods with no enemy within 11 units hides (the enemy cannot see or target it). It is revealed when an enemy comes within 9 or when it attacks, and its first 3 s of attacks after an ambush hit 30% harder.
- The computer gets no hidden damage or mana bonus in Tactical mode; difficulty comes from how well it fights (see below). The armies tire after 75 s instead of 90.

**Orders.**
- Orders now take time to reach squads: about 0.2-2 s depending on the general's distance and health, and the squad's cohesion. Charge and Retreat commit a squad for 3 s.
- **Single squads:** on a flat screen press **Tab** (Shift+Tab back) to select a squad, or click on the squad itself; **0** or clicking it again returns to the whole army. Order keys then go to that squad only, and clicking the field sends it there (it holds on arrival). In VR, point at one of your squads and tap **A** to select it, tap A on the field to move it there, and the left trigger's orders go to it; tap A on the squad again to deselect.
- **Flank** now sends squads around the side of a real enemy squad, then into its side or rear.
- Warnings appear when a squad is wavering, surrounded, routing, rallying, or its charge breaks.

**Generals and duels.**
- Generals are picked **blind**: the computer chooses without seeing your choice, guessing from your last general and your strongest. The reveal banner names its personality.
- Each enemy general has a **personality** (Aggressive, Cautious, Defensive, Opportunistic or Balanced) that shapes its battle plan and its duel habits: an Aggressive one tends to go Strike, Strike, Power; a Defensive one Guard, Guard, Strike; a Cautious one alternates Guard and Strike; an Opportunistic one counters your last move.
- A duel only starts if the target general is thinly guarded (fewer than 10 of his soldiers within 7 units) or is seeking the duel himself; otherwise his bodyguard keeps the generals apart and a seeking general stops short. Each duel exchange moves both armies' morale a little; the winner's squads gain 20 morale and the loser's Berserk meter empties. **Leaders are never left alone:** in Tactical mode the rule applies to your leader too. Your leader will not march without another general, someone must stay with him in a castle, and he fights last in battle (send another general first). Computer rulers never join a blockade. A general who **starts** a duel and loses also costs his side's other companies 15% of their troops to desertion.

**Crystals and events.**
- Crystals show as a see-through ghost for 10 s before they can be taken, with a small pie timer over each that fills as it forms; when the pie is full the crystal turns solid and glows, and are claimed by holding the ground beside them: four or more soldiers within 2 units, outnumbering the enemy there 1.5 to 1, for 2.5 s. Soldiers channelling a crystal stop fighting. Their effects are smaller: fury and the Cyclone and Thundercloud last 5-6 s, Meteor Shower 3 s, and reinforcements are halved.
- Battle events are announced about 4 s ahead (birds burst from the woods, horns, a shadow overhead, distant thunder), and ambushes and sellsword bands are half as big.

**The computer commander** works at squad level: it sees only what is within sight of its squads (not hidden ones), throws a squad at any enemy squad whose side is exposed while it is fighting to the front, piles onto wavering, disordered or isolated squads, keeps cavalry from charging through woods and bog, on Knight and Warlord sets the army's order itself (heavy troops charge rather than wait to be charged, archers hold, foot charges unless outnumbered and forms Square against incoming horse), keeps a reserve behind the line (except an Aggressive general) and commits it to a flank once the lines lock or to plug a breaking squad, and adapts: if it keeps being flanked it holds its end squads, and if it keeps being charged it forms Square. On Squire it rethinks every 3 s and often misses chances; on Knight every 1.6 s; on Warlord every 0.8 s and rarely misses.

**War table.**
- Every road and castle has a battlefield type, written on the road, and battles there use it (unless you picked a battlefield), so you can choose where to fight.
- **Blockades:** select a marching army and press **Blockade** (Y in VR) before it arrives. It then camps outside an enemy castle instead of storming it. Each week the garrison loses 15% of its troops, some health and loyalty, and sometimes a level of fortification, while the besiegers lose 3%. A starved-out castle opens its gates. Press **Storm the castle** whenever you're ready. A blockading army carries a flashing BLOCKADE sign, and you get a warning when one camps outside your castle; attack it to break the blockade. A computer defender sallies out when it is stronger, and computer attackers blockade strong castles half the time and give up after four weeks: they storm if they are at least four-fifths as strong as the garrison, otherwise they go home.
- **Balance of power:** when one nation holds 45% or more of the claimed castles (at least 8), the other two stop attacking each other and gang up on it.
- **Succession:** capturing a ruler no longer ends a nation. The highest-level free general takes the crown; a quarter of the others ride off to rival nations, loyalty drops and half the treasury is lost. The captured ruler becomes an ordinary prisoner who can be ransomed. A computer nation with two castles or fewer formally surrenders instead, and a nation with no free generals falls. This applies to you too: losing Kaelen hands the crown to your best general.
- In a two-player war the third nation stays on the map under computer control.

**Skirmish** gains an **Army ratio** setting (1:1, 1:1.5, 1:2, 1:3) that shrinks your army, for testing whether tactics can beat numbers. After every Tactical battle the results list a **Tactics** line: flank and rear blows, charges that struck home, broke on a square or were disrupted, and routs and rallies on each side.

## Difficulty
Pick one on the title screen (left trigger in VR):
- **Squire:** enemy troops hit 22% softer, enemy magic recharges slowly, the rivals mostly fight each other, Duskmarch keeps a 10-week truce, your garrisons recover fast, and Kaelen is always rescued if captured.
- **Knight (default):** enemy troops hit 10% softer, the enemy counter-picks less often, the rivals target each other as well as you, Duskmarch keeps a 6-week truce, your generals level faster, and Kaelen's bodyguard rescues him if he's captured.
- **Warlord:** the original tuning. Both rivals hunt you first, and losing Kaelen ends the war.

**Ludicrous gore** (checkbox under the slider) ignores the slider: every death leaves big splatters and a fountain of droplets, and about one death in sixteen erupts in a huge blood explosion that paints the ground around it. **Blood** is set with the slider on the title screen (0 = off, remembered between visits). Every soldier who dies leaves a splatter on the ground where he fell, with a spray of droplets at higher settings; higher settings make splatters bigger and more frequent. Splatters stay for the whole battle (up to about 680 at once) and clear when the next battle begins.

## Factions and rosters

Every general belongs to one faction for good (Brannoch is always Aldmere blue, Hask always Ashen red, Corvin always Duskmarch purple), and each faction has its own general for every troop type:

| | Aldmere | Ashen Legion | Duskmarch |
|---|---|---|---|
| Ruler | **Kaelen** (Infantry) | **Vorgrath** (Cavalry + Wyrm) | **Ysolde** (Cavalry, Eclipse) |
| Infantry | (Kaelen) | Hask, Skarn | Corvin, Odric |
| Cavalry | Brannoch, Maelis | (Vorgrath) | (Ysolde) |
| Archers | Seren, Ivo | Mordrae, Veyra | Brisa |
| Knights | Aldric | Morvane the Iron | Sir Evander Gloam |
| Monks | Elowen | Ashpriest Vell | Mother Aveline |
| Mages | Oriel Brightquill | Zareth | Thessaly |
| Harpies | Wren Skyward | Shrike | Nyx |
| Dragonriders | Tamsin Gale | Kessa | Rook Nightwing |

Each campaign the three rulers always take the field, and the rest of each roster is drawn at random to fill the faction's castles (Aldmere 6, Ashen 6, Duskmarch 5), so every war has a different line-up. In New Game+, your surviving generals carry over and the enemy rosters are redrawn. Skirmish lets you pick from all of them. Wandering generals (Garrick, Lyra, Tor) still turn up through Search.

## Troop types

| Type | Strong against | Weak against | Notes |
|---|---|---|---|
| Infantry | Cavalry | Archers, Knights | Spears and shields |
| Cavalry | Archers, Mages, Monks | Infantry, Knights | Fastest on the ground |
| Archers | Infantry, Harpies, Dragonriders | Cavalry, Knights | Keep shooting flyers even up close |
| Knights | Infantry, Cavalry, Archers | Mages, flyers | 11 HP, slow, 80% troop limit, shrug off spells better |
| Monks | (none) | Most things | Heal nearby soldiers; Elowen's **Mending Light** (one press, no aiming needed) heals the army, raises up to 25 of the fallen beside her with a pillar of light, then calls a holy burst down on the thickest enemy ranks (or where you point in VR) |
| Mages | Knights, Dragonriders | Cavalry, Harpies | Ranged magic bolts |
| Harpies | Mages, Monks, Archers in melee | Archers at range, Knights | Fly over rivers, walls and woods |
| Dragonriders | Infantry, Cavalry, Knights | Archers | 14 HP flyers, only 40% troop limit |

New generals: **Sir Aldric Ironvow** (Knights) and **Sister Elowen** (Monks) for Aldmere, **Zareth the Pyromancer** (Mages) and **Kessa Wyrmrider** (Dragonriders) for the Ashen Legion, **Nyx of the Talons** (Harpies) and **Thessaly the Seer** (Mages) for Duskmarch. Each type has its own ability: Shield Wall, Sanctuary, Arcane Surge, Dive and Inferno.

## Weekly castle tasks and loyalty

Select one of your castles to set its task for the coming weeks (in VR, press Y with the castle selected to cycle):
- **Rest** (default): generals there recover 50% faster.
- **Search**: each week there is a 22% chance to turn up a relic or one of three wandering generals: Garrick the Sellsword (Infantry), Lyra Swiftwind (Harpies) and Tor Ironhoof (Cavalry).
- **Fortify**: raises the walls one level a week, up to 3; each level adds 120 HP to the gate in sieges. Recovery is slower while the masons work.
- **Reward**: +15 loyalty a week for every general there.

Every general but Kaelen has **loyalty** (♥ in the castle panel). Wins raise it, losses and idle weeks lower it, and a relic gift gives +20. A general under 40 is restless; under 25, he may defect to a neighbouring enemy castle. Enemy castles fortify too, slowly.

## New Game+: the Ages

Unite the realm and, after the battle's results, the war table shows the victory screen with **Begin Age II** (in VR a large board appears: **A** begins the next Age, **X** starts over at Age I; the trigger is ignored there so you can't skip it by accident). A story card opens the new Age, and:
- Every Aldmere general who survived keeps their level, XP, relic and loyalty; wandering generals you recruited return with you; the vault carries over.
- Enemy generals gain 2 levels per Age (up to 10) and increasingly carry relics; enemy castles start with stronger walls.
- The enemy hits harder, recharges magic faster and counter-picks more each Age.
- New battle conditions appear: **Blizzard** from Age II (slower troops, shorter archer range, snow and white-out) and **Blood Moon** from Age III (everyone deals 25% more damage under a red sky).

Progress is saved in the browser: the title screen shows **Continue · Age N**, and losing restarts the current Age with the same carried-over generals. **Start over at Age I** wipes it.

## Boss battles

- **The Ashen Wyrm.** In any battle where Vorgrath fights, his dragon is a boss with its own health bar. Every 7-11 seconds it either swoops with fire across your densest ranks or **lands**: the landing stomp flattens nearby troops, and for about 4 seconds it sits on the field breathing fire while your soldiers, archers and mages can attack it. Your spells also wound it whenever it is low (landing, grounded or diving). Slay it and the enemy's morale collapses, Vorgrath loses his Dragon's Breath for the rest of the battle, and the campaign rewards the **Wyrmheart** relic (+20% spell power, +10 HP, +1 spell charge).
- **Queen Ysolde's Eclipse** (costs 2 charges, aimed like any spell): a black sun with a violet corona rises over the spot you aim at and the whole field goes dark for 7.5 seconds. The other side deals 30% less damage and loses morale, and dark lightning keeps striking soldiers under the black sun about twice a second (it drifts to follow the thickest ranks). The HUD shows YOUR ECLIPSE or ECLIPSE with the seconds left, and a banner counts the kills when it passes. When Ysolde fights for you, it works the same against the enemy.

**Resting:** on Squire and Knight, generals who lose a battle must rest for 1 week (never longer) before they can march again, while winning and marching need no rest at all. On Warlord the old, harsher rules apply: 2 weeks after any battle (won or lost, and after falling back from a defeat) and 1 week after arriving from a march. Resting generals show *Resting N wk* in the castle panel (RESTING on the VR party board) and can't be ticked for a party, but they still defend their castle if it's attacked. The weekly report tells you who is rested and ready. The AI factions follow the same rule.

**Prisoners after a battle:** every captured general gets one recruitment attempt when the battle ends, whichever side wins. If you win, each enemy general you captured either swears loyalty and joins you at the castle you hold (about 60% on Knight, a little better when you've just taken their castle, 10% worse if they already turned you down during the battle) or refuses and is executed. If you lose, each of your captured generals either goes over to the enemy and joins their army (25% + the difficulty's turn rate) or refuses and is executed (Kaelen keeps his own rescue rule). Battles between the two AI factions work the same way. Faction rulers are never recruited; they stay prisoners.

**Surrender:** the general-selection screen always ends with a surrender option: *Surrender the castle* when you defend, *Abandon the siege* when you attack, *Withdraw from the field* on the road (*Concede* in skirmish). Pick it twice to confirm. The battle ends as a defeat, but nobody else is risked: every general you still have forms an army on the war table and walks back to your nearest castle along the roads with all of his troops (prisoners the enemy already took stay prisoners). The same now goes for any army that loses a battle, yours or the AI's: the survivors march home instead of appearing there. A retreating army can't be caught on the road, passes through castles on its way, and turns toward another castle if its destination falls before it arrives. Click it and give it an order to turn it back into a normal army. With one of your armies selected, clicking any castle always sends it there (castle clicks win over nearby army markers), and the army turns on the spot along the shortest road from exactly where it stands.

**Retreat** scatters your soldiers toward the nearest edge of the field (any edge); everyone who gets off the field is saved. Your general heads for the nearest edge along a real path (around rocks, hills and rivers), and you can steer him exactly like a fleeing general: left stick in VR, WASD on desktop. He sprints by himself when enemies get within a few steps, and if something pins him for two seconds he squeezes past it. You can still cast while retreating (an empty-magic trigger pull no longer switches you to Charge), and when your general is fleeing after a lost round, the right trigger casts your spell (or fires your storm) when it's ready and sprints otherwise, while the left trigger always sprints. When he reaches any edge the round ends: he escapes with the soldiers who slipped away plus 60% of those still fighting, and can fight again in a later round. The enemy can escape the same way.

## Gold, the market and siege gear

Every nation has gold (you start with 60). The amount shows in the war-table bar and at the top of the VR panel.

- **Earning it:** each castle pays 8 gold a week (a capital 14). Winning a battle pays 30 gold, plus 1 per 8 enemy soldiers killed, 35 per general captured and 50 for taking or holding the castle in dispute; the loser gets a small consolation (1 per 16 kills). Computer nations earn 60% of that on Squire, 85% on Knight and 110% on Warlord.
- **Spending it:** select one of your castles or armies. On the flat page the market is at the bottom of the left-hand panel; in VR a Market board appears to the right of the war table (point and pull the trigger).
- **The payout:** on the results screen your winnings spin up on slot-machine reels after the spoils are listed: the digits whirl, lock one at a time from the left with a clang, then flash gold with a fanfare and show your new treasury. It appears on the VR results board too, and the trigger still skips it.

- **Battle plan:** right after the taunts, each round, you choose your starting formation (Line, Wedge, Square or Spread); the army moves into it as you highlight each one. On a flat screen click a card or press 1-4; in VR the list is on the wrist panel (left trigger next, right trigger choose). In multiplayer both commanders plan at once, and anyone who has not chosen after 25 seconds gets a Line.
- **Archers on the wall:** when you defend a castle whose gate still stands, the plan screen then asks whether to man the wall: none, 15% or 30% of your soldiers. Those soldiers become archers on the ramparts whatever your general's troop type. Their arrows reach a little over a quarter of the way down the battlefield (28% of its length, about four and a half times an ordinary archer's range) and hit 25% harder, take 60% less damage, and foot soldiers cannot reach them (enemy archers, mages, flyers and spells can). They are also the ones who pour boiling oil: with no archers on the wall near the gate, oil you bought goes unused. If the gate is broken or the wall is breached they come down and fight as ordinary archers. Computer defenders always man their wall (10% on Squire, 20% otherwise, 25% if they have oil).
- **Ramparts:** castle walls now have a flat wall-walk with a crenellated parapet on the outer face, a lintel over the gate and battlements on the gate towers.
- **Castle walls and the landscape:** a castle's gate road is kept clear. If mountains run across the approach, a smooth pass is cut through them down to ground level so the ram and the troops stay in view; woods stop at the wall and away from the gate, and trees standing in the wall or by the gate are removed. Clearing boulders and low walls from the gate road now also frees the ground they stood on, which fixes fleeing generals getting stuck on invisible walls.
- **Long rounds end sooner:** after 45 seconds of a round, crystals start appearing faster and faster (about 7 a minute early on, rising to about 20 a minute past two minutes), with no limit on how many, and they favour fight-ending ones (Meteor Shower, Thundercloud, Cyclone, Berserk Rage, Dread Horn) over ones that drag a fight out (Holy Nova, Resurrection, Reinforcements, Mana Surge).
- **Lava:** lava now has a sharp glowing edge with a black crust rim, and nobody can step on it or stand within about a unit of it. When soldiers fight right beside lava, now and then one is shoved in (with a scream). Castle gates are never placed by lava: any lava pool in a gate's approach is filled in.
- **Duels need open ground:** a duel is always fought where both generals can be seen: on roughly level ground clear of trees, boulders, walls, lava and the field's edge, with nothing (hills, mountains, trees) between the camera and either general. If there is no such ground within 25 units, the duel is put off for a few seconds.
- **Fight!:** the duel only starts once both generals have walked to their marks in front of the camera (anyone still on the way after 7 seconds is brought straight there), then a big FIGHT! sign and a horn open the first exchange.
- **Crowds slow a hunting general:** a general seeking a duel cannot dash when six or more enemy soldiers are packed around him or in his way, moves at half to 70% speed, and is now and then jostled to a crawl. With a clear road ahead he runs and dashes at full speed.
- **Cursor on walls:** the battlefield cursor now sits on top of a castle wall when you point at it, instead of sinking through.
- **Spell-ready cursor:** the cursor, laser and wrist hint only light up when you have enough magic for your general's spell (Dragon's Breath and Eclipse cost 2 charges).
- **Clean-cut tunnel mouths (Build 257).** No frame and no stones: the hillside the tunnel removed is put back in the map's own colours and lighting, leaning like the land around it, with a smooth arched hole cut through it and a short sleeve for the hole's sides. The jagged slabs and shards that used to stick out round mouths are gone. Every tunnel gets the clean cut; the style choice now only sets the lining (Clean cut: the land's own colours; Natural rock: grey stone). Numbers in ENC_ARCH.
- **Framed arch replaces the stone arch (Build 256).** Tunnels in the first style now get a smooth, thick, bevelled frame round the mouth, in the colour of the rock they're cut into, flaring back into the hill (no loose stones). The inside is lined with the hill's own stone so ceiling and walls match. Natural rock tunnels are unchanged. Frame sizes are in ENC_ARCH.
- **Tunnel style, chosen per tunnel (Build 255).** In the builder's World section (and on the VR board) pick *Stone arch* or *Natural rock*. New tunnels take the chosen style; sweep the Tunnel tool over an existing tunnel to restyle it. Natural rock tunnels get the smooth darkened mouth with no arch stones. The style is saved with the map.
- **Tunnel mouths: a way in that reads as a tunnel, with a stone arch (Build 254).**
  - **Darkening inward:** from each mouth the tunnel darkens gradually, floor and vault alike, down to about a quarter of the light 7 tiles in (`ENC_ARCH.dark`, `depth`). The opening reads as a real passage into the hill.
  - **Stone arch:** every mouth gets an arch of rounded stones. They run up one side, follow the vault's curve over the opening and come down the other side, with a little rubble at its feet. The stones are rock-coloured (cave stone inside caves) and every tunnel gets one automatically. Size and spacing are `ENC_ARCH.stone` and `gap`.
- **Tunnel fixes: no wall-climbing, solid rock from inside, smoother edges (Build 253).**
  - **No more walking up the tunnel wall.** A unit inside a tunnel could step sideways onto the hill beside it and end up partway up the wall, or on top. Now a unit leaving a tunnel tile can only step onto ground level with its feet (`ENC_LV.climb`).
  - Units are no longer drawn halfway up a wall or cliff they're standing next to. Their height ignores a neighbouring wall or drop more than 1.5 m away from the ground under them.
  - **Solid from inside.** The roof and vault fade only for a view from above. When your eyes are inside the tunnel (VR zoomed in, or a low camera), they stay solid rock.
  - **Smoother edges.** The rock-face jitter (crag offsets) is switched off on and within two tiles of a roof, and the roof's top gets one gentle pass of smoothing, so the edges and top of a tunnel no longer look jagged.
- **Tall rounded tunnels, and no climbing up steep roofs (Build 252).**
  - **The vault:** inside, a tunnel is now a tall rounded vault, highest along the middle and coming down to meet the walls. It's about 7 m high in a tunnel cut with a size-4 brush (`ENC_TUN.wall` 1.2 m at the sides, then a curve as tall as the tunnel is wide, `ENC_TUN.tall`). At each mouth a face of rock runs from the vault up to the roof, so the opening is an arch. The vault fades with the roof while your troops are inside, and never pokes through the top.
  - **Standing on a roof** now follows the land's slope rule (`smax`): a steep roof, such as the face of a cliff a tunnel was cut into, can't be climbed. Before, troops could walk up a cliff face over a tunnel in small steps. Getting on and off a roof now allows a step of at most 1.4 m (`ENC_LV.step`; was 1.5 m), and walking on it allows at most 1.5 m (`ENC_LV.climb`; was 1.6 m).
  - Tests: one new automatic check (vault shape, always under the roof, steep roof tiles not walkable).
- **Spells aim at the level you point at (Build 251).** On a map with tunnels or arches, a spell lands on the level you aim at. Point at the top of the bridge while it's drawn solid, and it lands on top. Point into the tunnel while the roof is faded, and it lands inside.
  - Damage goes only to troops and generals on that level, and its flashes, explosions and delayed waves (Ash Rain, Starfall) appear at that level's height. A spell cast without aiming goes to the nearest foe's level.
  - The aiming ring sits on the level you're pointing at (mouse and VR).
  - Arrows and bolts now fly between the right heights when shooting from a roof down into a tunnel.
  - Checked in the test harness: aimed at the bridge, Ash Rain hit the foe on top and not the one below; aimed into the tunnel, the reverse.
- **No see-through cracks along tunnel sides (Build 250).** The roof used to leave a gap wherever the hillside beside it was more than 1.5 m below the roof, so you could see into the tunnel from the side. Now the roof runs down to meet the hillside everywhere. Gaps are left only where the ground outside is at the tunnel's own floor level, which is where a mouth is (`ENC_TUN.mouth`).
  - The Tunnel tool now keeps a roof wherever the ground stood at least 1.2 m above the tunnel floor (`ENC_TUN.minRoof`, was 3.5 m). Low hillside beside the tunnel becomes a closed side, not an open slot.
- **Tunnel and arch tops blend into the hill (Build 249).** The top of a tunnel or arch is now coloured, shaded and lit exactly as the land would be at its height, using the same colour rules, noise, rock on steep faces, snow and lighting. The points where it joins the hillside are the very same points as the land's, so there is no seam, ridge or colour change. Inside caves it uses the cave's own stone colours.
  - In the builder the roof is now solid like the rest of the hill. It turns see-through only while you're working on a tunnel: with the Tunnel or Fill tunnel tool in hand, or while the pointer is on ground under a roof.
- **No automatic rock inside caves (Build 248).** Inside a cave all the ground is brown cave floor, and walking works exactly as on the surface: you can go anywhere that isn't too steep.
  - Grey now appears only where you paint it with **▦ Paint rock**; **▢ Erase rock** removes it. Painted rock is only a look, so you can still walk on it.
  - The old Rock wall tool is gone from caves. Rock walls painted with it in earlier builds become painted rock and can be walked on.
  - The cave-only rule that let floor run right up to a tall wall is gone too, so walking matches the surface. Tunnels keep it.
  - Tests: the cave-tools check now covers painted rock.
- **Two levels: walk over a tunnel and through it (Build 247).** Every roofed tile now has two levels: the tunnel floor below and the top of the roof above. Each unit knows which one it's on.
  - **Getting on top:** anywhere the roof meets the surrounding ground at about the same height (within 1.5 m, `ENC_LV.step`), you can walk straight across, as onto a bridge. Your units stay on the surface nearest their feet (within 1.6 m, `ENC_LV.climb`): walking over the hill takes you onto the roof, and walking in through a mouth takes you under it.
  - **Pathfinding** covers both levels, so troops find their own way up onto a roof or round and down into the tunnel. Orders keep the level you pointed at: while the roof is drawn solid, pointing at it means its top; while it's faded, the floor beneath.
  - **Fighting:** swords only reach the same level. Archers and mages on top can shoot down into a tunnel; from below they can't shoot up. Generals fight only on their own level.
  - The roof fades only while your troops are under it, not while they're standing on it. Troops on top stay dry and can't drown if the tunnel floods.
  - Ground right beside a tunnel counts its height against the roof rather than the tunnel floor, so the hill around a tunnel stays walkable up to its edge. Inside a tunnel, the walls rising beside the floor don't make the floor count as a slope.
  - Maps without a roof run exactly as before.
  - Tests: one new automatic check (up onto the roof and back down into the tunnel, the roof fading, pointing at the top, an archer shooting down, a sword unable to reach up).
- **Tunnels (Build 246).** Two new tools, on the surface and inside caves: **⌒ Tunnel** and **◙ Fill tunnel**.
  - **Tunnel:** start the stroke on the floor in front of a hill and sweep into it. The floor is carved level with where you started. Where the ground above stood at least 3.5 m higher (`ENC_TUN.minRoof`), the old surface stays on top as a roof, so the passage runs under the hill and out the other side. Lower ground is simply cut open.
    - Because the tunnel opening is left open, you get mouths at both ends.
    - Short spans make arches; a roof along the side of a cliff makes an overhang.
  - **Fill tunnel** puts the ground back up to its roof. Undo works as usual.
  - Walking, water and the checks all go by the floor, so a tunnel through a ridge counts as a way through. The roof is only drawn.
  - **In play** the roof fades to see-through while any of your troops are under it, and comes back when they're out. **In the builder** it's always half see-through, so you can see and work inside.
  - The roof is saved with the map, moves with its block, and goes in exports.
  - The VR board is a little taller to fit the two new tools.
  - Tests: one new automatic check (a tunnel through a ridge makes the map playable, keeps the roof, saves, undoes).
- **Caves walk like the surface (Build 245).** Height no longer decides what's rock inside a cave; slope does, exactly as outside.
  - You can walk anywhere that isn't too steep and is connected to the arrival point. That ground is drawn brown. Everything else is drawn grey as rock: steep walls, cliffs, painted Rock wall, and high ground you can't get up to (like the tops of the solid rock around a new cave).
  - A wall more than 2 m high beside the floor (`ENC_IN.cliff`) doesn't make the floor next to it count as a slope, so narrow passages stay walkable right up to their walls.
  - **⛏ Dig** now cuts a hole straight down with sharp sides (`ENC_IN.dig`, 9 m a second at full strength). To carve a level passage into a wall, start **Flatten** on the floor and sweep it into the rock.
  - The ceiling no longer affects anything, so the ceiling tools and the ceiling ±2 m buttons are gone. Its data is kept for a roof to come.
  - Tests: the cave-tools check now covers walking by slope, holes and passages. The ceiling check was removed.
- **More room under cave ceilings (Build 244).**
  - **New caves** start with the ceiling 8 m up (`ENC_IN.ceil0`, was 4 m). The chamber floor is at 0 and the solid rock around it stands 8 m tall, so you can raise floors, ramps and terraces up to about 6 m before they turn to rock.
  - **Ceiling ±2 m everywhere** (`ENC_IN.ceilStep`): two new buttons in the cave's World panel and on the VR board. They lift or drop the whole ceiling in one go, which is the quick way to turn too-high (grey) ground into floor in a cave you've already built. Undo takes it back.
  - **⛏ Dig** is much faster (it cuts the full height of the rock in a moment), since there's twice as much rock to cut.
  - Tests: one new automatic check.
- **Clearer cave messages (Build 243).**
  - A hand-built cave whose inside fails its checks now says why on its marker, for example "Inside: start area is open, enough room to fight", instead of "No cavern behind this cave".
  - Playing into such a cave goes in as a test run, with the snag markers shown inside.
  - The VR builder board shows the build number next to the frame rate, so you can check that the newest version has loaded.
- **Play from inside a cave starts in the cave (Build 242).** Pressing Play or Play in VR while you're building a cave's inside starts the run in that cave, at its arrival point, under dungeon rules as usual. Walking back to the arrival point (or a way out) brings the party up onto the surface. If the cave doesn't fit its hillside yet, the run starts outside and says so. An inside that fails its checks still goes in as a test run.
  - Tests: one new automatic check.
- **Rock and floor look different inside caves (Build 241).** Rock (any ground within 1.9 m of the ceiling) was a dark brown almost the same as the floor, so in the dark a cave looked open where it wasn't. Rock is now cold grey stone and the floor warm brown, in the builder and in play. If you want grey ground to be walkable, lower it or raise the ceiling over it.
- **Cave tools work exactly like the surface tools (Build 240).** A cave interior is now plain ground drawn as it is, the same as the surface. Any ground that stands within 1.9 m of the ceiling (`ENC_IN.head`) is rock: grey and impassable. Lower ground is cave floor.
  - So **Raise, Lower, Flatten, Smooth, Terrace and Roughen behave just as they do outside.** Raise a wall to make it taller, Lower it to bring it down, and Flatten from the floor to level rock away.
  - Build 239 drew rock up at the ceiling's height, so the tools acted on hidden ground under what you could see. That's why Raise seemed to work only on the upper tier, and why Dig and Flatten seemed to do nothing.
  - **⛏ Dig** stays as a shortcut: it only removes rock, with a firm edge, down to the floor you start from (or the nearest floor), so passages run level.
  - **Raise ceiling / Lower ceiling** move where rock begins. The floor turns orange where the ceiling is low.
  - Tests: the cave-tools check now also covers Flatten.
- **Cave tools work on what you point at (Build 239).** The tools inside a cave now behave like the surface tools.
  - **▲ Raise:** on the floor it lifts the floor (lift it far enough and it becomes rock); on a rock wall it makes the wall taller.
  - **▼ Lower:** on the floor it sinks the floor and leaves the walls alone. Started on a rock wall, it digs the wall away down to the floor beside it.
  - **⛏ Dig:** only ever removes rock, with a firm edge, down to the floor you started from (or the nearest open floor), so passages run level and the floor never gets deeper.
  - A new interior's chamber now has a clean wall instead of a ramp.
  - Tests: one new automatic check (each tool on floor and on rock).
- **Blocks inside caves (Build 238).** A cave interior can grow block by block, the same way the surface does.
  - Inside a cave, the World panel shows the plan of its blocks: click a **+** to add one, pick a block, then **▲ Raise**, **▼ Lower** or **✕ Remove block**. The VR board has the same plan, with **▲ To the surface** in place of **⛏ Inside a cave**.
  - All blocks match the interior's size (80 to start with), with up to 8 blocks and 640 tiles across.
  - A new block starts as solid rock, at the height of the cave beside it, ready to Dig into.
  - Raising or lowering a block moves its ceiling with its floor. Chests and ways out move with their blocks.
  - **Enough room to fight** inside a cave now needs 150 open tiles (`ENC_IN.room`) rather than a share of the whole area, since a cave is mostly rock.
  - Tests: one new automatic check (a block added inside: solid rock, the chest moved with its block, the ceiling rises with a raised block, still playable).
- **Hand-built cave interiors (Build 237).** Any cave mouth on a hand-made map can have an inside you build yourself, instead of a generated cavern.
  - **Going in:** the World panel lists your caves: press **⛏ Inside cave N**. In VR, point near a cave and press **⛏ Inside a cave** on the board. **▲ Back to the surface** returns you, and the cave keeps what you built. Saving, autosave, Export and Play from inside all save or play the whole map.
  - **How it works:** an interior is its own 80×80 canvas, saved inside its cave. It has a floor and a rock ceiling (4 m up to start with). Wherever the floor comes within 1.9 m of the ceiling (`ENC_IN.head`), or you paint **Rock wall**, the cave is solid rock, drawn up at the ceiling's height. A new interior is solid rock with one round chamber around the arrival point.
  - **Cave tools** replace the surface ones while you're inside:
    - **Dig** cuts rock away down to the floor of the nearest open cave, so passages run level.
    - **Lower floor** and **Raise floor** reshape the floor.
    - **Raise ceiling** and **Lower ceiling** give tall halls and low crawlways; lowering the ceiling to the floor closes a passage. In the builder the floor turns orange where the ceiling is low.
    - Markers: **Arrival** (where the party comes in), **Monster group**, **Treasure chest**, **Way out**.
    - Water, springs, landmarks, trails, push and pull work as on the surface.
  - **Way out:** comes up at another cave mouth on the same map, a tunnel through the mountain. Click a way out again to send it to a different mouth. One that leads nowhere is flagged red, and the map can't be played until it's linked.
  - **New checks inside:** every chest and way out reachable, and every way out linked. On the surface, a cave with an inside counts as a sound cavern only when its inside passes its own checks.
  - **In play:** walking into the mouth takes the party inside under **dungeon rules**: one general at a time with up to 120 troops (`ENC_IN.troopCap`); the rest wait. Inside it's dark, with the monster groups you placed.
    - Walk up to a chest to open it (40 gold, `ENC_IN.chestGold`).
    - Walk back to the arrival point (green light) to come up at the same mouth, or into a way out (blue light) to come up at its mouth.
    - Retreat and defeat bring everyone back up as with generated caverns. Live water runs inside too.
  - Tests: one new automatic check (build an inside with a passage, a chest and a way out; go in under dungeon rules, open the chest, come up at the other mouth).
- **Cheaper water on big worlds (Build 236).** It's the same simulation, with much less work wasted on water that isn't changing.
  - **Settled water sleeps.** A cell whose depth has barely changed for 30 steps (`ENC_FLOW.sleepN`, `sleepEps`), whether a full lake, a steady pool or dry ground beside the water, stops being worked on. It wakes as soon as what flows into it changes, a neighbour's level moves, a spring feeds it, rain falls or you sculpt.
    - In the checks, a river feeding a lake ends up within about 2–6 cm and 3% of the volume of the fully awake result, for a third to half of the work per step.
  - **Drawing and wading look only near the water.** The water mesh, the current and the depth checks for wading used to go over the whole map every few tenths of a second; on a 5-block world that caused a stutter each time. Now they visit only the cells near water, and the mesh isn't rebuilt at all while everything is asleep. In the harness the worst frame during play went from 43 ms to 19 ms.
  - **A time budget per frame** (`ENC_FLOW.budget` 6 ms on the desktop, `budgetVR` 3 ms in the headset). On a big world the water may run a little slower than real time instead of dropping the frame rate.
  - Tests: one new automatic check (sleeping versus fully awake on a river and lake: nearly the same water, much less work).
- **Autosave in the Terrain Builder, and the likely cause of the crashes fixed (Build 235).**
  - **Autosave.** Your map saves itself 20 s after a change (`ML_AUTO.every`), and straight away when the page is hidden or closed: taking the headset off, leaving the browser, or a tab switch.
    - A map that's already in 📁 My maps keeps its own entry up to date.
    - A map you haven't saved yet goes into a single **Autosave: <name>** entry under My terrains. Its card shows the time ("↺ autosaved …"). After a crash, open it from there.
    - Your first proper Save replaces the Autosave entry.
    - The VR board says AUTOSAVED instead of UNSAVED once an autosave has happened.
  - **The crashes:** every rebuild of the builder's scene (after each brush stroke, block change or undo) left the old terrain, trees and water in the graphics chip's memory. On a big world that's many megabytes a stroke, so the Quest's browser eventually ran out of memory and had to be restarted. Removed objects now release that memory; the shared tree and prop shapes are kept.
  - Undo keeps about half as many copies on big worlds (`ENC_WORLD.undoCells` 2,000,000 cells: about 8 steps at 480 tiles across, 30 on small maps).
  - Tests: one new automatic check (autosave into one entry, reads back the same, replaced by a proper Save, keeps a saved map's entry up to date).
- **Faster on the Quest with big worlds (Build 234).**
  - **The land is drawn in chunks** of 48×48 tiles (`ENC_CHUNK`) instead of one huge mesh. Chunks out of view aren't drawn, which helps most when you're zoomed in or playing.
  - **Brush strokes re-send only what they touch.** Before, every frame of a stroke re-sent the whole map's vertices to the graphics chip (over a million numbers on a 5-block world) and re-measured the whole mesh. Now only the chunks under the brush are updated.
  - **In the headset, the full rebuild after a stroke waits until you've let go for 0.7 s** (`ENC_PERF.rebuildDelay`). Strokes in a row no longer stall one after another. The land already shows the new shape while you work; the checks, water and trees catch up when the rebuild runs. On the desktop it still rebuilds right away.
  - **Fixed foveation** is switched on in the headset (`ENC_PERF.fov`): the edges of your view are drawn at lower resolution, which takes a lot of load off the Quest's graphics chip.
  - **The VR board shows frames per second and triangles drawn** under its status line, updated every 2 seconds, so you can see where a world starts to strain.
  - The skirts under the land's edges are now their own mesh.
  - Checked in the harness: every chunk vertex matches the whole map, colours carry over, and a stroke on the corner where four chunks meet updates all four.
- **The real height ceiling is gone (Build 233).** The brushes kept the ground between −20 m and 120 m, a limit from before worlds existed. A block raised above 120 m was cut down to 120 m wherever a brush touched it, which dug the pits and flat-topped walls into high blocks. Raise could never take land above 120 m either.
  - The limits are now −300 m to 1500 m (`ENC_HLIM`; saved maps hold ±1600 m). Raising and lowering whole blocks keeps to the same limits.
  - Tests: one new automatic check (a block raised to about 144 m, raised further by the brush, and smoothed without being cut down).
- **No more height ceiling when sculpting (Build 232).** Holding Raise on a spot used to stop rising at about eye level and grow a flat-topped cliff toward you instead. As the hill rose into your line of sight, the pointer met its near side rather than its top, so the brush crept toward you.
  - During a stroke the pointer now aims at the land as it was when the stroke began. Holding the trigger on one spot keeps raising that spot, however tall it gets. Lower and the other brushes work the same way. The ring still sits on the live surface.
  - Pointing from inside the land (in VR, a peak can reach above your hand) now passes through to the first ground beyond, instead of hitting right where your hand is.
  - Tests: one new automatic check (20 s of Raise aimed low across the land: the brush stays put and the spot rises over 60 m).
- **The whole world can be worked on (Build 231).** Pointing at the land (the mouse brush, the VR laser, and aiming in encounters) used to give up 750 m along the ray. On a world several blocks long, the far blocks were out of reach, so you couldn't sculpt beyond about one block from where you stood. The search now covers the whole map, however big, so every block can be worked on from anywhere.
  - Tests: one new automatic check (pointing along a 1×3 world reaches all of it).
- **World section on the VR board; no sky backdrop in encounters (Build 230).**
  - The VR Terrain Builder board is taller and has a proper **WORLD** section under the buttons. It shows a plan of your blocks: point at a dashed **+** to add a block there, or at a block to pick it (each block shows its height in metres). **▲ Raise block**, **▼ Lower block** and **✕ Remove block** sit beside the plan. Remove asks for a second tap within 3 seconds.
  - Build 229's single World row was easy to miss among the sculpting buttons, so this section replaces it.
  - The gradient sky backdrop is switched off in encounters and the Terrain Builder, on desktop and in VR. Battles and the rest of the game keep it.
- **Worlds made of blocks (Build 229).** The Terrain Builder's new **World** panel joins more blocks onto a map, so you can build bigger maps in any shape.
  - A map you open becomes the first block, and its size is the block size for that world. Every block matches it, so to make a world of 160×160 blocks, start from a 160-tile map.
  - The panel shows the blocks as a small plan. Click a **+** beside any block to add one there, in any direction: 1×3, 2×3, an L, a U and so on. A world can have up to 8 blocks (`ENC_WORLD.max`) and be up to 640 tiles across (`ENC_WORLD.maxSide`). That's 4 blocks in a row at 160, 5 at 120 and 8 at 80.
  - A new block grows out of the blocks beside it. Their edge carries on and softens into a gently rolling middle, ready to sculpt.
  - Click a block to pick it (it's outlined on the land), then use **▲ Raise** or **▼ Lower** to move it 2 m at a time (`ENC_WORLD.step`). The seams ease into the neighbouring blocks over 12 tiles either side (`ENC_WORLD.blend`), so a few steps make a gentle rise and many make a steep one. Water on the block moves with it.
  - **✕ Remove block** takes a block away with everything on it. The block holding the start or the waystone can't be removed until that marker is moved. Undo covers every World action.
  - It's all one canvas: every tool, brush and marker works across the seams as if it were one map.
  - Outside the blocks is void. Nothing is drawn there, nobody can walk there (a block's very edge counts as the brink), and water runs off a block into it the way it runs off the edge of a map. Each block's open sides get a rock skirt.
  - In VR, the board has a World row: pick the next block, raise, lower, and add a block to the north, east, south or west of the picked one.
  - **Saving:** a world saves its blocks and only the ground inside them. Big maps store their ground in the browser's IndexedDB, which has much more room than local storage; the My maps list keeps the name, settings and picture. Export and Import carry the whole world, and cards say "a world of N blocks".
  - **Speed:** flowing water now works only on the cells near water (the wet cells plus a 6-cell ring, rebuilt every few steps), so dry land costs nothing. That speeds up live water on ordinary maps too: in the test harness a 480-tile world went from about 18 ms to about 5 ms of work per frame. The trail-distance map that every rebuild needs is now a two-sweep distance transform, which took a 5-block world's rebuild from about 3.8 s to about 0.5 s on a desktop.
  - Tests: two new automatic checks (building a U-shaped world, raising a block with smooth seams, nobody in the void, save and read back, the 8-block limit; water running off into the void while only the cells near water are worked on).
- **Wading up to the neck (Build 228).**
  - Water up to 1.3 m (`ENC_LIVE.wade`) can now be waded, slower the deeper it is: full speed at the surface down to 20% at the neck (`ENC_LIVE.slow`). In a test, 0.21 m gave 87%, 0.46 m 72%, 0.71 m 57% and 0.94 m 42%. Before, only water under 0.5 m could be waded.
  - Deeper water still blocks the way. Anyone caught in it swims for a way out at 25% (`ENC_LIVE.swim`), and over 1.4 m they still take damage.
  - Wading works with **Live water** off too: still water is waded by its depth the same way.
  - The map checks still treat all water as impassable, so a map that's only crossable by wading doesn't pass them. Wading only ever adds ways through.
  - Tests: one new automatic check (wading depths and speeds, live and still).
- **Snags marked on the terrain (Build 227).** Every failed check now points at where it goes wrong, and the spot is marked in the 3D world with a red beam, a ring on the ground and a label that's always on top. Test runs, including ones started from the VR Terrain Builder, show them big; the builder shows slimmer ones while you work, and they move as you fix things. The spots:
  - **Waystone not reachable:** the waystone ("Waystone: no way here"), and the walkable tile nearest to it ("The way on foot ends here"), so you can see where the way is cut.
  - **Start boxed in** or **too little open ground:** the start.
  - **Start and waystone too close:** both.
  - **Each unreachable monster camp**, **each cave that doesn't fit its hillside**, **each unreachable cave mouth** and **each cave with no cavern behind it**.
  - **A settlement with no room to build:** its site.
  - Tests: one new automatic check.
- **Test runs for maps that fail their checks (Build 226).**
  - A map that fails its checks can now be walked as a **test run**, to find where the snags are. In the Lab, Play and Play in VR become **Test it anyway** and **Test it in VR**. In the Terrain Builder they become **Test it** and **🥽 Test it in VR**, and on the VR board **⚔ Test it**.
  - A test run is labelled as one. A banner names the failed checks, the in-game map shows the walkable ground and the route on foot, and the result starts with "TEST RUN (map not playable: …)".
  - The map itself stays not playable: running a test doesn't make it count as valid, so the rule against ever accepting an invalid map still holds. Starting a normal game on an invalid map is still refused.
  - **Fix (live water):** units on a bridge over deep water were treated as standing in the water and drowned (a party deployed on a bridge lost 36 troops in 2 s). On a bridge you're dry now.
  - Tests: two new automatic checks (test runs, and a bridge keeping troops dry).
- **Live water in play (Build 225).** The water simulation now keeps running through an encounter: springs keep feeding, streams keep running, hollows fill and spill, and water finds new ways down. A spring you placed but never ran in the builder starts flowing when the encounter begins. The rules, as decided:
  - **Wading:** water shallower than 0.5 m (`ENC_LIVE.wade`) can be crossed, more slowly the deeper it is (down to 45%, `ENC_LIVE.slow`). In a test, 0.15 m of water slowed a step to 83%.
  - **Deep water blocks** the way, even where it has just risen over the trail. Water can cut the route. Walkability updates twice a second (`ENC_LIVE.gridEvery`), and pathfinding follows it.
  - **Caught in deep water**, a unit swims for a way out at 35% speed (`ENC_LIVE.swim`).
  - **In over their heads** (deeper than 1.4 m, `ENC_LIVE.head`), units take damage. A squad loses 8% of its full strength a second (`ENC_LIVE.drown`), a general 4% of his HP a second (`ENC_LIVE.drownGen`). This applies to monsters too, but not to fliers. A banner warns when your troops or a general are in deep water.
  - **A drowned general** goes down and is carried out by his troops. Water takes no prisoners: the capture roll only follows blows from an enemy.
  - Bridges stay bridges. A hand-made map's water moves freely; a generated river stays within its own course.
  - The surface follows the water as it moves (refreshed every 0.4 s, `ENC_LIVE.meshEvery`). Live water pauses while the party is down in a cave.
  - The Lab has a **Live water** checkbox (on by default) to play with still water instead.
  - Cost: about 0.8 ms a frame on a 120-tile map on a desktop.
  - Tests: one new automatic check covering all of the above.
- **Basins fill, and springs you can delete (Build 224).**
  - **Fed water finds its level:** when a hand-made map is built, water is followed from each source (springs, and the top of any running stream) down the way the land drains. Every basin on its way fills to the rim where it would spill, and the water carries on from there. Dry runs of up to 12 tiles between pools are bridged (the stream running down into the next pool). Where the water runs out onto dry ground it soaks in, so no new streams appear across the land.
    - Still water with nothing flowing in keeps the level you gave it.
    - A basin deeper than 4 m or wider than 400 tiles is left alone (`ENC_FILL`), so a whole valley never floods.
    - This is part of the map's own water, so walking, bridges and the checks all agree with what you see. It takes 30 to 70 ms on a 120-tile map.
  - **Deleting springs:** a **⊘ Remove spring** tool (click the ring of stones; it's on the VR board too) and a **Remove all springs** button in the Water row. Both can be undone.
  - **Springs are hidden in play:** the ring of stones and the blue dot on the map show only in the Terrain Builder. In play the water simply comes from the spring's spot.
  - **Let it flow keeps rivers running:** if a running stream has no spring, Let it flow adds one at its head (and says so) instead of letting the river drain away. One Undo takes back the flow and those springs together.
  - Tests: two new automatic checks (basins filling along a river, and springs).
- **Flowing water, and Play in VR from the builder (Build 223).**
  - **Why the water still looked frozen:** up close it looked like frosted ice. Each ripple's phase was position × the current's direction, and the direction varies across every triangle. Positions run to about 100 m from the map's centre, so the phase swung wildly inside a triangle and drew zig-zag, crystal-like facets. The blocky noise pattern behind the ripples added its own crystal shapes.
  - **Now:** the surface is smooth wave trains in fixed directions, with exact slopes for the lighting.
    - On running water the pattern is carried downstream with a **flow map**: two copies, each slid along the current for 2 seconds and cross-faded so it never jumps. That's the usual way games make rivers flow.
    - Still water has four wind-wave trains crossing.
    - Foam is carried with the current the same way. The shallows are a little less pale, and the sky's reflection and the sun's glints are gentler.
    - In the test view, about 41,000 pixels change in half a second, against about 5,000 before.
  - **🥽 Play in VR** in the Terrain Builder (shown where VR is supported) takes the terrain straight into an encounter in the headset, with the party chosen in the Lab (Kaelen, Seren and Brannoch if none is chosen). The headset board has **⚔ Play it** too, which carries straight on in the session you're in. The Lab's Play in VR no longer asks for a second VR session when you're already in one.
  - Tests: one new automatic check (Play from the builder); the VR board check counts the new button.
- **Water that moves (Build 222).**
  - **The bug:** the water's clock was frozen. The game's main loop counts time in seconds, and the water divided it by 1000 again, so in play and in the builder it ran at a thousandth of real speed and looked frozen. It now follows the game clock exactly; a new automatic check holds it to one second per second in both places.
  - **Visible motion on a tabletop:** in VR the map is shrunk about 140 times, so true-to-life speeds (1 to 2 m/s) cross about a centimetre of table per second, which reads as frozen. Running water now scrolls at three times its real speed. Still water has two layers of wind ripples crossing at different speeds and directions, so it visibly churns.
  - **Ripple bands:** the ripples now tint the water lighter and darker where they catch the sky, as real water does from a distance, with a stronger tilt now that the pattern is large enough not to sparkle.
  - Settings: `ENC_WATER.flowVis` (how much faster than real running water scrolls), `ENC_WATER.wind` (still water's ripple drift), `ENC_WATER.bands` (strength of the light and dark bands).
- **Rivers by real physics (Build 221).**
  - **Friction:** the water simulation now has bed friction (Manning's n = 0.035, a natural stream). Water on a slope settles to a real depth and speed instead of an ever-faster thin sheet. In a test channel at 5% slope carrying 4 m³/s, it ran 0.25 m deep at 2.4 m/s against Manning's 0.26 m and 2.6 m/s. This applies to the builder's Let it flow too.
  - **Rivers are solved:** when a map is built for play, its flowing water is simulated along its own course until it settles, and the surface is drawn from that.
    - A generated river is fed at its head, at a rate from the Manning formula for its channel, and kept within its course.
    - On a hand-made map, springs feed it. A sloping stream with no spring gets one at its top, sized to its width and depth there. Its water can't rise more than 15 cm above where it was saved, so a lake fed by a stream never goes over its banks. Still lakes stay still.
    - It's solved once per map (about 0.3 s, then kept). The builder doesn't solve on every stroke; it shows the current from the last flow you ran. Nothing simulates during play.
  - **What you see:**
    - Depth and current come from the simulation. A thin chute carrying real water is still drawn as river, and the surface is smoothed over two gentle passes.
    - White water appears only where the current outruns its own waves (Froude number 1.6 to 3.2): drops, chutes and the lip of a fall, not the whole river.
    - Ripples run as streaks along the current, and their detail is 4 to 6 times larger than before. On a table-sized map in VR the old detail became glittery speckle.
    - Moderate depths read bluer, and the sun glints are softer.
  - **Turning a seed into a terrain:** its river's head becomes a spring, so ▶ Let it flow brings the river back. Walking now stays exactly as generated: tiles the generator lets you walk but the hand-made slope rule (which measures more strictly) wouldn't are marked force-open. Before, some converted seeds with caves couldn't be played, because the strip in front of the cave became too steep to walk and the cave was cut off.
  - Settings: `ENC_FLOW.manning`, `ENC_FLOW.solveSteps`, `ENC_WATER.froude`, `ENC_WATER.scale`.
  - Tests: four new automatic checks (Manning's formula, a generated river's solve, hand-made rivers and lakes, converting seeds).
- **Realistic water and water physics (Build 220).**
  - **How water looks (every map):** river, sea, swamp and painted water are now one surface, laid on the ground's own grid and carried a step past the water's edge.
    - Where a bank rises above the water, the surface stays level and the land cuts it along its contour, so shorelines follow the ground instead of the tiles. Where the land beside it is lower, the water thins out toward the edge.
    - A shader colours it by depth (pale over the shallows, dark in the deep) and fades it out at the shore with a light foam line. Ripples move downhill along the flow, faster on steeper water, with white water where it drops sharply. It catches the sun and reflects the sky at low angles, follows the time of day and works with fog.
    - Generated rivers now settle into their channels like painted water, so stretches that hung over lower ground sit lower and read as clear, shallow streams. This changes the look only; walking is as generated.
    - The minimum depth for painted water drops from 0.35 m to 0.15 m (`ENC_WMIN`), since thin water now shows by itself. That was what made shores ragged.
    - Settings: `ENC_WATER` (colours, wave height, flow speed). The shader compiles on WebGL 1 and 2, including at lower precision.
  - **Water physics in the Terrain Builder:** a shallow-water simulation (the "virtual pipes" kind) on the map's grid.
    - New **Spring** tool: Strength sets how much water it gives, and Remove marker takes it away.
    - New **Water** row: **▶ Let it flow** runs the water live; **🌧 Rain** falls on the whole map; **Dry out** removes all water; **Speed** ×1, ×4 or ×12. The VR board has Let it flow and Rain too.
    - Water runs downhill, pools in hollows, fills lakes until they spill at their lowest lip, and runs off the edge of the map. In a test, a spring filled a hollow to 6 cm over its lip and then ran off at its own rate; inflow matched what was held, what ran off and what dried up to within 0.2%.
    - Sculpting while it flows changes where the water goes. The Water brush pours and Drain soaks it up. A thin stream counts as water as soon as real water runs through it, while a still film left by rain doesn't.
    - **⏸ Stop** freezes what settled as the map's water and runs all the checks. Save, Save as new and Play stop it first, and one Undo takes back the whole flow.
    - The simulation only runs in the builder; nothing simulates during play. In VR it's limited to keep the frame rate. Settings: `ENC_FLOW` (time step, damping, evaporation, spring rate, rain, what counts as water).
  - Tests: three new automatic checks (the spring, lake and outflow with water conserved; the builder's flow controls and undo; shorelines, thinning edges and flow direction).
- **📁 My maps (Build 219).** One place for everything you keep, opened from **📁 My maps** at the top of the Encounter Lab or in the Terrain Builder. It has two sections:
  - **Saved seeds:** generated maps kept exactly as they were made. Each one stores the seed, every setting (not just the ones that differed from the defaults, which let saved seeds drift when a later build added something), and a fingerprint of the map.
    - **Load** always puts away any hand-made terrain that's showing. Before, clicking a saved seed with a terrain loaded only changed the weather, season and so on on your own map. If a later build makes a seed differently from when you saved it, Load says so.
    - **✎ Shape it** opens the seed in the Terrain Builder as a new terrain, leaving the saved seed alone.
    - Seeds saved before this build still load as they were (they had no caves then).
  - **My terrains:** maps you shaped yourself. Each keeps the terrain and every setting it was saved with: land, biome, season, time of day, weather, settlement, landmarks and caves. Loading one brings all of that back. **Save** in the builder updates the same terrain; **Save as new** keeps a separate copy.
  - Every entry has a picture of the map, its main settings, the date and build, and **Load**, **Edit** or **Shape it**, **Rename** or **Note**, **Export** and **Delete**. **Import** takes this library's exports and the Lab's older exports. The panel shows how much browser storage the maps use, and a full store is reported instead of failing silently.
  - In the Lab, the line under the map says what's showing (a generated seed or one of your terrains, with **Back to generated maps**). The one Save button there saves a seed or the terrain, whichever is showing, with the current settings.
  - Terrains saved before this build move into My terrains automatically. The old list is left untouched.
  - Fixes:
    - The in-game Lab test deleted your saved seeds when it ran. It now sets them aside and puts them back.
    - Since Build 216, each rebuild had added another copy of a small block of builder code (VR exit cleanup and the flat-page thumbstick turn) to the game file. Only the first copy ever ran, so nothing behaved differently. The copies are gone, and the build script now refuses to produce a file with any module in it twice.
  - Tests: one new automatic check covering all of the above, done without touching your own saved maps.
- **Caves and cliffs (Build 218).**
  - **Cliffs:** steep faces now lean, bulge and recede by themselves on every map, seeded and hand-made. Two new builder tools, **Push in** and **Pull out**, move rock sideways where you point (in VR, where the controller points; on the map, straight into the slope). That makes hollows, recesses, ledges and overhangs. Smooth evens them out, and undo, saving, export and import all keep them. This changes the look only: the ground you walk on is unchanged, and walkable ground keeps almost all of it back so rock never covers a path. Settings: `ENC_CRAG` (amount, sideways share, maximum, brush rate).
  - **Cave mouths:** a mouth is cut straight into a steep hillside. There's a short open approach, then an opening under the hill with a tunnel of rock behind it that fades to black. The hill keeps its shape over the cave; only the floor you walk on drops.
    - The new **Cave mouth** tool places one where you click. If the spot doesn't fit, it slides up or down the slope to the nearest spot that does. The hill must rise about 4.5 m above the mouth a few steps in.
    - A cave that still doesn't fit is shown in red on the map with the reason ("the hill is only 2.1 m high at the back"), and the map can't be played until it's fixed or removed. **Remove marker** takes caves away.
    - Generated maps get one by themselves where the ground allows (`caves` in the Lab settings, default 1). It goes on a steep hillside beside walkable ground near the trail, never on the trail, in the town, by water or by a landmark.
    - New checks for maps with caves: every cave fits its hillside, every mouth is reachable, and every cave leads to a sound cavern.
  - **Going down:** walking to the back of a mouth takes the party into a Natural Cavern, an ordinary dungeon made and validated like any other. Inside, **dungeon rules** apply: one general at a time, each bringing up to the cavern's troop cap, while the rest wait at the mouth. Generals who fall come back with 1 HP, as in any dungeon.
    - Coming up (by the stairs, retreat or defeat), everyone is back at the mouth with what survived plus the troops who waited. Gold found is added. You have to walk away from the mouth before it takes you down again.
    - The cavern remembers opened chests and cleared obstacles for the rest of the run. The run's result adds the caves explored, and troops lost underground count toward the total.
  - Converting a seed with a cave into a hand-made map keeps the cave, and the hill as it was before the cut.
  - Tests: five new automatic checks (generated caves, the cave tool, push and pull, natural cliffs, a cave trip under dungeon rules).
- **Water settles like water (Build 217).** Fixes painted water hanging in the air.
  - Before: a water stroke kept one surface level, taken from where it started. Dragged downhill, that level hung over the lower ground as a flat sheet, sometimes 15 m up. Each stroke sat at its own height, which made stepped edges, with trees showing underneath.
  - Now each painted tile holds water only a little above the dry banks beside it, and that limit carries across the water. Over flat water the lowest shore wins, so a lake fills to its banks and spills at its lowest notch. Going uphill the limit rises with the ground, so water painted from a hilltop runs down as a stream. Water is never shallower than 0.35 m over its bed. The tolerance, bank reach and minimum depth are settings (`ENC_WTOL`, `ENC_WBANK`, `ENC_WMIN`).
  - Painted water is drawn as one smooth connected surface instead of one flat square per tile, so a stream on a slope is a ribbon, not stairs.
  - Waterfalls on hand-made maps fall from the water at their spot to the lowest water close by, worked out each time the map is built. They follow your sculpting, and one placed away from water simply has no fall. Before, a waterfall copied from a seed kept its old heights, and one you placed yourself looked for a river the map didn't have.
  - Trees on water tiles are left out, and painting water no longer grinds hills down when you drag it uphill.
  - Converting a seed no longer copies a junk water level onto river tiles at the map edge. Where a seed's river runs along a hillside above the ground beside it, it now sits a little lower in its channel.
  - Tests: two new automatic checks (a stream down a slope; a lake spilling at a notch, and waterfalls).
- **Terrain Builder in VR (Build 216).**
  - The builder panel now has its own **🥽 Enter VR** button (shown only where VR is supported). Before, the builder hid the only VR buttons, so you couldn't get into the headset from it.
  - Leaving VR removes the tool board, and the next time you enter, the table is placed in front of you again.
  - In the Quest Browser's flat page, both thumbsticks send the same scroll signal: left/right now turns the view and up/down zooms.
  - Test fix: the character-event check now rerolls a campaign that happened to start with two rivals at one castle (it failed about one run in three).
- **Terrain Builder (Build 215).** Make encounter terrain by hand instead of relying on seeds alone. Open it from the Encounter Lab: **⛰ Terrain Builder** starts from the map on screen (any seed), and **Blank** starts from flat ground in one of three sizes. Still Lab only.
  - **Tools (20):**
    - Ground: raise, lower, flatten, smooth, terrace, roughen.
    - Layers: paint trail, erase trail, water, drain, forest, clear trees, block, force open.
    - Markers: start, waystone, monster camp, settlement, landmark, erase marker.
    - Brush size and strength are adjustable.
  - **Rules kept:** the builder never accepts an invalid map. The same checks as the generator run after every stroke (start area open, waystone reachable, camps reachable, settlement fits, room to fight, no trapped pockets). The panel shows ✓ Playable or what is wrong, and an unplayable map can't be started.
  - **Automatic help:** where the trail crosses water a bridge is built. A settlement marker grows a town on its site, with the Lab's town, stage, biome, season, light and weather settings. Landmarks keep their data (waterfall drop, stair steps, arch span).
  - **Desktop:** left-drag sculpts, right-drag orbits, middle or Shift-drag pans, the wheel zooms. Ctrl+Z / Ctrl+Y undo and redo (30 steps). Keys 1–9 pick tools; [ and ] change the brush size. A top-down map in the panel can be painted too.
  - **Phone:** the panel is a bottom sheet, with a toggle between painting and moving the view.
  - **VR (Quest):** the terrain sits on a table in front of you with a tool board beside it. Point and pull the right trigger to sculpt or press a button. A undoes, X picks the next tool. The usual sticks and grips move, turn and size the table. Nothing turns by itself.
  - **Saving:** maps are named and saved in the browser (about 100 KB each), listed in the Lab, and can be exported and imported as text. Play a saved map like any seed.
  - **Tests:** six new automatic checks (wall refused, brushes and undo, water and bridge, save round trip, seed to terrain, VR board).
- **Encounter Lab, phase 3: biomes, landmarks and settlements (Build 214).** Still Lab only; nothing in the campaign changes yet. Every number is in `ENCG`, `ENC_BIO`, `ENC_SET`, `ENC_TOWN`, `ENC_LM`, `ENC_CIV` and `ENC_CLOCK`.
  - **Biomes:** ancient forest, frozen mountain pass, swamplands (the water table fills the hollows with pools and the trail becomes a causeway), canyon labyrinth (layered rock with steep risers) and coastal cliffs (one side falls to the sea).
  - **Look:**
    - Each biome has its own ground, rock, foliage, water and building colours.
    - **Seasons:** spring blossom, summer, autumn gold and red, winter snow and bare trees.
    - **Light:** dawn, midday, sunset, a blood-red sunset, moonlight, or a running day-and-night clock.
    - **Weather:** fog, rain or snowfall, with particles.
    - Light is baked into vertex colours (no lights on Quest), and the clock relights the whole map cheaply.
    - Painterly touches: colour patches, darker hollows, warm and cool shifts.
  - **Landmarks (12):** waterfall, ancient mountain stair, forgotten shrine, natural stone arch, giant skeleton, hollow ancient tree, collapsed fortification, abandoned battlefield, giant mushroom grove, crystal outcrop, bandit encampment, standing stones.
    - Each goes where the land suits it: waterfalls where the river drops, the stair on a switchback stair, the arch over a cutting, the shrine in a hidden clearing, the fort near the summit, crystals at cliff feet.
    - Biome rules apply: no mushrooms in the canyon.
    - Drag one on the Lab map to move it. It stays if it fits there; otherwise it stays put and the Lab says so. Land-bound ones can't be moved.
  - **Settlements:**
    - Nine kinds of place: hunter's cabin, active mine, logging camp, farm, roadside inn, fishing village, monastery, town, abandoned settlement.
    - Six ways a town grows: trading (at a crossroads), mining (a mine dug into the rising ground), fishing (docks out into the river or sea), mountain (houses on the switchback terraces), farming (fields all round) and fortress (a keep, and walls with gates where the road passes).
    - Buildings stand on level ground off the street, facing it. Every door must be reachable, or that building isn't built.
    - A site needs a quiet, gently climbing stretch of road. If switchback stairs take all the room, the generator gives one up and the Lab says so.
  - **One seed, one place:** a settlement is laid out once at its fullest. The stage slider (founded, camp, village, town, thriving, declining, abandoned, ruins) shows the same buildings in the same spots: growing, then derelict, then knee-high walls. **Watch it grow** steps through them.
  - **Settlement record:** name, population (from the houses lived in), prosperity, security (guards and walls), what it produces, services (from the buildings standing), allegiance, and a history that grows with the place.
  - **Villagers:** one per resident, up to 36. Roles come from the buildings that stand: smith, merchants, innkeeper, farmers, miners, fishers, monks, guards, woodcutters, villagers.
    - They keep a day: home at night, work by day, the inn or square at dusk. Guards keep watch, and rain keeps some indoors.
    - Lived-in houses light their windows after dark.
    - When monsters come near they run for their doors. One caught beside a monster is hurt and can die, and blasts hurt them. Your soldiers never target them.
    - **Raid the settlement** puts monsters in the town to test this.
  - **Determinism fix:** list shuffles now use a seeded shuffle instead of a random sort comparator, which could give different results in different runs.
  - **Tests:**
    - 10 new automatic checks; 146 pass. They cover every biome, all nine kinds of place, all six kinds of town, stages, numbers, layout rules, landmark moves, the look, villager schedules, danger and harm, and the Lab.
    - Battle tests 87/87 (one existing timing flake passes on re-run).
    - Regressions and multiplayer pass (one existing timing flake passes on re-run).
- **Encounter Lab, phases 1–2 (Build 213):** procedural wilderness roads between castles, played on the dungeon engine. Reach it from the title screen's **Encounter Lab** button. Every number is in `ENCG`.
  - **Generator**, built in passes, each from its own seed so one layer can be rebuilt alone:
    1. **Land:** mountain climb, river valley or high ridge, with massifs and noise.
    2. **Trail:** a spline from the near edge to the far edge.
       - Switchback stairs climb a real escarpment: each leg sits on its own shelf, with a cliff between legs and level landings at the hairpins.
       - Side paths either loop back (flanking routes) or end in a hidden clearing.
       - Grades are capped.
    3. **Sculpting:** the land is cut and filled around the trail. The nearest trail sets the height, so trails at different heights meet in a cliff, never a ramp. Clearings are the trail swelling into open ground.
    4. **River:** follows the fall of the land, keeps clear of the road where it can, and is bridged where it crosses.
    5. **Navigation:** walkable where the slope is gentle enough, inside the play area.
    6. **Scenery:** forest grows in clumps (and blocks inside the play area), with rocks on cliffs.
    7. **Validation:** ten recorded checks: open start, goal reachable, every clearing and side path reachable, trail walkable end to end and at least 3 tiles wide, switchbacks can't be skipped, enough room to fight, trapped pockets closed, trail never too steep.
  - **Invalid maps:** if every attempt fails a check, the map is refused and can't be played.
  - **Lab screen:**
    - Seed controls. Rebuild Land, Trail or Scenery on its own.
    - Settings for terrain, landform scale, elevation, length, curvature, switchbacks, branches, trail width, clearing size and count, forest and river.
    - A map with an overlay of walkable ground and the route on foot.
    - The validation list.
    - Saved seeds with notes, and copy/paste of settings.
    - Pick up to 5 generals, troops, level and monster strength, then Play or Play in VR.
  - **Play:**
    - The dungeon engine's controls, squads, spells and monsters, on a vertex-coloured terrain with baked light, drawn as a diorama block, with a water ribbon, plank bridges and instanced forest.
    - All your generals take the road together. Tab or the left trigger switches who you command, the others follow and fight, and if your general falls the next takes command.
    - Monsters wait in the clearings. Reach the waystone at the far end. The result returns to the Lab.
  - **VR comfort:** new title-screen setting **VR: table follows your general** (on/off, slow/normal/fast), used in dungeons and encounters. Off, the table only moves when you grab it.
  - **Decided for later phases:**
    - Losing a road encounter uses the field-battle rules (patrols can capture generals), and bandits can steal relics, which stay in circulation.
    - Recruited wanderers, deserters and bandits join with no troops.
  - **Tests:**
    - 9 new automatic checks; 136 pass. They include 57 maps across five setting mixes, all valid.
    - A full walk to the waystone with fighting.
    - Dungeon → encounter → dungeon switching.
    - Battle tests 87/87, regressions and multiplayer pass.
- **Character events (Build 212):** your generals now come to you with requests, quarrels and news. Every number is in `EVC`.
  - **When:** each week there's a 35% chance of an event, at most one waiting at a time, at least 3 weeks apart. The same general won't come up again for 10 weeks.
    - An event appears only when its cause is real: rivals posted together, a friend in your prison, a fresh victory, an old wound, a vow of vengeance.
  - **The 25 events:**
    - Sparring match, quarrel, request for transfer, leave, back pay.
    - Victory feast, ambition (asks to be made viceroy), old wound, mentor, brothers in arms (two generals become friends).
    - Plea for a prisoner, whispers, empty cellar, old shrine, bandits, nameday.
    - Grief, vow, oath, thin rations, song, apart from a friend, envy, challenge.
    - The old oath between Aldric and Kaelen, which happens once per campaign.
  - **Choices:** most events offer two choices, and the text states what each one does. A few are news with a single button. Choices that cost gold are refused if you can't pay.
  - **Unanswered events:** after 3 weeks the stated default happens. For example, a quarrel left alone costs both generals 4 loyalty.
  - **No free troops:** events give loyalty, experience, rest, healing, gold, friendships or transfers, never soldiers.
  - **The rebellion warning** is now a character moment: the viceroy speaks, with his portrait.
  - **Where they show:**
    - The event bar on desktop and phone shows the general's portrait; one-choice events show a single button.
    - In VR the kingdom panel shows the portrait, with A and X for the choices.
    - The VR castle board now shows each general's loyalty (red below 25), friends and rivals.
  - **Multiplayer:** guests get their own kingdom's events and answer them like other offers.
  - **Tests:**
    - 8 new automatic checks, covering all 47 choices across the 25 events; 127 pass.
    - An 80-week campaign with events, the battle tests (87/87), the regressions and the multiplayer suites all pass.
- **Void Mirror fix (Build 211):** the mirror now reflects every enemy general spell for its 10 s, as its text says.
  - Before, if the mirror's holder couldn't cast at that moment (his own Thunder or Volley still falling, caged by Iron Maiden, sealed by Spellbreaker's Seal), the enemy paid but nothing came back. The mirror, not the general, casts the reflection now, so none of those block it.
  - A Thunder or Volley reflected while your own storm is running strikes the enemy army on its own and leaves your storm's bolts untouched.
  - **Tests:**
    - Two new battle tests: reflected when mid-storm, caged or sealed; reflected storm during your own storm.
    - Battle tests 87, automatic checks 119, multiplayer pass.
- **Loyalty and bonds (Build 210):** generals now care about how you treat them and about each other. Every number is in `BND`.
  - **What moves loyalty** (on top of the existing −1.5 a week, Reward weeks +15, a first relic +20, and +6 for a win or −8 for a loss):
    - **Level up:** +4.
    - **Executing a prisoner:** −2 to all your generals, and −12 more to any of yours who were his friends.
    - **Leaving your own general to die** (refusing his ransom or letting it lapse): −3 to all, and −10 more to his friends.
    - **Paying a ransom:** +2 to all, and +6 more to his friends.
    - **A friend defects or rebels:** −8 to those he leaves behind.
    - **Neglect:** a general who hasn't fought for 8 weeks, at a castle away from the front, loses 1 more a week. Battles and Reward weeks reset the count.
  - **Bonds:** 20 written into the setting, such as Seren and Ivo, Kaelen and Aldric, and Ysolde and Corvin as friends, or Brannoch and Maelis, and Zareth and Vell, as rivals.
    - Generals who win three battles together become friends, up to three friends each. Rivals never become friends.
    - **In battle:** a general's army gets +6% morale with a friend in the same army, or +10% instead if that friend has already fallen in this battle, and −5% if a rival is in the army. A banner says which applies.
    - **Vengeance:** when your general is executed, his friends swear vengeance and get +8% morale against that kingdom for 10 weeks.
    - **In the week:** friends at the same castle get +0.5 loyalty and rivals get −0.5.
    - Bonds work for AI generals in battle too. Loyalty only matters for player kingdoms.
  - **Display:** the general rows on desktop and phone list each general's friends and rivals.
  - **Multiplayer:** friendships formed in play and vows of vengeance sync to guests.
  - **Tests:**
    - 9 new automatic checks; 119 pass.
    - 80-week campaign run with no errors.
    - Battle tests 85/85, regressions and multiplayer pass.
- **Statecraft (Build 209):** three anti-snowball systems for the campaign. Every number is in `STC`.
  - **Coalition:** when one player kingdom holds 45% of all castles, the AI kingdoms still standing ally against it.
    - Partners stop attacking each other and favour targets owned by the leader.
    - It breaks when the leader drops below 35% or fewer than two members are left.
    - The kingdom panel shows "Coalition" on desktop and phone, and VR shows it on the stats line.
  - **Surrender:** a kingdom down to 2 castles may offer to submit. The offer comes when you hold at least 3× its castles and 2× its strength.
    - If you accept, its castles and generals join you, and the generals start at loyalty 60.
    - Its ruler goes into exile and leaves the map. Prisoners it held go home, and its relic vault passes to you.
    - Refused or ignored offers lapse after 3 weeks. A kingdom won't ask again for 8 weeks.
  - **Viceroys:** you can appoint a general at any castle other than your capital to govern his region (castles within 2 steps). The market has the controls.
    - **Hold:** he sets weekly tasks, moves idle generals to the threatened front and refills reserves from up to 30% of your gold.
    - **Attack:** he does the same, and also marches out on weaker neighbours at odds of 1.3 or better, keeping at least one general home. You fight the battles yourself.
    - Viceroys never defect at random. If a viceroy's loyalty falls below 25, you get a warning with two choices: a Reward week or dismissal.
    - If nothing is done for 3 weeks, he rebels with his region. Generals below 50 loyalty go with him, and loyal ones march home.
  - **Multiplayer:** viceroy state, the coalition and the new offers sync to guests. Guests answer offers the same way as ransom offers.
  - **Tests:**
    - 12 new automatic checks; 110 pass.
    - Two long campaign runs, 80 weeks with Attack viceroys and a run where the coalition forms, finished with no errors.
    - The full regression and multiplayer suites pass.
- **Relic looks (Build 208):** special soldiers now look different. The relic system is complete; Viper's Crown waits for summoning spells.
  - **Undead** (Necromancer's Bell, Reaper's Scythe, Pandora's Box): desaturated green, with a faint dotted green aura around the outline.
  - **Spectral troops** (Gravedigger's Lantern, Deathless Legion): translucent blue-white.
  - **Illusions** (Phantom Legion): translucent purple.
  - **Mind-controlled soldiers** (Chalice of Discord, Siren's Lyre): keep their own look, with a purple diamond above the head while it lasts.
  - **Permanently converted soldiers** (Treason Stone): wear their new kingdom's colours.
  - **How it works:**
    - The looks are drawn in the unit shader through a per-soldier attribute, so it's still one draw call.
    - Translucency is a pixel dither, so it needs no sorting and suits the pixel art.
    - Hosts send each soldier's look to guests in the unit packet.
    - Looks clear with the flags at the end of every round, on every screen.
  - **Tests:**
    - The shader code compiles under WebGL 2 and WebGL 1.
    - The round clean-up test now also checks that no special looks remain.
    - The two-player check has two new checks (14 in all): guests see the same looks, and they reset after the round.
- **Relic system completion (Build 207):**
  - **Multiplayer sync:** guests now see and use every Legendary effect.
    - **What guests see:**
      - Labyrinth walls;
      - the Titan's giant;
      - the Bargain dragon;
      - turned soldiers in their new colours;
      - every relic timer;
      - the Puppetmaster bar and countdown;
      - the Thief's Hand "Steal-cast" button.
    - **What guests can do:** a guest's stolen spell is cast on the host and paid with the host general's MP, and a guest holding the Puppetmaster's Crown commands the host's army.
    - **Blocking:** a puppeted guest is blocked on both screens.
    - **Mirroring:** everything is mirrored correctly for the guest's side.
  - **Puppetmaster's Crown:** when the computer uses it, it now actively commands its victim's army instead of holding it.
    - Every 2.5 s, squads in contact with the user's army retreat and the rest charge in piecemeal.
    - The bar says what it ordered.
    - When control returns, a person gets back the army order they had.
  - **Reaper's Scythe:**
    - Kills by your undead can raise more undead, still only under the troop limit. Spell and relic kills raise none.
    - A soldier rises at most once. Risen soldiers leave the list of the dead, so no Hourglass, Phoenix or Raise crystal brings them back too, and soldiers revived by another relic never rise.
  - **Round end:** giants, Bargain dragons, walls and the puppet now end with the round, on every screen.
  - **Audit:** 119 relics checked against their descriptions and the configuration numbers.
    - **Fixed: Second Wind.** It set stamina to an invalid value, because Windwalker's Boots' settings had overwritten its own (both were named `wind`; the boots are now `boots`). Every configuration object was checked for duplicate keys and missing references.
    - **Fixed: double morale changes.** Rallying Horn, Phoenix Standard, Dread Sovereign's Crown, Crown of the Eclipse and Crown of the Fallen King's morale lock applied their change twice with squads (once to each squad, once more through the army morale). They now apply it once.
    - **Descriptions updated** to match the approved behaviour: Reaper's Scythe, Conqueror's Debt, Treason Stone, Puppetmaster's Crown, Thief's Hand, Dragon's Bargain, Hourglass of Reversal and Pandora's Box.
  - **Relic Lab:**
    - 9 new battle tests (85 in all): 7 audit tests for relics no test measured, a second Reaper test, and a check that every Legendary effect is gone by the next round.
    - A two-player check runs 12 multiplayer sync checks.
- **Viper's Crown** stays pending until summoning spells arrive with perks.
- **Legendary relics, batch 3 (Build 206):** control, spells and conversion. 119 of 120 relics now work; only Viper's Crown waits for the summoning spells. Every number is in `R6`.
  - **Puppetmaster's Crown:** for 10 s the enemy general and army obey the user.
    - The victim can't give orders, cast, use relics, ability, sprint, duel or withdraw.
    - Its computer stops commanding it, and its general walks into the user's army.
    - If you use it, your order buttons command their army. If the computer uses it, their army holds.
    - A purple bar shows the countdown on desktop and phone, and the VR HUD shows the same message.
    - It ends early in a duel.
  - **Thief's Hand:** for 15 s the relic button becomes a second spell button that casts your own spell paid with the enemy general's MP.
    - It's T or the HUD button (now labelled "Steal-cast" with a countdown) on desktop and phone, V on the keyboard, and B or the right stick click in VR.
    - Your charges and cooldown apply, your MP is untouched, and the normal spell button still casts as usual.
    - The computer casts with stolen MP whenever it can.
  - **Crystal Usurper:** for 20 s each crystal the enemy takes works for you (attacks land on them, boons go to you). The banner first shows the normal claim, and the truth comes 1.6 s later.
  - **Void Mirror:** for 10 s each enemy general spell is paid by them but cast back from your side: attacks hit their own army, and blessings and summons serve you.
  - **Tyrant's Mirror:** once per battle, copies the enemy's Active relic at full strength (targeted ones aim for you), without spending your own.
  - **Chaos Prism:** each spell has a 20% chance of a free bonus random spell. It ignores cooldowns, costs nothing and can't chain.
  - **Treason Stone:** after the first 20 s of a round, 20% of the surviving permanent enemy troops change sides where they stand, in their own squad.
    - At the end of the round, troops of your general's type join him up to his limit, and the rest go to friendly reserves (rooms first).
    - In a skirmish there are no castles, so the rest are let go.
    - The soldiers are counted once, and their slots return to their own army afterwards.
  - **Conqueror's Debt:** winning a duel wins over 50% of the enemy's surviving permanent troops, with the same rule for joining and reserves.
  - **Relic Lab:**
    - 11 new battle tests (76 in all), including your inputs being blocked under the Crown with the on-screen countdown, and the redirect of your orders.
    - 1 new automatic check (98 in all): troops won by conversion in the campaign are neither duplicated nor lost, and no reserve goes over capacity while there's room.
  - **Fixes:**
    - Turned soldiers no longer leave an extra unit slot on the other side in later battles.
    - The temporary-squad test now judges the squad at the moment it means to.
- **Legendary relics, batch 2 (Build 205):** summons, undead and transformations. Every number is in `R5`.
  - **Rules for these relics:**
    - Undead are temporary, keep the type they had in life, last until the round ends and count toward the general's troop limit.
    - Spectral troops are temporary, last 20 s and don't count toward the limit.
    - None of them earn rewards, raise further undead, can be resurrected or enter reserves.
  - **Necromancer's Bell:** up to 25 of this round's fallen rise as undead where they fell. They're taken off the list of the dead, so they can't be raised twice.
  - **Gravedigger's Lantern:** spectral copies of every soldier lost this round fight again for 20 s.
  - **Reaper's Scythe:** each enemy soldier your troops kill has a 15% chance to rise as an undead ally of its type. Each soldier can only rise once, and only while you're under your troop limit. Kills by undead, spells or relics raise nothing.
  - **Deathless Legion:** when your last soldier falls, those lost in the previous 15 s return as spectral warriors for 20 s, so the round goes on.
  - **Titan's Horn:** a spectral giant fights for 30 s.
    - It walks to the thickest group of enemies and sweeps every 1.5 s over a radius of 3, knocking enemies back.
    - Enemies around it wear it down (it's as tough as about 30 soldiers).
    - Its kills give no rewards.
  - **Dragon's Bargain:** costs half your general's remaining HP (refused at 1 HP, and it never kills him). The dragon then crosses the field again and again for 30 s under computer control, breathing on the enemy. Its kills give no rewards, and Blackthorn Covenant doesn't count them as an enemy spell.
  - **Dragonlord's Sigil:** 30% of your surviving permanent non-dragon troops become Dragons until the round ends, keeping their share of health.
  - **Doppelgänger's Gambit:** both armies take each other's troop types in proportion for 20 s, keeping their share of health. Survivors change back, and ground troops caught over rough ground return to their general.
  - **Pandora's Box:** three different effects from the six. The general never drops below 1 HP, and the undead it raises respect the troop limit (the result says how many fit).
  - **The computer** uses all of them, and the description of each is up to date.
  - **Fixes:**
    - Summoned and teleported squads now start with the order the army is actually following, not the computer's latest choice before it reached the squads.
    - That was why "The computer commands its temporary squad like any other" kept failing.
    - Three timing-sensitive tests no longer depend on how long a test battle lasts.
  - **Relic Lab:** 11 new battle tests (65 in all), including interactions: undead can't be revived, and kills by undead or Worldbreaker raise nothing.
- **Legendary relics, batch 1 (Build 204):** 15 more Legendaries work. Every number is in `R4`.
  - **New rules for all Legendaries:**
    - Kills made by temporary troops, by soldiers turned against their own side, or by a relic's destruction give no XP, spell charges, berserk meter or kill streaks, and count for no relic.
    - Resurrection only brings back permanent soldiers who died this round.
    - "Until the battle ends" now means until the current general's round ends (Necromancer's Bell and Dragonlord's Sigil descriptions updated).
  - **Actives:**
    - **Black Sun:** for 20 s, enemy troop attacks (on troops and on your general) miss half the time, and your troops move 25% faster.
    - **Shatterstone:** destroys the crystal at the aim point. The computer destroys the crystal the enemy is closer to.
    - **Soul Anchor:** teleports your general to the aim point on your own half. The computer uses it to escape when wounded and surrounded.
    - **Labyrinth Stone:** raises a 10-wide magic wall at the aim point for 15 s, across the line between the armies.
      - It blocks soldiers and generals of both armies, flyers included, but not arrows or spells.
      - It's refused on troops, generals or crystals.
      - The computer puts it between its general and the enemy squad coming for him.
    - **Astral Gate:** sends half your troops (whole squads first) to the aim point, where they hold as their own squad. The computer sends them behind a wounded enemy general.
    - **Chalice of Discord:** 30% of enemy soldiers attack their own side, general included, for 15 s.
      - They ignore orders and crystals.
      - Anyone they strike fights back.
      - Their kills give nobody rewards.
    - **Mirror of Transmutation:** the enemy's strongest troop type becomes infantry for 20 s, keeping its share of health, then changes back.
    - **Hourglass of Reversal:** permanent soldiers on both sides who died in the last 10 s rise where they fell, at full health.
  - **Passives:**
    - **Soul Exchange:** once per battle, below 25% HP, swaps HP percentages with a healthier enemy general. Against a killing blow it saves him half the time. It works in duels.
    - **Crown of the Fallen King:** below 10% HP, troops get +50% damage and +50% defense, and their morale can't drop for 15 s.
    - **Soulbound Standard:** a killing blow is stopped by sacrificing 25 troops, and he returns to 25% HP. It needs 25 permanent troops and works in duels.
    - **Worldbreaker Seal:** below 10% of your starting troops, 30% of the surviving enemy troops are destroyed.
    - **Blackthorn Covenant:** if one enemy general spell kills at least 25% of your surviving troops, their general loses 20 HP (never below 1) and 8 MP.
    - **Shattered Aegis:** the first attacking crystal the enemy takes (Cyclone, Thundercloud, Meteor Shower, Dragon's Wrath) can't hurt your army or general for 20 s, including that one.
    - **Phoenix Down:** below 25% of your starting troops, 30% of the soldiers lost this round return.
  - **Clean-up:** walls, turned and changed soldiers and the list of the dead are cleared every round.
  - **Relic Lab:** 19 new battle tests (55 in all), including the reward rule for temporary troops, aim-point refusals that don't spend the relic, the computer's crystal choice, and clean-up between rounds. Battle tests can now be filtered by section.
  - **Flaky test fixed:** "The computer commands its temporary squad like any other" (it also failed now and then on Build 203) now checks that the squad follows the army order and is among the squads the computer commands, instead of comparing it with squads that had their own orders.
- **Ascension relics (Build 203):** the seven Ascension Legendaries now work: Alchemist's Heart, Titan's Blood, Adamantine Soul, Astral Chalice, Eternal Flame, Emperor's Legacy and Philosopher's Stone.
  - **Earning levels:** a level counts for a relic when the general wore it for at least half of the XP that level took (`ASC.thr`).
    - If XP spans several levels at once, it is split level by level.
    - Progress toward the current level is shown in the equip panel.
  - **Bonuses per counted level:**
    - +3 max HP;
    - +1 Attack;
    - +1 Defense;
    - +3 max MP (no extra charges);
    - +5 troop limit (no free troops: the limit rises, the troops don't);
    - +3% spell power.
  - **Permanent:** the bonuses stay when the relic comes off, aren't added twice when it goes back on, and carry into the next Age.
  - **Turned generals:** a general who changes sides gets his own copy of the record.
  - **Multiplayer:** guests see the same bonuses.
  - **Eternal Flame:** sprinting drains less stamina and stamina recovers faster, with diminishing returns.
    - Drain is cut by 8% at 1 level, 25% at 5 and 32% at 9, and is never cut by half.
    - Recovery is +17% at 1 level, +50% at 5 and +64% at 9.
    - Recovery from every source together, including Swiftmail, is capped at 2.5 times normal.
- **Reserve overflow:** leftover won troops now go to the nearest friendly reserve with room, then to the next nearest, until all are placed.
  - Only if every friendly reserve is full do they go to the nearest one past capacity, so no troops are lost.
  - That reserve then refuses stores and recruits until it is back under capacity.
- **Relic Lab:** 11 new automatic checks (97 in all), covering:
  - the 50% rule;
  - XP that spans several levels;
  - each relic's bonus;
  - unequip and re-equip;
  - a new Age;
  - no free troops;
  - Eternal Flame's limits with Swiftmail;
  - turned generals;
  - multiplayer sync;
  - overflow order;
  - that overflow can't be farmed.
- **Castle reserves (Build 202):** every castle now keeps a reserve of troops.
  - **Storing and drawing:** a general stationed at the castle can store his troops there or draw from it. Both are free and instant.
    - A general only draws troops of his own type, so there are no mixed armies.
    - Drawing stops at his troop limit.
    - Temporary troops never enter a reserve.
  - **Recruiting:** you can recruit straight into a reserve at the normal price (5 troops per gold piece), in any type that one of your generals at that castle leads.
  - **Capacity:** 300 troops, or 600 at a capital, plus 100 for each wall level. A slot for future upgrades adds 200 each. All of these numbers are in `RSV`.
  - **Conquest:** the reserve belongs to the castle, so whoever takes the castle takes the troops.
  - **New Age:** every reserve troop you hold moves to Highmere, even past its capacity. Drawing still works there, but storing and recruiting wait until there is room.
  - **No upkeep** for now.
  - **Where to find it:** the reserve actions are in the castle market on desktop, phone and VR.
    - Actions to draw troops are listed first, for the generals you have ticked or else the two who need troops most.
    - Actions to store troops appear only for the generals you have ticked.
    - The castle panel and the VR castle board show what the reserve holds against its capacity.
    - The VR market now shows 8 rows and adds a "More…" row when there are more items.
  - **Computer kingdoms:** they follow the same rules.
    - They draw from reserves before paying to reinforce.
    - When they have gold to spare, they stockpile at border castles (castles next to one they don't hold).
  - **Multiplayer:** reserves are synced to guests along with the rest of the castle state.
  - **Troops won in battle:** a shared function, ready for Treason Stone and Conqueror's Debt, handles them. Troops of the general's own type join him up to his limit, and the rest go to the nearest friendly castle's reserve. They go there even past its capacity, so no troops are lost.
  - **Relic Lab:** 14 new automatic checks (86 in all), covering:
    - capacity;
    - that no troops are created or lost;
    - that generals draw only their own type, and only at their limit;
    - that only stationed generals can use a reserve;
    - capacity limits, recruit price, and conquest;
    - carrying reserves into a new Age past capacity;
    - a new campaign starting empty;
    - troops won in battle;
    - the market rows;
    - the computer's use of reserves;
    - multiplayer sync.
- **VR B button:** B on the right controller now uses your active relic. The trigger still casts magic, and clicking the right stick still works too.
- **Relic system hardening (Build 201):** checks and fixes before Stage 4.
  - **Battle tests in the Relic Lab:** a new "Run battle tests" button runs 36 scripted tests (about a minute), each in its own short watched battle with random events and the computers' relic use switched off. Results go in the Lab panel and Copy results.
    - The 16 interaction tests: relics with spells, crystals, temporary troops and how rounds end.
    - 15 targeted tests for effects that rarely come up by chance, including Doppelgänger Mask, Martyr's Ring, Warlock's Ember, Witchfinder's Eye, Coward's Gambit, Sovereign's Edict, King's Ransom, Horn of Pursuit, Hourglass of the Undying, Blood Pact, Traitor's Dagger, Scorpion's Sting, Huntsman's Whistle and Berserker's Heart.
    - 5 safeguard tests:
      - nothing carries into the next battle;
      - temporary squads take their own orders;
      - the computer commands its temporary squads like any other;
      - killing temporary troops gives no charges, XP, berserk meter or relic counts, and illusions can't kill;
      - the Raise crystal only brings back fallen permanent soldiers.
  - **Doppelgänger Mask:** the computer no longer knows where your hidden general is. Its spells, its troops' pathing and a duel-seeking general all go by the decoy.
  - **Fix:** Martyr's Ring never triggered, because the army's starting size was counted before the soldiers were on the field.
  - **Fix:** leaving a battle part-way could leave soldier slots marked as temporary, so a later battle could treat real soldiers as temporary. Every temporary mark is now cleared however a battle ends.
  - **Fix:** Berserker's Heart's 25% stamina cost when it ends was never applied.
  - **Sovereign's Edict:** now widens every crystal spell (meteor storms, thunder clouds, cyclones, dragon's wrath and crystal blasts). Stormglass Orb now only widens general spells.
  - **Plaguebearer's Ring:** now poisons around every spell kill, so Arrow Storm, Dragon's Breath and crystal spells count as well as blasts.
  - **Kills by temporary troops** don't count for Gravekeeper's Tally.
  - **Descriptions** of 12 Rare relics now say exactly what they do (where Gravity Well opens, what Iron Maiden blocks, what Mimic's Eye adds, when King's Ransom, Crystal Ward and Jester's Coin can be used, and more).
- **Relics, Stage 3 of 4 (Build 200):** 37 Rare relics now work, so 79 of the 120 are built. Every Common, Uncommon and Rare relic works except Viper's Crown, which waits for summoning spells (planned to come with the perk system).
  - **Temporary troops:** the game now tells permanent troops from temporary ones (illusions now; summons, spectral and undead troops later).
    - Temporary troops are never kept after a battle, never counted as the general's troops, and can't be sacrificed.
    - Their deaths don't lower morale or count for casualty relics.
    - They form their own squad under the army's orders.
    - A round goes on while any of them are still fighting.
  - **New Actives:**
    - Blood Pact, Echoing Blade, Spellbreaker's Seal and Harbinger's Hourglass
    - Berserker's Heart: no retreat or withdrawal while it lasts, and stamina is lost afterwards
    - Iron Maiden: the caged general can't move, cast, use his ability, give orders, duel or be hurt
    - King's Ransom: sacrifices permanent troops only
    - Crown of Winter and Crystal Ward: Crystal Ward also guards against hazards next to a crystal
    - Jester's Coin, and Hourglass of Ruin: the next spell freezes the whole enemy army
    - Phantom Legion: 40 illusions that spells pass through; three hits make one vanish
    - Gravity Well: opens where you point
    - Widow's Veil: veiled soldiers can't be targeted, attacking reveals them, and blasts still land
    - Gorgon's Eye: stone soldiers can't be hurt
    - Siren's Lyre, Stallion's Crest, Trickster's Hourglass and Doppelgänger Mask
  - **New Passives:** Gambler's Dice, Coward's Gambit, Mirror of Vengeance, Martyr's Ring, Gravekeeper's Tally, Carrion King's Crown, Phoenix Standard, Bloodied Crown, Prism of Fortune, Hourglass of the Undying, Dread Sovereign's Crown, Crown of the Eclipse, Resonance Bell, Usurper's Signet, Plaguebearer's Ring, Sovereign's Edict, Mimic's Eye and Traitor's Dagger.
  - **Mimic's Eye:** when you use your troop ability, the enemy's ability bonuses apply to your troops as well.
  - **Traitor's Dagger:** a 25% chance after a duel win that the beaten general joins you, just as a persuaded general does.
  - **The computer** uses every new Active at sensible moments, and aims Gravity Well at the thickest enemy cluster.
  - **Testing:** 72 automatic checks, and 74 effects measured correctly in 18 battles. 16 new interaction tests in real battles cover relics with spells, crystals, temporary troops and how rounds end.
  - **Fix:** an Iron Maiden cage no longer carries into the next battle.
- **MP balance (Build 199):**
  - **Spellthief's Lantern** steals up to 6 MP.
  - **Ashen Hourglass** stops the enemy general's MP refill completely for 30 s.
  - **New descriptions, ready for later stages:** Gravekeeper's Tally (1 MP per 10 kills), Carrion King's Crown (2 MP per 20 deaths) and Blackthorn Covenant (20 HP and 8 MP).
  - **Fix:** spell-survival chances now combine as separate chances, as the spec says: Ward of Ash 20% with Spellcatcher's Vial 50% gives 60%, not 70%.
- **Horn of Pursuit settled (Build 198):** the winning general holds his ground during a pursuit, so the Horn no longer has a general speed bonus. It gives your troops +30% chase speed and +30% damage to the fleeing general for 10 s, and its description says so.
- **Stage 2 corrections (Build 197):**
  - **Windwalker's Boots** is built, so all 40 Common and Uncommon relics now work. For 10 s your troops ignore enemy soldiers in their way and press on to their destination: their Move or flank point, otherwise the enemy's archers, otherwise his general. They can still be hit and still take crystals, get no extra speed, and fight normally on arrival and when it ends.
  - **Horn of Pursuit:** also gives the general +30% speed. The winning general doesn't move during a pursuit yet, so in practice it's the troops (measured ×1.25 while still accelerating) and the +30% damage to the fleeing general (7.8 → 10.1 HP per hit).
  - **Scorpion's Sting:** the poison can now kill, which ends the duel.
  - **Last Laugh:** now counts crystal spells as well as general spells.
  - **Spell kills:** every spell kill now goes through one place (blasts, lightning, meteors, eclipse strikes, dragon breath, arrow storms, crystal spells). Before, Ward of Ash, Spellcatcher's Vial and Last Laugh only saw a small share, mainly arrow storms.
  - **Thunderstone** still never moves generals.
  - **Refresh:** a general at a friendly castle has his spent relics refreshed at once; there's no wait for the week.
  - **Stormglass Orb:** its +10% spell area now works on blasts, lightning, meteors, eclipse strikes, dragon breath and arrow storms.
  - **Clearer messages:** "No magic" now says whether the spell charge or the MP is missing.
  - **Relic Lab:** 5 new checks (57 in all), plus a targeted Horn of Pursuit test in a real pursuit.
- **Relics, Stage 2 of 4 (Build 196):** 28 Common and Uncommon relics now work, which makes 42 built in all. Only Windwalker's Boots is held back, waiting on a design decision.
  - **Active relics:** the relic button (T, the HUD button, or right stick click in VR) can be used once per battle, during the field fight or the pursuit, never in a duel.
    - A completed battle, or a week at one of your castles, makes the relic usable again. A battle you withdraw from does not.
    - If a relic can't work right now (Quickening Stone with no crystal forming, Panic Bell with no enemy retreating, Warlock's Ember in the first 20 s), it says why and stays unused.
    - The button shows "(spent)" once it's been used.
  - **The 19 Actives:** Rallying Horn, Second Wind, Battle Standard, Field Medic's Satchel, Stonewall Charm, Warcry Pendant, Dustveil Amulet, Warlock's Ember, Quickening Stone, Thunderstone, False Retreat, Spellcatcher's Vial, Panic Bell, Sapper's Spike, Vanguard's Beacon, Spellthief's Lantern, Ashen Hourglass, Horn of Pursuit and Huntsman's Whistle.
  - **The 9 Passives:** Ironroot Band, Steadfast Buckle, Veteran's Medal, War Drummer's Charm, Vampire's Fang, Executioner's Axe, Scorpion's Sting, Last Laugh and Fateweaver's Knot.
  - **New mechanics:**
    - Attack misses (Dustveil).
    - Knockback for living troops: Thunderstone throws them back; Vanguard's Beacon and Ironroot Band resist it.
    - Panicked troops flee and come back instead of leaving the field.
    - Crystal countdowns can be halved or paused.
    - MP can be stolen, and its refill slowed.
  - **Bonuses stack:** percentage bonuses add up, as the spec says. Every number is in R2.
  - **Computer:** it uses its Active relics when they suit the moment, with aggressive generals quicker to act. It also fires them before a losing round ends rather than waste them.
  - **VR relic board:** it now shows the full name, kind and description of the relic you point at (or picked), so you can read before choosing. The Sell button is no longer cut off.
  - **Relic Lab:** 7 new Stage 2 checks (52 in all). The battle check now gives each general an Active as well as a Passive and keeps going until all have been seen; in testing, 47 effects measured correctly in 12 battles.
- **Spread keeps its spacing (Build 195):** a Spread army no longer bunches up as it charges. Each soldier advances straight ahead in his own lane and turns in on his foe only for the last few strides. A soldier who meets an obstacle, or sees a rock, wall, cliff or lava within 14 strides ahead in his lane, paths around it as before until his lane is clear. The distances are in SPREADK.
- **MP pool (Build 194):** generals now have MP as well as spell charges, ready for the MP-based relics in Stage 2.
  - **A spell needs both:** a charge (the gauge that refills during battle, now labelled CHG) and MP. Most spells cost 10 MP; Dragon's Breath and Eclipse cost 20.
  - **Max MP:** 20 + 2 per level (Lv 5 = 28, Lv 10 = 38). It refills 0.15 per second in battle, and the mana crystal fills it.
  - **MP carries between battles like HP:** a general who casts a lot arrives at his next fight low. Each week at a castle he recovers the same share as his HP (more when the castle rests), and Reinforce refills it. Levelling up adds 2.
  - **Shown in:** the battle HUD (blue MP bar under CHG, MP on the spell button), the VR HUD, the castle panel (MP number and a blue bar), the castle board in VR and the general choice before each round. "Not enough MP" tells you when a charge is ready but MP isn't.
  - **Relics:** Wyrmheart's +20% now goes to max MP, and Witchfinder's Eye cuts the MP cost (10 → 8). Mana Pearl still adds a charge. The Equip preview shows spell charges, max MP and spell MP cost.
  - **Balance:** in watched battles spells drop from about 4.8 to 3.1 a minute with full MP, fewer when generals arrive tired. The computer follows the same rules.
  - **Every number is in MPCFG.** The Relic Lab has six new MP checks, and its battle check measures max MP and MP spent per spell.
- **Relic tests in Skirmish (Build 193):** a quick way to check the whole Stage 1 relic system.
  - **Relic tests button** (Skirmish screen) opens the Relic Lab:
    - **Run automatic checks:** builds a throwaway campaign in memory (nothing is saved), runs 40 checks and marks each pass or fail with what was measured. The checks cover the registry, equipping, loyalty, limits, reward odds, dungeon rewards, the merchant, captured and fallen kingdoms' relics, computer kingdoms, the battle formulas and next-Age carry-over.
    - **Battle check (watch):** AI-vs-AI battles at 4x where each general wears a different built Passive. It keeps rematching until every built relic has been measured in a real battle (usually 3–5 battles).
    - **Relic test campaign:** every built relic in your vault (Commons twice), 5000 extra gold, the merchant waiting at Highmere and relics for the computer kingdoms, for trying the Equip panel by hand on desktop, phone and VR.
    - **Check by hand:** a list for the things only a person can judge, with remembered ticks, and Copy results for sharing.
  - **Skirmish relics:** now Random, None or Choose. Choose gives every general an Active and a Passive picker, plus "Spread built Passives".
  - **Relic check readout:** an optional box (and a board in VR) that measures each relic live as the battle code uses it: stats, spell max and start, morale, troop damage, spell cost, ability cooldown, spell power, stamina, duel time and damage, Ward of Ash saves and the relic button.
  - **Fix:** carrying a relic into the next Age no longer gives the +20 first-time loyalty bonus again.
  - **Fix:** a new Age now loads your carried-over relics and vault before handing out the computer kingdoms' starting relics, so a Legendary you carry can't also go to them.
- **Relics, Stage 1 of 4 (Build 192):** the foundation of the new relic system.
  - **Registry:** all 120 relics are defined as data (60 Active, 60 Passive; 10 Common, 10 Uncommon, 20 Rare, 20 Legendary of each), with a self-check that runs at start-up.
  - **What works in this stage:** 14 relics. The 13 old relics became their matching Passive relics, plus Witchfinder's Eye. Wyrmheart and Ward of Ash have their new effects.
  - **Only built relics drop:** relics that aren't built yet never drop. One you already own is marked "arrives in a later stage".
  - **Two slots:** every general has one Active and one Passive slot. The old relic special moves are gone; the relic button (T, or right stick click in VR) is now for Active relics, which come in Stage 2.
  - **Vaults:** each kingdom has a shared vault, with ownership limits (Common and Uncommon 4 per kingdom, Rare 2, Legendary 1 in the whole world).
  - **Equip panel:** an Equip button sits on every general in the castle panel. It opens next to the castle panel on desktop, over it on phones, and as its own board in VR. It has the two slots, Active/Passive tabs, rarity filters, sorting, owned/free/worn-by counts, full descriptions, current → projected stats, swapping, taking a relic from another general and selling to the merchant. Changes are only allowed at your own castles.
  - **Loyalty:** a general gains +20 loyalty the first time he receives each relic type.
  - **Where relics come from:**
    - Won battles roll on the S–D rank tables, scaled by how strong the beaten army was (relic chance capped at 80%).
    - Castle Search weeks roll on the C table.
    - The wild dragon still gives Wyrmheart, and only the dragon does.
    - Dungeon bosses give one guaranteed Uncommon-or-better relic the first time. Hidden vault chests use the hidden-treasure tables, with the rarity fixed when the map is made.
    - The wandering merchant keeps a stock of 3–5 relics between visits (75% Common, 25% Uncommon). It sells at 100 / 300 G, buys back at 50 / 150 / 500 / 1,500 G, and refills sold slots weekly.
  - **Spoils:** relics move with captured or executed generals and fallen kingdoms. Any copy over a limit becomes gold.
  - **Computer kingdoms:** they get the same vaults, rewards and limits, and re-equip their generals each week to suit their troops and personality.
  - **Next Age:** carry-over keeps equipped relics, the vault and the relic loyalty history; older saves convert automatically.
  - **Developer tools:** add ?dev to the address for a Relic dev panel (grant, force a rarity, simulate reward odds, Legendary owners, inspect a general), or use window.relDev in the console.
  - **Castle panel:** its styling, lost back in Build 24, is restored.
- **Dragons face forward, triggers fixed (Build 191):**
  - **Flyers:** dragons and harpies in battle now turn to face the way they're flying, so a dragon no longer flies tail-first or breathes fire out of the wrong end.
  - **VR triggers:** the game now reads which hand pulled the trigger from the trigger event itself. Before, after a controller dropped out and reconnected (headset sleep, tracking loss), both triggers could act as the left one and pause the war map, instead of the right one selecting.
- **Troops learn from the lava (Build 190):** on volcano maps, troops no longer keep piling into the lava at the same spot.
  - **Danger marks:** where soldiers have gone over the edge, or where molten rock from an eruption is burning on the ground, paths now cost more. After a few losses the rest of the army takes another way, such as the other bridge or around the burning patch.
  - **Lasts a while:** the mark from a fall fades after about 25 seconds, and burning patches count while they're still hot.
  - **Keeping back:** troops near a spot where others fell keep back from the edge, so crowd pushes send far fewer over.
  - **No straight lines into lava:** close-range moves no longer go in a straight line into the lava.
  - **Result:** in test battles on the volcano map, losses to lava dropped from about 45 per battle to about 18. Some still go over in the first crush at a bridge, as intended.
- **Results labels (Build 189):** after a battle, a general is listed as "Captured" only if they were taken prisoner. One who went over to the other side, during the battle or after it, is listed as "Defected".
- **Winning frees captured generals (Build 188):**
  - **Freed generals:** if one of your generals is captured during a battle and you go on to win it, they're freed, and the same goes for the enemy when they win. Freed generals come back hurt (30% health) with no troops, and can't march for three weeks while they recover. The results screen marks them "Freed".
  - **Turncoats:** generals who switched sides mid-battle aren't freed. They follow the side-switching rules.
  - **Refusals:** a captured general who refuses to join now "refuses to serve you and is taken prisoner" (it used to say "executed", though they were actually kept prisoner). Their fate is still decided later through ransom demands.
- **Fix: the same general on both sides (Build 187):** a general who turned traitor mid-battle and was then captured back (or escaped), or an enemy you persuaded mid-battle who was then captured again, could stay alive on both sides after the battle, so you'd meet Tamsin with Tamsin. Generals who change sides during a battle now go through the same end-of-battle rules as everyone else. As a safety net, if two live copies of one general ever exist, the newer one is kept.
- **Caves found on the road (Build 186):** your armies marching between castles sometimes find a cave beside the road (about a 1 in 8 chance per stretch of road, at most one find per week, up to three road caves at once, from week 2). So several dungeons can be on the map together.
  - **Each cave:** its own fresh random map, marked CAVE (the castle dungeon is marked DUNGEON).
  - **Who can go in:** you can send an expedition from either castle at the ends of that road, if it's yours. Rivals holding either end can send expeditions too.
  - **Like the castle dungeon:** rivals claim a cave left for four weeks. A cave closes when its sanctum is claimed, but no new cave replaces it on a timer.
  - **The castle dungeon:** works as before, one at a time, and a new one opens a week or two after the last is finished.
- **Fresh maps only (Build 185):** every new dungeon on the war map is a freshly generated random map, still validated like every map. Maps approved in the Lab are no longer used on the war map. They stay available in the Lab, and a map pinned with "Test on war map" still goes first.
- **Random dungeon maps (Build 184):** each new dungeon now uses a random map, not the next one in order. It's one of the approved maps not finished yet (built in, or approved in this browser's Lab), and once those are used up a freshly generated one. A map pinned with "Test on war map" still takes priority.
- **Dungeon site fixes (Build 183):**
  - **New campaigns:** starting a new campaign (from the title screen or "fight again") now clears the previous campaign's dungeon site and dungeon records. Before, a new campaign could carry over a dungeon that was already finished, or a "next dungeon in week N" timer from the old one.
  - **Closing on the way out:** leaving a dungeon only closes its site if the sanctum was claimed during that visit.
  - **Older saves:** for a dungeon carried over from an older save, closing on the way out now checks the dungeon record itself rather than its depth setting, so it can't miss.
- **The war goes on above (Build 182):**
  - **Time underground:** the war map's clock keeps running while you're in a dungeon, at a slower rate of a week about every four minutes. The dungeon header shows the current week, and a banner tells you when a new week starts above. Pausing the war map before going down keeps time stopped.
  - **Courier:** when a battle you're part of breaks out above ground, a little courier in a blue cloak runs down the way you came, holding a sealed note. Nothing can touch him. He hands the note to your general, the dungeon freezes, and a dialog tells you who is attacking where. "To battle!" (or a trigger in VR) takes you up to fight it as normal. When the battle is over you're back underground, exactly where you were, on the same floor.
  - **Undefended castles:** a castle with nobody fit to defend it falls without a battle, and you just get the news below.
  - **Generals underground are away:** they don't defend their castle while they're down there. If their castle falls while they're below, they head for your nearest castle when they come up. Troops their castle raised while they were away are kept.
- **Rivals claim neglected dungeons (Build 181):** if a dungeon is still unfinished four weeks after it opened, the nearest rival kingdom moves in to claim it, wherever its castles are.
  - **The expedition:** it sends up to five generals (never more than the dungeon admits). It picks someone able to handle each required obstacle first, then its strongest.
  - **Determined:** a claiming army doesn't give up after a quiet week. It fights through every guard group, and it hacks past obstacles it has no ability for, losing men doing it.
  - **Fresh waves:** if it's beaten back, a fresh expedition goes in the next week and starts from the deepest floor the last one reached. Kills stay dead, so each wave gets further.
  - **Racing them:** once it plunders the sanctum the dungeon closes as usual, and the next one opens elsewhere a week or two later. You can still go in and race them; you'll meet them down there.
- **Dungeons appear on the map (Build 180):** there is now one dungeon on the war map at a time, sitting beside a castle.
  - **How long it stays:** it stays put until its sanctum is claimed, by you or plundered by a rival. Then it falls silent, and a week or two later a new one opens beside a different castle (any owner, unclaimed castles included), using the next map. The first dungeon of a campaign opens in your lands.
  - **Who can enter:** you can send an expedition from the castle it's beside, or from any of your castles on a road next to it, whichever has the most fit troops. If you hold neither, clicking it tells you which castle to take. Rival expeditions only come from nations that hold the dungeon's castle or one next to it.
  - **Lab test maps:** a map pinned with "Test on war map" takes over the current dungeon in place.
- **Deeper dungeons (Build 179):**
  - **Depth:** dungeons can now be up to 10 floors deep. The seed decides: most are 3–6 floors, about one in six reaches 9 or 10, and a few are still 1–2. Every floor is built and validated like before. The Lab's Floors setting goes up to 10, and the Lab's rival-floor picker lists every floor.
  - **Deeper means harder:** from depth 4 down, monsters gain about 6% health and damage per floor (up to +60%), and elites get more common, with more of them per group.
  - **Starting deeper:** coming back to a dungeon puts you straight on the deepest floor you've reached before (until its sanctum is claimed). The stairs up still lead back to earlier floors.
  - **Saves and approvals:** dungeons already in a save, and maps you approved in the Lab, keep the depth they had.
- **Next dungeon, click to deselect (Build 178):**
  - **Next dungeon:** once a dungeon's sanctum has been claimed (by you, or plundered by a rival), the entrance on the war table moves on to the next approved map. It uses the maps built into the game, then the ones you approved in the Dungeon Lab, in order. A map pinned with "Test on war map" is used until it's finished, then the approved list takes over. When every approved map is finished, the entrance falls back to freshly generated (still validated) dungeons. Coming back from a finished dungeon tells you where the entrance leads now.
  - **Deselect:** clicking or pulling the trigger on the castle (or army) you already have selected deselects it.
- **Dungeon bestiary and encounters (Build 177):** dungeon enemies are now monsters, kept separate from kingdom troops. Troops only show up in a dungeon with a real rival general.
  - **Bestiary:** 101 monsters (the 100 from the spec plus the Necromancer) are defined as data: family, tier, role, behaviours, spawn weight, earliest floor, resistances, loot and sprite. **32 are playable**, including all ten on the first list: Skeleton Warrior, Bone Archer, Giant Bat, Cave Spider, Slime, Mimic, Necromancer, Burrowing Worm, Gelatinous Cube and Stone Golem. The other 69 are design entries only. The generator never spawns them, and the Lab's new **Bestiary** page shows each one as *planned* with its unbuilt behaviours struck through.
  - **Behaviours (shared building blocks):** chase, melee, ranged, keeping distance, swooping, flying, webs that pin a squad, hiding in ambush, burrowing and erupting, splitting, skeletons reassembling (smash the bones to stop it), zombies rising once, summoning from corpses, engulfing, mimics, charging, fleeing, guarding a spot, territory, patrols, poison, exploding on death, healing allies and statues that wake when you get close.
  - **Ecosystems:** each dungeon type has its own monster families. The Crypt is mostly undead, with gothic horrors and rare constructs, and a Lich boss. The Lair is now a *Natural Cavern* of cave creatures, slimes and fungi, with a Burrowing Worm boss. The Fortress has constructs and underground folk, with some undead, rare demons, and a Stone Golem or Minotaur boss.
  - **Encounter types:** groups are bought from a strength budget sized to the expedition and danger. Types are guards, patrols, ambient wildlife (slower to notice you, not counted as fights for pacing), mimic chests, two families already fighting each other, and the sanctum boss. Bosses lash out with a shockwave and call help at two thirds and one third health. Monsters of hostile families fight each other, not just you.
  - **Damage types:** troop attacks and spells now have an element (slash, pierce, blunt, magic, fire, lightning, holy), and monsters resist or take extra from them. For example, a Golem shrugs off swords but cracks under monks' blows.
  - **Loot:** monsters drop a little gold and the odd curio, and a mimic holds its chest's gold. Killed groups stay dead, and summoned or split monsters drop nothing, so there's nothing to farm.
  - **Old saves:** dungeons from before this build repopulate once with monsters.
- **Darkness removed (Build 176):** the black blocks over unexplored rooms are gone and the whole floor is visible again, and spells can be cast anywhere in range again. Only the map still hides rooms you haven't entered (with the corridors next to the rooms you have), filling them in as you explore.
- **Darkness, crushing boulders, deeper rivals (Build 175):**
  - **Darkness:** as in Castle of the Winds, every room you haven't been in is a block of darkness, walls and all. A corridor lights up as soon as you've been in either room it joins, so you can see the doors leading out. Walking in (or sending your squad in) lights the room, and the map only shows what you've lit. You can't cast into darkness ("You can't see into that room").
  - **Boulder:** a rolled boulder crushes every enemy soldier or monster in its path and flings the bodies aside. Enemy generals it hits take heavy damage. Your own troops are safe.
  - **Rival expeditions:** a single rival expedition can now be met on any floor. It is rarer than before (about a 2.5-8.5% chance per rival nation per week from week 3, depending on the leader's personality) and brings one to five generals (never more than the dungeon admits). Off-screen it works down through the floors, and in real time it takes the stairs down when it has explored a floor (you can follow it). If it retreats from a lower floor, it heads back to the surface. In the Lab you can pick up to 5 rival generals and which floor they're on.
- **Multi-floor dungeons (Build 174):**
  - **Depth:** a dungeon is now one, two or three floors deep (the seed decides, roughly a third each). Every floor is a full dungeon of its own, made and checked by the same generator and validation, with its own key-and-lock, twin plates, ability gates, vaults and guards. Each floor down is one step more dangerous.
  - **Stairs:** every floor but the last ends in a stairs room instead of the sanctum, and the sanctum with its guardians and altar is on the bottom floor. Walk onto the stairs (or press A at them) to take your general and his troops down or back up; you arrive at the matching stairs. Each floor keeps its own state (opened chests, cleared gates, dead guardians, rooms seen) while you're on other floors. Only the remaining troops of guard groups you left half-beaten come back at full strength.
  - **Display:** the HUD, the VR HUD and the map show the depth. The expedition screen says how deep the dungeon goes, and its required abilities cover every floor.
  - **Dungeon Lab:** each map shows its floor count with a tab per floor (map, gates and validation checks for that floor). A Floors menu can force 1, 2 or 3 floors for any seed, and approvals record the floor count.
  - **Not yet:** rival expeditions only explore the first floor for now.
- **Starfall is an explosion (Build 173):** in dungeons, Kaelen's Starfall is now a single star that streaks in at a steep angle and lands 0.2 seconds after you cast, exactly where you aimed. The impact is a white-hot flash, then a fireball using the battlefield's explosion frames, a shockwave ring racing out to the edge of the 3.6-unit blast, a spray of sparks and debris, a hard screen shake and a strong rumble in VR. It leaves a scorch mark that stays on the floor. Damage lands on impact, heaviest at the centre, throwing troops outward.
- **Obstacles leave physically (Build 172):** the boulder shifts and wobbles while your troops push, then rolls through into the next room and parks in a corner (or against the far wall if the corners are taken), where it stays on later visits. The barricade's planks are knocked flying and stay on the floor as debris. The locked and twin-plate doors rise up into the ceiling. Thornwood, seals and cursed mist still burn, dissolve or fade away.
- **Switch generals on the fly (Build 171):** the left trigger in VR (Tab on desktop, or the "Switch to …" button) instantly swaps your general for the next one waiting, right where you stand, with no menu and no pause. The general you switched out steps back into the waiting line with his surviving troops and his wounds, so you can cycle through your whole party and back. Retreat (B or Y in VR, Esc on desktop) still opens the menu for withdrawing a general for good or leaving the dungeon.
- **Fix: entrance door and pointing at gates (Build 170):**
  - **The door was in the wrong room:** since Build 166 the entrance door was sometimes placed past the first gate, so generals walked in on the far side of a boulder and couldn't push it from there. The door now always goes in one of the entrance hall's own walls.
  - **Pointing at gates in VR:** pointing at a closed gate, or the floor at its foot, now targets the gate itself (the laser turns gold), and A sends the right troops to it from up to 16 units away.
- **Dungeon deaths like the battlefield (Build 169):** soldiers and monsters killed in a dungeon die the way they do in battle. The blow throws them back (spells throw them higher), fliers drop out of the air, armour chips fly, and the body lies still, blinks and fades. Blood follows the same settings: the Blood slider sets how often and how big the stains are, the stains stay on the floor for the rest of the visit, and Ludicrous gore adds sprays, extra stains and the occasional burst.
- **Every dungeon spell rebalanced (Build 168):** Dragon's Breath is a real 11-unit cone that burns everything in front of the general and drives it back. Thunder Lance pierces everything in a 12-unit line, then arcs to the three enemies nearest where it ends. Arrow Storm drops two waves over a wider area. Into a fortress guard group (158 troops), one cast now takes out roughly: Starfall about half, Dragon's Breath 45-55%, Arrow Storm and Thunder Lance about 40%, and Ash Rain about 35%. Eclipse takes about a quarter and stuns, and Mending Light heals. Battlefield spells are unchanged.
- **Stronger dungeon spells (Build 167):** spells in dungeons recharge in 5 seconds instead of 9 and hit about twice as hard (power 30 + 8.5 per level instead of 24 + 3). Blasts throw enemies back from the centre and hit hardest in the middle. Starfall now drops one great star and two smaller ones around it, with a screen shake and a controller rumble. A level-7 Kaelen's Starfall cuts a fortress guard group roughly in half.
- **Dungeon door and retreat/swap (Build 166):**
  - **The door:** each dungeon has a great double door in a wall of the entrance hall, marked EXIT · WAY IN. Every general comes in through it, and it swings open as you approach. Walking up to it asks whether to send your general out.
  - **Retreat or swap, anywhere:** press B or Y in VR, Tab or Esc on desktop, or the "Retreat / swap general" button. The game pauses on a menu listing the generals waiting at the stairs. Pick one and your current general withdraws with his survivors while the new one walks in through the door. You can also **Leave the dungeon**, or **Stay** (B again, or Esc) to carry on. Rival expeditions also leave through the door.
- **VR dungeon view stays put (Build 165):** when you move the dungeon with the grips, it stays where you leave it. The table still slides along to follow your general, but keeps him at the spot you chose instead of snapping back to the default one. Rotating or zooming with the right stick now pivots around your general.
- **Taller, dressed dungeon walls (Build 164):** walls are nearly twice as tall, built of dressed stone courses with a carved frieze and plinth, a cornice along the top, and pilasters every few tiles. Each archetype has its own dressing: red banners in a fortress, glowing rune plaques in a crypt, lava veins in a lair. Walls on the near (camera) side of each room are cut down low, like the front of a diorama, so they never hide your troops. The locked and twin-plate doors are taller to match.
- **Dungeon combat and commands (Build 163):**
  - **Visible arrows:** archers fire real arrows that arc and point the way they fly, and mages fire glowing bolts. Every hit flashes.
  - **Aimed spells:** your spell lands where you aim. In VR that's where the right-hand laser points; on desktop it's the mouse (a gold ring shows the spot). On a phone, press the spell button, then tap the spot. Range is 14 units; aiming further casts as far as the spell reaches.
  - **Redirecting your troops:** in VR, point at the floor and press A to send the squad there. Each new press redirects them, and they march there before picking new fights. Pointing at a gate or sign within reach uses it instead. On desktop, right-click a spot.
  - **Gate labels:** every closed gate shows what it needs ("LOCKED: NEEDS A KEY", "HOLD BOTH PLATES", "NEEDS HEAVY PUSH"...). Pressing A at a twin-plate door sends your squad onto the far plate, so you only have to step on the other.
- **One general at a time, pick-up by touch (Build 162):**
  - **One at a time:** an expedition's generals go in one at a time, in the order you chose them; the rest wait at the stairs. When the one inside falls, is captured, or withdraws (the Withdraw button, Esc twice, or Y twice in VR), the game pauses and you choose who goes in next, or leave the dungeon. The new general starts from the last safe spot his predecessor reached (somewhere with no enemies close), and everything already done stays done. Rival expeditions work the same way: when their general is beaten or pulls back, the next one takes over.
  - **Pick-up by touch:** walking any general or soldier over a key or chest collects it, and reaching the altar claims the sanctum once its guardians are dead. Walking up to a clue sign shows its text. The HUD lists what you've found.
- **Dungeon keys (Build 161):** a key is picked up as soon as any of your generals or soldiers steps on it (rival expeditions too), and a locked door opens by itself when one of your generals or soldiers reaches it while you hold a key. A and E still work on both.
- **Dungeons: rival expeditions, map, Lab play mode (Build 160):**
  - **Rival kingdom expeditions:** from week 3, a rival nation may send one or two of its real generals (never its ruler) into the dungeon with troops from their own armies; scouts report it in the war log. While they're underground they can't march. Each week they push further: solving any obstacle their troops or spells can, taking keys, fighting guardians when strong enough, looting chests (the gold goes to their treasury) and plundering the sanctum. They come home when they've lost too much, finished, or stalled, with their real survivors. If you go in while they're inside, they're physically there and act in real time. Aggression pulls them toward fights and toward your party, opportunism toward treasure and a weakened party, caution toward retreat. They use their troops and spells on puzzles (an enemy mage can open a seal you then walk through) and hold the room if they're cut off from the stairs. Everything they change is the same dungeon state you see.
  - **Fighting them:** your squads, theirs and the monsters all fight each other, but nobody picks a fight through a wall or closed gate. A general beaten by the other kingdom's expedition falls under the war table's existing rule for defeats off the battlefield (captured 22% of the time, a ruler 8%; captured generals enter the normal prisoner and ransom system), otherwise he escapes home with his survivors. A general beaten by monsters is carried out by his troops, as before.
  - **Dungeon map:** M, the Map button, or right stick click in VR shows the rooms you've entered, with your troops, any rival generals you can see, and the monsters you know about. Opened chests, taken keys and cleared obstacles disappear from it.
  - **Dungeon Lab → ▶ Play this map:** pick any generals from the whole roster (up to 5), troops each, level, monster strength (none to brutal) and an optional rival expedition (kingdom and how many generals), then **Play** or **Play in VR**. Every run is a fresh copy of the map with throwaway generals, so nothing touches a campaign. When you leave you're back in the Lab with a summary of the run.
- **Dungeons, first playable foundation (Build 159):** a **DUNGEON** cave mark sits on the war table beside whichever of your castles holds the most troops. Click it (or point and pull the trigger in VR) to open the expedition screen: choose up to the dungeon's limit of generals from that castle (Crypt 3, Lair 2, Fortress 5); each brings troops from their own army up to the dungeon's cap and the rest stay home. The screen lists any ability the main route needs and whether your party has it. Inside, it's real-time and top-down: you steer one general, the other generals follow, and every general's squad follows him, fights nearby enemies (aggressive generals' squads range further, opportunistic ones pick off weakened files) and regroups. Fights use the battle's troop stats and match-up table and your generals' real spells; losses come off the generals' real troop counts when you leave, and a general beaten down to nothing is carried out by his troops. The world clock stops while you're underground.
  - **Controls:** desktop WASD (or click a spot) to walk, E to act / tell the squad to hold, Q hold or follow, right-click a spot to send the squad there, Space for the spell, Tab next general, Esc twice to retreat. Phone: tap to walk plus the on-screen buttons. Quest: left stick walks, right trigger casts, A acts (or sends the squad where you point), X hold/follow, left trigger switches general, B hold/follow, Y twice retreats.
  - **Puzzles share one rule:** obstacles ask for abilities, and troops and spells provide them (Infantry and Knights push, Cavalry and Knights break barricades, Archers and Mages trigger switches from range, Mages dispel, Monks purify, Harpies and Dragons fly, Dragons and fire spells burn; Arrow Storm and Thunder Lance hit switches, Mending Light purifies, Eclipse dispels). Every dungeon also has a key-and-lock door and a twin-plate door: hold one plate with your squad and stand on the other. A clue sign stands before every obstacle.
  - **Generator:** each dungeon is built from a seed: parameters (archetype, danger, size, capacity), then a progression graph (main route, key branch, cache, optional ability-locked vaults, sometimes a two-step vault), then rooms from templates on a 5x4 grid with 3-wide corridors, then enemies, treasure and clues, then 14 validation checks (objective reachable with only the required abilities, keys before locks, no circular dependencies, optional abilities never required, every room and object reachable, closed gates really block, squads fit every door, pacing, retreat), then a polish pass (rewards in dead ends, one safe shortcut loop, torches, rubble) and the checks again. A dungeon that fails is regenerated, never accepted. Dungeon state (opened chests, solved gates, defeated guardians, claimed sanctum) is saved per seed for the campaign.
  - **Dungeon Lab** (title screen): flip through seeds, see each map with its validation report, Approve or Reject with a note, set any map as the test entrance, then Copy or Download the export and paste it back to Claude to make those maps the built-in set.
- **Merchant freeze fixed (Build 158):** since Build 126 the relic description helper called itself instead of the relic's text, so anything that described a relic (the merchant's wares in a castle's market, a relic being handed over, relic spoils) crashed. In VR the market board hit it every frame, which stopped drawing and froze the view and head tracking. The description is fixed, and a fault in a frame's update no longer stops that frame from being drawn.
- **Quieter phone screen (Build 157):** on a phone the big centre-screen callouts (Rampage, gathers power, hunts...) are a small line just under the army bars instead, the kill counter is smaller, the clear-view button is labelled **Hide** / **Show**, it steps aside while you choose a general, and Watch mode on a phone starts in clear view.
- **Clear view / full screen (Build 156):** a ⛶ button in the top corner (or C on the keyboard) during battles and on the war table puts away everything on top of the action: army bars, docks, banners, speech, combo counter, the Watch bar and, when watching, the duel controls. It also asks the browser for full screen where allowed (Android Chrome and desktop; iPhones only allow full screen for video, so there it is the clear view alone). The same button stays faded in the corner to bring everything back; panels that need an answer (choosing a general, plans, challenges, results) still appear. On phones the Watch bar now sits along the bottom in one row.
- **Phone scrolling (Build 155):** in the phone layout the title screen is a plain scrolling page instead of a centred grid, and every full-screen panel (title, Skirmish, generals, results, tutorial, multiplayer, logs, war table bar) allows vertical finger panning with momentum and keeps the scroll inside the panel; panels are sized to the visible screen (dvh) so their bottoms are reachable.
- **Phone layout (Build 154):** on a phone (small touch screen; never the Quest browser) the game switches to a phone layout automatically. The title screen's **Layout** button cycles Auto / Phone / Desktop (remembered), and `?ui=phone` or `?ui=desktop` in the address forces one.
  - Battle: a compact top bar and a bottom dock with the orders in one swipeable row, the spell as a big button, then Ability, Relic, Send squad and a single Form button that cycles formations; held sideways the whole dock is one swipeable row. Key hints ("1", "R", "J ·") are dropped and "Click" reads "Tap".
  - The view bar (view mode, reset view, VR, log) folds into a ⚙ button in the top corner.
  - Skirmish: Your army / Enemy army tabs, two cards a row, settings in two columns, and the Back / Randomize / Watch / To battle buttons pinned to the bottom.
  - Panels (generals, results, tutorial, multiplayer, logs) use the full screen; tap targets are at least about 40 px; the tutorial shows touch controls (tap, drag to turn, pinch to zoom, two fingers to move).
  - Tall screens keep a landscape-like field of view so the battlefield is not cropped at the sides.
- **Hidden really hides (Build 154):** the title screen (and any panel with its own display style) ignored the `hidden` attribute, so on a flat screen the title box stayed on top of the war table and battles. Hidden now always wins.
- **General personalities (Build 153):** every general now has two independent personality values, Aggression (0 extremely cautious to 100 extremely aggressive) and Opportunism (0 extremely disciplined to 100 extremely opportunistic), replacing the old five-label personalities. The values for all 32 generals live in `GPERS` and every weight they feed lives in `PWT`, both near the top of the tactical AI section. They shape, through the existing weighted decisions and never by fixed classes:
  - **Army orders** (charge, hold, flank, retreat), now one scored decision shared by the enemy and the Watch-mode autopilot at every difficulty, with hysteresis (the current order is favoured, held for a minimum time that is longer for disciplined and shorter for opportunistic generals, and only replaced by a clear margin).
  - **Formations** (on top of the existing counter-formation logic), **spell timing** (aggressive cast early, cautious keep magic for a threat, opportunists wait for a packed target, disciplined cast in step with their order, nobody waits over 15 s), **relic timing**, **duel hunting and avoidance**, and **duel moves** (reading the foe, offence, guarding, or a steady pattern).
  - **Squads**: how many reserves are kept and when they are committed, how often and how early flanks are tried, piling onto weak, isolated or exposed support squads, how far from the line squads may strike, how readily targets are switched, sending squads for crystals, and forming square against horse.
  - **Between rounds and on the war table**: which general is sent next (by the side's commander: the ruler in a campaign), how long a general is kept in the fight, and AI rulers' ransom choices (execute, price, pay).
  - Difficulty is unchanged and separate: it still sets think speed, misjudgement, reserves allowed and which manoeuvres exist; personality only shifts preferences.
  - **Battle report**: each round now lists both generals' personalities, and a **Personality detail** button in the AI report shows the actual inputs and score contributions behind each AI decision (orders, formations, spells, relics, duels, reserves, flanks, pile-ins, crystals, general picks).
- **Nobody stands in lava (Build 152):** four times a second every soldier on the ground is checked: one found in the lava dies at once with a lava splash. One caught in the no-go strip at the lava's edge (where movement is blocked, so he could freeze in place) is nudged back onto firm ground, and if he is still stuck after 1.5 s he goes into the lava. A general caught in the strip is pushed back out instead. This also covers routing troops.
- **Randomize at the top (Build 151):** the Skirmish Randomize button now also sits at the top of the screen beside the title, so it is visible without scrolling, and each army has its own 🎲 button that picks three random generals for just that side.
- **Skirmish Randomize (Build 150):** a Randomize button on the Skirmish screen picks three different random generals for each side plus a random battlefield, conditions and battle type (open field about two times in three, otherwise a siege with either side attacking). Level, army ratio and the relics setting are left as they are. Press it again for a new mix, then To battle or Watch AI vs AI.
- **Crystal claiming (Build 149):** a crystal is claimed by the side that has more troops (a general counts double) within 3 units of it for 1.5 s. Holding starts during the forming countdown, so troops already waiting take it the instant the timer ends; troops gather and wait beside a crystal in its last 2 s. Crystals no longer form where troops cannot stand all round them (inside the lava's no-go edge, against walls or cliffs). The tactical AI now sends its nearest free squad (any troop type) to a crystal that is ready or nearly ready, unless it already has troops on it or the enemy holds it in strength; the squad rejoins the army once the crystal is taken.
- **Recruiting prisoners first (Build 148):** between rounds the computer tries to win over every captured general it holds before it picks who will fight. In Watch mode the left side now does this too (one attempt per prisoner per round, each shown with its result), and the enemy's attempts on your captured generals are now announced whether they turn traitor or refuse.
- **No landing marker (Build 147):** the glowing circle that showed where a volcanic bomb would land is gone; nothing gives its target away (the roar still announces that one is coming).
- **Volcanic bomb angle (Build 146):** every bomb now comes in at exactly the same angle as the Starfall meteor spell, in a straight line from up and to the back-left, just from 1.5 times as far and taking 1 s.
- **Volcanic bomb cycles (Build 145):** two separate cycles now run on lava fields. Troop bombs come about every 15 s: 80% land right on a randomly chosen soldier and 20% land just outside the blast of one (so that soldier is barely spared, though his neighbours may not be). Random bombs come about every 20 s and land anywhere on the field; one that lands in the lava throws up a triple lava splash instead. Bombs now come in at a shallow angle from far off, on a gently curving path with a dense trail of fire, instead of dropping almost straight down.
- **Volcanic bomb aim (Build 144):** bombs that are not aimed at troops now mostly (about 85%) land in the ground between the two armies, somewhere between their centres and spread along the front; now and then (about 15%) one lands anywhere else on the field.
- **Volcanic bombs (Build 143):** on lava fields a huge flaming lava meteor comes down about three times a minute during the fighting (first one 8-18 s into each round, then every 12-28 s). A roar warns that one is coming. One in three is aimed straight at troops of either side; the rest land on open ground away from the armies. The blast kills troops at its heart, burns and scatters those around it, hurts nearby generals, shakes morale and leaves a crater and a big splotchy mess: a huge stain, ten large splotches with hot spots, five burning patches and a ring of smaller spatters, all cooling over 30 s like other splashed lava.
- **Spells splash lava (Build 142):** any spell blast that lands in the lava or close beside it (meteors from Starfall and Ash Rain, lightning and Thunder Lance bolts, crystal blasts, and about a third of the dragon's fire) throws up the same lava splash as a body falling in, with globs, burning patches, hot spots and stains that cool over 30 s. Big blasts sometimes splash twice.
- **Patch cap fix (Build 141):** the 24-patch limit now counts only the big burning patches, so a field full of droplet hot spots no longer stops new patches from forming.
- **Droplet stains burn (Build 140):** the small droplet stains around a splash now burn too: each is a small hot spot (about the size of the stain) that hurts and repels troops until it has cooled dark after 30 s, with the odd lick of flame while hot.
- **Cooling lava (Build 139):** every lava stain now cools over 30 s, from white-hot yellow through orange and red to a dark scorched brown that stays for the rest of the battle. Burning patches last the full 30 s, cooling with their stain (glow and flames die down), and keep burning and repelling troops until they have gone dark. Patches now carry over between rounds of the same battle.
- **Lava stains (Build 138):** splashed lava stains the ground the way blood does: the same splat shapes, coloured from white-hot yellow through orange to deep red and shimmering with the lava. Droplets leave small stains around each splash and every burning patch leaves a large one. They stay on the field for the whole battle (up to 640 at once; the oldest give way, as with blood).
- **Lava splash and burning patches (Build 137):** the splash is now the star: a bigger flash and glow, 26 molten droplets thrown higher and farther, and a thin, see-through wisp of smoke (effects can now be partly transparent). Up to two globs arc onto dry ground and leave glowing patches of lava for 6 s. Anyone standing in a patch is burnt every half second and scrambles away from its centre; the patch fades out as it cools.
- **Fireballs always land (Build 136):** when a big spell filled the effect pool, the game recycled the oldest effects, including meteors and fireballs still on their way down, so they vanished in mid-air and their blast never happened. Effects that still have work to do are now never recycled; ordinary smoke and sparks are dropped instead. (Test: 20 meteors under a flood of smoke all landed; the old build landed none.)
- **Lava (Build 136):** a dead soldier's body that lands in lava (thrown by a blast, shoved by a foe, or falling from the sky) makes a big splash of lava with a puff of smoke instead of leaving a corpse. Bodies can now be thrown into the lava rather than bouncing off its edge. Crowds pressed against the lava lose soldiers over the edge: the more troops packed around a soldier at the edge, the more likely he goes in. Flyers over lava now and then drop into it.
- **Back to Skirmish after watching (Build 135):** when a watched battle is over (trigger on the results screen, or Exit on the panel or bar) the game leaves VR and opens the Skirmish menu, instead of dropping you on the title where the next trigger would start a campaign.
- **Leaving a watched battle (Build 134):** on the results screen of a watched battle a trigger pull (when not pointing at the panel) works as usual again: the first skips the tally, the next returns to the title. Build 129 had blocked it, so without the panel the results screen could not be left.
- **Watch panel position (Build 133):** the VR watch panel now sits directly above the VR battle display, at the same tilt and in the same space, instead of being placed from your head position.
- **Watch mode in the headset (Build 132):** in VR the frame loop returned before the Watch autopilot, the watch panel and the battle report ran, so in the headset the left side never acted (it never picked its next general) and the panel never appeared. They now run before the VR/desktop split. The same early return had also kept the Thundercloud and Eclipse upright fix (Build 125) from running in VR; that now works too. Fast-forward sub-steps no longer speed up view movement.
- **Watch mode fixes (Builds 130-131):** the VR watch panel is now placed from where your head is when it first appears (about 1.4 m ahead and half a metre up, facing you) and stays there; recentring places it again. On the battlefield both computer sides fight exactly as the enemy does in a normal battle (including falling back when beaten). On the general selection screen the concede/withdraw option is removed in Watch mode, so the left side always sends its next general (if a pick ever stalls it sends the strongest one after 4 s). Regular play is unchanged.
- **Watch controls (Build 129):** while watching, none of your battle inputs work: triggers, A/B/X/Y, stick clicks, keyboard battle keys and clicking the field are all ignored; you can still move and zoom the view. In VR a small panel floats high in front of you, fixed in the room rather than following your head, with Pause, 1x, 2x, 4x, Report and Exit (Report, Rematch and Exit once the battle ends); point at it and pull the trigger. On a computer the same buttons sit in a bar along the top (keys: Space pause, 1/2/4 speed, R report, Esc exit). Fast forward runs extra simulation steps per frame, so the battle behaves the same at any speed.
- **AI battle report:** every battle, watched or played, is written up round by round: the armies, each round's generals and how it ended, kills, a timeline every 5 s (troops, morale, magic, general HP, cohesion), order and formation changes, every squad decision the tactical AI made, and every on-screen event. The last 8 reports are kept on the device. Open them from **AI report** on the title screen (or Report while watching on a computer); Copy or Download, then paste the text into a chat to have the AI tuned from it.
- **Watch AI vs AI:** the Skirmish screen has a **Watch AI vs AI** button next to To battle. Pick both armies as usual and the computer commands both sides: it picks the generals, plans, gives orders, casts spells (with the same gather-power pause the enemy uses), uses abilities and relic powers, fights duels and runs from pursuits. Your battle controls are hidden while you watch; you can still move the view, and **Rematch** keeps watching. Starting a normal battle or going back to the title ends Watch mode.
- **Tactical is the game:** the Tactical mode toggle is gone from the title screen and VR title panel; squads, cohesion, flanking, charges, blockades and the smarter enemy are always on. A new **Squads** page in the How to play guide explains squads and how to select one.
- **Relic powers:** every relic now also gives its bearer one special move per round, on the right thumbstick click in VR or T on the keyboard. Enemy generals use theirs too.
  - Sunsteel Blade, *Blinding Flash*: enemy troops near your general are dazzled and can't strike for 3 s.
  - Aegis of Highmere, *Bulwark*: your troops take half damage for 7 s.
  - Heartwood Charm, *Regrowth*: heals your general by a third and restores every soldier.
  - War Standard, *Call the Banners*: 14 reinforcements charge in.
  - Mana Pearl, *Wellspring*: refills all your magic.
  - Stormglass Orb, *Stormcall*: four bolts strike the thickest enemy ranks.
  - Duelist's Gauntlet, *Call Out*: forces a duel the enemy can't refuse.
  - Swiftmail, *Forced March*: troops move 45% faster for 6 s and your general gets full stamina.
  - Lion Banner, *Lion's Roar*: big morale boost, enemy loses heart, routed troops come back.
  - Ember Ring, *Ring of Fire*: fire bursts in a ring around your general.
  - Ward of Ash, *Veil of Ash*: enemy magic can't hurt your army or general for 8 s.
  - Crown of Echoes, *Echo*: your general's ability recharges and fires again.
  - Wyrmheart, *Wyrm's Call*: a dragon sweeps across the enemy army.
- **Thundercloud:** the cloud rises right over the crystal that was claimed, then darts to the enemy standing in the thickest knot of his comrades, follows him and strikes, catching as many as the blast reaches. It then darts to another dense knot some distance away and strikes again, about once every 0.8 seconds, until it is spent.
- **Upright overhead effects:** the Thundercloud and the Eclipse sun turn to face you but stay upright, so tilting your head in VR no longer spins them.
- **Stunning a fleeing general:** any attacking spell that hits a general running for the edge stuns him for 1.3 seconds (sparks circle his head), long enough for your soldiers to catch up; he can't be stunned again for 2.5 seconds after that. Spells aimed at or near him are led to where he'll be when they land, and a dragon's fire bends toward him. Mending Light doesn't stun.
- **Turning the tables:** if a fleeing general's magic kills every last pursuing soldier, the chase stops and the two generals fight a duel for the round instead. The round that had been awarded is taken back, and the duel's winner takes it and captures the loser. It works both ways: an enemy general who destroys your pursuers forces a duel on you. It does not apply to a general who is withdrawing.
- **Fleeing in VR:** when your general is running for the edge, A (or X) sprints. The triggers no longer sprint: the right trigger only casts magic, and tells you if you have none.
- **VR A button:** tap A to send a squad where you point (or to open or shut your own gate when you point at it). Hold A for half a second to seek a duel or stop seeking. The right thumbstick click no longer does anything in battle.

- **Opening your own gate:** when you defend a castle and the gate still stands, press **O** (or the Open gate button; in VR point at your gate and tap A) to swing it open so your troops can sally out. Press again to shut it; anyone standing in the gateway is pushed clear (defenders inside, attackers outside). An open gate lets the attackers in too, and the ram and boiling oil stop while it is open. The gate is shut again at the start of each round. On Knight and Warlord a computer defender opens its gate and charges when it outnumbers you nearly two to one.

- **At a castle:** *Boiling oil* (40 gold, up to 2 per castle): each gives three pours on attackers bunched at your gate, killing light troops and stalling a ram for a few seconds. *Sellswords* (50): 25% more troops for one general, above his usual limit (never more than 400). *Reinforce* (from 10 gold, depending on how depleted he is): one general back to full troops and health and no longer resting. Each goes to the first ticked general it applies to, otherwise to the general who needs it most.
- **For an army on the march:** *Battering ram* (60): sits in midfield until your ground troops reach it. The six nearest soldiers then take it up as a crew, push it to the gate at walking pace and pound the gate; it stops whenever fewer than three crew are at it, and fresh soldiers nearby replace the fallen. Crew don't fight while they push, so on Hold the ram never moves. *Ladders* (45): up to three ladders on clear stretches of wall that ground troops can climb. *Catapult* (90): three stones knock a hole in the wall away from the gate (about 11 seconds in), then it bombards the defenders every 5 seconds. While the gate stands, a third of the attackers head for the ladders or the hole and the rest keep hitting the gate. Gear is carried by that army and used up in its next castle battle.
- **The wandering merchant:** from week 3, some weeks a merchant turns up at a random castle carrying two relics at 110 gold each. He is a small figure in a straw hat with a pack and staff (a MERCHANT sign floats over him) who walks the roads: he stops beside a castle for about a week, then walks to a neighbouring castle, for around six weeks or until he sells out. You can only buy while he is stopped at a castle, and only that castle's owner can buy; the feed says where he is heading. The relic goes to the first ticked general without one, otherwise to a general there without one, otherwise to your vault.
- **Computer nations** buy too: a ram (and sometimes ladders, and on Warlord a catapult) when they march on a castle, oil when one of theirs is threatened, the merchant's relics, and reinforcements for badly depleted generals.
- **The other two nations are at war too:** the Ashen Legion and Duskmarch attack each other's castles and clash on the roads. Those battles are not played out, but you see the results: a flashing BATTLE! marker at the spot, then the winner's name in its colour, castles changing banners, and a line in the feed (who took or held what, and who was taken prisoner). They are now somewhat keener to attack each other than before.

- **When a ruler falls:** his nation still collapses and its castles stand empty, but his remaining generals no longer vanish. Each one swears to the nation that captured the ruler (60%) or rides to the other surviving nation (40%), arriving at that nation's nearest castle with 60% of his troops and a week's rest. If only one other nation is left, they all join it. The feed lists who went where.

- **Selecting on the war table:** pointing at a castle selects the castle, even when a party is just leaving it or passing in front. To change a party's course, point at the party itself out on the road (a halted or blockading party can be selected at its castle).
- **Rulers and their bodyguard:** a computer nation's ruler (Vorgrath, Ysolde) always keeps at least one other general with him, in his castle or on the march. He only rides out when capture is unlikely: escorted by other generals, against an empty castle or one his army outmatches by more than two to one, and with no hostile army heading for either end of the road. From deep inside his own land he may also move up, escorted, to a neighbouring castle of his that nobody threatens; if he is ever left alone, the nearest free general is sent to join him. In battle a computer side fields its other generals first and its ruler only when no one else is left. For you nothing is forced, but the general-select screen now highlights a general other than Kaelen by default.

- **Prisoners: ransom or execution.** A captured general who will not change sides is held by the captor (rulers excepted: capturing a ruler still ends that nation). Within a week a gold-bordered prompt appears in the war-table bar for each prisoner you hold: **Demand ransom** (40 gold plus 12 per level; the prompt shows how much gold the other side has) or **Execute**. If you demand ransom, a computer nation usually pays when it can afford to and the general goes home with a quarter of his troops; if it cannot or will not pay, the prisoner is executed. When a computer nation holds one of your generals it will, after a week or so, usually demand a ransom (25% dearer) and occasionally execute him outright. You have three weeks to **Pay** or **Refuse**; refusing, or letting the demand lapse, gets him executed. In single player every ransom prompt pauses the war and offers a third choice, **Wait** (left trigger in VR): play carries on and the demand stays in the panel, and it comes back on its own when you can afford it and again in its last week (a prisoner decision comes back after two weeks). Executed generals are gone for the rest of the war. In VR the prompt shows on the wrist panel: A demands ransom or pays, X executes or refuses. The prompt has its own layout there, with the A and X choices on a separate line. Banner messages on the wrist panel are no longer cut off: short ones show whole, and long ones scroll across the bottom like a ticker. Between two human players the captor chooses and the owner then gets the demand.

- In multiplayer each player has their own gold and buys for their own nation; the host's game does the bookkeeping.

## Sieges

When a general flees at the end of a round, the gate is thrown open so the winner can chase him down through it; the rest of the wall stays up. If the gate was still standing, it is shut again at the start of the next round with the damage it had.


Every battle for a castle is a siege. A stone wall with towers runs the full width of the field in front of the defenders, with a wooden gate placed in the clearest lane across the field; rocks and ruin walls in that lane are cleared away, and a causeway crosses any water, so the gate can always be reached. Attackers path to the gate and batter it (Knights ×2.2, Dragonriders ×1.8, Mages ×1.4, Infantry ×1.2, Cavalry ×0.6, Archers and Monks barely scratch it). The gate starts at 180 HP plus 120 per level of fortification. Defenders behind the wall take 30% less damage from arrows, bolts and spells, and the defending AI holds the wall while the gate stands. Harpies and Dragonriders fly straight over. When the gate falls the defenders lose heart and the attackers surge. A broken gate stays broken for the rest of the battle. The HUD shows the gate's health. Skirmish can also set up a siege either way round.

## Multiplayer

Up to three players share one war table, one nation each (Aldmere, the Ashen Legion or Duskmarch). With only two players there is no computer nation: the third nation is left off the map, and its castles start empty and unclaimed for either player to take.

- **Starting:** on the title screen press **Multiplayer**. One player presses **Host a war** and gets a five-letter room code; the others type the code and press **Join**. Everyone picks a nation in the room list, then the host presses **Start the war**. Do this on the flat page; press **Enter VR** afterwards if you want to play in the headset.
- **How it works:** the host's game runs the war table and every battle; the other players get a live feed of the castles, armies, soldiers, spells and sounds, and their clicks and buttons are sent back to the host. Players connect directly to each other (WebRTC through the free PeerJS service), so a few strict networks such as some work or school Wi-Fi can block the connection.
- **On the war table:** everyone plays at the same time. You can only select, march, redirect, halt and set tasks for your own nation. Any player can pause.
- **Battles:** when two players' armies meet (on a road or at a castle), those two fight a live battle. Each picks a general at the start of every round, then gives orders, casts spells (Thunder Lance and Arrow Storm are aimed bolt by bolt for both players), sends squads, uses abilities, seeks duels and duels (both pick Strike, Guard or Power) and steers when retreating or fleeing. If you are on the right-hand side of the battle, your screen is mirrored so your army is always on the left. There are no taunts in multiplayer, and the difficulty bonuses the computer gets (extra enemy damage and mana) are switched off between two humans.
- **The third player** watches the battle for now; everything else on the war table waits until it ends. After a battle, each fighter gets their own results screen, and the war resumes once both press Return to the war table (or after 40 seconds).
- **Winning:** a nation falls when it loses its last castle or its ruler (Kaelen, Vorgrath or Ysolde) dies. A captured human ruler can be cut free by their bodyguard on the easier difficulties. The last nation standing wins the war.
- **Voice chat:** hosting or joining a room asks for your microphone, and everyone in the room can then talk, from the lobby onward. It is an open mic. The small bar in the top-left corner has **Mic on/off** and shows each player's name, which turns green while they speak; the game's sound dips a little while someone is talking. With three players, **To: everyone** switches to speaking only to one player (the third hears nothing from you), and that player sees "only to you" next to your name. In VR, hold the left thumbstick click for half a second to turn the mic on or off and hold the right thumbstick click to change who hears you; the status shows at the bottom right of the VR panel. A quick click still does what it did before (ability and squad), but in multiplayer it now fires when you let go. If you refuse the microphone you can still hear the others. Headphones avoid echo.
- **Leaving:** if a player disconnects or goes silent for 15 seconds, the computer takes over their nation.

## Skirmish

**Skirmish** on the title screen sets up a one-off battle: pick up to three generals for each side from all fourteen, the battlefield, the conditions (clear, fog, night, storm or random), a level (as written, all Lv 5 or all Lv 10) and whether generals carry random relics. Nothing carries over to the campaign. Afterwards you can take a rematch with the same setup or go back to the title.

**Flying troops** (harpies and dragons) climb over obstacles instead of passing through them: rocks, desert stone walls, siege walls and gate towers all have a height (trees don't: flyers pass straight through forests), and flyers look ahead and rise smoothly above whatever is in front of them (and over rising ground), then settle back down once past.

**Rapid fire:** with Thunder Lance or Arrow Storm charged, hold the right trigger (or hold the mouse button) and bolts or volleys keep firing at the aim point as fast as they recharge (about 4–5 a second). Enemy generals now cast the same way: a run of aimed strikes, each at one of your soldiers (or now and then at your general), instead of one big swarm. Thunder Lance is a troop-killer, not a general-killer: a bolt only hurts a general on a near-direct hit (within about 1.8 units), does 3 damage instead of 7, and one cast can do a general at most 10 damage in total however many bolts land on him. The same limit applies to enemy generals casting it at yours.

## Relics

Twelve relics, each held by one general: Sunsteel Blade (+2 attack, +25% duel damage), Aegis of Highmere (+2 defense), Heartwood Charm (+12 HP), War Standard (+40 troops), Mana Pearl (+1 spell charge and starts charged), Stormglass Orb (+25% spell power), Duelist's Gauntlet (+1.5 s to choose in duels), Swiftmail (faster stamina), Lion Banner (+15% starting morale), Ember Ring (+10% troop damage), Ward of Ash (-20% magic damage taken) and Crown of Echoes (abilities recharge 30% faster). In the campaign, winning a battle has a 55% chance to turn up a relic (taking Vorgrath always does); it goes to the general who earned the most XP that battle, or to the vault if everyone already carries one. Hand out vault relics from a castle's panel.

## The campaign
A crystal in the faction's colour floats above any castle where a ruler is staying (blue for Kaelen, red for Vorgrath, violet for Ysolde), so you can always see where each crown is. When a ruler marches out, the crystal travels with his army above its banner. The war table is a living map of 18 castles joined by roads. Aldmere (you), the Ashen Legion and Duskmarch all move armies in real time. Click one of your castles (the strongest generals with troops are pre-ticked; tick or untick to choose your marching party of up to five. In VR a castle board appears to the left of the table: point at a general and pull the trigger to tick him), then click any castle on the map and your army marches there along the roads. You can run several campaigns at once: as soon as one army sets off, select another castle and send a second (or third) army while the first is still on the road. Click a marching army (it has a generous click area, and armies win over castles behind them) to change its orders: redirect it to an enemy castle, use Change course to send it anywhere, Halt it on the road and March on later, or Turn back. In VR, point at the army and pull the trigger, then press A for Change course or X to Halt/March on. In VR: point at your castle and pull the right trigger, then point at the target and pull it again; A cancels. Armies that meet on a road clash, and an army that reaches an enemy castle attacks it. Every battle drops into a battlefield that matches the castle's region. Taking a castle grows your territory, and armies claim empty castles along their route. Capturing a nation's ruler makes it collapse; a nation left with no castles scatters. Once no rival holds a castle, the unclaimed castles swear fealty and the realm is yours: the war is won when every castle flies Aldmere's banner, and lost if Kaelen is captured or your last castle falls. Every week (18 seconds), generals resting in castles heal and muster fresh troops. An advisor line always says what's happening and what to do next, a short feed lists recent events, and rings on the map mark castles with ready generals (gold), castles under threat (red) and castles one road from your selection (white). When you have nothing to do, time fast-forwards automatically. Pause with Space or the Pause button, and change the speed up to 4x.

After every battle a results screen tallies enemy slain and soldiers lost, fills each general's XP bar (with a fanfare on level-ups), slams down a rank from S to D, and lists the spoils: castles won, prisoners taken, new ranks. Click or pull the trigger to skip ahead. Generals gain experience from kills, wins, duels and captures. Each level raises their HP, attack and defense, increases how many troops they command (110 at level 0 up to 400), and strengthens their spell. Ranks run from Captain to Warlord.

## How a battle works
Every round opens with the two generals trading taunts: the camera zooms in on each in turn while they speak in a Taiyo-style dialogue box. In VR the diorama glides toward you so each speaking general stands about 75 cm in front of you, then glides back to where you had it when the battle begins. Any trigger, Space or a click skips it.

Each side fields three generals, each leading 400 troops of one type. Spears beat cavalry, cavalry rides down archers, archers shred infantry. You pick a general for each round, the Ashen Legion tries to counter-pick, and survivors carry their losses into the next round. The battle ends when one side runs out of generals.

- **Orders:** Charge (hits harder, takes more), Hold (everyone stops where they stand, fights only what comes close, takes less damage and restores morale), Flank (sweeps around the enemy's sides), Retreat (falls back to the general), Withdraw (pulls your general out with the troops he has left).
- **Battlefields:** pick one on the war table or leave it on Random. Every battle generates a fresh layout, and soldiers path around obstacles with a flow field.
  - *Thornfield Crossing:* a river crossed only at a bridge and fords, a lake, woods, boulders.
  - *Greyfang Highlands:* snow-capped cliff ridges wall off the field; armies funnel through the passes.
  - *Mirewater Fen:* bogs slow everyone, deep pools block the way, reeds and dead trees.
  - *Sunscar Ruins:* dunes cut into lanes by the broken walls of a dead city, with a palm oasis.
  - *Frostmere:* a frozen lake that slows every army, broken through in places.
  - *Eldwood:* deep woods across most of the field and a stream with fords.
  - *Ashen Wastes:* a lava river crossed by two stone bridges, lava pools, embers.
  Woods slow troops (cavalry most) and halve arrow damage to anyone inside. Archers are nimble skirmishers: when a meteor (Starfall or Ash Rain) is coming down near them, about half of them scatter out of the blast. Lightning gives no warning, but after each bolt about half the archers nearby break and spread out, so a storm can't keep hammering the same packed clump.
- **Flying troops:** harpies and wyrms beat their wings and bob in the air all the time, including when standing still.
- **Multi-kills and Berserk:** when a general's spell or strike (Starfall, Ash Rain, Thunder Lance bolts, Arrow Storm volleys, Dragon's Breath, a crystal's meteors) kills two or more soldiers at once, a "+N" number pops up over the kills (gold for you, red for the enemy, bigger for bigger hauls). Every kill, by spells or by troops, fills that side's **Berserk** meter (the red bar under morale; the label shows BERSERK %), and every soldier you lose fills yours at half rate, so the losing side gets there too. It fills at 150 and carries over from round to round within a battle.
- **Berserk spell:** when your meter is full (the bar turns gold and a banner tells you), your next spell is free, even with no mana, and doubled: twice the meteors for Starfall and Ash Rain, twice the bolts or volleys for Thunder Lance and Arrow Storm (with 16 seconds to use them), a wider and hotter Dragon's Breath, a double-length Eclipse with twice the dark bolts, and twice the soldiers raised by Mend. Casting it empties the meter. To save it for a later round, hold off casting. Computer generals get it too: on Squire their meter fills at half speed, their Berserk spell is only 1.5 times as strong, and they use it only when they are losing; on Knight it fills at 80% speed; on Warlord it is the same as yours. Between two human players it is identical for both.
- **Reactive battlefield:** Meteors (Starfall, Ash Rain, the Meteor Shower crystal), Dragon's Breath and wild wyrms set woods on fire. A burning forest roars for about 12 seconds, burns any ground troops and generals inside (both sides), can spread to nearby woods, and then leaves a bare clearing with no slowdown and no arrow cover. Thunder Lance bolts shatter boulders they hit, opening new paths. In a Blizzard, rivers and lakes freeze solid and can be crossed anywhere (slowly); lava stays lava. Every meteor leaves a scorched crater that slows troops crossing it.
- **Battle events:** about a third of fights get a surprise 10 to 22 seconds in: an **ambush** (20 soldiers burst out of a forest near the enemy army), **sellswords** (a band of 24 of Garrick's sellswords, Lyra's harpies or Tor's riders joins whichever side is losing), a **wild wyrm** (a dragon sweeps across the field burning everyone under it), or a **storm** rolling in.
- **Morale:** kills and spells raise it, losses lower it. An army below 20% starts to rout.
- **Formations** (F or the buttons; Y in VR): Wedge smashes Line (+30%) and Spread (+40%) but breaks on a Square (-30%); Square hits Wedges hard, moves slowly and takes 45% more magic; Spread takes about half damage from magic but hits softer. Changing formation takes a moment to settle. The enemy reads your formation and counters it.
- **Abilities** (R; left-stick click in VR), 22 s cooldown: infantry **War Cry** (+morale, +30% damage), cavalry **Thunder Charge** (+60% speed, +25% damage), archers **Eagle Eye** (+50% damage, longer range).
- **Power-ups:** 2 to 5 times per fight a spinning, faceted crystal (the first 3-4 seconds in, the second soon after, then every 7-10 seconds, capped at five) (with a glowing core, sparkles, a halo and a pool of coloured light on the ground) appears between the armies (up to three at once). Nearby soldiers, and every cavalryman, are drawn to it; the first side to touch it claims it and the enemy can't. Every grab is a moment: slow motion, a shockwave ring, a column of light, a fanfare and a cheer. **Thundercloud** (violet) follows the enemy army for 8 seconds, dropping a lightning bolt about once a second. **Meteor Shower** (orange) rains about seven meteors on enemy soldiers over 5.5 seconds. **Cyclone** (pale cyan) is a tornado that rushes into the enemy ranks for 8 seconds and hurls soldiers into the sky (knights only take damage). **Berserk Rage** (amber) sets your army ablaze for 10 seconds: +60% damage, -25% damage taken, a battle cry and a kill count when it ends. **Dread Horn** (red-orange) sends three shockwaves out from your general, shakes enemy morale and frightens a share of their soldiers to death (more of them close by). **Holy Nova** (green) heals your general 50% and every soldier to full, blasts enemies near your general, and calls four pillars of light down on the enemy. **Reinforcements** (white) send 24 fresh soldiers charging in from your edge of the field. **Mana Surge** (blue) fills your magic, resets your spell and ability cooldowns and refills stamina. **Resurrection** (red ☥) raises up to 30% of your starting army from where they fell. **Dragon's Wrath** (gold, rare) is a legendary crystal: it is bigger, announced with a fanfare and marked by a pillar of light, and whoever grabs it summons a dragon that flies across the field burning the soldiers beneath it. The enemy gets the same effects against you if they grab first. Troops on Hold only chase orbs that are very close. **Send a squad** (G then click, or the Send squad button; in VR point and tap **A**): the 12 soldiers who can get there fastest break off, run to that spot (snapping to a crystal if you point near one), grab anything there and then rejoin the fight. You can send a new squad every second, so several crystals can be raided at once (each squad takes the 12 nearest soldiers not already on a run). Squads and soldiers running for a crystal follow a real path to the spot: rocks and stone walls are part of the pathfinding map, so they route around boulder fields instead of walking into them, and a soldier pinned against something for half a second sidesteps free. A squad gives up after 20 seconds.
- **Drama:** kill streaks call out (Carnage, Rampage, Slaughter...) and swing morale; big multi-kills and duel clashes freeze the frame for a beat, and a general falling or an army breaking drops into slow motion. An army down to its last 15% makes a **last stand** (+60% damage, -35% damage taken, won't rout). Routed troops **rally** if their general survives six seconds. After 90 seconds the smaller army starts to tire.
- **Telegraphs:** the enemy general glows and shouts "gathers power!" 1.6 seconds before every spell, so you can scatter (Spread) or strike first. Floating tags above each army show its formation and whether the match-up is STRONG, EVEN or WEAK.
- **Battle conditions:** some battles roll **Fog** (archer range -30%), **Night** (archer damage -20%), **Blizzard** (freezes the water) or **Storm** (random lightning hits both sides; Thunder Lance recharges 60% faster).
- **Generals** fight on the field, take damage, and each has a spell: Starfall, Arrow Storm, Thunder Lance, Ash Rain, Dragon's Breath. MP holds spell charges, and weaker troop types get more magic to compensate: archer generals hold 5 charges, start with 2 and refill one every ~10 s; infantry hold 3, start with 1, ~16 s; cavalry hold 3, start with 1, ~20 s, and gain less MP from kills. Dragon's Breath costs 2 charges. **Thunder Lance** (cavalry) calls a 10-second storm of 8 bolts (more at higher levels): each click, Space or right-trigger pull drops one precise bolt where you aim, so you can snipe the enemy general or pick apart clumps. Unused bolts strike the thickest enemy ranks when the storm ends, and Esc releases them early. **Arrow Storm** (archers) works the same way: one charge gives 7 volleys (more at higher levels), and each click or trigger pull drops a tight barrage of 20 arrows in a small circle where you aim. Higher levels recharge faster, kills add MP, and each cast spends one charge with a 4-second cooldown.
- **Capture:** a general who falls in a duel or to a spell is taken prisoner. When an army breaks, or a general withdraws, he has to run to any edge of the field to escape, pathing around rivers and walls, while the other army chases him (cavalry is best at this). Catch him before he crosses the edge and he's a prisoner; this works both ways. While an enemy general flees you can keep casting at him (Space and click, or aim and pull the right trigger): Starfall and Ash Rain chase him with a tight cluster, Thunder Lance and Arrow Storm bolts and volleys land where you aim, and if your magic brings his health to zero he is struck down and captured on the spot. Generals have a **stamina** bar (STA, under morale): sprints nearly double their speed for a couple of seconds and refill slowly while they jog. Steer your fleeing general with WASD/arrows or the left stick (he still drifts toward his edge, and the stick goes back to sliding the table afterwards), and sprint with Space or the right trigger; enemy generals sprint when chasers get close, and generals seeking a duel burst across long gaps. Between rounds you can try to persuade prisoners to join you with fresh troops, and the enemy will try the same with yours. Capturing Vorgrath ends the battle.
- **Duels:** like Dragon Force, a duel only starts when the two generals meet on the field. Press Seek duel and your general rides out to find his rival; a strong enemy will hunt yours, and a badly outmatched one will avoid you (which costs his army morale). When they meet, the camera swings to a side-on fighting-game view: health bars and portraits at the top, a countdown in the centre, and a LOCKED IN tag the moment either fighter commits. Both moves are revealed together at the clash. Strike beats Power, Guard beats Strike, Power breaks Guard. A gold glow and a rising whine mean he is winding up a Power blow. Run out the clock and you Strike by reflex. The timer is 3 s on Squire, 2.4 s on Knight, 1.8 s on Warlord, and an exchange resolves the moment both fighters lock in. Win three exchanges in a row to charge a **CRITICAL** (shown as ★ by your name) that doubles your next winning hit; lock in within the first 40% of the timer and win for a **Quick read** (+30%). From the eighth exchange it's **sudden death**: all damage doubles. A typical duel now lasts 10 to 20 seconds.

## Sound
Everything is synthesized live in the browser: formant-filtered voices for battle cries and crowd cheers, war drums with rotating rhythms (faster when an army is charging), a din of steel that swells with the fighting, and a valley reverb over it all.

## Controls
- **Desktop:** drag to orbit, right-drag or WASD to pan, Q/E to turn, scroll or pinch to zoom (far enough to see the whole table). 1-4 orders, 5 seek duel (press again to stop), 6 withdraw, Space aims your spell (click the field to fire, Esc cancels). In duels J/K/L = Strike/Guard/Power. Number keys pick a general.
- **Quest:** grip to grab the table, both grips to scale and turn it. Left stick slides the battlefield, right stick turns and zooms, B resets. Point the right controller to aim your spell and pull the right trigger to fire (otherwise it orders a charge). Left trigger cycles orders, A seeks a duel (again to stop), X twice withdraws. When the enemy hunts your general, a war horn sounds and the controllers buzz. In duels the table glides in close and a scoreboard floats above the fighters: right trigger Strike, left trigger Guard, A/X Power. When choosing a general: left trigger next, right trigger deploy.

Dragon Emperor I not required.

## Debug log

If something breaks, open **Debug log** on the title screen (or the **Log** button in the view bar). It keeps the last 400 entries in the browser, even through crashes and VR sessions: errors with stack traces, warnings, battle and campaign milestones, XR session start/end, WebGL context loss, and a heartbeat every 30 seconds with frame rate, unit and particle counts. **Copy** or **Download .txt** and send it over. A single bad frame no longer freezes the game: the error is logged and the next frame carries on. A red toast appears on desktop when an error is logged. Once a second the game also saves a snapshot of what it is doing (state, unit and effect counts, settings and the last ten on-screen events, plus the last four log lines); for 6 seconds after every button press and every screen change (deploy, taunt, duel, round end, results, war table) the game also saves a step-by-step trace of each frame; a **VR close-ups** checkbox on the title screen can switch off the zoom-in for taunts (and soften it for duels) as a crash test; key steps (every trigger press, choosing a general, deploying, round end, results, returning to the war table) are also saved instantly, so the next load can report the last step the game reached before the tab died; if the tab dies without closing normally, the next load logs it as an ERROR with that snapshot. Frames that stall for more than 1.5 seconds are logged too. A background watchdog notices when the game stops producing frames for 3 seconds and records which part of the frame it was in, so a freeze shows up on the next load as "Previous session froze … while running: <stage>". Heartbeats and crash snapshots also carry GPU stats (geometries, textures, shader programs), live sound voices, uptime and the slowest frame. To keep the Quest's GPU calm, the VR HUD uploads at most 15 times a second, the VR results board at most 12, crowd cheers and battle cries are rendered once when sound starts and replayed as recordings (a live cheer used to start two or three hundred audio nodes in one frame), sounds are capped at 56 at once, and Ludicrous gore allows about three big blood bursts a second.
