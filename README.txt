Eternian Chess — ScareGlow and Trap Jaw update
Build date: 6 December 2026

INSTALL
1. Extract this ZIP.
2. Copy/replace index.html in the root of your Eternian-Chess GitHub repository.
3. Keep the bundled assets folder, manifest-fullbleed-20261203.webmanifest and stockfish folder in the repository.
4. Commit and push through GitHub Desktop.

CHANGES IN THIS BUILD
- ScareGlow and Trap Jaw now use exactly the same Stockfish profile as Tri-Klops:
  Skill Level 2, 140 ms, 17% Classic AI substitution, Classic AI level 2.
- ScareGlow still glows out the entire remaining army on bot moves 2 and 4.
- Between major glow-outs, one random piece glows out after every ScareGlow move.
- The existing four-piece glow-out still occurs at a random interval of 5–8 ScareGlow moves.
- ScareGlow's spoken glow-out remarks accompany only the full-army and four-piece episodes, not every routine single-piece glow.
- If a four-piece episode is due while the player is in check, the single-piece glow still occurs; the next four-piece interval is rescheduled.
- The glow fades after the player's move. Chess rules are unchanged.
- Trap Jaw's mechanical-arm capture animation and ScareGlow's visual/dialogue personality remain.

CALIBRATION EVIDENCE
The user-supplied 6 December 2026 PGN contains 30 completed games:
- ScareGlow beat Tri-Klops 10/10.
- ScareGlow beat Evil-Lyn 10/10.
- ScareGlow beat Skeletor 10/10.
- Each pairing was played with ScareGlow as both White and Black (five games each colour).
- Trap Jaw was not included in this PGN.
The update matches ScareGlow and Trap Jaw's engine configuration to Tri-Klops. This is a matched-profile adjustment, not a claim that their future results are guaranteed to be 50/50.

The Stockfish JS/WASM files are bundled in stockfish/. Keep that folder alongside index.html.
