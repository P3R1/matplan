# Matplan PWA
Statisk norsk kostholdsapp uten server eller avhengigheter.

## GitHub Pages
1. Opprett et offentlig repository på GitHub, for eksempel `matplan`.
2. Pakk ut ZIP-filen og last opp filene i mappen til roten av repositoryet (index.html skal ligge i roten).
3. Settings → Pages → Build and deployment → Deploy from a branch → main / (root) → Save.
4. Åpne URL-en GitHub viser under Pages på Android i Chrome. Velg Installer app / Legg til på startskjermen.
5. Åpne appen én gang med internett før offline-bruk.

Data ligger i localStorage på enheten. Eksporter sikkerhetskopi i Innstillinger før du sletter nettleserdata eller bytter enhet. Ingen synkronisering mellom enheter. Næringsverdier er estimater, ikke laboratorieberegninger. Ved oppdatering av appfiler, øk cacheversjonen i sw.js.

Lokal test: `python -m http.server 8000` og åpne http://localhost:8000. Service worker krever HTTPS eller localhost.
