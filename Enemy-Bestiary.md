<html>
<body>
<p><em>For architecture, unlock rules, persistence and integration details, see the <a href="Bestiary-System">Bestiary System</a> page.</em></p>
<p>The game currently has six enemies across three tiers: three normal enemies, two elites and one boss.</p>
<p>Every enemy follows its own fixed routine. During battle an <strong>intent icon</strong> appears above each enemy, telling you in advance what it will do on its next turn — attack, defend, or inflict a status effect on you. Read the icon, learn the routine, and you can decide whether to spend cards on burst damage this turn or hold back and block.</p>
<p><strong>Stats:</strong> ❤️ Health ｜ ⚔️ Attack ｜ 🛡️ Armour</p>
<hr>
<h2>⚪ Normal Enemies</h2>
<h3>Lesser Shade</h3>
<img width="414" height="375" alt="image" src="https://github.com/user-attachments/assets/2f06ea7d-5161-4a4e-99dd-0e155025e311" />

<p>❤️ 24 ｜ ⚔️ 6 ｜ 🛡️ 0</p>
<p>The most basic minion. Every turn it flips a coin between attacking and defending, with attacks slightly more likely.</p>
<p>No armour and a small health pool make it the easiest enemy to deal with. The only nuisance is that it is unpredictable — you line up a burst and it happens to defend, you play it safe and it swings at you.</p>
<h3>Bone Crawler</h3>
<img width="398" height="368" alt="image" src="https://github.com/user-attachments/assets/d2d19e6c-a500-4d7d-94ec-40b96e785609" />
<p>❤️ 30 ｜ ⚔️ 5 ｜ 🛡️ 2</p>
<p>A four-turn cycle: <strong>defend, attack, defend, defend</strong>.</p>
<p>It spends most of its time defending, gaining 5 armour each time on top of the 2 armour it starts with. At 5 attack it is barely a threat to your health, but the armour stacks up layer by layer and becomes very hard to punch through if the fight drags on.</p>
<h3>Dark Acolyte</h3>
<img width="367" height="354" alt="image" src="https://github.com/user-attachments/assets/c41143a8-2935-446a-b703-0f36f1d2ba0c" />
<p>❤️ 34 ｜ ⚔️ 7 ｜ 🛡️ 1</p>
<p>A two-turn cycle: <strong>banks armour on odd turns, attacks on even turns</strong>.</p>
<p>The catch is that its attack deals base attack plus its current armour, and <strong>the armour is not spent when it attacks</strong>. So the thicker its armour, the harder it hits, and the armour stays to keep growing.</p>
<p>Left alone it opens at 7 damage and climbs into the twenties within a few cycles.</p>
<hr>
<h2>🟣 Elite Enemies</h2>
<h3>Void Knight</h3>
<img width="440" height="404" alt="image" src="https://github.com/user-attachments/assets/3a95ee10-ef6e-49c3-8c23-98eac28564b8" />
<p>❤️ 40 ｜ ⚔️ 16 ｜ 🛡️ 0</p>
<p>Enrages at low health. Once its health drops <strong>below half</strong> it enters an enraged state, and from then on every attack deals <strong>double damage</strong> — 16 becomes 32. The enrage never wears off; once it triggers it lasts until the knight dies.</p>
<p>No armour and not much health, but 16 base attack is the highest in the roster, and a single 32-damage hit after the enrage takes a large chunk out of you at once. A textbook glass cannon.</p>
<h3>Tomb Guardian</h3>
<img width="555" height="375" alt="image" src="https://github.com/user-attachments/assets/59fc9853-1d9b-4d61-80fe-1c3a92774351" />
<p>❤️ 72 ｜ ⚔️ 10 ｜ 🛡️ 5</p>
<p>Breaks and retaliates. A three-stage cycle:</p>
<ul>
<li><strong>While it has armour:</strong> a normal attack for 10</li>
<li><strong>The moment its armour is depleted:</strong> it retaliates for double damage, 20, and prepares to restore its shield</li>
<li><strong>The following turn:</strong> it defends, recovering 5 armour</li>
</ul>
<p>Then it returns to normal attacks and repeats indefinitely.</p>
<p>The toughest non-boss enemy in the game. It turns breaking its shield from a reward into a trap — you strip the armour, feel like you are finally hitting the enemy itself, and instead eat a double-damage hit while it puts the shield straight back up next turn.</p>
<hr>
<h2>🔴 Boss</h2>
<h3>Boss Knight</h3>
<img width="865" height="680" alt="image" src="https://github.com/user-attachments/assets/3f1f3df8-4bb7-4ed2-8735-25ba6b21389b" />
<p>❤️ 150 ｜ ⚔️ 14 ｜ 🛡️ 8</p>
<p>The only enemy that does not follow a fixed routine. Its behaviour is driven by two layers, <strong>phase</strong> and <strong>pressure</strong>, and each turn it picks one action from a weighted random draw.</p>
<p><strong>Three phases</strong>, advancing by remaining health and never going backwards — healing the boss will not return it to an earlier phase:</p>

Phase | Trigger | Character
-- | -- | --
Phase One | ❤️ above 65% | Defensive; only attacks and defends
Phase Two | ❤️ below 65% | Turns aggressive; starts inflicting status effects on you
Enraged | ❤️ below 30% | Attacks frequently, and its status effects get nastier

</body>
</html>
