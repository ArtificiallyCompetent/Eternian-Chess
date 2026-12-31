ETERNIAN CHESS — ROBOTO TRAINING GROUND (Dec 2026)

Install: Copy the contents of this ZIP into your Eternian-Chess GitHub repository, replacing matching files, then commit and push in GitHub Desktop. Keep other repository files unless explicitly replacing them.

Changes:
- At an achieved rating of 800 Elo or higher, Roboto's Training Ground congratulations image appears on the next app load; Continue dismisses it permanently on that browser/device.
- Text on the image says "Heroic Master".
- Home image now has "Battle villain" and "Train with heroic master" buttons in the former Choose Your Enemy button area.
- Training button shows "Coming soon" (actual heroic training opponents will be added in a future release).
- Generic mystery cards, including blank future enemy slot, and Trap Jaw are hidden from the Choose Your Enemy screen. Existing records and engine settings are preserved.
- Next unlock milestone after 800 is 850 Elo.

Note: No actual Heroic Master opponent is implemented yet; this remains 'Coming soon' until the future 850 Elo feature is built.

Validation: JavaScript syntax checked with Node.js v22. Browser smoke testing was attempted but the browser sandbox blocked opening both local files and localhost; no real Android run was performed.
