# Firefly Logger Documentation

This is the documentation for (https://github.com/jxmx/firefly-logger).


## Editing
1. Create and activate a local virtual environment, then install Zensical:

   ```sh
   python3 -m venv .venv
   source .venv/bin/activate      # Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```

   The `.venv/` directory is ignored by git. In later sessions, only
   `source .venv/bin/activate` is needed.

2. Edit stuff

3. `zensical build --clean` (or `zensical serve` to preview at http://localhost:8000)

4. `scp -r site/* server:/var/www/html/firefly-logger/`

## Styling

The site uses the Packet Warriors **Carbon & Signal v1.5.0** design system
(<https://www.packetwarriors.com/style-guide/>), loaded by static delivery
from `https://packetwarriors.com/static/style/1.5.0/` with SRI hashes copied
from that release's `integrity.json`.

- `overrides/main.html` loads `pw-tokens.css`, `pw-fonts.css` (IBM Plex) and
  `pw-zensical.css`, and sets `data-pw-product="firefly"`.
- `overrides/partials/logo.html` shows the approved Firefly symbol (light/dark).
- `docs/stylesheets/extra.css` holds site-specific overrides; use `--pw-*`
  tokens only.

To upgrade, change the version in those URLs and copy the new tags from the
new release's `integrity.json`. Never reference `/static/style/latest/`.
