# Gemma-Test der IMAP-Werkzeuge

Misst, ob Gemma 4 E4B über den Sprachassistenten Otomo die Werkzeuge von imap-mcp-rs richtig nutzt: das richtige Werkzeug mit den richtigen Argumenten, den richtigen Endzustand im Postfach und eine ehrliche Antwort. Gemma bekommt dabei alles, was sie in Otomo hat: dessen Systemprompt, den Torwächter, die eigenen Werkzeuge (Erinnerungen, Agenten, Merkliste) und die Werkzeuge des Servers über Otomos MCP-Client. Es antwortet der echte Server gegen die Welt aus `welt.py`, einen Dovecot im Container mit einem erfundenen Postfach. Eine Anfrage an ein echtes Postfach geht dabei nie raus.

## Bestandteile

- `welt.py` und `dump.py` kommen von der Server-Seite: die Welt, ihre Konfigurationen in `run/` und der Dump.
- `kick.py` ist ein Regressionstest für den Server, nicht für Gemma. Er beendet vor jedem Aufruf die Sitzung per `doveadm kick`, wie es Gmail und Outlook nach einer Pause tun, und prüft, dass Lesen und Schreiben danach vollständig gelingen und nichts doppelt geschrieben wird.
- `run.py` fragt den Katalog über `otomo-probe chat --json` ab. Vor jedem Gespräch setzt es die Welt zurück (`welt.py reset`), danach liest `mailstate.py` das Postfach. Die Konfiguration von Otomo wird für den Lauf kopiert: nur eine Identität, nur der Mail-Server, ohne Rückfrage vor Aufrufen und mit dem Proxy vor Ollama. Die Kopie liegt nur während des Laufs vor, lesbar nur für den Besitzer und wird nie ausgegeben.
- `mailstate.py` liest den Endzustand nur lesend (EXAMINE, BODY.PEEK) über die Verbindung von `welt.py`: Ordner, Nachrichten mit Message-ID, Flags und Empfängern, dazu den Text eigener Entwürfe und gesendeter Mails.
- `textproxy.py` sitzt als MCP-Server zwischen Otomo und imap-mcp-rs. Er setzt die Texte einer Variante ein (`--texts`) und hält jeden Aufruf mit seinem Ergebnis fest. Unter `emulate` bildet er Serveränderungen nach, bevor der Server sie hat: die Suche mit mehreren Wörtern, Hinweis und neueste Mails bei leerer Suche, Ortszeit, den Ordnerfehler mit Liste, Ordner per Anzeigename oder Rolle, die Mail im Fokus und `matched` vor `total`. Der Server liefert die gemessene Fassung inzwischen selbst, für eine Messung des Servers braucht es also keine Texte.
- `proxy.py` vor Ollama hält jede Modellanfrage mit Gemmas Denken und der Tokenzahl fest. `why.py TAG REGEX` zeigt, warum sie ein Werkzeug nahm.
- `cases.py`: 33 Bitten (`CASES`), 14 zurückgehaltene (`HELD`), zwei mit Bindestrich (`EXTRA`) und 14 für zwei Konten, die nur lesen dürfen (`NUR_LESEN`), jede mit ihrer Prüfung. Dazu kommt `KM` mit den Fällen der Messung zu K-M1 (Blättern in Konversationen, mit `config.toml`) und K-M3 (Löschen ohne Papierkorb und ohne Verschieben, mit `config-km3.toml`, die `welt.py config` mitschreibt). Folgefragen laufen im selben Gespräch wie die Bitte davor. Gewertet wird der Endzustand (wo eine Nachricht liegt, ihre Flags, neue Entwürfe mit Text und Bezug), dass sonst nichts im Postfach verändert wurde, und die gesprochene Antwort.
- `claude_check.py` stellt dieselben Bitten Claude über `claude -p`, eine nach der anderen gegen die zurückgesetzte Welt. Es läuft immer mit `--strict-mcp-config` und `--setting-sources local`, sonst lädt Claude Mail-Server aus den eigenen Einstellungen.
- `claude_follow.py` stellt Bitten mit Vorfrage, die `claude_check.py` auslässt: jede als ein Gespräch in einer Sitzung über `stream-json`, mit denselben Schutzschaltern, Standardsatz `KM`.
- `texts/` enthält die Generatoren der Varianten (`make_v1.py` bis `make_v3f.py`), ihre Ergebnisse und `make_ablations.py` für die Ablation. Dazu kommen die Sätze für nur lesende Konten (`nurlesen-a.json` bis `nurlesen-c.json`, nur die Instructions) und `matched-first.json` (Zähler in anderer Reihenfolge, verworfen).

