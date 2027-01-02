# Änderungen der Agent-Versionen

Alle Änderungen am ITSH Cockpit Agent seit Beginn der signierten Pakete, neueste oben.
Die Einträge werden beim Veröffentlichen einer Version automatisch ergänzt.
Agents vor 0.32.0 aktualisieren sich nicht selbst und werden einmal von Hand mit `install` aktualisiert.

## [0.161.0] – 2027-01-02
Cockpit und **neues Agent-Paket**.
### Neu
- **Wiederherstellungsschlüssel von BitLocker im Cockpit:** Der Agent sichert sie selbst, auch von Geräten, die schon verschlüsselt sind. Im Reiter „Verschlüsselung“ steht je Laufwerk, ob der Schlüssel im Cockpit ist. Anzeigen können ihn nur Global-Admins mit 2FA. Ersetzte Schlüssel bleiben als „früher“ erhalten. Kann das Cockpit einen Schlüssel selbst nicht mehr lesen, fordert es ihn beim Gerät neu an.
- **Befehl `bitlocker-backup` im Agent:** sichert die Schlüssel sofort und meldet, ob sie im Cockpit sind. Die neuen Softwarepakete verschlüsseln erst danach.
### Geändert
- **SSH-Schlüssel unter Windows:** Der Agent ändert die Schlüsseldatei jetzt selbst statt mit einem PowerShell-Script. Scheitert das Schreiben, kommt die alte Datei zurück. Alle Prüfungen sind geblieben.

## [0.157.0] – 2027-01-01
Cockpit, Agent und Freischalt-Werkzeug. **Neues Agent-Paket 0.157.0:** Verschlüsselung, Neustart ohne PIN und CMD-Pakete brauchen es, CMD-Pakete außerdem das neue Freischalt-Werkzeug.
### Neu
- **Reiter „Verschlüsselung“ am System:** zeigt je Laufwerk, ob es mit BitLocker oder LUKS verschlüsselt ist, ganz oder nur im genutzten Bereich, wie es entsperrt wird und ob das System nach einem Neustart auf eine Eingabe wartet. PIN, Passwörter und Wiederherstellungsschlüssel werden nicht gelesen.
- **Neustart ohne BitLocker-PIN:** Wartet ein Windows-System beim Start auf PIN, Passwort oder USB-Stick, ist bei „Neu starten“ der Haken „einmal ohne PIN starten“ gesetzt. Der Schutz pausiert kurz vor dem Neustart für genau einen Start. Klappt das nicht, wird der Neustart abgebrochen. Bei LUKS warnt das Cockpit nur.
- **Skill für KI:** Im Software-Center gibt es neben dem Leitfaden den Button „Skill für KI“. Die ZIP-Datei bringt Claude (App und Claude Code), ChatGPT und Codex bei, Softwarepakete nach dem Leitfaden zu bauen. Den Ordner für das fertige Paket bestimmt der Nutzer. Ein selbst angelegter Ordner mit einer EXE oder MSI lässt sich damit auch nachträglich passend machen.
- **`ANGABEN.md` im Versionsordner:** „Paket anlegen“ liest Parameter, Name in der Programmliste, Herausgeber, Rückgabewerte und Höchstdauer daraus und füllt den Entwurf aus. Beim Einlesen zeigt ein Beispiel, wie der Ordner aussehen soll.
- **CMD-Pakete:** Windows-Pakete können auch aus `Install-….cmd` und `Uninstall-….cmd` bestehen.
### Geändert
- **Leitfaden für Softwarepakete:** Ordner und Pakete heißen künftig `SWC_<OS>_<Produktname>_<TYP>/<Version>`, z. B. `SWC_WIN_VLC_EXE/3.0.24`. Neu sind Abschnitte für Pakete nur aus einer EXE oder MSI, für `ANGABEN.md` und für CMD. Bisherige Namen gehen weiter.

## [0.156.0] – 2026-12-31
**Neues Agent-Paket** für das RustDesk-Setup und das Werkzeug „ITSH Freischaltung“. Der Agent selbst bringt nichts Neues gegenüber 0.148.0. Braucht das Cockpit 0.156.0.
### Sicherheit
- **RustDesk-Setup, QuickSupport:** Startet nicht mehr mit Rechten, die über die Rückfrage von Windows gegeben wurden, sondern bittet um einen normalen Start.
- **RustDesk-Setup, Passwort:** Der Prozess, der das Passwort setzt, ist nur noch für SYSTEM und Administratoren lesbar.
- **ITSH Freischaltung:** Wird der Startlink ein zweites Mal benutzt, lehnt das Werkzeug ab sofort alles ab, auch eine Anfrage, die gerade noch übertragen wird.

## [0.148.0] – 2026-12-29
Cockpit und **neues Agent-Paket**. Behebt offene Fehler: F24 bis F32.
### Neu
- **Software-Center, Deinstallieren nach dem Test:** Ein getestetes Paket lässt sich schon vor der Freigabe wieder deinstallieren, aber nur von den Systemen, auf denen es als Test lief. Beim Zurückziehen und Löschen nennt die Rückfrage die Systeme, auf denen es laut letztem Auftrag noch installiert ist.
- **Software-Center, Scripte:** Die Paketliste zeigt, womit ein Script läuft: PowerShell 5.1, PowerShell 7 oder bash.
- **Standort, Entfernung:** 0 km ist jetzt eine gültige Angabe. Nur ein leeres Feld gilt als „fehlt“. Bisher gespeicherte Nullen stehen auf „fehlt“ und müssen einmal neu eingetragen werden, weil sich nicht erkennen lässt, welche gewollt waren.
### Geändert
- **Software-Center, EXE und MSI:** Ein EXE- und ein MSI-Paket desselben Programms ersetzen einander nicht mehr, und „Aktualisieren“ richtet sich danach, wie das Programm installiert wurde. Das meldet der Agent ab 0.148.0; bei älteren Agents bleibt es wie bisher.
- **Fehler 1603 bei MSI-Paketen (Agent):** Ist das Programm schon installiert, nennt die Ausgabe das als möglichen Grund und sagt, was zu tun ist.
- **Farben der Schilder:** Blau heißt überall „läuft oder wartet, du musst nichts tun“, was gerade läuft, ist kräftiger. Orange heißt „hier muss jemand etwas tun“. Offene Jobs sind damit in Menü, Ring, Kundenzeile und beim System gleich blau. „Remote“ und „Treiber“ sind Petrol, reine Hinweise grau.
- **Knöpfe:** Bei den RustDesk-Eingängen und beim Onboarding stehen sie in gleichmäßigen Reihen, bei einem einzigen Eingang steht „1 Eintrag“.
### Behoben
- **Onboarding:** „gesperrt“ verschwindet sofort nach der Freischaltung. Bisher blieb es bis zu 5 Minuten stehen.

## [0.147.0] – 2026-12-29
Cockpit und **neues Agent-Paket**. Behebt offene Fehler: F16, F21, F23 und den größten Teil von F20.
### Sicherheit
- **RustDesk unter Windows (Agent und Setup-Programm):** Neue Installationen laufen über das MSI-Paket von RustDesk. Es entpackt sich nicht mehr in einen Ordner des angemeldeten Benutzers, in dem ein anderes Programm Dateien austauschen könnte. Geräte, auf denen RustDesk mit der EXE installiert wurde, bekommen weiter die EXE, denn RustDesk lehnt den Wechsel ab.
- **Chat:** Eine Adresse kann höchstens die Hälfte der Plätze belegen, auf denen abgelehnte Uploads zu Ende gelesen werden. Im Cockpit gilt dasselbe.
### Geändert
- **Agent-Update, Rückfall:** Die vorherige Version bleibt liegen, bis die neue ihr erstes Inventar abgeliefert hat. Bisher reichte der erste Kontakt zum Cockpit. Außerdem zählt jetzt auch ein Start, der schon an der Konfiguration scheitert, und Windows startet den Dienst danach selbst neu. Wer inzwischen von Hand eine andere Version installiert hat, behält sie.
- **Agent (Windows):** Er schreibt eine Warnung ins Log, wenn sein Datenordner aus einer älteren Installation nicht geschützt ist.
### Behoben
- **Zu große Datei im Cockpit:** Die Seite sagt gleich beim Auswählen, dass die Datei zu groß ist und was erlaubt ist. Bisher kam nach dem Hochladen eine Fehlerseite der Firewall.
- **RustDesk aktualisieren:** Geräte, auf denen RustDesk mit dem MSI-Paket installiert wurde, ließen sich über den Agent nicht aktualisieren.
- **Agent (Windows):** Ist der Domänencontroller nicht erreichbar, halten Abfragen zu Konten den Agent nicht mehr lange auf.
- **Systemseite:** Der Grund eines gescheiterten Entfernens verschwindet, wenn das Entfernen abgebrochen wird.

## [0.146.0] – 2026-12-29
Cockpit und **neues Agent-Paket**. Behebt 21 Funde des Sicherheitsscans vom 27.12.2026 (Paket 3 von 3) und drei Fehler aus den offenen Fehlern (F16 bis auf einen Rest, F18, F19). Für Freischaltungen ist das Werkzeug „ITSH Freischaltung“ ab 0.146.0 nötig.
### Sicherheit
- **Agent-Ordner (Windows):** Vor der Installation prüft der Agent seinen Datenordner. Liegt dort etwas von einem normalen Benutzer, bricht er ab und nennt den Pfad. Log- und Datenordner entstehen immer geschützt.
- **Scripte des Agents (Windows):** Scripte für Windows-Updates und Inventar laufen aus einem geschützten Ordner und lassen sich nicht mehr austauschen.
- **Agent entfernen:** Ein normaler Benutzer kann das Entfernen nicht mehr mit einem eigenen Ordner blockieren. Klappt die Vorbereitung nicht, bleibt der Agent, und die Systemseite zeigt den Grund.
- **SSH-Schlüssel unter Windows:** Der Agent trägt Schlüssel nur noch ein oder aus, wenn Ordner und Datei dem System oder einem Administrator gehören und niemand sonst sie ändern kann. Sonst ändert er nichts.
- **SSH-Schlüssel unter Linux:** Der Agent übernimmt eine `authorized_keys` von root nur noch, wenn das Konto sie selbst lesen darf, und hält einen vorhandenen Ordner `.ssh` nie für neu angelegt.
- **Abgelehnter SSH-Schlüssel:** Die Systemseite zeigt beim Auftrag unter „Was ist zu tun?“ den Besitzer, die vorhandenen Schlüssel und den fertigen Befehl oder einen Rat. Schlüssel anderer Personen bleiben immer stehen. Darf das Konto die Datei nicht lesen, nennt der Agent nichts aus ihrem Inhalt.
- **Deinstallieren aus dem Software-Center:** Der Agent prüft auch die Ordner über dem Deinstallationsprogramm und startet es nicht, wenn andere als Administratoren sie austauschen können. Die Meldung nennt den Ordner und wem er gehört oder wer ihn ändern kann.
- **Softwarepakete:** Installationsprogramme und Scripte bleiben von der Prüfung bis zum Ende gesperrt und lassen sich auch über umgebogene Verknüpfungen nicht mehr austauschen.
- **RustDesk-Installation (Agent und neues RustDesk-Setup, Windows):** eigener geschützter Temp-Ordner, der Installer bleibt von der Prüfung der Signatur bis zum Ende gesperrt. Das Setup übernimmt keinen Ordner unter `C:\ProgramData\IT-SERVICES-HAEFELE`, der einem normalen Benutzer gehört oder eine Verknüpfung ist, und sagt, was zu tun ist. Bereits verteilte Setups funktionieren weiter.
- **RustDesk-Passwort gehört fest zu seinem Auftrag:** Das verschlüsselte Passwort gilt nur für Agent und Auftrag bzw. für die RustDesk-ID. An anderer Stelle eingereicht, lehnt das Cockpit es ab. Ältere Agents und schon verteilte Setups funktionieren weiter.
- **Freischaltung mit Rechnernamen:** Anfrage und Ticket nennen je Gerät Rechnername und Kennnummer. Das Werkzeug zeigt sie mit dem Kundennamen vor dem Unterschreiben. Der Agent nimmt ein Ticket nur an, wenn sein eigener Rechnername darin steht. Sonst bleibt das Gerät gesperrt, und die Kachel „Onboarding“ nennt den Grund. Ältere Agents lassen sich mit den neuen Tickets weiter freischalten.
- **Keine Weiterleitungen:** Der Agent folgt bei Anfragen an das Cockpit keiner Weiterleitung mehr. Ein übernommenes Cockpit kann ihn so nicht mehr an andere Adressen im Kundennetz schicken.
- **Sperren von Hand:** Eine in der `config.json` gesetzte Sperre geht beim Registrieren und Freischalten nicht mehr verloren und gilt sofort. Eine ungültige `config.json` überschreibt der Agent dabei nicht.
- **Inventar mit Grenzen:** Ein Benutzer kann mit übergroßen Einträgen in seiner Programmliste nicht mehr verhindern, dass der Rechner sein Inventar meldet. Zu große Berichte kommen gekürzt an, mit Hinweis beim System.
- **Docker und ClamAV:** Präparierte Images oder Dateien halten Inventar und Agent nicht mehr auf. Das Cockpit entfernt Nullzeichen selbst, das hilft auch älteren Agents.
- **AnyDesk-ID (Windows):** Sie erscheint nur noch, wenn AnyDesk für den Rechner installiert ist und die Datei SYSTEM oder Administratoren gehört. Nur gestartete (portable) AnyDesk-Programme werden nicht mehr gemeldet.
- **System wechselt den Kunden:** Der frühere Kunde sieht auf der Lizenzseite und im Verlauf keinen neuen Namen mehr. Kundenrollen sehen in Jobs zu SSH-Schlüsseln des früheren Kunden weder Konto noch Anmeldenamen; bei anderen Schlüsseln des Cockpits steht „Schlüssel des Cockpits“ statt des Namens. Das gilt auch für Verlauf und Export.
- **Meldungen der Agents** zum Entfernen und Freischalten erscheinen ohne unsichtbare Zeichen, ihre Texte stehen in Anführungszeichen. `itsh-cockpit-agent status` zeigt Fehlertexte ohne Steuerzeichen und auf 300 Zeichen gekürzt.
### Geändert
- **RustDesk-Passwort:** Es zählt nur noch als gesetzt, wenn RustDesk es bestätigt. Antwortet der Dienst noch nicht, versuchen Agent und Setup es bis zu 45 Sekunden lang erneut. Hat RustDesk es nicht übernommen, schlägt der Auftrag mit Grund fehl, und das bisherige Passwort bleibt im Cockpit.
- **Schild „nicht bestätigt“:** Es steht bei „RustDesk-Eingänge“ und auf der Systemseite, wenn RustDesk das Passwort beim Setup nicht bestätigt hat. Das Setup zeigt die ID trotzdem an und bittet darum, sie auch telefonisch durchzugeben.
- **SSH-Schlüssel schon vorhanden:** Unter Windows meldet der Agent nur noch Erfolg, wenn der SSH-Server die Datei für das Konto auch annimmt.
### Behoben
- **Chat:** Wird ein großer Upload abgewiesen, zeigt der Chat den Grund oder führt zur Anmeldung, statt es immer wieder zu versuchen.
- **SSH-Zugang (Windows):** Ein abgelehnter Zugang entfernt nicht mehr die gemeinsame Schlüsselzeile eines anderen Zugangs.
- **Systemliste:** Nach einem Kundenwechsel zählt sie für den neuen Kunden nur Aufträge seit dem Wechsel.
- **Audit-Log:** Benutzer anlegen, ändern und löschen, Einwilligungen, Passwort oder zweiten Faktor zurücksetzen und das Ausscheiden eines Globalen Admins werden nur zusammen mit dem Eintrag gespeichert.
- **Wiederherstellung:** Der Wiederherstellungstest gibt danach keinen falschen Alarm mehr.
- **Ticket und Anhang gleichzeitig löschen** führt nicht mehr zu einem Fehler.
- **Agent, Log-Ordner:** Ein nicht nutzbarer Log-Ordner beendet den Dienst nicht mehr, so bleibt auch der Rückfall nach einem Update möglich. Unter Windows steht der Grund in der Ereignisanzeige.
- **Agent, Virenscanner (Windows):** Hält er ein neues Script kurz fest, wartet der Agent bis zu 2 Sekunden, statt den Job abzubrechen.
- **Agent, SSH-Schlüssel suchen:** Eine hängende Suche startet nicht mehrfach.
### Bewusst nicht geändert
- **Paketsysteme** (Chocolatey, apt, dnf, yum, zypper) werden nicht eingeschränkt.
- **RustDesk unter Linux:** Das Passwort ist beim Setzen weiter kurz für lokale Benutzer sichtbar, RustDesk bietet keinen anderen Weg.

