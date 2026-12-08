# Ablage Web

Lesezugriff auf die abgelegten Dokumente der Ablage-Automatik – fürs iPhone gemacht. Gegenstück zur Ablage.app auf dem Mac: Ordner durchblättern, Dokumente suchen (Name oder Text) und öffnen. Es wird nichts verändert.

- Eine Datei (`index.html`), keine Abhängigkeiten, kein Build-Schritt
- Im öffentlichen Code stehen keine persönlichen Daten; ohne Dropbox-Verbindung zeigt die Seite nur die Anmeldung („Mit Dropbox anmelden“)
- Aktuelle Version: steht in `index.html` (`VERSION`)

## Wo liegt was?

| Was | Wo |
|---|---|
| Programm | dieses Repo `joesa1958/ablage` – öffentlich, **enthält keine persönlichen Daten** |
| Repo | https://github.com/joesa1958/ablage |
| Webseite | https://joesa1958.github.io/ablage/ (GitHub Pages, Branch `main`, Ordner `/`) |
| Dokumente | gemeinsame Dropbox (Ablageordner der Ablage-Automatik) |
| Einstellungen der Web-Ansicht | Dropbox: `Ablage-Web.json`, `Anzeige-Namen.json`, `Ablage-Merkdaten.json` |
| Dropbox-Zugang | eigene Dropbox-App der Ablage (nicht die App „Wohnmobil-Checkliste“); Redirect URI `https://joesa1958.github.io/ablage/` |
| Dropbox App Console | https://www.dropbox.com/developers/apps |
| Anmeldung auf dem iPhone | nur lokal in der Home-Bildschirm-App (wird nicht gesichert) |

## Einrichten auf dem iPhone

1. In Safari https://joesa1958.github.io/ablage/ öffnen, Teilen → **Zum Home-Bildschirm**.
2. Über das neue Symbol öffnen, **Mit Dropbox anmelden**, mit dem gemeinsamen Konto anmelden und erlauben.

Bei Problemen mit der Anmeldung: In der App Console unter Settings → OAuth 2 → Redirect URIs muss `https://joesa1958.github.io/ablage/` stehen (genau so, mit Schrägstrich am Ende).

## Wiederherstellen, falls etwas weg ist

- **Webseite weg:** im Repo unter Settings → Pages wieder `main` und `/ (root)` einstellen.
- **Programm:** liegt vollständig auf GitHub (Code → **Download ZIP** als zusätzliche Sicherung).
