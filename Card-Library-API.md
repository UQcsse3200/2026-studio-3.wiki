<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Card Library API</h1><p>The Card Library is Team 6's central registry of card definitions. Other systems should look up cards here instead of keeping their own copies.</p><p>Public retrieval goes through <code inline="">CardService</code>. <code inline="">CardLibrary</code> is the implementation that also registers cards.</p><ul><li><p><code inline="">CardService</code>: <a href="https://github.com/UQcsse3200/2026-studio-3/blob/Feature6-Ziqin/source/core/src/main/com/csse3200/game/cards/CardService.java">source</a></p></li><li><p><code inline="">CardLibrary</code>: <a href="https://github.com/UQcsse3200/2026-studio-3/blob/Feature6-Ziqin/source/core/src/main/com/csse3200/game/cards/CardLibrary.java">source</a></p></li></ul><p>Team 5 and other gameplay systems should depend on <code inline="">CardService</code>. Card loading within Team 6 uses <code inline="">CardLibrary.register(...)</code>.</p><h2>Registering Cards</h2><p>Register individual cards using <code inline="">register()</code>:</p><pre><code class="language-java">CardLibrary library = new CardLibrary();

library.register(strike);
library.register(defend);
</code></pre><p>A collection of cards can also be registered when the library is created:</p><pre><code class="language-java">CardLibrary library = new CardLibrary(List.of(strike, defend));
</code></pre><p><code inline="">register()</code> stores each card using its unique ID.</p><p>It does not validate individual card fields such as energy cost, rarity, type, or effect information. Per-card validation is the responsibility of <code inline="">CardConfig.validate()</code> and the card loading/validation component.</p><h2>Retrieving Cards</h2><p>Look up a card using its ID:</p><pre><code class="language-java">CardService cards = library;

Optional&lt;CardConfig&gt; strike = cards.getCard("strike");

if (strike.isPresent()) {
    CardConfig config = strike.get();
    // Use the card configuration
}
</code></pre><p>Unknown IDs return <code inline="">Optional.empty()</code> rather than <code inline="">null</code>:</p><pre><code class="language-java">Optional&lt;CardConfig&gt; missing = cards.getCard("not-a-real-card");

// missing.isEmpty() == true
</code></pre><p>A null ID is handled in the same way and returns <code inline="">Optional.empty()</code>.</p><p>Retrieve all registered cards using:</p><pre><code class="language-java">List&lt;CardConfig&gt; allCards = cards.getAllCards();
</code></pre><h2>Behaviour</h2>
Situation | Behaviour
-- | --
Valid card with a unique ID | Registered and can be retrieved using that ID
Duplicate ID | Throws IllegalArgumentException; the original card is preserved
Null card | Throws IllegalArgumentException
Blank or null ID during registration | Throws IllegalArgumentException
Unknown ID passed to getCard() | Returns Optional.empty()
Null ID passed to getCard() | Returns Optional.empty()
Caller attempts to modify getAllCards() result | Throws UnsupportedOperationException; the library remains unchanged

<p><code inline="">getAllCards()</code> returns an unmodifiable snapshot. Adding or removing elements from the returned list cannot modify the Card Library's internal collection.</p><h2>What This API Does Not Do</h2><ul><li><p>It does not load JSON files. This is handled by the card loading component.</p></li><li><p>It does not validate energy cost, rarity, type, target type, or effect fields. This is handled by <code inline="">CardConfig.validate()</code> and the loading/validation component.</p></li><li><p>It does not create in-game card entities. Runtime card entity ownership is handled through Team 5 / Team 6 integration.</p></li></ul><h2>Example for Other Teams</h2><p>Team 5 and other gameplay systems should access card definitions through <code inline="">CardService</code>:</p><pre><code class="language-java">CardService cards = cardLibrary;

CardConfig strike = cards.getCard("strike")
        .orElseThrow(() -&gt;
                new IllegalStateException("Missing card: strike"));

List&lt;CardConfig&gt; deckOptions = cards.getAllCards();
</code></pre><p>Calling systems are responsible for deciding how an unknown card ID should affect gameplay.</p><h2>Tests</h2><p><code inline="">CardLibraryTest</code> covers:</p><ul><li><p>registration of valid cards</p></li><li><p>retrieval by ID</p></li><li><p>retrieval of all registered cards</p></li><li><p>duplicate ID rejection</p></li><li><p>preservation of the original card after a duplicate registration attempt</p></li><li><p>unknown and null ID handling</p></li><li><p>null and blank registration inputs</p></li><li><p>protection of the returned collection from modification</p></li></ul><p>All 12 <code inline="">CardLibraryTest</code> tests currently pass.</p><h2>Current Integration Status</h2><p>The Card Library is currently using a minimal <code inline="">CardConfig</code> stub while the final Card Data Model implementation from #31 is being integrated.</p><p>Once the final <code inline="">CardConfig</code> is merged, the temporary stub will be removed and this documentation will be updated if required.</p><p>Filtering by card type or rarity is not currently part of the Card Library API and is considered an optional extension.</p></body></html><!--EndFragment-->
</body>