## [0.142.0] – 2026-12-26
Betrifft nur das Cockpit. Das Agent-Paket 0.142.0 bringt am Agent nichts Neues, es enthält alles aus 0.138.0, 0.140.0 und 0.141.0.
### Neu
- **Support beendet:** Das Cockpit kennzeichnet Betriebssysteme und Programme, für die es keinen Support mehr gibt. Die Daten kommen von endoflife.date und werden bei der täglichen Prüfung geladen.
  - **Seite „Bekannte Lücken“:** neuer Ring „Support beendet“ mit Liste: was, seit wann, Nachfolger, welches System. Auf Wunsch auch, was in den nächsten 180 Tagen endet.
  - **Systemübersicht und Systemseite:** Schild mit Datum am Betriebssystem, dazu die Karte „Support der Programme“.
  - Es zählt der normale und der erweiterte Support. Bezahlter Zusatzsupport (z. B. ESU) zählt nicht, so ein System lässt sich mit Grund ausblenden.
- **Datenschutzerklärung, E-Mails an das Ticketsystem:** Ist der Mail-Eingang eingerichtet, beschreibt ein eigener Abschnitt, was gespeichert und wann es gelöscht wird. Die Fristen kommen aus „Aufbewahrung & Dateigrößen“, die Frist im Postfach steht nur da, wenn das Löschen dort an ist.
  - **Eigene Firma:** neues Feld „Mail-Anbieter mit Anschrift“. Ist es gefüllt, nennt der Abschnitt „Empfänger“ den Anbieter.
  - Die Seite „Datenschutz ITSH Cockpit“ nennt E-Mails und Tickets bei den Datenkategorien und Fristen.
### Behoben
- **Fehlalarme bei Adobe:** Alte Einträge der NVD schreiben die Version mit vollem Jahr (2017.009). Dadurch galten aktuelle Versionen als betroffen.
- **Hinweis zu den Grenzen:** Er behauptete, Docker-Container würden nicht geprüft. Das macht das Cockpit seit 0.140.0.

## [0.141.0] – 2026-12-26
Braucht zwei Einträge in der `.env` des Servers (siehe „Geändert“) und das Agent-Paket 0.141.0, das auch alles aus 0.138.0 und 0.140.0 enthält.
### Geändert
- **Keine feste Adresse mehr im Agent:** Eine Neuinstallation ohne `-server` bricht mit einem klaren Hinweis ab. Bisher nahm der Agent dann `cockpit.its-haefele.de`. Installierte Agents behalten ihre Adresse, die Befehle aus dem Cockpit enthalten sie schon immer. Die Beschreibung des Dienstes nennt keine Adresse mehr.
- **Keine feste Adresse mehr am Server:** `COCKPIT_PUBLIC_HOST` und `COCKPIT_HOST_IP` müssen in der `.env` stehen. Fehlt einer der Werte, bricht das Update mit einer klaren Meldung ab.
### Behoben
- **Mail-Eingang, Hinweistext:** Er behauptete, im Postfach werde nie gelöscht. Seit 0.140.0 ist das einstellbar.

## [0.138.0] – 2026-12-26
Punkte mit „Braucht Agent 0.138.0“ wirken erst mit dem neuen Agent-Paket, der Rest betrifft nur das Cockpit.
### Neu
- **Docker-Container anzeigen:** Der Linux-Agent meldet die Container eines Systems mit Name, Projekt, Image, Version, Baudatum des Images und Status. Er liest nur, startet und ändert nichts und meldet weder Umgebungsvariablen noch Befehle oder eingebundene Ordner. Braucht Agent 0.138.0.
  - **Seite „Container“ im Software-Center** mit Ringen (Alle, Laufen, Probleme, Gestoppt, Altes Image), Suche und Blättern. „Altes Image“ heißt: vor mehr als 90 Tagen gebaut.
  - **Am System** steht eine Kachel, sobald es Docker gibt. Lässt sich Docker nicht abfragen, steht das da.
  - Sehen darf das, wer auch „Bekannte Lücken“ sieht; Kundenrollen nur ihre Kunden. Den Inhalt der Images prüft das Cockpit noch nicht auf Lücken.
- **Aufbewahrung, Agent-Pakete:** Einstellbar ist, von wie vielen Agent-Versionen die Dateien bleiben (2 bis 20, Vorgabe 3).
### Geändert
- **Alte Agent-Pakete** belegten den größten Teil der Datenbank und steckten in jeder Sicherung. Das Cockpit löscht ihre Dateien jetzt, die Einträge mit den Änderungen bleiben. Pakete, auf die noch ein System aktualisiert werden soll, und das neueste freigegebene bleiben immer.
- **Chat-Dateien am Sicherungsziel** lassen Platz für drei Sicherungen, mindestens 1 GB. Reicht der Platz nicht, warten sie, und das Ziel zeigt „Platz knapp“. Nennt ein Ziel seinen freien Platz nicht, bleibt es wie bisher.
- **Ringe auf dem Handy** laufen beim Scrollen nicht mehr mit und verdecken nichts mehr.
### Behoben
- **Button „Jetzt prüfen“** bei „Bekannte Lücken“ in den Einstellungen sah aus wie ein Schild. Er ist jetzt gefüllt und steht neben „Speichern“.
- **Paketaufträge unter Linux:** Wird der Agent-Dienst während eines Auftrags beendet, darf die Paketverwaltung ihren Schritt abschließen, statt mittendrin abzubrechen. Gilt auch für bestehende Installationen, außer die Dienstdatei wurde von Hand geändert. Braucht Agent 0.138.0.

## [0.137.0] – 2026-12-26
Punkte mit „Braucht Agent 0.137.0“ wirken erst mit dem neuen Agent-Paket, der Rest betrifft nur das Cockpit.
### Neu
- **Bekannte Lücken (CVE):** Das Cockpit vergleicht die installierte Software aller Systeme mit öffentlichen Listen bekannter Sicherheitslücken (Debian, Ubuntu, NVD, CISA KEV). Es lädt nur die Listen herunter, deine Daten bleiben auf dem Server.
  - **Seite „Bekannte Lücken“ im Software-Center:** je Programm und System die schwerste Lücke, weitere zum Aufklappen, dazu Einstufung, ob sie schon ausgenutzt wird und in welcher Version sie behoben ist. Filter über die Ringe, die Suche und die Schalter. Lücken ohne Update sind zunächst ausgeblendet, ihre Anzahl steht am Schalter.
  - **Am System:** Kachel mit der Anzahl je Einstufung und eine eigene Seite, auch mit den Programmen, die nicht geprüft werden konnten, und dem Grund.
  - **„Aktualisieren“** steht dort, wo das Cockpit das Programm auf diesem System schon heute aktualisieren kann.
  - **Ausblenden** geht nur mit Grund und steht im Audit-Protokoll. Wird eine ausgeblendete Lücke später aktiv ausgenutzt, erscheint sie wieder.
  - **Einstellung** unter Einstellungen → Überwachung: ein/aus, alle 1 bis 30 Tage, Uhrzeit, „Jetzt prüfen“. Ab Werk ist die Prüfung an und läuft täglich um 04:00 Uhr, höchstens einmal am Tag. Die Glocke meldet dem Globalen Admin, wenn lange keine Prüfung gelang.
  - **Grenzen:** „Nicht geprüft“ heißt nicht sicher. Edge zeigt zu wenig, Office und der Inhalt von Docker-Containern werden nicht geprüft, für Ubuntu fehlen Lücken ohne Update, und Versionen ohne Support des Herstellers zeigen zu wenig. Linux-Pakete und Windows selbst brauchen Agent 0.137.0.
