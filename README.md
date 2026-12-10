# isr-guest

Seite für **guest.ibizastardustradio.com**: das Gast-Formular von Ibiza Stardust Radio.
Die eigentliche Logik (Upload, Firebase) kommt aus dem Haupt-Repo `draganooor/isr-website` (`guest/app.js`, `portal/`).
Ändert sich dort `guest/index.html`, diese `index.html` mit anpassen (gleicher Inhalt, nur absolute Adressen).

**Wichtig:** Die absoluten Adressen zeigen auf die eigene Domain der Hauptseite (seit 10.12.2026 `https://beta.ibizastardustradio.com/`).
Nicht `draganooor.github.io/isr-website/` verwenden: GitHub leitet das auf die eigene Domain um, und nach so einer Umleitung
lädt der Browser Skripte und CSS nicht (CORS/Mixed Content), die Seite bleibt bei „Loading…“ hängen.
Zieht die Hauptseite auf eine andere Domain um (CNAME im Haupt-Repo), hier alle Adressen mit ändern.
