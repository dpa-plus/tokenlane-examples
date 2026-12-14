# OpenClaw mit Tokenlane

[Konfiguration](tokenlane.json) · [English](README.md)

Du brauchst ein [Tokenlane-Geschäftskonto](https://tokenlane.de/). Lege einen eigenen Inferenzschlüssel mit Ausgabenlimit an und übergib ihn dem OpenClaw-Prozess als `TOKENLANE_API_KEY`. Der Schlüssel gehört weder in die JSON-Datei noch in Git oder den Chat.

1. Speichere [tokenlane.json](tokenlane.json) in einem frischen Testprofil als `openclaw.json`. Bei einem bestehenden Profil zuerst die Konfiguration sichern und nur `models.providers.tokenlane` ergänzen. Falls dein Agent eine Modellliste vorgibt, nimm dort die vollständige Referenz aus dem Beispiel auf.
2. Prüfe das Profil mit `openclaw config validate` und `openclaw models list --provider tokenlane`. Starte ein laufendes Gateway nach Änderungen an den Umgebungsvariablen neu.
3. Teste mit einem erfundenen Projektbericht ohne Versand an einen Kanal.

```sh
openclaw agent --local --session-id sample-test \
  --model tokenlane/deepseek/deepseek-v4.1-flash-1017 \
  --message 'Projektbericht: Build fertig, Team Entwicklung, Freigabecode amber314. Gib nur den Code aus.'
```

Erwartet wird `amber314`. Der erste Teil wählt den Anbieter in OpenClaw. Dahinter steht die vollständige Modell-ID von Tokenlane. Für einen Wechsel ein Modell aus dem [Katalog](https://api.tokenlane.de/v1/models) mit den passenden Grenzen und Eingabeformaten ergänzen und `--model` ändern. Das Beispiel begrenzt Kontext und Ausgabe vorsichtig. Preisangaben sind USD-Schätzwerte je Million Tokens vom Dezember 2026. Abgerechnet wird in Euro.

Fehlt der Schlüssel, prüfe die Umgebung des gestarteten Prozesses. Bei unbekanntem Modell prüfe die lokale Liste, die Modell-ID und die Regeln des Arbeitsbereichs. Über den Schlüssel kannst du Anbieter, Länder und Budget einschränken. Das Beispiel nutzt die [Plugin-Voreinstellungen](https://tokenlane.de/docs/guides/plugins) ohne zusätzliche Dienste.

Im lokalen Modus läuft der Agent auf deinem Rechner. Für die Inferenz geht der Kontext an Tokenlane. Standortzusagen der Route gelten nur für diese Verarbeitung. Prüfe Sitzungsdateien, Werkzeuge und angebundene Nachrichtendienste separat.

Zum Rückbau die gesicherte Konfiguration und Umgebung wiederherstellen, das Gateway neu starten und den Testschlüssel widerrufen. Geprüft mit OpenClaw 2026.6.35.