- **Notzugang mit Notfallschlüssel:** `user add` und `user reset` auf dem Server gehen nur noch mit einem Notfallschlüssel, sobald es einen gibt. `user reset` gilt nur für den Benutzer des Schlüssels. Jede Benutzung ersetzt den Schlüssel, der Befehl zeigt den neuen einmal an; ein abgelehnter Befehl ändert nichts. Unter Einstellungen → Notzugang erzeugt ein Globaler Admin einen neuen Schlüssel samt Blatt für den Passwort-Tresor (kopieren, drucken). Die Glocke meldet jede Benutzung, bis sie zur Kenntnis genommen ist, und erinnert, solange kein Schlüssel eingerichtet ist. In bestehenden Cockpits laufen beide Befehle bis dahin ohne Schlüssel.
- **Neuinstallation:** `deploy.sh --install` legt den ersten Globalen Admin selbst an und zeigt Startpasswort und ersten Notfallschlüssel einmal an. Der erste Benutzer muss Globaler Admin sein.
### Geändert
- **PowerShell 7 wird vor dem Start genauer geprüft:** Können andere als Administratoren (unter Linux root) den Installationsordner oder eine Datei darin ändern, startet der Agent das Script nicht und nennt die Stelle. Braucht Agent 0.137.0.
- **Deinstallation von EXE-Programmen:** Der Agent startet das Deinstallationsprogramm nur noch, wenn ausschließlich Administratoren und Windows selbst es ändern können. Neu abgelehnt werden damit auch Rechte einzelner Benutzerkonten, von Dienstkonten, LOKAL und Remotedesktop-Anmeldungen. Braucht Agent 0.137.0.
- **Paketjob unter Linux abbrechen:** Die Paketverwaltung bekommt bis zu 45 Sekunden, um den laufenden Schritt sauber zu beenden. Bisher wurde sie sofort beendet, und Pakete konnten halb eingerichtet zurückbleiben. Braucht Agent 0.137.0.
- **Sehr lange Ausgaben:** Der Agent behält von der Ausgabe eines Jobs nur noch Anfang und Ende im Speicher. Die Anzeige im Cockpit bleibt gleich. Braucht Agent 0.137.0.
- **Inventar** enthält unter Linux zusätzlich das Quellpaket, wenn es anders heißt oder eine andere Version hat, und unter Windows die Revision des Builds (Vorbereitung für die Prüfung auf bekannte Sicherheitslücken). Braucht Agent 0.137.0.
- **Paketablage, neue Version:** „Paket anlegen“ übernimmt die Angaben der vorigen Version aus demselben Ordner: Parameter, Name in der Programmliste, Herausgeber, Rückgabewerte, Deinstallation, Höchstdauer und Notiz. Vorrang hat die freigegebene, sonst die neueste. Die Paketseite nennt sie zum Prüfen. Datei, Link und Prüfsumme kommen aus dem neuen Ordner; unterschreiben, testen und freigeben bleiben nötig.
- **`user reset` auf dem Server** schaltet von Hand gesperrte Benutzer nicht mehr nebenbei ein. Das geht nur noch mit `-enable` und steht im Audit-Protokoll. Die Meldungen von `user add` und `user reset` sind jetzt deutsch, und `user add` lehnt unbekannte Kundennummern ab.
### Behoben
- **Chat-Dateien an den Sicherungszielen, nach einem Update:** Startet der Chat etwas später als der Sicherungsdienst, wartet der erste Abgleich bis zu 2 Minuten. Bisher stand er bis zu einer Stunde als „fehlgeschlagen“ da. Sicherungen warten nicht, und ein Chat, der wegbleibt, wird weiter gemeldet.
- **Verlauf der Sicherungsziele:** Derselbe Fehler bei den Chat-Dateien steht nur noch einmal da, mit der Zeit des ersten und des letzten Auftretens. Sicherungen und Chat-Dateien behalten je 200 Einträge und verdrängen sich nicht mehr.
- **Ticket speichern:** Geräte, die inzwischen einem anderen Kunden gehören, gingen dabei vom Ticket verloren. Sie bleiben jetzt; das Ticket nennt ihre Anzahl.
- **Chat, ungelesene Nachrichten:** Nach einem Verbindungsabbruch zeigte das Gerät noch die alte Zahl, auch wenn der Chat auf einem anderen Gerät schon gelesen war.
- **Abrechnungs-PDF doppelt:** Zwei gleichzeitige Klicks legen die Aufstellung nur einmal als Dokument ab.
- **Verlauf der Wiederherstellungen:** Eine auf dem Server mit `restore-undo` zurückgenommene Wiederherstellung steht jetzt als „zurückgenommen“ statt „erfolgreich“. Das gilt für künftige Fälle, ältere Einträge bleiben.

## [0.134.1] – 2026-12-25
Ergebnis der Durchsicht des gesamten Codes. Die Punkte unter „Agent“ brauchen Agent 0.134.1.
### Neu
- **Abrechnung, ältere Monate:** Offene Tasks aus Monaten vor dem angezeigten stehen auf der Abrechnungsseite in einer eigenen Kachel, dazu gibt es einen Hinweis in der Glocke. Bisher fielen vergessene Monate nirgends auf.
- **Ticket neu zuordnen:** Hinweis, dass die Beschreibung für den neuen Kunden sichtbar wird. Anhänge aus E-Mails des bisherigen Kunden werden dabei „intern“.
### Geändert
- **Preise:** Die fünf Preise der Abrechnung (`stunde`, `stunde_ausserhalb`, `kontingent`, `kontingent_ausserhalb`, `km`) lassen sich nicht mehr entfernen. 0,00 bleibt möglich.
- **Jobs:** Windows-Updates und „Alles aktualisieren“ gehen einzeln an den Agent, andere lange Jobs höchstens zu zweit. Bisher konnten wartende Jobs nach 3 Stunden als fehlgeschlagen gelten, bevor sie begonnen hatten. Ein Neustart, der direkt danach angelegt wird, wartet auf das Ende und verfällt wie bisher nach 1 Stunde.
### Behoben
- **Abrechnung:** Fehlt ein Preis oder lässt er sich nicht lesen, wird nicht abgerechnet. Bisher zählte er als 0,00. Auch Verträge und ihre Dokumente entstehen nicht mehr mit fehlenden Preisen, Kontakten oder Geräten.
- **Verträge, Fristen am Monatsende:** Beginn 31.05., 12 Monate, 3 Monate Kündigungsfrist ergibt den 28.02. statt des 03.03.
- **Chat:** Geht beim Senden die Verbindung verloren und kam die Nachricht nicht an, steht der Text wieder im Feld, mit Hinweis. Bisher war er weg.
- **Systemseite:** Benutzer einzelner Kunden sehen nur Jobs aus der Zeit, seit der das System zu ihrem Kunden gehört.
- **Agent-Updates:** Einstellungen je Kunde ziehen bei einer neuen Kundennummer mit und verschwinden mit dem Kunden. Ein Lesefehler setzt sie nicht mehr auf die Vorgaben zurück. Eine verspätete Fehlermeldung zu einer alten Version löscht kein neues Ziel. Für langsame Leitungen gibt es mehr Zeit zum Herunterladen, auch beim Agent- und RustDesk-Setup.
- **Installation unter Linux:** Der Hinweis nennt den richtigen Dienstnamen.
### Agent
- **Hängende Abfragen:** Hält ein Unterprozess die Ausgabe offen, wartet der Agent nicht mehr endlos.
- **Chocolatey:** Installationen nutzen einen geschützten temporären Ordner statt `C:\Windows\Temp`, in den jeder Benutzer schreiben darf.
- **Update nach einem Rückfall:** „Update starten“ installiert eine zurückgenommene Version auf Wunsch noch einmal.
- **„Alles aktualisieren“** darf 150 statt 30 Minuten dauern.
- **SSH-Port:** Der Agent fragt ihn bei `sshd` ab und erkennt so auch Einträge in `sshd_config.d`.
- **Stromausfall:** Neues Programm und Konfiguration sind sicher auf der Platte, bevor sie die alten Dateien ersetzen. Lassen sich die Zugangsdaten nach der Anmeldung nicht speichern, versucht es der Agent erneut.
- **Jobs:** Nach erledigten Jobs fragt der Agent sofort nach weiteren. Den neuen Stand meldet er einmal, wenn keine mehr da sind.

## [0.133.0] – 2026-12-25
### Neu
- **Paketseite, Hinweis auf gesperrte veraltete Systeme:** Lassen sich veraltete Systeme gerade nicht aktualisieren, steht unter „Versionen im Einsatz“, wie viele es sind und warum (z. B. „1 × Jobs: aus“), mit Link auf die Liste. Bisher war nicht zu sehen, warum „Aktualisieren (5)“ weniger zählt als die Tabelle.
### Geändert
- **Paketablage, Grenzen für Downloads:** „Gleichzeitige Downloads“ und „Bremse in Mbit/s“ stehen in einem eigenen Kasten mit einem gemeinsamen Button „Speichern“. Bisher sah er aus, als gälte er nur für die Bremse.
### Behoben
- **Softwarepakete, falsches „erfolgreich“:** Ist RustDesk als MSI installiert, bricht die EXE ab, meldet aber Erfolg. Der Auftrag endet jetzt mit Fehler und dem Hinweis, zuerst die MSI zu deinstallieren. Auch sonst gilt ein Update per EXE oder MSI als fehlgeschlagen, wenn unter dem angegebenen Namen in der Programmliste nach 2 Minuten unverändert die ältere Version steht. Braucht Agent 0.133.0.

## [0.132.0] – 2026-12-24
### Geändert
- **Paketablage: Adresse jederzeit änderbar.** Art, Server, Port, Freigabe und Ordner lassen sich auch ändern, wenn schon Pakete in der Ablage liegen. Die Ablage schaltet sich dann aus, bis die Verbindung getestet und sie wieder eingeschaltet ist. Danach liest das Cockpit alle Dateien neu ein. Sind sie gleich, bleiben Unterschrift und Freigabe gültig, sonst ist nur das betroffene Paket gesperrt. Eine IP-Adresse geht genauso gut wie ein DNS-Name.
- **Paketname wie der Ordner:** „Paket anlegen“ übernimmt den ganzen Ordnernamen, z. B. `SWC_WIN_IrfanView`. Bestehende Pakete behalten ihren Namen.
- **Formular „Paket bearbeiten“ neu angeordnet:** Leitfaden unter der Überschrift, „Installations-Script“ und „Deinstallations-Script“ nebeneinander, Parameter über die ganze Breite. Der Haken „Deinstallations-Script wird nicht benötigt“ steht bei Script-Paketen immer da.
- **Script-Pakete: Parameter und Wert in einer Zeile**, z. B. `-FileUrl https://…`, ohne Anführungszeichen. Zwei Zeilen gehen weiter. Steht in einem älteren Script-Paket schon `-Name Wert` in einer Zeile, kommt es nach dem nächsten Bearbeiten oder Kopieren als Name und Wert getrennt im Script an; unterschriebene Pakete ändern sich nicht. Bei EXE/MSI bleibt jede Zeile ein Parameter.
- **Leitfaden für Scripte:** Die Vorlagen schicken beim Download die Startseite des Servers als Herkunft (`Referer`) mit. Manche Hersteller, z. B. irfanview.info, liefern sonst nur eine HTML-Seite. Im Software-Center steht der Button jetzt unter der Überschrift.
- **RustDesk-Einstellungen:** neuer Name für Kachel und Seite, volle Breite. Die Version gilt nur noch für die Installer-EXE.
- **RustDesk-Passwort anzeigen:** Button „Passwort kopieren“, keine grüne Linie mehr, und die Seite springt nach „Passwort anzeigen“ wieder zu RustDesk.
### Entfernt
- **Button „RustDesk installieren/aktualisieren“** auf System- und Kundenseite, Windows und Linux: RustDesk kommt jetzt aus dem Software-Center. „Einrichten“ (Windows) und „Neues RustDesk-Passwort“ bleiben.
- Schalter „Linux ohne Desktop zulassen“; der gespeicherte Wert gilt weiter.
### Behoben
- **Agent, Deinstallieren (Windows):** Ob es geklappt hat, entscheidet jetzt die Programmliste, nicht der Rückgabewert. RustDesk beendet beim Entfernen auch sein eigenes Deinstallationsprogramm und galt deshalb als fehlgeschlagen. Gilt erst mit der neuen Agent-Version.

## [0.127.0] – 2026-12-22
### Neu
- **Software-Center: Script-Pakete für Windows und Linux (Stufe 2):** Neben Download-Paketen (EXE/MSI) gibt es die Art „Script“. Windows: `.ps1` mit Windows PowerShell 5.1 oder PowerShell 7. Linux: `.sh` mit bash oder `.ps1` mit PowerShell 7. Script und optionales Deinstallations-Script (je höchstens 256 KB, UTF-8, `.sh` mit Zeilenenden LF) werden im Cockpit hochgeladen, mit dem Freischalt-Werkzeug signiert, getestet, freigegeben und verteilt wie bisher. Feste Parameter, erlaubte Rückgabewerte und Höchstdauer stehen im Paket und sind mit signiert. Deinstallieren gibt es nur mit Deinstallations-Script. Import und Export nehmen die Scripte mit.
- **Software-Center für Linux:** Linux-Systeme bekommen Script-Pakete ab Agent 0.127.0. Ein Paket passt nur zu Systemen seines Betriebssystems (Schild „kein Windows“ bzw. neu „kein Linux“). „Schon installiert“ und die Spalte „Installiert“ vergleichen unter Linux mit der Paketliste (dpkg/rpm) des Inventars; der Eintrag ist dort genau ein Paketname, z. B. `openssh-server`.
- **Agent führt Scripte aus:** Der Agent holt das Script beim Cockpit, prüft Größe und SHA-256 gegen die Signatur, legt es in einen Arbeitsordner nur für SYSTEM/Administratoren bzw. root, prüft es unmittelbar vor dem Start noch einmal und startet es ohne Fenster bzw. ohne Terminal. Die Ausgabe kommt mit Anfang und Ende in den Job. Höchstdauer und Abbrechen beenden den ganzen Prozessbaum bzw. die Prozessgruppe.
- **Paketseite vor dem Signieren:** zeigt Name, SHA-256 und genaue Größe des gespeicherten Scripts und Deinstallations-Scripts zum Vergleich mit dem Freischalt-Werkzeug.
- **Fernwartungs-Kachel: Zeile „SSH“ immer da:** Meldet das Inventar keinen SSH-Dienst, steht dort das Schild „nicht installiert“.
### Geändert
- **ITSH Freischaltung – Deinstallations-Script ist Pflicht:** Enthält die Anfrage ein Deinstallations-Script, berechnet das Werkzeug Größe und SHA-256 selbst aus der lokalen Datei (Befehl `-remove-file`, im Menü und im Fenster als Pflichtfeld) und signiert ohne sie oder bei Abweichung nicht. So kann ein übernommenes Cockpit kein fremdes Deinstallations-Script mitsignieren lassen.
- **Härtung der EXE-Deinstallation:** Der Agent startet ein eingetragenes Deinstallationsprogramm nicht, wenn Benutzer, Authentifizierte Benutzer, Jeder oder INTERAKTIV das Programm oder seinen Ordner ändern dürfen, wenn es nicht auf einem lokalen festen Laufwerk liegt oder wenn es ein Programm aus dem Windows-Ordner ist (z. B. `rundll32`, `cmd`, `sdbinst`). Solche Programme dann von Hand deinstallieren. MSI ist nicht betroffen.
- **Herausgeberprüfung** (Windows-Signatur der Installationsdatei) endet nach höchstens 2 Minuten mit Meldung, statt bis zur Höchstdauer des Pakets zu warten.
- **Software-Center mit gewähltem System** (von der Systemseite aus): Es zeigt nur noch Pakete für das Betriebssystem dieses Systems.
- Neues Agent-Paket 0.127.0 und neues Werkzeug „ITSH Freischaltung“. Script-Pakete sind erst für Agents ab 0.127.0 wählbar; vorhandene signierte Pakete bleiben gültig.
### Behoben
- **Download-Pakete auf Systemen ohne Windows** melden jetzt klar, dass das Paket für Windows ist, statt mit einer allgemeinen Meldung zu scheitern.
- **Abbruch beim Holen eines Scripts:** Wird ein Script-Auftrag beim Holen des Scripts abgebrochen oder läuft die Höchstdauer ab, meldet der Agent das so statt „keine Verbindung zum Cockpit“.

