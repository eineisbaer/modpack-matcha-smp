# Matcha SMP Client (packwiz)

Reines Client-Pack für den öffentlichen Server **play.mcmatcha.net** ("MATCHASMP").
Minecraft 26.3, Fabric 0.20.1. Stand 2026-12-13.

## Server (Stand 2026-12-13)

- Laut Server-Ping Paper 26.3, laut MOTD und Server-FAQ Matcha Flavoured 1.12.9. Kein `enforcesSecureChat` im Status.
- Laut FAQ im Discord des Servers: Voice Chat (opt-in), LOD-Support für Distant Horizons und Voxy, Rechtsklick-Ernte und weitere Komfort-Änderungen laufen am Server. Cracked Clients gehen nicht. Empfohlene Mods des Betreibers: Voxy oder Distant Horizons, Simple Voice Chat.
- Regeln (Auszug, Discord `#rules-and-info`): 2b verbietet X-Ray und alle Mods für unfaire Vorteile, Freecam ist erlaubt, aber nicht zum Suchen von Erzen oder Strukturen. 2d verbietet AFK-Fischen. 2e verbietet Seed-Scraping.

## Warum nur Client-Mods

- Auf Paper gehen keine Fabric-Inhalts-Mods. Alles in diesem Pack läuft am Client, alle Einträge stehen auf `side = "client"`.
- **Distant Horizons ist fest drin** (Vorgabe von Lars: bei Matcha immer DH). Voxy nicht, weil es OpenGL 4.6 braucht und am Mac nur über GLA läuft, das passt nicht zu Vulkan.
- **Opt-in** (packwiz fragt beim ersten Start, standardmäßig aus): Freecam (Regel 2b beachten).
- Bewusst nicht dabei: JEI (Server schicken seit 1.21.2 keine Rezepte mehr an den Client, und der Matcha-Autor rät davon ab), Jade, AppleSkin (Matcha hat keinen Hunger), Rechtsklick-Ernte (macht der Server), die Matcha-Mod-Jar (Matcha läuft am Server).
- Xaero-Minimap: Höhlenmodus nur fair nutzen (Regel 2b).

## Matcha-Resourcepack

- Der Server schickt **kein** Resourcepack (geprüft beim ersten Join am 2026-12-13: `server-resource-packs/` leer). Das Pack hier ist also Pflicht.
- `resourcepacks/matcha-flavoured.pw.toml` ist das offizielle Matcha-Resourcepack `MFRP_1_12_9_26_3.zip`. Ohne es haben Matcha-Items falsche Namen und Vanilla-Texturen.
- Die Version muss zur Matcha-Version am Server passen. Der Eintrag ist mit `packwiz pin` festgenagelt, weil `packwiz update` sonst die Mod-Jar der neuesten Version zieht.
- Server aktualisiert (MOTD zeigt z.B. "MATCHA 1.12.10")? Dann:
  ```sh
  curl -s 'https://api.modrinth.com/v2/project/matcha-flavoured/version?game_versions=%5B%2226.3%22%5D&loaders=%5B%22minecraft%22%5D' | python3 -c 'import json,sys;[print(v["id"],v["version_number"]) for v in json.load(sys.stdin)]'
  ~/go/bin/packwiz remove matcha-flavoured
  ~/go/bin/packwiz modrinth add --project-id QI0EmgZ1 --version-id <ID der +rp-Version> --meta-folder resourcepacks -y
  ~/go/bin/packwiz pin matcha-flavoured
  ```
  Danach `side` auf `client` setzen und in `config/defaultoptions/options.txt` den Dateinamen in `resourcePacks` anpassen.
- Dazu: Matcha Block Overlays (Continuity-Variante), Matcha Flavoured Anvil Fix (für 1.12.9) und Client Sort - Matcha Flavoured (für 26.2 gebaut, `max_format` 999, läuft auf 26.3).

## Inhalt (Auswahl)

- Leistung: Sodium, Sodium Extra, Reese's Sodium Options, Lithium, FerriteCore, ImmediatelyFast, Entity Culling, More Culling, BadOptimizations, Dynamic FPS, Debugify
- Optik: Iris (ohne Shader, opt-in), Continuity, EMF/ETF, 3D Skin Layers, Not Enough Animations, Visuality, Particle Rain, Better Clouds, LambDynamicLights, Cosy Critters
- Ton: AmbientSounds, Presence Footsteps, Sound Physics Perfected, Sounds
- Server-Funktionen: Simple Voice Chat, Distant Horizons
- Bedienung: AutoFish for Everyone (Regel 2d: kein AFK-Fischen, Makro nur mit Blick auf den Bildschirm), Freecam (opt-in), Client Sort (mit Matcha-Knöpfen als Resourcepack), Resourcify, Mod Menu, Mouse Tweaks, Zoomify, Status Effect Bars, Better Advancements, Advancement Plaques, Xaero's Minimap und World Map, Shulker Box Tooltip, Chat Heads, No Chat Reports, Fast IP Ping
- Particle Rain, Better Clouds, Cosy Critters, Visuality, AmbientSounds und Better Advancements empfiehlt der Matcha-Autor auf Modrinth.

## AutoFish for Everyone auf 26.3

- Es gibt nur einen Build für 26.2 (`autofish-8.0.1-26.2-fabric.jar`, verlangt `minecraft >=26.2`). Der Eintrag ist mit `packwiz pin` festgehalten.
- Abgleich der Aufrufe gegen den 26.3-Client und die Fabric API: 142 von 143 vorhanden. Es fehlt `LocalPlayer.drop(boolean)`, das nur der Item-Filter nutzt (wirft geangelte Items weg). Der Filter ist standardmäßig leer und geht laut Autor im Multiplayer nicht. **Item-Filter nicht befüllen**, sonst stürzt das Spiel beim nächsten passenden Fang ab (`NoSuchMethodError`).
- Erscheint ein Build für 26.3: `packwiz unpin autofish-for-everyone`, `packwiz update autofish-for-everyone`, `side` auf `client` setzen.

## Default Options

`config/defaultoptions/options.txt` ist die options.txt von Lars aus dem Matcha-Pack (Vulkan, Render Distance 8). Geändert: `resourcePacks` aktiviert die Matcha-Packs. Wirkt nur bei neuen Instanzen.

## Ablauf

```sh
~/go/bin/packwiz modrinth add <slug> -y   # danach side = "client" setzen
~/go/bin/packwiz refresh
git commit -am "Was geändert wurde"
git push origin HEAD                      # Forgejo
./push-github.sh                          # öffentliche Kopie, Quelle für den Pre-launch-Befehl
```
