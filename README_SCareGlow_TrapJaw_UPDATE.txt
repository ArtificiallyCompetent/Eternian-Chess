Eternian Chess — ScareGlow / Trap Jaw update (6 December 2026)

Install:
1. Replace the repository's index.html with this package's index.html.
2. Keep the assets folder, manifest-fullbleed-20261203.webmanifest and stockfish folder in the repository.
3. Commit and push through GitHub Desktop.

Changes:
- ScareGlow and Trap Jaw now share Tri-Klops's exact Stockfish profile (Skill 2, 140 ms, 17% Classic substitution, Classic level 2).
- ScareGlow retains full-army glow-outs on bot moves 2 and 4.
- Between larger episodes, one random piece glows after every ScareGlow move.
- Four-piece glow-outs remain on the existing random 5–8 bot-move schedule.
- Spoken glow-out remarks occur only during the full-army and four-piece episodes.
- Special powers, unlock thresholds, bot dialogue outside glow-out remarks, records, points, Orb, icons, annotations, move history, Stockfish hints and other bots are unchanged.

Calibration evidence:
- Uploaded PGN: 30 games, all checkmates.
- ScareGlow beat Tri-Klops 10/10, Evil-Lyn 10/10, Skeletor 10/10.
- Trap Jaw was not in the PGN.
- This update matches the two bots' engine settings to Tri-Klops; future calibration matches can measure the resulting win rates.
