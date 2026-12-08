# MCP4Unreal-Support

Dies ist das offizielle öffentliche Support-Repository für MCP4Unreal.

**Sprachen:** [English](README.md) · [العربية](README.ar.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Português (Brasil)](README.pt-BR.md) · [Русский](README.ru.md) · [Türkçe](README.tr.md) · [简体中文](README.zh-Hans.md)

Unterstützt: MCP4Unreal 1.0.1 für Unreal Engine 5.8 unter Windows x64, nur Editor. Andere Engine-Versionen, andere Plattformen und gepackte Spiele werden nicht unterstützt.

## Dokumentation

Dieses Repository enthält die Anleitungen nicht. Die Dokumentation wird mit dem Plug-in geliefert, im Ordner `Docs`: `Engine\Plugins\Marketplace\<MCP4Unreal>\Docs` (Fab) / `<Project>\Plugins\MCP4Unreal\Docs`.

- `INSTALLATION.md`: Voraussetzungen, Installation und Aktivierung des Plug-ins, der Editor-Endpunkt, die STDIO-Brücke, Überprüfung der Einrichtung, Aktualisierung und Deinstallation.
- `QUICK_START.md`: deine ersten Aufrufe: eine Zustandsprüfung, Tools und Actors auflisten, eine Änderung in der Vorschau ansehen und einen Demo-Workflow ausführen.
- `CLIENT_SETUP.md`: einen MCP-Client über Streamable HTTP oder STDIO verbinden, das Auth-Token, Client-Vorlagen, Überprüfung und häufige Verbindungsfehler.
- `COMPATIBILITY.md`: die unterstützte Engine und Plattform, die abgedeckten Transporte und Clients sowie Hinweise zu optionalen Modulen.
- `LIMITATIONS.md`: was die Version 1.0.1 nicht abdeckt, und der Umfang jedes Tool-Bereichs.
- `SECURITY.md`: der Sicherheitsleitfaden des Plug-ins: das Auth-Token, die Voreinstellung nur über Loopback, Ratenlimits, Python-Ausführung, Bestätigungsschranken und der Datenschutz bei Supportberichten.
- `TROUBLESHOOTING.md`: häufige Symptome mit Ursachen und Lösungen sowie das Exportieren eines Supportpakets.
- `EXAMPLES.md`: ausgearbeitete Beispiele mit den im Plug-in enthaltenen Tools.

## Vor dem Erstellen eines Issues

1. Prüfe die Versionen von MCP4Unreal und Unreal Engine.
2. Suche in vorhandenen Issues und reduziere die Reproduktion auf möglichst wenige Schritte.
3. Verwende das Formular für einen [Fehlerbericht](../../issues/new?template=bug_report.yml&language=Deutsch) oder einen [Funktionswunsch](../../issues/new?template=feature_request.yml&language=Deutsch).
4. Du kannst auf Deutsch schreiben; eine englische Übersetzung ist nicht erforderlich.

Im Unreal Editor öffnet die Aktion **GitHub-Issue öffnen** (in den Editor-Einstellungen unter MCP4Unreal, in den Schnellaktionen für den MCP-Zustand und im Dialog nach einem Absturz) nach deiner Bestätigung das Fehlerbericht-Formular in deinem Browser. Es füllt Sprache, MCP4Unreal-Version, Unreal-Engine-Version, Windows-Version und eine Zusammenfassung vor. Prüfe diese Felder und ergänze den Rest. Es wird nichts automatisch gesendet.

## Benötigte Angaben

- MCP4Unreal-Version sowie Unreal-Engine-Version bzw. -Build.
- Windows-Version, der verwendete MCP-Client und die Verbindungsart (Streamable HTTP oder STDIO).
- Der genaue Tool-Name, falls bekannt.
- Klare Reproduktionsschritte sowie erwartetes und tatsächliches Verhalten.
- Ob ein fehlgeschlagener Aufruf `possibly_applied` gemeldet hat.
- Den Fehlercode und die Fehlermeldung aus der Antwort des Tools sowie die gesendeten Anfrageparameter (entferne vorher Tokens, private Pfade und private Namen).
- Ob die Antwort `truncated` oder eine Ablehnung enthielt.
- Nur bei Bedarf ein kurzer, bereinigter Log-Auszug.
- Optional: ein bereinigtes lokales Supportpaket. Führe in deinem MCP-Client `diagnostics.preview_support_bundle` aus und prüfe das Ergebnis, führe dann `diagnostics.export_support_bundle {"confirm_mutation": true}` aus. Die ZIP-Datei wird in `Saved/MCP4Unreal/SupportBundles` in deinem Projekt abgelegt. Wenn du ein geprüftes Supportpaket anhängst, nenne dessen `bundle_id`.

## Datenschutz

Veröffentliche niemals Auth-Token, private Prompts, unveröffentlichte Projektdaten, Zugangsdaten, private Endpunkte, absolute Projektpfade, Minidumps oder ungeprüfte Supportpakete. MCP4Unreal darf weder automatisch ein GitHub-Issue erstellen noch ein Supportpaket hochladen. Prüfe alle vorausgefüllten Texte und Anhänge vor dem Absenden.

Sicherheitslücken bitte gemäß [SECURITY.md](SECURITY.md) und nicht öffentlich melden.