## [0.125.0] – 2026-12-21
### Behoben
- **Software-Download bei Herstellern mit Hotlink-Schutz:** Manche Download-Server (z. B. irfanview.info) liefern ohne Herkunftsangabe eine Webseite statt der Datei; der Agent meldete dann „file incomplete“. Der Agent nennt jetzt bei jedem Download die Startseite des jeweiligen Servers als Herkunft (`Referer`, nur Adresse des Servers, nie Pfad oder Query), auch nach Weiterleitungen. Kommt trotzdem eine Webseite, sagt die Meldung das ausdrücklich.
### Geändert
- Neues Agent-Paket 0.125.0. Bereits unterschriebene Pakete bleiben gültig; ITSH Freischaltung ist unverändert.

## [0.124.0] – 2026-12-21
### Neu
- **Dateien hineinziehen:** Felder für eine einzelne Datei (z. B. die unterschriebene Datei beim Softwarepaket, Onboarding-Ticket, Schlüsselwechsel, Bilder) nehmen eine Datei jetzt auch per Ziehen und Ablegen an.
- **ITSH Freischaltung – Speicherort:** „Datei wählen …“ öffnet unter Windows den Dialog des Explorers. Die unterschriebene Datei landet dadurch standardmäßig im Ordner der Anfrage (sonst der Installationsdatei, sonst Downloads); „Speichern in“ zeigt den Ordner, „Ändern …“ wählt einen anderen. Auch beim Erzeugen der Schlüssel lässt sich der Ordner so wählen.
- **ITSH Freischaltung – Hell/Dunkel:** Umschalter oben rechts (Automatisch, Hell, Dunkel); die Wahl bleibt gespeichert.
### Geändert
- Das neue Werkzeug kommt mit dem Agent-Paket 0.124.0.

## [0.123.0] – 2026-12-21
### Neu
- **„ITSH Freischaltung“ mit eigenem Fenster:** Ein Doppelklick unter Windows öffnet jetzt eine Oberfläche zum Klicken mit den Reitern Softwarepakete, Tickets, Schlüsselwechsel, Schlüssel erzeugen und Hilfe. Anfrage und Schlüsseldatei werden vorgeschlagen, alle Angaben stehen vor dem Unterschreiben als Tabelle da. Das Fenster öffnet sich in Edge oder Chrome ohne Adressleiste und Menü, privat und mit eigenem, leerem Profil. Es läuft nur auf dem eigenen PC und ist nur über einen einmaligen Startlink erreichbar.
- **Konsole bleibt:** Das bisherige Menü gibt es mit `ITSH-Freischaltung menu`, alle Befehle mit Parametern sind unverändert. Unter Linux startet das Werkzeug weiter mit dem Menü.
### Geändert
- **Anleitung „Freischaltung signieren“** im Cockpit beschreibt das neue Fenster.
- Das neue Werkzeug kommt mit dem nächsten Agent-Paket.

## [0.121.0] – 2026-12-20
### Neu
- **Software-Center mit eigenen Softwarepaketen (nur Windows, EXE und MSI):** Pakete per Download-Adresse anlegen, importieren und exportieren, unterschreiben, auf einem PC testen, freigeben und an alle Kunden, einzelne Kunden oder einzelne Systeme verteilen. Deinstallieren geht genauso. Jeder Auftrag zeigt das Ergebnis je System, Fehlgeschlagene lassen sich wiederholen und offene abbrechen. Dafür brauchen die Systeme den Agent 0.121.0 und den aktuellen Freischalt-Schlüssel.
- **Unterschrift mit dem Firmenschlüssel:** „ITSH Freischaltung“ hat den Menüpunkt „4 Softwarepaket signieren“. Das Werkzeug berechnet die Prüfsumme selbst aus der Installationsdatei. Der Agent installiert nur, was gültig unterschrieben ist und genau dieser Datei entspricht. Die Unterschrift gilt 12 Monate.
- **Rolle „Global-Softwareversorgung“:** bereitet Pakete vor, testet und verteilt sie. Unterschreiben, freigeben, zurückziehen und löschen darf nur der Globale Admin. Die Rolle sieht nur das Software-Center und das eigene Konto, im Chat nur interne Nachrichten. Kunden-Admins verteilen freigegebene Pakete an ihre eigenen Systeme.
### Geändert
- **Reihenfolge der Jobs:** Ein Softwareauftrag geht immer allein an den PC, nach allen älteren Jobs. Jüngere Jobs warten, bis er abgeholt ist.
### Sicherheit
- **Installationsprogramme laufen in einem geschützten Ordner:** Auch ihr TEMP-Ordner ist nur für SYSTEM und Administratoren beschreibbar, damit niemand auf dem PC etwas unterschieben kann.

## [0.100.1] – 2026-12-15
### Geändert
- **Verbindung zuerst über IPv4:** Der Agent (Windows und Linux) und das RustDesk-Setup verbinden sich mit dem Cockpit zuerst über IPv4. IPv6 wird nur verwendet, wenn IPv4 nicht funktioniert. Braucht Agent 0.100.1.

## [0.87.1] – 2026-12-11
### Behoben
- **Neustart-Warnung kam auf Debian 13 nicht im Terminal an:** Der Agent kündigt einen Neustart (und dessen Abbruch) unter Linux jetzt zusätzlich selbst an – in allen Terminals und auf dem Desktop, wie die Nachricht aus 0.86.1. Auf älteren Systemen kann die Ankündigung von `shutdown` zusätzlich erscheinen. Braucht Agent 0.87.1.

## [0.86.1] – 2026-12-11
### Behoben
- **Nachricht kam auf Debian 13 nicht im Terminal an:** Neuere systemd-Versionen nennen bei SSH-Anmeldungen kein Terminal mehr; der Agent hat die Sitzung deshalb übersprungen („niemand angemeldet“), und auch `wall` erreicht sie nicht. Der Agent findet die Terminals jetzt selbst über die laufenden Programme und schreibt direkt hinein (Umlaute unverändert), ohne `wall`. Ein Terminal in einem anderen (z. B. `sudo`) bekommt die Nachricht nur einmal. Braucht Agent 0.86.1.

## [0.86.0] – 2026-12-11
### Neu
- **Nachricht an angemeldete Benutzer:** auf der Systemseite („Nachricht senden“ neben „Neu starten“) an ein System, auf der Kundenseite an mehrere – dort sind am Anfang alle Systeme angehakt. Alle Sitzungen bekommen sie, auch auf Terminalservern: unter Windows als Fenster, unter Linux in allen Terminals und auf dem Desktop als Benachrichtigung. Verschwindet nach 15 Minuten bis 8 Stunden; wer bis dahin nicht an ist, bekommt sie nicht mehr. Recht „Jobs“ + 2FA, Verlauf und „Zuletzt gesendet“ mit Ergebnis (nur Anzahl der Sitzungen, keine Benutzernamen). Braucht Agent 0.86.0. Migration 0074.

## [0.79.0] – 2026-12-10
### Neu
- **Virenschutz auf Windows Server:** Der Agent erkennt neben Microsoft Defender jetzt auch Sophos, Trend Micro (Apex One/Worry-Free, Deep Security/Vision One), Bitdefender GravityZone, ESET, CrowdStrike Falcon, SentinelOne, G DATA, WithSecure, Malwarebytes/ThreatDown, Avast/AVG Business, Webroot, WatchGuard (Panda) und Acronis Cyber Protect an ihren Windows-Diensten (Server haben kein Sicherheitscenter). Aktiv = Schutzdienst läuft.
- Signaturalter, wo lokal lesbar: ESET (RMM-Schnittstelle, per Policy aktiviert), Bitdefender (`eps.rmm.exe`), Sophos (AutoUpdate in der Registry), Trend Micro Apex One/Worry-Free (Pattern-Datum); sonst „Konsole des Herstellers“.
- Kritisch auf Windows Server nur, wenn ein erkanntes, aktives Produkt veraltete Signaturen hat (lesbar und älter als 2 Tage); ein gestoppter Schutzdienst oder ein Server ohne Virenschutz wird nur angezeigt. Agent 0.79.0 nötig.
### Behoben
- Systemseite: das Signaturalter (Defender, ClamAV) zeigte statt der Tage eine interne Zahl.

## [0.68.6] – 2026-12-08
### Behoben
- **RustDesk 1.5.4 lässt sich unter Windows wieder installieren.** RustDesk signiert ab 1.5.4 mit einem neuen Zertifikat (DigiCert statt Sectigo), in dem die Organisation `Purslane` statt `PURSLANE` heißt; die Herausgeberprüfung lehnte den Installer deshalb ab („signature check failed: unexpected publisher“). Beide Schreibweisen werden jetzt akzeptiert, der Vergleich bleibt exakt. Agent und Setup-Programm (Windows).

## [0.65.4] – 2026-12-05
### Behoben
- **Agent (Windows): Zustand speichern bei gleichzeitigem Lesen.** Der Agent ersetzt `state.json` und den Spool per Umbenennen; war die Datei gerade von einem anderen Prozess geöffnet (z. B. `ITSH_Cockpit-agent status`, Virenscanner, Backup), schlug das mit „Access is denied“ fehl und der Zustand (z. B. gemeldete TLS-Phase, Update-Status) war erst beim nächsten Speichern aktuell. Das Umbenennen wird unter Windows jetzt bis zu 9× mit wachsender Pause wiederholt (höchstens 0,45 s). Linux unverändert. Neuer Agent (Windows).

## [0.62.0] – 2026-12-04
### Neu
- **Webterminal: Ablehnungsgrund sofort im Cockpit.** Lehnt der Agent eine Sitzung ab, meldet er den Grund (neuer Endpunkt `POST /api/v1/agents/terminal/{session}/fail`). Der Browser zeigt sofort z. B. „SSH-Dienst auf 127.0.0.1 nicht erreichbar“, „SSH-Port geändert“, „am Gerät gesperrt“, „schon zwei Webterminals“ oder „Uhr des Systems falsch“ statt nach 60 Sekunden „Agent nicht erreichbar“. Braucht Agent 0.62.0.

### Behoben
- „Bereit“ endet beim Ausschalten bzw. bei Sperre am Gerät sofort, nicht erst nach 65 Sekunden.
- Eingaben im Terminal zählen als Aktivität auch dann, wenn eine Prüfung (Datenbank) einmal fehlschlug.
- Agent: nach Verbindungsfehlern höchstens 30 Sekunden Pause (bisher bis 5 Minuten) – nach einem Server-Neustart ist das Webterminal schneller wieder bereit.
- Host-Schlüssel-Pfade mit Leerzeichen werden richtig gelesen.
- Abzeichen „Webterminal: nicht verfügbar“ statt „aus“, wenn der Agent älter als 0.61.0 ist; nie sichtbarer Hinweis im Installationsblock entfernt.
- Eingaben laufen über eine Warteschlange: ein volles SSH-Fenster hält das Lesen vom Browser (Fenstergröße, Schließen) nicht mehr an.
- Ältere Safari-Versionen (vor 15.4): Die Terminal-Seite erlaubt die WebSocket-Verbindung zum Cockpit ausdrücklich.

