# Blade Tide research logs

Every time a player dies in Blade Tide, the game saves that death screen's data in the player's browser.
Open the log page (`../log.html`, also reachable by pressing **L** on the death screen) to see every run and download them.

To collect results for research, download the CSV from each player's log page and add it to this folder.

## CSV columns

One row per round. A run's overall stats are repeated on each of its rows.

| Column | Meaning |
|---|---|
| runId, playerId | Unique run id, and an anonymous id per browser |
| date, version | When the run ended (UTC, ISO 8601) and the game version |
| survivedSec | Total time survived, in seconds |
| roundsSurvived | Rounds where the player reached the flag |
| kills, maxCombo | Enemies killed, and the longest kill streak without being hit |
| avgSecBetweenAttacks, attacks | Average seconds between attacks (counted from the first attack), and the attack count |
| groundSlams | Ground slams used |
| build | The full build in one cell: difficulty · weapon · shield · combo power (group by this to compare builds) |
| difficulty | Easy, Normal, Hard or Nightmare (runs logged before difficulty existed count as Normal) |
| weapon | Whip, Sword or Mace. Older runs may say Long Sword (the same sword before it was renamed) or Short Sword (since removed) (oldest runs: taken from their first round) |
| shield | Tower Shield, Round Shield or Glass Shield (older runs: taken from their first round) |
| comboPower | Lightning Bolts or Combo Bomb |
| gearChanges | Times the player swapped gear at a safe zone table. When gear changed, the build, weapon, shield and comboPower columns list every piece in order, like "Sword → Mace"; the round columns show what was held in each round |
| holeFalls, trapHits | Times the player fell into a hole, and hits taken from traps (empty for runs logged before these existed) |
| comboUsedOnAttacks | Lightning/bomb use: how many bolts (Lightning Bolts) or bombs (Combo Bomb) were thrown |
| comboUsedOnShield | Combo points spent fixing the shield (hold F) |
| shieldRaises, shieldHits | Times the shield was raised, and hits it blocked |
| worstMapLossPct | The most of the shield map that was ever blacked out |
| glassShatters, glassRebuildSec | Glass shield breaks, and its rebuild time setting |
| round_round, round_weapon, round_shield, round_comboPower | The round number and that round's picks (round_comboPower is empty for older runs) |
| round_shieldRaises, round_shieldHits, round_mapLossPct | Shield use in that round |
| round_timeToFlagSec | Time to reach the flag (empty for the round the player died in) |
| round_diedAfterSec | Time into the round when the player died (empty for completed rounds) |