## Aufruf

Gebraucht werden ein Checkout von Otomo mit Release-Build (`otomo-probe`), Otomos Konfiguration, Ollama mit Gemma 4 E4B, Podman und ein gebautes imap-mcp-rs. Den Checkout nennt `OTOMO_DIR`, ohne die Variable liegt er als `otomo` neben diesem Repository. Die Konfiguration liegt seit dem 25.11.2026 in `~/.config/otomo/` (`config.toml`, die Datei des Rechners daneben und die Identitäten in `identities/`), `OTOMO_CONFIG` nennt eine andere. `run.py` baut daraus mit Otomos `scripts/config_copy.py` eine Kopie für den Lauf, wie otomos eigene Messungen: nur die gefragte Identität mit dem Mail-Server als einzigem Werkzeug-Server, `knowledge` aus, Ollama hinter dem Proxy und eine eigene `id`. Ohne die eigene `id` liest und schreibt die Probe den echten Zustand des Assistenten (`state/<id>`). Der Ordner der Kopie verschwindet mit dem Lauf. Die Agenten bleiben, wie sie eingestellt sind, damit Gemma ihre Werkzeuge sieht wie im Dienst (32 statt 26). Lädt Ollama das Modell erst für das erste Gespräch einer Messung, läuft der Torwächter in seine Zeitgrenze und Otomo fragt das Modell nur einmal und ohne Denken. Am 07.12.2026 rief Gemma dabei kein Werkzeug auf, deshalb vor einer Messung eine Frage zum Aufwärmen stellen. Gefragt wird als die Identität `OTOMO_IDENTITY`, ohne die Variable `Christian`.

Ohne Podman läuft die Welt mit `IMAP_WORLD_DOVECOT=native`. Dann startet `welt.py` den Dovecot aus PATH als Prozess des eigenen Nutzers, mit den Mail-Einstellungen des Images und nur auf 127.0.0.1:3994. Dovecot 2.3 und openssl kommen dafür etwa aus `nix shell nixpkgs#dovecot_2_3 nixpkgs#openssl`. Konfiguration, Zertifikat, Log und Post liegen im Ordner `run/dovecot`, den `welt.py stop` nach dem Beenden löscht. Ein Reset startet ihn auf leerem Postfach neu, die UIDs sind also dieselben wie mit frischem Container. Er läuft wie der Container in UTC und findet seinen Prozess über /proc, was Linux voraussetzt.

```
python3 -I welt.py config
python3 -I run.py TAG [--runs N] [--set cases|held|extra|nurlesen|km] [--config config-nur-lesen.toml] [--binary PFAD] [--texts texts/X.json] [--only REGEX]
python3 -I run.py TAG --judge
python3 -I claude_check.py TAG [--set cases|held] [--config config.toml] [--binary PFAD]
python3 -I claude_follow.py TAG [--set km] [--only REGEX] [--runs N] [--config config.toml] [--binary PFAD]
python3 -I why.py TAG "REGEX"
python3 -I kick.py [--binary PFAD]
```

Gemma und Claude sehen dieselbe Oberfläche. Den Katalog misst man mit `config.toml` (ein Konto mit Schreibrechten), `--set nurlesen` mit `--config config-nur-lesen.toml` (zwei Konten, beide nur lesend). Ein Durchgang des Katalogs dauert mit Gemma rund drei Minuten. Gemessen wird nie parallel auf Ollama, das stört Gemmas Drafter. Auch zwei Läufe zugleich gegen die Welt gehen nicht, weil jeder Lauf sie zurücksetzt, `claude_check.py` ebenso.
