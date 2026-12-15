# GIS GEORGIA website
Static site. Edit `build.py` (content) and `style.css`, then run `python3 build.py`.
Deploy: push to `main` in a GitHub repo, then Settings → Pages → Source: GitHub Actions.

## Adding content
- Student items: add an object (`title`, `text`, `url`, `tag`) to `data/students.json`, run `python3 build.py`, push.
- Menu: edit `NAV` at the top of `build.py` (a `("Label", [(href, label), ...])` entry is a dropdown).
- Chrome extensions: add an object to `data/extensions.json` (same fields).
- Donations page: add an object to `data/donations.json`.
