# krypta-site

Webseite von **Krypta Chat** (iOS, Connexa GmbH): https://marco-p-keller.github.io/krypta-site/

Statische Seiten für GitHub Pages (Branch `main`, Ordner `/`).

- `index.html`, `en.html`: Startseite DE/EN mit häufigen Fragen
- `privacy*.html`: Datenschutzerklärung in 7 Sprachen. **Nicht von Hand ändern.**
  Der Text kommt wortgleich aus der App (`ios-native/Krypta/Resources/Localizable.xcstrings`,
  Schlüssel `privacy.policy.body`, Repo `Marco-P-Keller/krypta`). App Store Connect verlinkt hierher.
- `support*.html`: Hilfe, Melden/Blockieren, Konto löschen (7 Sprachen). App Store Connect verlinkt hierher.
- `imprint.html`: Impressum

Die Seiten erzeugt ein Skript aus dem Krypta-Repo; geänderte Texte zuerst dort anpassen.
Die Verfügbarkeit prüft `.github/workflows/check.yml` täglich.
