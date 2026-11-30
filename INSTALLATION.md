# Sofascore Adapter 0.1.0

Experimenteller, inoffizieller ioBroker-Adapter für Fußballergebnisse und Ligatabellen.

## Installation

In ioBroker Admin unter **Adapter → Aus eigener Quelle installieren → GitHub** das Repository `SvenM74/iobroker.sofascore` auswählen bzw. `https://github.com/SvenM74/iobroker.sofascore` eingeben. Danach eine Instanz anlegen.

## Grafische Konfiguration

In den Adaptereinstellungen Land, Liga und Verein auswählen und mit **Verein hinzufügen** speichern. **Gesamte Liga hinzufügen** abonniert die Ligatabelle und jüngste Spiele. Mehrere Vereine aus unterschiedlichen Ligen sind möglich. Abfrageintervall: standardmäßig 15 Minuten, mindestens 5.

## Datenpunkte

- `sofascore.0.clubs.<teamId>.nextMatches`, `lastMatches`: JSON.
- `sofascore.0.clubs.<teamId>.nextMatch.*`, `lastMatch.*`: Spielinformationen.
- `sofascore.0.competitions.<leagueId>.standings`: Ligatabelle als JSON.
- `sofascore.0.competitions.<leagueId>.teams.<teamId>.position`, `points`, `played`.
- `sofascore.0.info.connection`, `lastUpdate`, `error`.

## Wichtige Einschränkungen

Version 0.1.0 ist ein Entwicklungsstand. Die Syntax der Quelldateien wurde lokal geprüft, aber es wurde **kein Live-Test in ioBroker oder gegen Sofascore** durchgeführt. Die verwendeten Sofascore-Endpunkte sind nicht offiziell dokumentiert und können jederzeit geändert oder gesperrt werden. Die Vereinsliste einer Liga basiert derzeit auf deren Tabelle; Pokalwettbewerbe ohne Tabelle können daher leer bleiben. Keine Verbindung zu oder Unterstützung durch Sofascore.

Lizenz: MIT.