## [0.61.0] – 2026-12-04
### Neu
- **Webterminal:** Ein Terminal im Browser auf Systemen mit SSH-Dienst (Linux, Windows mit OpenSSH).
  - Schalter „Webterminal: an/aus“ je System (Globaler Admin und Kunden-Admin, mit 2FA, Standard aus) und Knopf „Webterminal öffnen“ in der Fernwartungs-Kachel; Darstellung mit xterm.js.
  - Das Cockpit ist der SSH-Client; der Agent (ab 0.61.0) tunnelt nur zu `127.0.0.1:<eigener SSH-Port>`. Angemeldet wird ausschließlich mit dem eigenen Cockpit-Schlüssel des Benutzers; der Host-Schlüssel des Systems muss zum gemeldeten Inventar passen.
  - Grenzen: 2 Sitzungen je System, 20 insgesamt, Ende nach 15 Minuten Leerlauf bzw. höchstens 2 Stunden.
  - Die Sitzung endet bei Abmeldung, Rechteverlust, Ausschalten, Sperre am Gerät sowie Entfernen oder Deaktivieren des Systems (Prüfung alle 30 Sekunden).
  - Audit-Einträge `terminal_started`, `terminal_ended`, `terminal_failed` und Verlauf `terminal.session`; nie Eingaben oder Ausgaben.
- **Verbot am Gerät:** Option `denyTerminal` (Installationsoption `-deny-terminal`, Kästchen „Web-Terminal am Gerät verbieten“ im Installationsblock ab Agent 0.61.0, Befehl `itsh-cockpit-agent terminal deny|allow`). `denyJobs "strict"` sperrt das Webterminal ebenfalls. Direkte SSH-Verbindungen sind nicht betroffen.
- **Host-Schlüssel im Inventar:** Der Agent meldet die öffentlichen Host-Schlüssel seines SSH-Dienstes.
- **Hinweis „Agent noch nicht bereit“** nach dem Einschalten, bis der Agent das nächste Mal nachfragt (höchstens etwa 5 Minuten); statt 60 Sekunden Warten.
- Neue Abhängigkeit `github.com/coder/websocket` v1.8.15; xterm.js 6.0.0 und addon-fit 0.11.0 (MIT) liegen lokal im Server.
- Migration 0064.

### Sicherheit
- Webterminal-Schalter, Start und Verbot am Gerät: Rechteprüfung mit frischem 2FA-Code, Origin-Prüfung am Browser-WebSocket, Schlüssel und Web-Sitzung werden während der Sitzung weiter geprüft.
- Nur die Terminal-Seite erlaubt zusätzlich `style-src 'unsafe-inline'` (xterm legt Stile zur Laufzeit an); Skripte bleiben auf `'self'` beschränkt.

## [0.59.2] – 2026-12-03
### Behoben
- **Zertifikatsfehler-Phase des Agents (aus 0.59.0):**
  - Startet der Agent neu, während die Phase noch läuft, schreibt er den Hinweis mit Abhilfe erneut ins Log (mit Beginn der Phase).
  - Eine beendete, noch nicht gemeldete Phase geht nach einem Neustart sofort mit einem Bericht raus statt erst mit dem Tagesbericht.
  - Beginnt eine neue Phase, bevor die vorige gemeldet ist, setzt sie die vorige fort (Beginn bleibt). Bisher überschrieb sie die ältere, die dann nie beim Server ankam.
  - Scheitert der Sofort-Bericht nach Wiederkontakt beim Sammeln, versucht der Agent es nach 1/5/15/60 Minuten erneut statt erst mit dem Tagesbericht.

## [0.59.0] – 2026-12-02
### Hinzugefügt
- **Snaps aktualisieren:** In der Update-Kachel gibt es bei offenen Snap-Updates (nur Linux) den Knopf „Alle Snaps aktualisieren“ (Recht „Jobs“ + 2FA). Neue Job-Art `snap_refresh_all`, der Agent führt `snap refresh` aus und schickt danach ein neues Inventar. Agents unter 0.59.0 bekommen einen Hinweis statt des Knopfs. Migration 0063 (`jobs_type_check`). Anlass: DMZ253 brauchte `snap refresh` von Hand.
- **Zertifikatsfehler des Agents:** Scheitert die Verbindung mit „certificate signed by unknown authority“ (z. B. ISRG Root X2 nach einem `ca-certificates`-Update abgeschaltet), schreibt der Agent einmal je Fehlerphase einen Hinweis mit Abhilfe ins Log und in `status`. Nach Wiederkontakt meldet er Beginn und Ende der Phase sofort mit einem Bericht; die Systemseite zeigt sie in der Agent-Kachel. `doku/Betrieb.md` 7b um `dpkg-reconfigure ca-certificates` ergänzt.
- **Windows-Anzeigeversion:** Der Agent meldet `DisplayVersion` (z. B. „24H2“); Systemübersicht und Systemseite zeigen „Windows 11 Pro 24H2 (10.0.26300)“.

## [0.57.5] – 2026-12-02
### Behoben
- **Virenschutz unter Windows Server 2025:** Server 2025 hat den Security-Center-Namespace, meldet darin aber keine Produkte. Der Agent hat Defender deshalb nicht angezeigt und fälschlich „No active antivirus protection“ gemeldet. Ist das Security Center leer und Defender vorhanden, wird Defender jetzt wie auf anderen Servern über `Get-MpComputerStatus` angezeigt.
- **RustDesk-Installation unter Windows meldete „failed“, obwohl RustDesk installiert war:** `--silent-install` beendet sich, bevor die Dateien liegen; die Versionsprüfung kam zu früh („installed version unknown“), die Grundkonfiguration wurde dadurch nicht gesetzt. Der Agent wartet jetzt bis zu 3 Minuten auf die erwartete Version. Auf betroffenen Systemen die Installation einmal wiederholen – sie meldet „bereits installiert“ und setzt die Konfiguration.
- **Chocolatey installieren schlug fehl („unexpected publisher“):** Chocolatey 2.7.5 ist mit einem neuen Zertifikat signiert, dessen Organisation „Chocolatey Software, Inc“ ohne Punkt heißt. Beide Schreibweisen werden jetzt exakt akzeptiert.
- **Windows Updates blieben in den Windows-Einstellungen sichtbar:** Nach der Installation über das Cockpit fordert der Agent eine neue Suche des Update Orchestrators an (`UsoClient StartScan`), damit die Einstellungen-App die installierten Updates nicht mehr anbietet.

## [0.55.0] – 2026-11-27
### Hinzugefügt
- **SSH-Schlüssel auf dem System erkennen:** Der Agent meldet beim Inventar die SHA256-Fingerabdrücke der Schlüssel in der Schlüsseldatei des gespeicherten SSH-Benutzers (Linux `~/.ssh/authorized_keys` aus `/etc/passwd`, nie root; Windows `administrators_authorized_keys` für Administratoren, sonst `C:\Users\<Benutzer>\.ssh\authorized_keys`). Datenschutz: nur Fingerabdrücke, kein Schlüsselmaterial, keine Kommentare oder Optionen. Nur lesend und link-sicher (Linux `openat` mit `O_NOFOLLOW`, Datei erst per `O_PATH` geprüft – regulär, ein Link, Eigentümer Benutzer oder root – dann mit `O_NONBLOCK` gelesen; Windows ohne Reparse-Punkte), höchstens 256 KB und 200 Schlüssel, Zeitgrenze 30 s; Fehler nur als Zustand. Der Server sendet dafür den SSH-Benutzer im Poll (`sshUser`, nie root) und bereinigt die gemeldeten Felder. Agent-Paket 0.55.0 nötig, ältere Agents zeigen nichts Neues.
- **Anzeige je SSH-Zugang:** Aktive Zugänge zeigen am Zustand „aktiv“ den Tooltip „Auf dem System gefunden (Stand: …)“ oder zusätzlich das Abzeichen „fehlt auf dem System“ (vermutlich von Hand entfernt). Verglichen wird nur mit einem Inventar, das nach der letzten Änderung des Zugangs erhoben wurde; sonst gilt der Zustand als unbekannt. Ein fehlender Schlüssel lässt sich mit „Meinen neuen Schlüssel eintragen“ erneut eintragen (der alte, noch aktive Zugang wird ersetzt, Audit `ssh_grant_replaced_missing`).
### Geändert
- **Kommentar der eingetragenen Schlüsselzeile:** `itsh-cockpit:<Benutzer> <JJJJ-MM-TT>` (Anmeldename in ASCII, ä→ae, ö→oe, ü→ue, ß→ss, sonst `_`; Datum der Schlüsselerstellung in Europe/Berlin). Gilt auch für die Jobs beim Schlüsseltausch; bestehende Einträge erhalten ihn beim nächsten Eintragen.
- **Spalte SSH:** Der Knopf „Meinen Schlüssel eintragen“ steht direkt unter „Speichern“ des SSH-Benutzers und heißt „Meinen neuen Schlüssel eintragen“, wenn der eigene Schlüssel schon eingetragen ist (aktiver Zugang oder auf dem System gefunden). Ist der aktuelle Schlüssel aktiv und nicht als fehlend gemeldet, ist der Knopf gesperrt (Tooltip: neuer persönlicher Schlüssel im Profil wird automatisch eingetragen); der Grund einer Sperre steht direkt unter dem Knopf. In der Tabelle „SSH-Zugänge“ steht „Entfernen“ bzw. „Von Hand entfernt“ klein unter dem Cockpit-Benutzer; die eigene Knopfspalte entfällt.

## [0.53.0] – 2026-11-27
### Hinzugefügt
- **Schalter „Schlüssel-Anmeldung“ und „Passwort-Anmeldung“:** Direkt neben der Überschrift „SSH“ der Fernwartungs-Kachel zwei Abzeichen (grün = möglich, rot = gesperrt bzw. nicht möglich). Ein Klick schaltet um – mit Rückfrage, 2FA-Code aus dem Seitenkopf und Recht „Jobs“; der Tooltip nennt, was der Klick tut, oder den Grund, warum nicht umgeschaltet werden kann. Solange ein Schalt-Job offen ist oder auf das nächste Inventar wartet, sind beide gesperrt („wird umgeschaltet“). Agents unter 0.53.0 zeigen die Abzeichen ohne Klick („Umschalten ab Agent 0.53.0“).
- **Job `sshd_login`** mit ausdrücklichem Soll-Zustand (`pubkey`, `password`), gebildet aus dem letzten Bericht und dem geklickten Schalter. Schutz gegen Aussperren in Zentrale und Agent: nie beide aus; Passwort aus nur mit möglicher Schlüssel-Anmeldung (inkl. Schlüsseldatei bzw. Windows-Block „Match Group administrators“) und mindestens einem aktiven SSH-Zugang; Schlüssel aus nur mit Passwort an. Audit `sshd_login`, Verlauf „SSH-Anmeldung umgeschaltet“ mit Soll-Zustand. Migration 0058 (Jobtyp). Agent-Paket 0.53.0 nötig.
- **Agent:** gleiche sichere Schritte wie 0.51.0 (Prüfung, Sicherung, Schreiben, `sshd -T`, Neuladen, Rücknahme bei Fehler, höchstens 5 Sicherungen). Der neue Cockpit-Block (`# managed by ITSH Cockpit: SSH login`) oben in `sshd_config` bzw. im Linux-Drop-in `00-itsh-cockpit.conf` setzt `PubkeyAuthentication` und `PasswordAuthentication` ausdrücklich, bei gesperrtem Passwort zusätzlich `KbdInteractiveAuthentication no` und `ChallengeResponseAuthentication no`. So kann das Cockpit auch eine von Hand gesetzte Sperre aufheben. Nach dem Schreiben muss `sshd -T` den Soll-Zustand zeigen, sonst wird zurückgenommen.
### Geändert
- Ersetzt den Schalter „Nur Schlüssel-Anmeldung“ aus 0.51.0: „Nur Schlüssel-Anmeldung: an“, „Ausschalten“, „Vom Cockpit verwalten lassen“, der Erklärsatz und die Statuszeile „Schlüssel-Anmeldung: … Passwort-Anmeldung: …“ entfallen (die Abzeichen zeigen den Zustand, Gründe stehen im Tooltip und in einer kurzen Hinweiszeile). Der Endpunkt `/systems/{id}/ssh-keyonly` entfällt; die Jobs `sshd_keyonly_on/off` bleiben gültig und werden vom Agent weiter ausgeführt, aber nicht mehr angelegt. Ein alter Key-only-Block wird beim ersten Umschalten durch den neuen Block ersetzt.
- Die Warnung beim Entfernen/Widerrufen des letzten aktiven SSH-Zugangs gilt jetzt, wenn die Passwort-Anmeldung laut letztem Bericht gesperrt ist – unabhängig davon, wer sie gesperrt hat – und auch, solange ein Job zum Sperren der Passwort-Anmeldung offen ist oder auf das nächste Inventar wartet (Systemseite und Profil).
- Review vor dem Release: Rückfrage und Tooltip beim Sperren der Schlüssel-Anmeldung warnen, dass die SSH-Zugänge des Cockpits dann nicht mehr funktionieren und Konten ohne Passwort nicht mehr hineinkommen; der Agent prüft die Wirkung auch, wenn nichts zu ändern ist; das alte Drop-in wird mitgesichert (`sshd_config.itsh-<Zeit>.dropin`); „wird umgeschaltet“ berücksichtigt jeden offenen SSH-Konfigurations-Job.

