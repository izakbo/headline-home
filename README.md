# Headline Home

A full-page Home Assistant dashboard for wall tablets. Every page starts with one sentence, large enough to read from across the room: *7° outside, 6 lights on. Kitchen window is open.*

One JavaScript file. No other card or integration to install, no code loaded from elsewhere.

> Interface in **English** and **French**. The card follows the language of your Home Assistant profile, and uses English for every other language.

![Home page](docs/home.jpg)

| Rooms | Media |
|---|---|
| ![Rooms](docs/rooms.jpg) | ![Media](docs/media.jpg) |

| Lights | House |
|---|---|
| ![Lights](docs/lights.jpg) | ![House](docs/house.jpg) |

## What it shows
- **Home:** weather, lights that are on, calendar, what is playing, climate, doors and locks, vacuum, scenes, cameras
- **Lights:** every lamp by room. Tap to switch, slide to dim
- **Rooms:** one tile per area, with a picture of the room if you have one: bright when a light is on, dark when it is off. Tap for everything in that room
- **Media:** a large player with artwork, sources or favourites, speakers to play together, every other player with its volume
- **House:** power, electricity, gas and water from your Energy dashboard, temperature and humidity over 7 days, batteries, devices that no longer answer, updates

It reads your areas and devices from Home Assistant, so it works without any configuration.

## Made for a tablet that stays on the wall
- Redraws only the tiles that changed, and nothing when the change is somewhere else in the house
- Written for old tablets too: Chrome 67 and Safari 15.4, the oldest browsers Home Assistant 2026.12 supports
- Goes back to the first page after 5 minutes without a touch
- Optional dark clock that moves every minute, against burn-in
- "Turn everything off", garage doors and unlocking need a long press. A tap never does it

A tablet that is plugged in all year can end up with a swollen battery. Use a smart plug, or the charge limit of the tablet, to keep it between about 20 % and 80 %.

## Install
Needs Home Assistant 2026.3 or newer.

**With the Marketplace (2026.11 and newer):**

[![Open your Home Assistant and add this repository](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=izakbo&repository=headline-home&category=plugin)

**With HACS (older versions):** Custom repositories, add this repository with the type *Dashboard*, then download *Headline Home*.

**By hand:** copy `headline-home.js` to `config/www/`, then add `/local/headline-home.js` as a *JavaScript module* in Settings > Dashboards > Resources.

Then create a dashboard, choose the view type **Panel (single card)**, and add:

```yaml
type: custom:headline-home
```

The card fills the page and covers the top bar. The clock opens the Home Assistant menu. To edit the dashboard, add `?edit=1` to its address.

## Options
All of them are optional.

```yaml
type: custom:headline-home
rooms: [living_room, kitchen, bedroom]
hide_rooms: [attic]
exclude:
  - light.*_segment_*
  - switch.gate_relay
individual_only: [light.aquarium]
cameras: [camera.front, camera.garden]
scenes: [scene.movie, scene.dinner]
pictures:
  living_room: {on: /local/rooms/living-on.jpg, off: /local/rooms/living-off.jpg}
  kitchen: /local/rooms/kitchen.jpg
  garden: camera.garden
backgrounds:
  home: /local/rooms/living-on.jpg
home_entities: [sensor.rain_today]
names:
  light.tz3000_lamp: Reading lamp
  kitchen: The kitchen
favorites:
  - name: Slow morning
    source: Slow morning
    picture: /local/slow-morning.jpg
max_volume: 60
screensaver: 30
```

| Option | What it does |
|---|---|
| `language` | `en` or `fr`. Without it, the language of your profile |
| `pictures` | A picture for each room (area id). `on` and `off` are the same view with and without light, and the card fades from one to the other. One picture alone is dimmed when the light is off. A room without a lamp always shows its bright picture; list its switch in `extra_lights` if that is its lamp. A camera works too. Without this option, the pictures you gave your areas in Home Assistant |
| `background` | One picture behind every page, for example `/local/photo.jpg`. `false` for none. Without it, the picture of a room where a light is on, or a sky that follows the sun |
| `backgrounds` | A picture for each page: `home`, `lights`, `rooms`, `media`, `house` |
| `pages` | Which pages, in which order: `home`, `lights`, `rooms`, `media`, `house` |
| `rooms`, `hide_rooms` | Order of the areas (area ids), and areas to leave out |
| `exclude` | Entities to hide everywhere. `*` stands for anything |
| `individual_only` | Lamps that "turn off" buttons for a room or the whole house never touch |
| `extra_lights` | Switches to treat as lamps |
| `names` | Another name for an entity or a room (use the area id for a room) |
| `weather`, `calendar` | Without them, the first ones found. `calendar: false` hides the calendar |
| `cameras`, `scenes`, `home_entities` | What to add to the Home page. A room whose picture is one of these cameras is not repeated in the row of rooms |
| `times` | A list of timestamp sensors, shown as hours: `{title: Trains, entities: [sensor.next_train]}` |
| `players` | Media players to show, in this order |
| `favorites` | Pictures at the top of the Media page. Each has a `name`, a `picture`, and a `source`, or a `content_id` and `content_type`. `player` chooses where it plays |
| `max_volume` | Highest volume the sliders can set, in percent |
| `power`, `energy` | Sensors for the House page. Without them, your Energy dashboard, or else every meter found |
| `temperature`, `humidity` | Up to 4 sensors each for the 7-day charts |
| `battery_alert` | Percentage under which a battery counts as low. Default 20 |
| `lock_control` | `true` lets the card lock and, with a long press, unlock. Without it, locks are only shown |
| `return_home` | Minutes before going back to the first page. Default 5, `0` for never |
| `screensaver` | Minutes before the dark clock. Default `0`, never |
| `full_screen` | `false` keeps the card inside its view |

## Good to know
- For the room pictures, put the phone or the tablet on something steady and take the same view twice, lights on, then lights off. 1000 pixels wide is enough. Files in `config/www/` can be opened by anyone who can reach your Home Assistant, without a password.
- Anyone who can touch the tablet can use it. If visitors can reach it, `exclude` gate relays and anything else they should not switch on.
- Doors with the device class `garage`, `gate` or `door` need a long press to open. Set the device class ("Show as") of your garage door.
- Lamp groups are hidden when their lamps are already on the page.
- Two things leave your home network only if you choose them: pictures you link from the internet, and artwork your media players take from the internet.

## Try it
Open `demo.html` in a browser: an invented house, no Home Assistant needed. The demo loads its icons from jsDelivr.
Open `tests/test.html` to run the tests. The last line gives the result.

## Licence
MIT. The [Inter](https://github.com/rsms/inter) typeface is included in the file, under the SIL Open Font License 1.1 (see `FONT-LICENSE.txt`). Built with the help of Claude Code. The look was inspired by wall dashboards shared by the Home Assistant community.
