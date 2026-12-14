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
| groundSlams, boltsThrown | Ground slams used, and lightning bolts thrown |
| maxBoltsBetweenComboResets | Most bolts thrown between two hits taken |
| comboPower | Lightning Bolts or Combo Bomb (empty in runs logged before the choice existed) |
| comboBombs, biggestComboBomb, comboBombKills | Combo bombs set off, the largest count detonated at once, and enemies they killed |
| comboSpentMending | Combo points spent mending the shield (hold F) instead of on bolts or bombs |
| shieldRaises, shieldHits | Times the shield was raised, and hits it blocked |
| worstMapLossPct | The most of the shield map that was ever blacked out |
| glassShatters, glassRebuildSec | Glass shield breaks, and its rebuild time setting |
| round_round, round_weapon, round_shield | The round number and that round's picks |
| round_shieldRaises, round_shieldHits, round_mapLossPct | Shield use in that round |
| round_timeToFlagSec | Time to reach the flag (empty for the round the player died in) |
| round_diedAfterSec | Time into the round when the player died (empty for completed rounds) |