## [0.51.1] – 2026-11-27
### Behoben
- **Inventar nach einem Neustart:** Der Agent merkt sich die Startzeit des Systems, die er zuletzt gemeldet hat (`bootTime` in `state.json`, Linux `/proc/stat` btime, Windows `GetTickCount64`). Beim Start des Dienstes meldet er das Inventar kurz danach, wenn sich die Startzeit geändert hat (Abweichungen bis 2 Minuten gelten als gleich). Bisher zeigte das Cockpit nach einem Neustart-Job „Neustart ausstehend“ und den alten letzten Start, bis zum nächsten täglichen Lauf, weil das Inventar nach dem Job noch vor dem Neustart gemeldet wurde. Der erste Start nach dem Update merkt sich den Wert nur. Agent-Paket 0.51.1 nötig.

## [0.51.0] – 2026-11-27
### Hinzugefügt
- **SSH-Konfiguration prüfen:** Läuft ein SSH-Dienst, ermittelt der Agent beim Inventar die wirksame Konfiguration mit `sshd -T -f <sshd_config>` (Linux `sshd` aus den Systemverzeichnissen, Windows `System32\OpenSSH\sshd.exe` bzw. `Programme\OpenSSH\sshd.exe`) und meldet `pubkey`, `password`, `kbdInteractive`, `keyFileOK` (Windows: Block `Match Group administrators` mit `administrators_authorized_keys`; Linux: `AuthorizedKeysFile` enthält `.ssh/authorized_keys`), `keyOnlyManaged` und bei einem Fehler `configError` – keine Dateiinhalte, keine Benutzer. Linux ohne `-C`: Match-Blöcke werden nicht ausgewertet (siehe `doku\SSH-Konfiguration.md`).
- **Fernwartungs-Kachel:** Unter den SSH-Zeilen „Schlüssel-Anmeldung: möglich / nicht möglich (Grund)“ und „Passwort-Anmeldung: erlaubt / gesperrt“ (gesperrt nur, wenn Passwort **und** Keyboard-Interactive aus sind). „Meinen Schlüssel eintragen“ warnt, wenn die Schlüssel-Anmeldung laut letzter Prüfung nicht möglich ist (Eintragen bleibt möglich).
- **Schalter „Nur Schlüssel-Anmeldung“:** Jobs `sshd_keyonly_on` / `sshd_keyonly_off` (Recht „Jobs“ + 2FA, Agent ab 0.51.0; Audit `sshd_keyonly_on/off`, Verlauf). Einschalten nur mit mindestens einem aktiven SSH-Zugang und möglicher Schlüssel-Anmeldung. Der Agent prüft vorher selbst, sichert `sshd_config` als `sshd_config.itsh-<Zeitstempel>` (Rechte wie das Original), setzt einen Cockpit-Block mit `PasswordAuthentication`, `KbdInteractiveAuthentication`, `ChallengeResponseAuthentication no` an den Anfang der `sshd_config` (Linux mit `Include sshd_config.d/*.conf`: stattdessen `sshd_config.d/00-itsh-cockpit.conf`), prüft mit `sshd -T` Syntax und Wirkung, lädt den Dienst neu (Linux `systemctl reload ssh|sshd`, Windows Dienst `sshd` neu starten) und stellt bei jedem Fehler die vorherigen Dateien wieder her. Ausschalten entfernt Block bzw. Datei wieder. Atomares Schreiben, keine Links/Junctions; Fehlergründe übersetzt in der Jobliste.
- Migration 0057 (Jobtypen). Agent-Paket 0.51.0 nötig.
- Review vor dem Release: `/run/sshd` wird bei Bedarf angelegt (Ubuntu mit `ssh.socket`); Windows startet `sshd` nur neu, wenn er lief; Warnung beim Entfernen/Widerrufen des letzten Zugangs eines Nur-Schlüssel-Systems; höchstens 5 Sicherungen; Ausschalten auch ohne laufenden SSH-Dienst; SELinux-Label per `restorecon`, falls vorhanden.

## [0.50.0] – 2026-11-27
### Hinzugefügt
- **Neustart über das Cockpit:** Auf der Systemseite (oberste Kachel) „Neu starten“ in X Minuten (vorbelegt mit der Standard-Vorwarnzeit), zu einem Zeitpunkt (höchstens 7 Tage voraus, deutsche Zeit) oder sofort (= in 1 Minute, damit der Agent sein Ergebnis noch meldet). Solange ein Neustart geplant ist, zeigt die Kachel den Zeitpunkt und „Neustart abbrechen“. Recht „Jobs“ (Globaler Admin, Kunden-Admin für eigene Kunden) und 2FA; Audit `reboot_requested`/`reboot_cancelled`, Verlauf „Neustart angefordert“/„Abbruch des Neustarts angefordert“. Auf dem Cockpit-Server zusätzlich die Warnung, dass auch das Cockpit neu startet. Ein Neustart wird weiterhin nie automatisch ausgelöst.
- **Jobs `reboot` / `reboot_cancel`:** Windows `shutdown.exe /r /t <Sekunden> /c <Nachricht> /d p:0:0` (Abbruch `/a`) aus dem Systemordner, Linux `shutdown -r +<Minuten> <Nachricht>` (Abbruch `-c`) aus den Systemverzeichnissen; Argumente einzeln, keine Shell. Erfolg = `shutdown` hat den Befehl angenommen. Angemeldete Benutzer erhalten eine feste Nachricht mit dem Namen der Eigenen Firma und der Zeit („Wartung durch …: Neustart in 5 Minuten. Bitte speichern Sie Ihre Arbeit.“); Zentrale und Agent prüfen die Zeichen (Buchstaben, Ziffern, Leerzeichen, `.:,-()`, höchstens 200). Ein Neustart „in X Minuten“ verfällt, wenn der Agent ihn nicht binnen einer Stunde abholt; einer zu einem Zeitpunkt zu diesem Zeitpunkt.
- **Einstellungen → Updates:** „Standard-Vorwarnzeit für Neustarts“ (1–1440 Minuten, Standard 5; Globaler Admin).
- **Systemübersicht:** Eigener, blinkender Status-Punkt (Türkis) für „Neustart ausstehend“ mit Legende; ohne Blinken bei „Bewegung reduzieren“. Kritische Updates (rot) haben Vorrang.
- Migration 0056 (Jobtypen). Agent-Paket 0.50.0 nötig; ältere Agents zeigen einen Hinweis statt des Knopfs (Design: `doku\Neustart.md`).
- Ein Abbruch ohne geplanten Neustart (Windows 1116) gilt als Erfolg; Linux-Systeme ohne systemd lehnen Neustart-Jobs mit Hinweis ab. Windows schließt beim geplanten Neustart offene Programme (`/t` > 0 wirkt wie `/f`); einen bereits geplanten Neustart lehnt Windows ab (1190), Linux ersetzt ihn.

### Behoben
- **Test `TestSSHKeys`:** räumt seine Daten jetzt wirklich auf (die Datenbankverbindung wurde vor dem Aufräumen geschlossen) und vergleicht ausstehende Entfernungen mit dem Startwert, damit er auf der gemeinsamen Testdatenbank stabil läuft.

## [0.49.0] – 2026-11-27
### Hinzugefügt
- **SSH-Schlüssel je Benutzer:** Im Profil lässt sich ein Schlüsselpaar (ed25519) erzeugen oder ein eigener öffentlicher Schlüssel hinterlegen, ersetzen und widerrufen (Globale Admins, Kunden-Admins, 2FA). Der private Schlüssel liegt nur verschlüsselt im Cockpit und wird nie angezeigt.
- **Jobs `ssh_key_add` / `ssh_key_remove`:** Der Agent trägt den Schlüssel in `authorized_keys` ein bzw. entfernt ihn (Linux je Benutzer, `root` abgelehnt; Windows nur Administratoren über `administrators_authorized_keys`). Schlüsselwechsel trägt den neuen Schlüssel überall ein, wo der alte war.
- **SSH-Zugänge am System:** Liste „SSH-Zugänge“ in der Fernwartungs-Kachel mit Eintragen/Entfernen und Job-Ergebnis.
- **Glocke und Automatik:** Ausstehende Entfernungen erscheinen in der Glocke (auch nach fehlgeschlagenem oder verfallenem Job, bei entfernten Systemen mit „von Hand entfernen“ und Bestätigung). Fehlgeschlagene Entfernungen werden bei jeder Meldung erneut angelegt (1 Stunde Abstand). Die tägliche Aufräumung widerruft Schlüssel deaktivierter und ausgeschiedener Benutzer sowie von Rollen ohne Schlüsselrecht; Rollen-, Kunden- und Systemzuordnungswechsel entfernen die Zugänge; die Agent-Entfernung wartet auf die Schlüssel-Entfernung (die Entfernen-Jobs werden vor der Entfernungsanforderung angelegt). Die tägliche Aufräumung holt außerdem das Entfernen offener Zugänge widerrufener Schlüssel nach; hängende Eintragungen (Job verfallen, abgebrochen oder gelöscht) gelten als fehlgeschlagen und lassen sich neu eintragen.
- **Kunden und SSH-Zugänge:** Wird ein Kunde inaktiv, werden die SSH-Zugänge auf seinen Systemen entfernt. Solange dort noch SSH-Zugänge offen sind, wird der Kunde weder von Hand noch automatisch gelöscht.
- Migrationen 0054 (Jobtypen) und 0055 (`ssh_keys`, `ssh_key_grants`). Agent-Paket 0.49.0 nötig (Design: `doku\Web-Terminal.md`).

### Behoben
- **Windows-Update-Jobs:** Der `param()`-Block stand nicht am Anfang des Skripts, daher wurden `-Mode`, `-UpdateId` und `-Exclude` seit 0.9.0 nie übergeben. Jetzt steht `param()` zuerst.

## [0.48.0] – 2026-11-27
### Hinzugefügt
- **SSH in der Fernwartung:** Der Agent meldet einen laufenden SSH-Server (Linux `ssh`/`sshd`, Windows-Dienst „OpenSSH SSH Server“) samt Port aus der `sshd_config`. Die Fernwartungs-Kachel zeigt je privater IPv4 eine Zeile „SSH“ mit Befehl, „Kopieren“ und „Verbinden“ (`ssh://`). Neues Feld „SSH-Benutzer“ je System (Recht Asset-Daten bearbeiten, Audit `system_ssh_user`, Verlauf). Migration 0053.
- **Linux ohne Desktop:** Der Agent meldet, ob ein X-Server/Xwayland installiert ist. Fehlt er und ist RustDesk installiert, zeigt die Kachel „kein Bildschirm – bitte SSH nutzen“ (Anlass: DMZ253, RustDesk-Server stürzt mit „cannot open display“ ab).
- **Einstellungen → RustDesk:** Schalter „Linux ohne Desktop zulassen“ (`allow-linux-headless`, Standard an), wird bei RustDesk-Installationen unter Linux gesetzt.
- Agent-Paket 0.48.0 nötig (Design: `doku\SSH-Fernwartung.md`).

## [0.47.0] – 2026-11-27
### Hinzugefügt
- **Updates als ok vermerken:** Jede Update-Zeile der Systemseite hat „als ok vermerken“ (Recht „Jobs“ + 2FA-Code, Audit `update_marked`/`update_unmarked`, Verlaufseintrag). Vermerkte Updates gelten je System und Paket für jede Version, zählen nicht mehr als offen (Update-Zahl, Systemliste, Kundenübersicht, kritisch) und stehen im zugeklappten Abschnitt „Vermerkte Updates (n)“ mit „Vermerk aufheben“. „Alle installieren“ überspringt sie bei Chocolatey (`choco upgrade all --except=…`) und Windows Update (`-Exclude`); unter Linux gibt es dafür einen Hinweis. Agents unter 0.47.0 bekommen kein „Alle installieren“, solange Vermerke bestehen. Migration 0051.
- **Benutzerkontext erkennen:** Der Agent meldet je Programm, ob es für den Rechner oder nur in einem Benutzerprofil installiert ist (ohne Benutzernamen), und zusätzlich die Store-Pakete (MSIX/Appx) aller Benutzer. Chocolatey-Updates solcher Programme tragen das Abzeichen „Benutzerkontext (vermutet)“; scheitert ein Job mit `0x80073CF9`, merkt sich das Cockpit das („Benutzerkontext (bestätigt)“) und die Jobzeile empfiehlt, als Benutzer zu aktualisieren oder das Update als ok zu vermerken. Anlass: oh-my-posh auf NBMH.
- **Paketlisten aktualisieren (Linux):** Neuer Job `pkg_refresh` (`apt-get update`, `dnf`/`yum makecache`, `zypper refresh`), Knopf rechts oben in der Update-Kachel – auch ohne offene Updates – und in der Zeile „Paketlisten veraltet“. Danach schickt der Agent ein neues Inventar.
- Agent-Paket 0.47.0 nötig (Design: `doku\Update-Vermerk-Benutzerkontext.md`).

