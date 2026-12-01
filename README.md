# Website Eliza Stenzhorn

Gebaut mit Hugo (Theme: Academic 4.8, basierend auf der Vorlage von Felix Rusche).

## Wo steht was?
- **Biografie, Foto, Links:** `content/authors/admin/_index.md` (Foto als `avatar.jpg` in denselben Ordner legen)
- **Abschnitte der Startseite:** `content/home/*.md` (z. B. `publications.md`, `workingpapers.md`)
- **Menü oben:** `config/_default/menus.toml`
- **E-Mail, Adresse, Farbschema:** `config/_default/params.toml`
- **Farben:** `themes/hugo-academic/data/themes/own2.toml`
- **PDFs (CV, Papers):** `static/files/` → erreichbar unter `/files/NAME.pdf`

## Veröffentlichen
Jede Änderung, die auf GitHub (Branch `main`) landet, wird automatisch gebaut und online gestellt (siehe `.github/workflows/hugo.yml`).
