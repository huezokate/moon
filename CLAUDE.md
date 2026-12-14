# Moon repo notes
- Keys are locked in `vault.json` (AES-GCM, PBKDF2 600k). Never commit plaintext keys.
- `index.html` is the whole writing-desk app (vanilla JS, no build). Served by GitHub Pages from the `gh-pages` branch (copy index.html there after changes); chapters stay on `main`.
- `chapters/NN-slug.md` hold the novel. Never rewrite Kate's prose unless asked; she authors, Claude refines.
- Voice: Ko narrates in first person, present tense, thoughts in *italics*, humor as armor. Restraint over explanation.