## [0.46.0] – 2026-11-26
### Entfernt
- **winget:** Der Agent fragt winget nicht mehr ab, das Cockpit zeigt und zählt keine winget-Updates mehr (auch nicht von älteren Agents). winget läuft nur im Benutzerkontext, seine Updates ließen sich über das Cockpit nie installieren und waren irreführend. Software-Updates laufen nur über Chocolatey bzw. den Linux-Paketmanager und Windows Update. Agent-Paket 0.46.0.

## [0.45.0] – 2026-11-26
### Hinzugefügt
- **Inventar jetzt anfordern:** In der obersten Kachel der Systemseite (Knopf „Inventar jetzt anfordern“, danach „Inventar angefordert (seit HH:MM)“) und auf der Systemübersicht („Inventar für alle anfordern“) lässt sich das Inventar sofort abholen, statt bis zum nächsten Tageslauf zu warten (Recht „Jobs“, ohne 2FA, Audit `inventory_requested`, kein Verlaufseintrag). Der Agent (ab 0.45.0) startet auf den Hinweis `reportInventory` der nächsten Abfrage sofort einen Inventarlauf; der Agent schickt den Zeitstempel der Anforderung mit dem neuen Inventar zurück, und nur dieses Inventar erledigt die Anforderung (unabhängig von der Uhrzeit des Rechners). Entfernte Systeme und Agents unter 0.45.0 werden übersprungen. Migration 0050, Agent-Paket 0.45.0 nötig (Design: `doku\Inventar-Anfordern.md`).

## [0.44.0] – 2026-11-26
### Hinzugefügt
- **Jobs abbrechen:** Auf der Systemseite (Kachel „Jobs“) lässt sich jeder wartende oder laufende Job mit „Abbrechen“ beenden, dazu „Alle offenen Jobs abbrechen“ je System (Recht „Jobs“, 2FA, Bestätigungsdialog mit Hinweis auf eine mögliche halbe Installation, Audit und Verlauf). Wartende Jobs werden sofort abgebrochen und nie ausgeliefert; bei laufenden zeigt der Job „Abbruch angefordert“, der Agent (ab 0.44.0) fragt während der Abarbeitung alle 30 Sekunden nach, beendet den Prozessbaum und überspringt noch nicht gestartete Jobs der Lieferung. Neuer Status „abgebrochen“; ältere Agents zeigen bei laufenden Jobs den Hinweis „Abbrechen erst ab Agent 0.44.0“. Migration 0049, Agent-Paket 0.44.0 nötig (Design: `doku\Job-Abbrechen.md`).

### Behoben
- **Glocke „Speicher des Cockpit-Servers knapp“:** nennt jetzt die geltende Schwelle (eigene des Systems, sonst die zentrale Einstellung) statt fest „weniger als 20 %“.
- **Job-Ergebnis wurde nicht gespeichert:** Meldete ein Windows-Installer den Rückgabewert −1 als 4294967295 (z. B. oh-my-posh), lehnte die Datenbank das Ergebnis ab und der Job blieb auf „läuft“. Solche Werte werden jetzt in ihre vorzeichenbehaftete Form umgerechnet.
- **Sicherheit:** Das Zugriffs-Log des Reverse-Proxys schreibt Agent-Schlüssel, Cookies und Authorization-Kopfzeilen nicht mehr mit.

## [0.43.0] – 2026-11-26
### Hinzugefügt
- **Chocolatey über das Cockpit installieren:** Neuer Job „Chocolatey installieren“ für Windows-Systeme ohne Chocolatey, einzeln auf der Systemseite oder für alle betroffenen Windows-Systeme eines Kunden (Recht „Jobs“, 2FA, Audit und Verlauf; Systeme mit ausgeschalteten Jobs, deaktivierte und entfernte Systeme werden übersprungen). Der Agent lädt das offizielle Paket von chocolatey.org (nur HTTPS, Weiterleitungen nur auf chocolatey.org, höchstens 50 MB), entpackt es geschützt gegen Pfade außerhalb des Ziels, prüft danach jede entpackte Datei („alles verboten außer erlaubt“: Authenticode mit Herausgeber „Chocolatey Software, Inc.“, reine Datendateien, Lader-Dateien und das unsignierte 7-Zip/RefreshEnv.cmd nur an festen Pfaden) und führt das Install-Skript erst danach aus (Frist 15 Minuten); danach meldet er sofort ein neues Inventar. Ist Chocolatey schon da, endet der Job mit „already installed“. Migration 0048, Agent-Paket 0.43.0 nötig (Design: `doku\Chocolatey-Installation.md`).

## [0.42.1] – 2026-11-26
### Behoben
- **Agent hing bei Software-Jobs:** Ließ ein von Chocolatey gestartetes Setup (z. B. AutoHotkey) die Ausgabe offen, wartete der Agent endlos, meldete keine Ergebnisse mehr und holte keine weiteren Jobs. Jetzt wartet er nach Programmende höchstens 30 Sekunden auf die Ausgabe. Bei Zeitüberschreitung beendet er alle vom Job gestarteten Programme (Windows: Job-Objekt, Linux: Prozessgruppe). Höchstdauer je Job 30 statt 60 Minuten.

## [0.41.0] – 2026-11-25
### Hinzugefügt
- **RustDesk über das Cockpit installieren:** Grundkonfiguration unter Einstellungen → RustDesk (Version, Passwortverfahren, Einmalpasswort, Sitzung bestätigen, Fernkonfiguration, Update-Prüfung, eigener Server/Key/Config-String; nur Globaler Admin, 2FA). Jobs „RustDesk installieren/aktualisieren“ und „Neues RustDesk-Passwort“ auf der Systemseite und beim Kunden (2FA). Der Agent lädt RustDesk direkt aus dem offiziellen GitHub-Repo, prüft unter Windows die Signatur (Herausgeber PURSLANE) und installiert unter Windows bzw. Debian/Ubuntu; danach wird die installierte Version geprüft. Ein Zufallspasswort je Rechner geht versiegelt ans Cockpit, wird verschlüsselt gespeichert und nur mit 2FA angezeigt (Audit). Migrationen 0044 und 0045. Agent-Paket 0.41.0. Design: `doku/Fernwartung.md`.
### Sicherheit
- Restrisiko (bewusst): Beim Setzen steht das Passwort kurz in der Prozessliste (RustDesk-CLI bietet keinen anderen Weg); für Debian-Pakete gibt es keine Signatur von RustDesk.

## [0.40.0] – 2026-11-25
### Hinzugefügt
- **Fernwartungs-IDs:** Der Agent meldet die Rechner-ID der installierten Fernwartungs-Tools – RustDesk, TeamViewer und AnyDesk (Windows und Linux), Supremo (Windows). Nur die ID wird gelesen, keine Passwörter oder Sitzungs-IDs; ohne Installation (QuickSupport) wird nichts gemeldet. Anzeige auf der Systemseite und beim Asset (Abschnitt „Fernwartung“ mit Kopieren und Verbinden) sowie als Spalte in Systeme, Asset-Center und Assets beim Kunden; Änderungen stehen im Verlauf des Systems. Migration 0043. Design: `doku/Fernwartung.md`.
- **Agent-Paket 0.40.0** – enthält auch das Icon für `ITSH-Freischaltung.exe` (aus 0.38.0).

## [0.37.0] – 2026-11-25
### Hinzugefügt
- **Freischalt-Schlüssel je Firma:** Jedes Cockpit hat einen eigenen Ed25519-Schlüssel (Hauptschlüssel plus Ersatzschlüssel) für die Onboarding-Freischaltung, getrennt vom Release-Schlüssel von ITSH. Jeder Globale Admin kann damit Tickets signieren, auch in anderen Firmen. Konzept: `doku\Freischalt-Schluessel.md`.
- **Werkzeug „ITSH Freischaltung“** (`ITSH-Freischaltung.exe` für Windows, `ITSH-Freischaltung_linux_amd64` für Linux; Konsolen-Assistent und Kommandozeile): Schlüssel erzeugen (passwortgeschützte Dateien, scrypt + AES-256-GCM), Onboarding-Tickets signieren, Schlüsselwechsel signieren. Zeigt vor jedem Signieren den Inhalt und fragt nach Bestätigung. Die Dateien stehen im signierten Manifest (Feld `tools`, mit SHA-256) und als eigene GitHub-Release-Assets.
- **Seite Einstellungen → Freischalt-Schlüssel** (Globaler Admin, 2FA): öffentliche Schlüssel hinterlegen (korrigierbar, bis ein Agent einen davon gemeldet hat – diese Sperre bleibt dauerhaft bis zum Notfall-Zurücksetzen), Vorlage und Upload für den Schlüsselwechsel, Gerätetabelle (aktuell, Wechsel ausstehend, andere Schlüssel – Block mit `-replace-unlock-keys` einfügen, kein Schlüssel, Agent zu alt; Filter nach Kunde), Hinweise in der Glocke (nicht eingerichtet, Geräte mit ausstehendem Wechsel, „Schlüssel wechseln, bevor <Name> ausscheidet“).
- **Schlüsselwechsel:** Wechsel-Nachricht (Kontext `itsh-cockpit-unlockkeys-v1`, steigende Nummer, ohne Ablauf), mit einem aktuellen Schlüssel signiert; das Cockpit verteilt sie der Reihe nach an alle Agents (Rückmeldung `POST /api/v1/agents/unlock-keys/ack`, Verlaufseinträge). Geräte, die Wechsel verpasst haben, holen sie nacheinander ab.
- **Hilfe-Seite „Freischaltung signieren“** (Avatar-Menü und Link in der Onboarding-Kachel): Schritt-für-Schritt-Anleitung, Download-Links und SHA-256 der Werkzeug-Dateien aus dem signaturgeprüften Manifest.
- **Notfall-Befehl** auf dem Server-Host für den Fall, dass beide Schlüssel verloren sind: `server unlock-keys reset` (mit Abfrage, Audit-Eintrag zuerst, nie über die Weboberfläche).
- Agent: Parameter `install -unlock-key` (max. 2), `-unlock-keys-seq` und `-replace-unlock-keys`; `config.json` kennt `unlockKeys` und `unlockKeysSeq`; die Abfrage meldet Stand und Schlüssel-IDs.

### Geändert
- **Tickets gelten nur noch mit dem Firmenschlüssel**, nicht mehr mit dem Release-Schlüssel – Agent und Cockpit prüfen ausschließlich gegen die Firmenschlüssel (kein Übergang). Ohne gespeicherten Schlüssel lehnt der Agent Tickets ab („no unlock key - paste the install block again“); das Cockpit bietet solche Geräte im Onboarding nicht an. `release unlock-ticket` entfällt; `01_build\New-UnlockTicket.ps1` ruft das Werkzeug auf und braucht `-Key` (kein `ITSH_SIGNING_KEY` mehr).
- **Installationsblöcke enthalten die Schlüssel** (`-unlock-key … -unlock-keys-seq …`), sobald im Cockpit welche hinterlegt sind und die freigegebene Agent-Version mindestens 0.37.0 ist. Ein erneut eingefügter Block ersetzt vorhandene Schlüssel am Gerät nicht (nur mit `-replace-unlock-keys`).
- Onboarding setzt Agent ab 0.37.0 mit aktuellem Schlüsselstand voraus.
- `Build.ps1` baut das Werkzeug mit, `Build.ps1 -Release` und `Publish-AgentRelease.ps1` nehmen es ins Manifest bzw. als Release-Assets auf.

### Hinweise
- **Agent-Paket 0.37.0 nötig.** Bestehende Agents haben keinen Firmenschlüssel: Installationsblock auf jedem Gerät, das freigeschaltet werden soll, **erneut einfügen** (Registrierung bleibt).
- Einrichtung nach dem Update: Werkzeug holen, Schlüssel erzeugen, öffentliche Texte unter Einstellungen → Freischalt-Schlüssel eintragen (`doku\Betrieb.md`, Abschnitt 7c).
- Migration `0041` (Freischalt-Schlüssel, Wechsel-Nachrichten, Stand je Agent).

