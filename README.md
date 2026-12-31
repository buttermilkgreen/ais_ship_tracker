# 🚢 AIS Ship Tracker for Home Assistant

This Home Assistant add-on allows you to draw an invisible box over any body of water in the world where you wish to track shipping traffic. Whenever a ship sails into that box, the add-on will intercept its radio broadcast and instantly push the ship's telemetry directly into a Home Assistant entity.

It creates a sensor entity (`sensor.last_passing_ship`) that you can use to trigger notifications, plot on a map, sound a horn, or just keep a log of maritime traffic outside your window.

You can also track multiple vessels and show them on a map. The [auto-entities](https://github.com/thomasloven/lovelace-auto-entities) custom card from HACS is required for dynamically displaying these vessels. 

**Dashboard Example**

<img width="640" height="441" alt="Dashboard Example" src="https://github.com/user-attachments/assets/1a4e671f-60b4-4144-b426-e8ffdf0148a9" />

---

**More Info - Attributes** 

<img width="196" height="320" alt="More Info Attributes" src="https://github.com/user-attachments/assets/90077aad-f351-4145-8c90-4f2bdc167eb4" />


---

## 🛠️ Installation

To install this add-on, you need to add this repository to your Home Assistant add-on Store. 

1. Open your Home Assistant dashboard and navigate to **Settings** > **add-ons**.
2. Click the **add-on Store** button in the bottom right corner.
3. Click the **three vertical dots** (⋮) in the top right corner and select **Repositories**.
4. Paste the URL of this GitHub repository into the box and click **add**.
5. Close the pop-up and refresh the page. 
6. Scroll down to the bottom of the add-on Store, find the **AIS Ship Tracker**, and click **Install**.
7. Enter you API key and bounding box co-ordinates. Steps in section #2 and #3

*Optional steps for showing multiple ships on a map*

8. Install [auto-entities](https://github.com/thomasloven/lovelace-auto-entities) to allow you to have a map card with multiple ship entities 
9. Install [Card-mod](https://github.com/thomasloven/lovelace-card-mod) to allow you to make the ship icons on the map smaller
10. There is more info on this in the docs below including the yaml to configure a multi-ship map.

---

## 🔑 Getting Your API Token

* **Open Waters** *(Default)*: Generate a free token in one click (no account needed) at [openwaters.io/ais/token/](https://openwaters.io/ais/token/) and enter it in the API Key box.
* **AIS-catcher**: No API key or cloud account required. See below for more information.
* **AISStream.io** *(Unsupported)*: AISStream.io has been sunset by its developers. Existing users should switch **Data Source** to **Open Waters** or **AIS-catcher**.

---

## 🗺️ Drawing Your Bounding Box

You need to tell the add-on exactly where to look. To do this, imagine drawing a rectangle over a map. The add-on needs to know the exact GPS coordinates of two opposite corners: the **Bottom-Left** and the **Top-Right**. The easiest way to do this is with BBoxFinder. 

**How to find your coordinates using bboxfinder:**
1. Go to [bboxfinder.com](http://bboxfinder.com).
2. Zoom in on the area of water you want to monitor.
3. Click the **rectangle tool** (the small box icon on the left of the map) and draw your tracking zone.
4. Look at the very bottom of the screen. You will see a string of four numbers next to the word **Box** (e.g., `-2.718, 51.423, -2.521, 51.501`).
5. Paste the numbers into the boxes in order in the add-on config:
   * **First number:** Paste into `Bottom-Left Longitude (West)`
   * **Second number:** Paste into `Bottom-Left Latitude (South)`
   * **Third number:** Paste into `Top-Right Longitude (East)`
   * **Fourth number:** Paste into `Top-Right Latitude (North)`

---
## 📍 Multi-Ship Tracking (Map Card)
You can track multiple ships simultaneously for viewing on a map. The [auto-entities](https://github.com/thomasloven/lovelace-auto-entities) custom card from HACS is required for dynamically displaying these vessels. The official HA Map card will not populate dynamically. Given this add on creates entities for ships as they enter our bounding box, it needs this alternative map solution.  
[Card-mod](https://github.com/thomasloven/lovelace-card-mod) is also recommended to make the ship icons smaller using CSS.

When the *"Multi-Ship Tracking"* configuration is enabled:
* Every ship that enters your bounding box will automatically generate a dedicated entity formatted as `sensor.ais_ship_{mmsi}`.
* These entities dynamically update their GPS co-ordinates and include an icon indicating their current navigational status.
* Ship Timeout: To keep your map clean, ships that stop broadcasting will have their co-ordinates cleared after a specified period of inactivity (default is 30 minutes, configurable via "Ship Timeout").
* Clear Ships on Startup: You can configure the add-on to automatically purge all existing ship entities from the map whenever the add-on is restarted.

Example YAML for a solid map view using auto-entities and card-mod:
```yaml
type: custom:auto-entities
show_empty: false
card:
  type: map
  title: null
  dark_mode: false
  cluster: false
  card_mod:
    style:
      ha-map $ ha-entity-marker $: |
        .marker {
          height: 30px !important;
          width: 30px !important;
        }
filter:
  include:
    - entity_id: sensor.ais_ship_*
      options:
        label_mode: icon
```

<img width="255" height="248" alt="Map View" src="https://github.com/user-attachments/assets/4df277d1-bc7f-4bc7-a8ae-e9ffec2d9622" />

### Icon Reference

The ship's icon on the map is based on its current navigational status. This status is also available as an attribute. If a status is not defined by the vessel, it defaults to a standard ferry icon.

| Icon | Navigational Status | MDI Name |
| :---: | :--- | :--- |
| <img src="https://api.iconify.design/mdi/ferry.svg" width="20"> | Under way using engine | `mdi:ferry` |
| <img src="https://api.iconify.design/mdi/anchor.svg" width="20"> | At anchor | `mdi:anchor` |
| <img src="https://api.iconify.design/mdi/pier.svg" width="20"> | Moored | `mdi:pier` |
| <img src="https://api.iconify.design/mdi/fish.svg" width="20"> | Engaged in fishing | `mdi:fish` |
| <img src="https://api.iconify.design/mdi/sail-boat.svg" width="20"> | Under way sailing | `mdi:sail-boat` |
| <img src="https://api.iconify.design/mdi/lifebuoy.svg" width="20"> | Aground | `mdi:lifebuoy` |
| <img src="https://api.iconify.design/mdi/lifebuoy.svg" width="20"> | Not under command | `mdi:lifebuoy` |
| <img src="https://api.iconify.design/mdi/lifebuoy.svg" width="20"> | Restricted manoeuvrability | `mdi:lifebuoy` |
| <img src="https://api.iconify.design/mdi/lifebuoy.svg" width="20"> | Constrained by her draught | `mdi:lifebuoy` |
| <img src="https://api.iconify.design/mdi/lifebuoy.svg" width="20"> | AIS-SART active | `mdi:lifebuoy` |
| <img src="https://api.iconify.design/mdi/ferry.svg" width="20"> | Not defined / Unknown | `mdi:ferry` |

___

## 📊 Entity Attributes & Telemetry

The add-on creates and updates a single entity by default: `sensor.last_passing_ship`. The main state of this sensor will always be the name of the most recently spotted ship. 

Attached to this entity is a set of attributes extracted directly from the vessel's radio transponder. Where you enable `Multi-ship Tracking`, all ship entities are created with the attributes below. 

The following update every ~10 seconds for ships underway and ~3 minutes for ships at anchor/moored
* **`mmsi`**: The Maritime Mobile Service Identity. This is a unique 9-digit number assigned to the vessel.
* **`spotted_time`**: The exact local time the transponder data was received.
* **`latitude`**: The exact GPS latitude coordinate.
* **`longitude`**: The exact GPS longitude coordinate.
* **`speed_knots`**: The vessel's current speed over ground.
* **`course`**: The vessel's direction of travel in degrees.
* **`heading`**: The true direction the ship's bow is pointing in degrees.
* **`navigational_status`**: The current operational state of the vessel (e.g., "Under way using engine", "At anchor", "Moored").
* **`vessel_class`**: The class of the current vessel, either Class A (generally for commercial vessels) or Class B (generally for leisure vessels).

The following update every ~6 minutes for ships underway and at anchor/moored:

* **`ship_length`**: The total physical length of the vessel in metres.
* **`imo_number`**: The unique, permanent 7-digit identifier assigned to the hull.
* **`call_sign`**: The vessel's unique alphanumeric maritime radio call sign.
* **`vessel_type`**: The categorisation of the ship, such as "Cargo Ship", "Pleasure Craft", or "Search and Rescue".
* **`destination`**: The intended port or location the vessel is sailing towards. Note this is manually updated by crew so can vary in quality and accuracy. 
* **`eta`**: The projected arrival time at the destination, formatted as DD/MM HH:MM UTC. Note this is manually updated by crew so can vary in quality and accuracy. 



**Example of how this appears:**

```yaml
state:
  translated: "11.9"
  raw: "11.9"
  last_changed: "2026-04-23T15:06:23.721Z"
  last_updated: "2026-04-23T15:06:23.721Z"
attributes:
  friendly_name: GOLDEN CALYPSO
  ship_name: GOLDEN CALYPSO
  mmsi: "352006081"
  spotted_time: "2026-04-23 16:06:23"
  latitude: 51.00354
  longitude: 1.4393983333333333
  speed_knots: 11.9
  course: 227.8
  heading: 227
  navigational_status: Under way using engine
  vessel_class: Class A
  icon: mdi:ferry
  destination: GBFAW
  eta: 24/04 01:00 UTC
  ship_length: 156
  imo_number: "1037713"
  call_sign: "3E8544"
  vessel_type: Tanker
```

**Note:** When `Multi-ship Tracking` is enabled, entities are created for every ship that enters the bounding box. After the `Ship Entity Timeout` expires (default 30 minutes), ships will be removed from the map **but** they will remain in your Home Assistant entity list until the next Home Assistant restart. This is due to how the Home Assistant REST API works, in that you can only create and modify entities, but not delete them. 

---
## 🛠️ Config Specifics

* **`Data Source`**: Choose between `Open Waters` (free open-source online websocket, default) or `AIS-catcher` (local antenna via MQTT). (`AISStream.io` is retained in the list only so existing configs boot cleanly and alert users that AISStream.io has been sunset by its developers.)
* **`API Key`**: Your free personal token from [openwaters.io](https://openwaters.io/ais/token/). Not needed when using AIS-catcher.
* **`Bounding Box - Bottom-Left Longitude (West)`**: Left edge of the bounding box and the first number from bboxfinder co-ordinates.
* **`Bounding Box - Bottom-Left Latitude (South)`**: Bottom edge of the bounding box and the second number from bboxfinder co-ordinates.
* **`Bounding Box - Top-Right Longitude (East)`**: Right edge of the bounding box and the third number from bboxfinder co-ordinates.
* **`Bounding Box - Top-Right Latitude (North)`**: Top edge of the bounding box and the fourth number from bboxfinder co-ordinates.
* **`Enable Bounding Box for AIS-catcher`**: Only relevant for AIS-catcher users. When using AIS-catcher, all ships heard by your antenna are tracked. Turn this on if you want to restrict local tracking to your bounding box co-ordinates.
* **`Include Class B Vessels`**: Class B vessels (typically leisure craft) will be shown.
* **`Multi-Ship Tracking`**: Creates new entities for all ships that enter the bounding box in the format `sensor.ais_ship_{mmsi}`.
* **`MMSI Filter`**: Only shows ships with the MMSI(s) you specify. Separate each MMSI with a comma.
* **`Ship Entity Timeout (Minutes)`**: How long before ships are cleared from the map after receiving no updates.
* **`Clear Ship Entities on Startup`**: Clears all ship entities from the map when add-on starts.
* **`API Monitoring`**: Enable entity to monitor API connection and service health status.
* **`API Monitoring URL`**: URL to check for API uptime and connectivity. Defaults to `https://aisuptime.buttermilkgreen.fyi/api/v1/status?simple=true` (hidden in the configuration UI for normal installations).

---

## 📡 Using AIS-catcher

If you have an SDR dongle (such as an RTL-SDR) and an antenna, you can feed ships directly from **[AIS-catcher](https://github.com/jvde-github/AIS-catcher)** into this add-on instead of relying on a cloud stream.

### What needs to be in place:
1. **AIS-catcher running on your network** 
2. **Mosquitto broker:** You should have the official Mosquitto broker add-on installed and running in Home Assistant. The add-on automatically discovers your broker connection details.
3. **AIS-catcher outputting to MQTT:** Run AIS-catcher with MQTT output enabled using the `JSON_FULL` format. For example:
   ```bash
   /usr/local/bin/AIS-catcher -Q mqtt://<user>:<password>@<ha_ip>:1883 msgformat JSON_FULL topic ais/data
   ```
   *(The add-on automatically listens to `ais/#` and `aiscatcher/#`, so common topics like `ais/data` or `aiscatcher/json` work straight away).*

### Relevant Config:
* **Switch the Data Source:** Set **Data Source** to `AIS-catcher` in the add-on configuration and save.
* **API Key is ignored:** You can leave the API key blank (or leave your existing key as it is). It is not used in this mode.
* **Bounding box is disabled by default:** Because an antenna is naturally limited by line of sight to your local horizon, you do not need to draw a box. The add-on will track all vessels your aerial picks up. Existing co-ordinates left over from Open Waters mode will not block any ships.
* **Optional bounding box filtering:** If you live on a hill and your aerial can see 30 miles out, but you only want alerts for ships entering a specific port or estuary, turn on **Enable Bounding Box for AIS-catcher**. The add-on will then filter your local radio packets using your bounding box co-ordinates.
* **Everything else stays the same:** Multi-ship map cards, MMSI filtering, Class B inclusion/exclusion, entity timeouts, and startup clearing all work identically to the cloud mode.

### Why do I see "Unknown Ship Name"?
When listening to live radio transmissions with your own aerial, ships will often initially appear as `Unknown Ship Name`. This is completely normal:

* Ships broadcast their **location and speed** frequently (every few seconds), but these messages do not include the vessel's name.
* Ships only broadcast their **name and static data** once every **6 minutes**.
* When a vessel first comes within range of your aerial, the add-on plots its position straight away, but it has to wait for that 6-minute radio packet to arrive over the air before it can update with the real name.

**Tips:**
* **Automations:** If you have automations (like spoken announcements or notifications), add a condition so they only fire once the name is known:
  ```yaml
  condition:
    - condition: template
      value_template: "{{ trigger.to_state.state not in ['Unknown Ship Name', 'unavailable', 'unknown'] }}"
  ```
* **Use a Bounding Box:** If your aerial reaches several miles out, drawing a smaller bounding box over the water within your aerial's range and turning on **Enable Bounding Box for AIS-catcher** gives your antenna time to pick up the ship's name before it sails into your viewing zone.

---

## ⚠️ API Reliability

Please keep in mind that Open Waters is a **free, open-source, community-supported service**. 

* **Dropped Connections:** The server may occasionally drop the connection to your add-on if it gets too busy. The add-on will try to reconnect without you having to do anything. Look in the add-on logs if you suspect constant connectivity issues.
* **Ghost Ships:** You may sometimes see `Unknown Ship Name`. This usually happens because a smaller boat (like a yacht or fishing vessel) has not programmed its name into its radio transponder, or because the feed simply hasn't caught the broadcasted name yet. This is normal behaviour.
* **Outages:** Sometimes the add-on appears to be connected in the logs, but no ships are being reported. You can check Open Waters service status at [status.openwaters.io](https://status.openwaters.io/).

The add-on does show connectivity state via entity `sensor.ais_connection_status` and if in doubt, check the logs. 

By default, the add-on monitors the Open Waters health endpoint (`https://ais.openwaters.io/health`) and shows its reported status directly on the connection status entity. 

* **API Uptime Monitoring**: This is enabled by default. In Open Waters mode, the connection status entity reflects the status fetched from the Open Waters health endpoint, while the underlying WebSocket connection status is kept available under the `websocket_status` attribute. If disabled, the entity shows connectivity status relative to your WebSocket connection directly.
* **Anonymous Telemetry**: When API Uptime Monitoring is enabled, the add-on sends anonymous telemetry payload (including version, data source, configuration flags, a persistent random UUID, and the number of monitored vessels on your watchlist) to the status endpoint. This helps understanding of user deployment size and configuration choices. No private information, API keys, or GPS coordinates are ever transmitted. You can disable telemetry entirely by turning off API Uptime Monitoring in the configuration.

### Example telemetry payload:

```json
{
  "uuid": "7a892b11-d144-489e-8c38-e6c1dfa0134f",
  "version": "1.5.2",
  "data_source": "Open Waters",
  "filter_local_by_bounding_box": false,
  "enable_map_entities": false,
  "include_class_b": true,
  "clear_map_on_startup": false,
  "map_timeout_minutes": 30,
  "enable_api_monitoring": true,
  "watchlist_count": 2
}
```


---

## 📱 Creating an Alert Automation


The best approach for triggering an automation when new ships enter the bounding box is to use the **`mmsi`** attribute. Every ship has a unique MMSI number, so this is guaranteed to change with every single vessel.

Here is an example YAML automation that utilises the telemetry data. Replace the `notify.notify` action with your preferred notification service. 

```yaml
alias: Ship Alerts
description: Triggers a notification whenever a unique MMSI enters the tracking zone.
triggers:
  - entity_id:
      - sensor.last_passing_ship
    trigger: state
    attribute: mmsi # <--- Only fires when the unique MMSI changes
conditions:
  - condition: template
    value_template: "{{ trigger.to_state.state not in ['unavailable', 'unknown'] }}"
actions:
  - data:
      title: 🚢 Ship Spotted: {{ trigger.to_state.state }}
      message: >
        MMSI: {{ trigger.to_state.attributes.mmsi }}
        Speed: {{ trigger.to_state.attributes.speed_knots }} knots
        Status: {{ trigger.to_state.attributes.navigational_status }}
        Time: {{ trigger.to_state.attributes.spotted_time }}
    action: notify.notify 
mode: single
```

**Tip:** Do not set your automation to trigger when the ship's *name* changes. If two "Unknown Ship Name" vessels pass by in a row, the state doesn't change, and Home Assistant will ignore the second ship. 


---
## ⛵️ Vessel Type Mapping

The `vessel_type` attribute comes from the AIS feed as a number, which is mapped to the particular vessel. Below are the possible variations. Note that the `vessel_type` attribute in the entity is the **Vessel Type Name**, not the Vessel Type Number. Any automations need to be against the name. 

| Vessel Type Number | Vessel Type Name |
| :--- | :--- |
| 20-29 | Wing in ground (WIG) |
| 30 | Fishing |
| 31-32 | Towing |
| 33 | Dredging |
| 34 | Diving Ops |
| 35 | Military Ops |
| 36 | Sailing |
| 37 | Pleasure Craft |
| 40-49 | High-Speed Craft |
| 50 | Pilot Vessel |
| 51 | Search and Rescue |
| 52 | Tug |
| 53 | Port Tender |
| 54 | Anti-pollution Equipment |
| 55 | Law Enforcement |
| 60-69 | Passenger Ship |
| 70-79 | Cargo Ship |
| 80-89 | Tanker |
| 90-99 | Other |

---
## 🐛 Issues or feedback?

Please raise a Github issue.  
