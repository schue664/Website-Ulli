# Website Ulli Schützmeier

Statischer Nachbau der bisherigen Wix-Seite www.ulli-schuetzmeier.de (Stand Dezember 2026), zum kostenlosen Hosten mit **GitHub Pages**.

## Aufbau

| Datei | Seite im Menü |
|---|---|
| `index.html` | Startseite |
| `yoga-1.html` | Yoga → `gruppenkurse.html`, `einzelstunden.html`, `firmenyoga.html` |
| `yoga-plus.html` | Yoga Plus → `kopie-von-yoga-plus.html` (Gruppenkurse), `kopie-von-gruppenkurse.html` (Einzelstunden), `kopie-von-einzelstunden.html` (Retreat), `kopie-von-retreat-auszeit.html` (Special mit René Hug) |
| `kopie-von-yoga-plus-1.html` | Goodbye-stress → `kopie-von-good-by-stress.html` (Gruppenkurse), `kopie-von-gruppenkurse-1.html` (Firmenkurse) |
| `kopie-von-good-by-stress-1.html` | Ich bilde aus → `kopie-von-firmenkurse.html` (Yin-Basisausbildung), `kopie-von-yin-basisausbildung-1.html` (Aufbaumodule), `kopie-von-yin-basisausbildung.html` (Workshops) |
| `kopie-von-ich-bilde-aus.html` | Über mich |
| `datenschutz.html`, `impressum.html` | Fußzeile |

Die Dateinamen entsprechen absichtlich den alten Wix-Adressen (z. B. `/yoga-1`), damit bestehende Links und Google-Einträge weiter funktionieren.
Alle Farben und Schriftgrößen stehen in `style.css`, alle Bilder in `img/`.

## Texte ändern

Direkt auf github.com: Datei anklicken → Stift-Symbol („Edit“) → Text ändern → „Commit changes“. Nach ca. 1 Minute ist die Änderung online.
Termine/Preise stehen z. B. in `gruppenkurse.html` – einfach nach dem alten Text suchen (Strg+F) und ersetzen.

## Veröffentlichen mit GitHub Pages

1. Repository auf **Public** stellen (Settings → General → ganz unten „Change visibility“). Mit einem kostenlosen GitHub-Konto funktioniert Pages nur bei öffentlichen Repositories.
2. Settings → **Pages** → „Build and deployment“: Source = *Deploy from a branch*, Branch = `main`, Ordner = `/ (root)` → Save.
3. Nach 1–2 Minuten ist die Seite unter `https://schue664.github.io/<repo-name>/` erreichbar. Dort alles prüfen, bevor die Domain umgestellt wird.

## Eigene Domain von Wix zu GitHub umziehen

Die Domain `ulli-schuetzmeier.de` nutzt derzeit die Nameserver von Wix (`ns14/ns15.wixdns.net`). E-Mail läuft über Outlook (`ulli.schuetzmeier@outlook.de`) und ist vom Umzug **nicht** betroffen.

**Weg A – Domain bei Wix lassen, nur DNS ändern** (schnell):

1. In Wix: Einstellungen → Domains → `ulli-schuetzmeier.de` → „DNS-Einträge verwalten“.
2. Die vier **A-Einträge** für `@` (Hauptdomain) setzen, alte Wix-A-Einträge löschen:
   `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
3. **CNAME** für `www` → `schue664.github.io` (ersetzt den alten Eintrag `cdn3.wixdns.net`).
4. Im GitHub-Repository: Settings → Pages → „Custom domain“ = `www.ulli-schuetzmeier.de` → Save (legt automatisch eine Datei `CNAME` an). Sobald der Haken erscheint: **Enforce HTTPS** aktivieren.
5. DNS-Änderungen brauchen ein paar Minuten bis 24 Stunden.

Achtung: Die Domain ist bei Wix ein eigenes Abo. Das Premium-Paket (Website) kann gekündigt werden, das Domain-Abo muss dann weiterlaufen – oder:

**Weg B – Domain zu einem günstigeren Anbieter umziehen** (dauerhaft am billigsten, ca. 1 €/Monat, z. B. INWX, IONOS, Strato, Netcup):

1. In Wix den **Auth-Code** (Transfercode) für die Domain anfordern und die Domain-Sperre aufheben.
2. Beim neuen Anbieter „Domain-Transfer“ mit diesem Code beauftragen.
3. Beim neuen Anbieter die gleichen DNS-Einträge wie oben (4 × A, 1 × CNAME `www`) setzen.
4. Erst wenn die Seite unter der Domain von GitHub ausgeliefert wird, das Wix-Premium-Abo kündigen.

## Was es auf der Wix-Seite gab und wie es hier ersetzt ist

- **Buchungs-Buttons**: waren schon bei Wix einfache E-Mail-Links (`mailto:`), funktionieren unverändert.
- **Kontaktformular**: im Impressum wird ein Kontaktformular erwähnt; auf der Seite gab es keins. Falls eins gewünscht ist: kostenloser Dienst wie Formspree oder Web3Forms (Formular schickt eine E-Mail) – oder den Satz im Impressum anpassen.
- **Datenschutzerklärung**: wurde 1:1 übernommen. Für GitHub Pages sollte ein Abschnitt zum **Hosting bei GitHub** (GitHub Inc., USA; Server-Logfiles mit IP-Adressen) ergänzt werden, z. B. mit dem Generator von Dr. Schwenke, den die alte Seite schon genutzt hat. Die neue Seite setzt keine Cookies und lädt keine externen Schriften oder Skripte.
- **Statistik/Wix-Apps**: gibt es nicht mehr. Bei Bedarf kann eine datenschutzfreundliche Statistik (z. B. GoatCounter) ergänzt werden.