## [0.36.22] – 2026-11-24
### Hinzugefügt
- **Onboarding-Freischaltung:** Die Gerätesperre `denyJobs` lässt sich aus dem Cockpit aufheben – mit Einwilligung eines auftragsberechtigten Ansprechpartners (Mail mit Link, öffentliche Seite `/onboarding/<Token>`, 3 Stunden, einmal nutzbar) und einem auf dem Entwicklungs-PC signierten Freischalt-Ticket (eigener Signatur-Kontext, 3 Stunden gültig). Kachel „Onboarding“ auf der Kundenseite (nur Globaler Admin, 2FA): Vorgang anlegen, Mail erneut senden, Ticket-Anfrage herunterladen, Ticket hochladen, abbrechen; Zustand je System, Hinweis an der Glocke, Verlauf und Audit-Log. Der Agent prüft Signatur, Agent-ID, Ablauf und Einmal-Wert, sichert die Konfiguration und meldet das Ergebnis.
- **Strenge Gerätesperre:** `install -deny-jobs-strict` (`"denyJobs": "strict"`) lässt sich nur am Gerät aufheben; Tickets werden abgelehnt, das Cockpit bietet keinen Vorgang an.
- **Werkzeug `01_build\New-UnlockTicket.ps1`** (mit `release unlock-ticket`): erzeugt aus der Ticket-Anfrage das signierte Ticket; der Signaturschlüssel (`ITSH_SIGNING_KEY`) bleibt auf dem Entwicklungs-PC. Vor dem Signieren zeigt es Vorgang, Kundennummer und Agent-IDs der Anfrage und fragt „Signieren? (ja/nein)“ (`-Yes` nur für Scripte).

### Hinweise
- **Agent-Paket 0.36.22 nötig** (Agents ab dieser Version verstehen das Ticket und die strenge Sperre).
- Migration `0040` (Onboarding-Vorgänge).
- **Sophos-WAF:** neuer öffentlicher Pfad `/onboarding/*` (Link-Seiten); ggf. Upload-Ausnahme für `/customers/*/onboarding/*/ticket`; Regelwerk in `doku\Betrieb.md`, Abschnitt 4.

## [0.35.5] – 2026-11-23
### Hinzugefügt
- **Update-Hinweis in der Abfrage** (Design: `doku/Agent-Update-Hinweis.md`): Die Antwort von `POST /api/v1/agents/poll` enthält `updatePending` (manuell angestoßenes Update steht an) und `updateCheckMinutes` (wirksamer Prüfabstand). Ein manuell angestoßenes Update holt der Agent beim nächsten Kontakt (rund 5 Minuten) statt erst im Stundenrhythmus; Auto-Update setzt keinen Hinweis.
- **Prüfabstand für Agent-Updates** einstellbar: global unter Einstellungen → Updates und je Kunde auf der Kundenseite (`POST /customers/{number}/agent-check`); 15 Min. bis 24 Std., Standard 1 Std., mit Audit-Eintrag.

### Geändert
- Agent: Die regelmäßige Update-Prüfung ist zufällig innerhalb des Prüfabstands verteilt; der Abstand kommt vom Cockpit (nicht aus der `config.json`). Die Prüfung nach einem Inventar-Bericht bleibt.
- Agent: Es bleibt kein ungenutzter Registrierungs-Token in der Konfiguration. `install -token` auf einem bereits registrierten Rechner meldet „already enrolled – token not needed“ und speichert den Token nicht; beim Start entfernt der Agent einen übrig gebliebenen `enrollToken`. Eine Neuregistrierung erfordert weiterhin zuerst `uninstall -purge`.
- Befehlsblöcke (Windows und Linux): Sie erkennen einen bereits registrierten Rechner (nicht leerer `agentKey` in der Agent-Konfiguration, ohne Werte auszugeben) und melden dann „[ITSH] Fertig. Agent aktualisiert, der Rechner bleibt im Cockpit registriert.“, sonst wie bisher „… erscheint in ca. 3 Minuten im Cockpit.“
- Doku: Prüfabstand und Hinweis in `Agent-Updates.md`, `Einstellungen.md`, `Betrieb.md`; Onboarding-Freischaltung in `Agent-Steuerung.md` und `Agent-Befehlsketten.md` auf 0.35.8 verschoben.

## [0.35.4] – 2026-11-22
### Hinzugefügt
- Installations-Befehlsketten (0.35.4): Nach dem Erstellen eines Registrierungs-Tokens zeigt die Kundenseite fertige Befehlsblöcke je Plattform (Windows PowerShell, Linux) in den Varianten „mit Jobs“ und „nur Inventar“, mit Token-Abfrage oder Token aus Datei. Die Blöcke laden den Agent vom Cockpit und vergleichen den SHA-256-Hash mit dem Wert, den das Cockpit aus seinem signaturgeprüften Manifest einsetzt (die Signatur prüft der Block selbst nicht; Vertrauensanker ist die Cockpit-Seite per HTTPS).
- Öffentlicher Download der freigegebenen Agent-Version unter `GET /downloads/public/agent/*` (nur freigegebene, signaturgeprüfte Version, strenge Prüfung von Manifest und Host).
- Agent: Option `install -token-file <Datei>` (erste nicht leere Zeile, Datei bleibt erhalten); die Blöcke nutzen sie nur für Agents ab 0.35.4.
- Server-Adresse in den Blöcken aus `COCKPIT_PUBLIC_HOST`.

### Sicherheit
- Windows-Block: Setup-Ordner `C:ProgramDataITSH Cockpitsetup` mit Besitzer und geschützter DACL, nach dem Schützen erneut geprüft, Datei-Handle während der Prüfung offen gehalten.
- Linux-Block läuft in einer Subshell-Funktion; die Token-Abfrage liest von `/dev/tty` ohne Echo, der Token landet nicht in der History.

## [0.35.0] – 2026-11-22
### Hinzugefügt
- **Agent-Steuerung:** Schalter „Jobs“ je System im Cockpit (Systemseite, mit 2FA); Abzeichen „Jobs: an“, „Jobs: aus“, „Jobs: am Gerät gesperrt“, „Wird entfernt“, „Entfernt“ und Hinweis bei Agents < 0.35.0. Neues Recht `permAgentControl` (Globaler Admin, Kunden-Admin für eigene Kunden).
- **Agent entfernen:** je System und gesammelt je Kunde (Kundenseite, hinter „Ändern“); der Agent entfernt sich nach Bestätigung selbst (Dienst, Konfiguration, Schlüssel, Logs) und stoppt ohne Neustart; Zurücknehmen bis zur Bestätigung möglich. Bestätigt wird erst, wenn der Helfer kopiert und geprüft ist; der Helfer schreibt `uninstall.log` neben seine Kopie. Hinweis bei inaktiven Kunden mit Link; Systemfilter „Entfernt“.
- Agent: `install -deny-jobs` und Konfiguration `denyJobs`, `allowRemoteCommands`; gemeinsame Abfrage `POST /api/v1/agents/poll` für Jobs und Befehle alle `jobPollMinutes` (Standard 5), auch bei `denyJobs`. Ausgelieferte Jobs auf gesperrten Geräten werden als fehlgeschlagen („denied on device“) gemeldet.
- Migration `0031_agent_control.sql`; Verlauf und Audit für Schalter, Entfernen und Gerätesperre.

### Geändert
- `allowRemoteJobs` entfällt (wird ignoriert, einmaliger Log-Hinweis, Datei wird nicht umgeschrieben). **Hinweis:** Agents nehmen nach dem Update auf 0.35.0 Jobs an, sofern nicht `denyJobs` gesetzt ist (bewusst; bisher sind nur interne Agents im Einsatz).
- Entfernte Systeme zählen nicht mehr für Kacheln, Agent-Updates und die Managed-Pauschale. Die alte Job-Abfrage `PathJobs` bleibt für Agents < 0.35.0 bestehen.

### Behoben
- Agent entfernen (Linux): Helfer liegt unter `/var/lib/itsh-cockpit-remove` statt `/run` (auf Debian 13 `noexec`); vor der Bestätigung wird geprüft, dass der Ordner nicht `noexec` ist. `uninstall.log` übersteht einen Neustart.

### Sicherheit
- Der Server prüft Jobs-Schalter, Entfernen und Gerätesperre atomar beim Ausliefern von Jobs (`ClaimJobs`); Jobs entfernter Agents werden mit „agent removed“ abgebrochen. Der Agent prüft `denyJobs` zusätzlich selbst. Das Entfernen-Hilfsprogramm liegt außerhalb des Programmordners (Windows: geschützter Ordner unter `%ProgramData%`, Linux: `systemd-run`).

### Hinweis
- „Agent entfernen“ ist bisher nur mit Tests (Attrappen) geprüft; der Echttest unter Windows (DEUMTITSHNB00) und Linux (DEUMTITSHDMZ253) folgt nach dem Release.

## [0.33.15] – 2026-11-21
### Geändert
- Systemübersicht, Spalte Kunde: kompakt „Nummer · Kürzel“ bzw. nur die Kundennummer, wenn kein Kürzel eingetragen ist; der volle Name als Tooltip. Die Liste scrollt dadurch nicht mehr seitlich.
### Behoben
- Agent (Windows): Nach einem Selbst-Update startet ein kurzer Hilfsprozess den Dienst sofort neu. Bisher übernahm das die Dienst-Wiederherstellung, die nach mehreren Updates am selben Tag 5 bzw. 15 Minuten wartete. Wirkt ab dem nächsten Update nach 0.33.15 (der Wechsel auf 0.33.15 selbst läuft noch über die Wiederherstellung).

## [0.33.10] – 2026-11-21
### Behoben
- CSV-Export: Schutz gegen Formel-Einschleusung prüft das erste sichtbare Zeichen (vorher ließ ein führendes Leerzeichen z. B. „ =BEFEHL“ durch).
- Speicher knapp: Berechnung ohne möglichen Zahlenüberlauf.
- `grow-root.sh`: Der Probelauf ändert wirklich nichts mehr (Neueinlesen der Platte nur mit `--apply`).
- Agent (Linux): Austausch beim Selbst-Update in einem Schritt (atomar) – der Programmpfad zeigt nie auf eine fehlende Datei; die alte Version bleibt als Kopie für den Rückfall. Windows unverändert (laufende Programme lassen sich dort nur umbenennen).

## [0.32.2] – 2026-11-21
### Behoben
- Agent: Der gewollte Neustart nach einem Selbst-Update wird als Info („restarting for the agent update“) statt als Fehler „agent failed“ protokolliert.
- Hinweis: Der Tag `ITSH_Cockpit/v0.32.2` zeigt auf den Code-Stand; dieser CHANGELOG-Eintrag wurde unmittelbar danach nachgetragen.

## [0.32.1] – 2026-11-21
### Behoben
- Versionsnummern von Agent-Paketen werden streng geprüft (nur `X.Y.Z` aus reinen Zahlen, keine führenden Nullen oder Vorzeichen).
### Hinweis
- Erste Version, die über das Auto-Update an Agents ab 0.32.0 verteilt wird (Test des Selbst-Updates unter Windows und Linux).

## [0.32.0] – 2026-11-21
### Hinzugefügt
- **Agent-Releases und Auto-Update** (Design: `doku/Agent-Updates.md`): signierte Agent-Pakete (Ed25519, Schlüssel nur in der Entwicklung) mit Änderungstext; Veröffentlichung im öffentlichen Repo `its-haefele/itsh-cockpit-agents` (`Build.ps1 -Release`, `Publish-AgentRelease.ps1`, Hilfsprogramm `cmd/release`).
- **Agent-Versionen im System-Center:** täglicher automatischer Abruf (abschaltbar) oder Hochladen durch den Globalen Admin; nur gültig signierte Pakete werden übernommen (höchstens 3 Versionen plus die genutzten). Neue Versionen müssen mit 2FA freigegeben werden; Hinweis oben für Globale Admins.
- **Verteilung:** Update für ein System (vor der Freigabe nur Globaler Admin zum Testen), für alle Systeme eines Kunden oder alle Systeme (erst wenn ein System die Version meldet), jeweils mit 2FA; Auto-Update global, je Kunde und je System (System „aus“ hält die Version fest). Kunden-Admins für ihre Kunden; Hinweis „Agent-Update verfügbar“ für Kunden-Admins.
- **Agent aktualisiert sich selbst:** stündliche Prüfung und nach jedem Bericht, unabhängig von `allowRemoteJobs`; nur neuere, signierte Versionen; Austausch mit Neustart über die Dienst-Wiederherstellung, Rückfall auf die alte Version nach 3 Starts ohne Serverkontakt; abschaltbar mit `disableUpdates`.
- Migration `0029_agent_updates.sql` (Agent-Versionen, Dateien, Update-Ziel je Agent).
### Geändert
- Download für Neuinstallationen nimmt die neueste freigegebene Version (sonst die Dateien aus dem Image).
- Windows-Dienst: Wiederherstellung greift auch bei gewolltem Beenden mit Fehlercode (nötig für den Neustart nach dem Update) – wirkt nach `install` mit Agent ab 0.32.0.
### Sicherheit
- Jedes Agent-Update (System, Kunde, alle) und jede Freigabe nur mit 2FA; der Agent installiert nur neuere, signierte Versionen (kein Zurückstufen).
- Breite Verteilung und Auto-Update erst, wenn ein vom Cockpit angestoßenes Update erfolgreich war (nicht anhand einer vom Agent selbst gemeldeten Version).
- Release-Pakete: Grenzen für entpackte Größe und Dateianzahl, eindeutige Dateien und Plattformen im signierten Manifest.

