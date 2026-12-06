---
name: home-assistant
description: Mit Home Assistant aus dem herdr-Add-on sprechen. Nutzen beim Lesen von Entitätszuständen, Aufrufen von Diensten, Rendern von Templates, Prüfen der Konfiguration, Bearbeiten von Registries oder Storage-Dashboards über die WebSocket-API, Verwalten anderer Add-ons, Updates von Core, Add-ons und Marketplace-Integrationen oder um den Nutzer nach einer langen Aufgabe zu benachrichtigen.
---

Das herdr-Add-on bringt kleine CLI-Werkzeuge mit, die sich mit `$SUPERVISOR_TOKEN`
über den Supervisor-Proxy anmelden. Nimm sie statt selbst geschriebener curl-
oder Python-Clients.

| Werkzeug | Zweck |
|---|---|
| `ha-state [entity\|domain.\|muster] [-a]` | Zustände als `entity<TAB>wert einheit<TAB>name`; `-a` gibt das volle JSON mit Attributen aus. `ha-state light.`, `ha-state 'sensor.buro_*'` |
| `ha-api [-s] [METHODE] PFAD [JSON\|-]` | REST-API von Core (`states/...`, `services/<domain>/<service>`, `template`, `history/period/...`). `-s` spricht die Supervisor-API an (`addons`, `addons/<slug>/logs`, `backups`) |
| `ha-ws TYP [JSON\|-]` | Ein WebSocket-Befehl, gibt sein `result` aus. Registries (`config/entity_registry/list`, `.../update`), `lovelace/config`, `lovelace/config/save`, `recorder/...` |
| `ha-check` | Konfiguration prüfen, Exit-Code 1 wenn ungültig. Vor jedem Reload oder Neustart ausführen |
| `ha-notify "Text" ["Titel"]` | Den Nutzer benachrichtigen (Persistent Notification oder `HA_NOTIFY_SERVICE`) |
| `ha` | Offizielle Supervisor-CLI: `ha addons`, `ha addons logs <slug>`, `ha backups new --name X`, `ha core info` |
| `yq` | YAML direkt bearbeiten: `yq -i '.key = "value"' datei.yaml` |

## Regeln

- Zuerst eine vorhandene `CLAUDE.md` in `/config` lesen; sie hat Vorrang vor
  diesen Vorgaben.
- Nach YAML-Änderungen: `ha-check`, dann gezielt die Domain neu laden
  (`ha-api POST services/automation/reload`) statt Core neu zu starten.
- `/config/.storage/` nie bearbeiten, solange Home Assistant läuft; stattdessen
  `ha-ws`.
- Templates zum Testen rendern: `ha-api POST template '{"template": "{{ ... }}"}'`.
- Das Add-on läuft mit der Supervisor-Rolle `manager`. Das herdr-Add-on selbst
  nicht neu starten, stoppen oder umkonfigurieren (das beendet die Sitzung). Ob
  vor einem Neustart von Core oder anderen Add-ons nachgefragt wird, regelt der
  Berechtigungsmodus in `~/.claude/CLAUDE.md`.
- Wenn eine lange oder unbeaufsichtigte Aufgabe fertig ist, `ha-notify` ausführen.

## Updates

- Offene Updates: `ha-state update. | awk '$2=="on"'`, Versionen und
  `release_url` mit `ha-state update.<name> -a`. Vor dem Update die Release-Notes
  lesen (`gh release view <tag> -R <owner/repo>`) und Breaking Changes mit der
  Konfiguration abgleichen (`grep -rn <entity> /config --exclude-dir=.storage`).
- Add-ons und Integrationen: `ha-api POST services/update/install
  '{"entity_id":"update.<name>"}'`. `"backup": true` nur, wenn der Nutzer es will.
- Core: `ha core update` (wartet, bis Core wieder läuft). Mit `update.install`
  reißt beim Neustart die Verbindung ab und der Aufruf meldet einen Fehler.
- Marketplace (eingebaut, früher HACS): Bricht `update.install` mit „Open the
  Marketplace and read the warning first“ ab, obwohl der Nutzer den Hinweis
  bestätigt hat, liegt das daran, dass die Bestätigung pro Benutzer gilt und das
  Add-on als Benutzer „Supervisor“ spricht. Prüfen mit
  `ha-ws marketplace/info | jq .warning_accepted`; ist es `false`, den Nutzer
  fragen und mit `ha-ws marketplace/warning/accept` bestätigen. Weitere Befehle:
  `marketplace/repositories/list`, `marketplace/repository/install`.
- Integrationen aus dem Marketplace brauchen danach einen Neustart von Core
  (Repair `restart_required`, `ha-ws repairs/list_issues`). Mehrere Updates
  sammeln und einmal neu starten, am besten zusammen mit einem Core-Update.
- Nach dem Neustart: `ha-ws repairs/list_issues` und
  `ha core logs | grep -E 'ERROR|WARNING'`. Neue Entities einer bestehenden
  Integration können andere IDs bekommen als die alten (z. B. mit Raum-Präfix);
  an das vorhandene Schema angleichen, bevor Automationen sie nutzen.

## Stolperfallen

- **YAML-Dashboards** (`mode: yaml`): Home Assistant cacht die Konfiguration und
  prüft nur die mtime der Hauptdatei, nicht die der per `!include` eingebundenen
  Views. Nach Änderungen an einer eingebundenen Datei die Hauptdatei mit `touch`
  anfassen, dann den Browser neu laden.
- **Storage-Dashboards** (UI-Modus, `.storage/lovelace.*`): mit `ha-ws lovelace/config`
  laden und mit `ha-ws lovelace/config/save` speichern, nie die Datei bearbeiten.
- **Umbenennen von Geräten oder Entities**: Ist die gewünschte Entity-ID noch
  belegt (z. B. von einem alten oder umgezogenen Gerät), bekommt die neue Entity
  einen Ersatznamen wie `sensor.0x<ieee>_*` oder `_2`. Vorher mit
  `ha-ws config/entity_registry/list` prüfen, die alte ID frei machen
  (`config/entity_registry/update` mit `new_entity_id` oder löschen) und erst dann
  umbenennen. Gerätenamen sagen nicht sicher, wo ein Gerät steht; im Zweifel
  nachfragen.
- **Automationen abschalten**: `automation.turn_off` bleibt über Neustarts
  erhalten, solange die Automation kein `initial_state` hat.
