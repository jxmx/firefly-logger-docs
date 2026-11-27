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