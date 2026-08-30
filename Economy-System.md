<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Economy System</h1>
<p><em>[Keira0206] · edited just now · 1 revision</em></p>
<p><strong>Team 7 | Core API: stable, Persistence: pending confirmation with Team 4 | Issues: [#10](https://github.com/UQcsse3200/2026-studio-3/issues/10)</strong></p>
<h2>Overview</h2>
<p>This page describes how other teams interact with the player's gold resource. The component is <code>InventoryComponent</code> — it tracks the player's gold, exposes safe spend/add methods for the shop and reward systems, and enforces a hard floor of 0 (gold can never go negative).</p>
<p>There's no separate inventory class for enemies — <code>InventoryComponent</code> is player-only, attached directly by <code>PlayerFactory</code>.</p>
<h2>Quick Start</h2>
<p><strong>Real game (inside a GameArea)</strong></p>
<pre><code class="language-java">Entity player = PlayerFactory.createPlayer();
InventoryComponent inventory = player.getComponent(InventoryComponent.class);
</code></pre>
<p><strong>Tests / isolated usage — no factory needed</strong></p>
<pre><code class="language-java">Entity entity = new Entity();
InventoryComponent inventory = new InventoryComponent(/* gold */ 100);
entity.addComponent(inventory);

inventory.subtractGold(40);   // deducts gold if affordable
inventory.addGold(20);        // adds gold (also accepts negative deltas)
</code></pre>
<h2>Core Economy API</h2>

Method | Description
-- | --
InventoryComponent(int gold) | Initializes with the given starting gold, floored at 0
int getGold() | Current gold
Boolean hasGold(int gold) | Read-only check for whether current gold covers the amount. Does not modify state
void setGold(int gold) | Sets gold directly, clamped to a minimum of 0. Fires updateGold
void addGold(int gold) | Adds to gold; accepts negative deltas (e.g. for effects that drain gold). Result is clamped at 0
boolean subtractGold(int amount) | Deducts gold if affordable. Fails safely (no state change, returns false) if insufficient funds or amount is negative


<h2>Open Questions</h2>
<p><strong>Should shop purchases use <code>subtractGold()</code> or <code>addGold(-price)</code>?</strong>
Open — the two behave differently on insufficient funds. Recommend standardizing on <code>subtractGold()</code> for anything that should be able to fail (purchases), and reserving <code>addGold()</code> for gains and effects that shouldn't block gameplay.</p>
<p><strong>Does gold need a naming-convention pass to match <code>EnergyComponent</code>'s <code>canAfford()</code>?</strong>
<code>hasGold()</code> here is equivalent to <code>canAfford()</code> on <code>EnergyComponent</code>. Not blocking, but worth aligning naming across resource components for consistency if other teams expect it.</p>
<h2>Where to Get It</h2>
<p>Currently on: <code>[Feature-7-Keyuelu]</code>
Contact: <code>[Keira0206]</code> (Team 7)</p>
<h2>Related Pages</h2>
<ul>
<li>Energy System</li>
<li>Combat Stats System</li>
<li>Player API</li>
<li>Event System</li>
<li>Components</li>
</ul></body></html><!--EndFragment-->
</body>
</html>