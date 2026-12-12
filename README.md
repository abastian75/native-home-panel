# Set up a Home Panel without AI

Companion 0.7.17 · Elecrow Advanced 10.1-inch ESP32-P4 V1.2 / 1024×600 only.

The companion configures your tablet; firmware 0.9.13 adds square adaptive tiles alongside the existing thermostat and menus. You configure existing Home Assistant entities; the app does not discover or provision your lights, alarm or other equipment into Home Assistant for you.

## Release status

This is a development release of the Home Assistant companion. Install it through a HACS custom repository or manually. It is not part of the default HACS catalog. The repository tree contains the companion. Credential-free firmware 0.9.13, firmware source, and an illustrated 24-page PDF/offline HTML manual are available as assets of the separate [firmware development prerelease](https://github.com/abastian75/native-home-panel/releases/tag/firmware-v0.9.13). Erased-board startup, stock C6 compatibility, Wi-Fi onboarding, real web OTA and USB recovery on a spare panel still need a physical test. A later experimental firmware failed startup on the development tablet and was rolled back. Do not install held 0.9.9 or staged 0.9.10 firmware. The configured development tablet now boots 0.9.13 with rendering and HA synchronization confirmed; this is not a clean-board installation test.

Do not describe the complete clean-install product as validated yet. No new firmware is included in the companion ZIP.

### Firmware and illustrated manual

- [Read the 24-page manual (PDF)](https://github.com/abastian75/native-home-panel/releases/download/firmware-v0.9.13/Home-Panel-User-Guide.pdf)
- [Download the offline illustrated guide (PDF + HTML)](https://github.com/abastian75/native-home-panel/releases/download/firmware-v0.9.13/Home-Panel-User-Guide-0.9.13.zip)
- [Download the clean-install firmware package, source and checksums](https://github.com/abastian75/native-home-panel/releases/download/firmware-v0.9.13/Elecrow-Advanced10-P4-Clean-Install-0.9.13.zip)

Only Elecrow Advanced 10.1-inch P4 V1.2, 1024x600, 16 MB, engineering-sample P4 silicon 0.x/1.x (image maximum 1.99). The factory image is for initial USB installation; the OTA image is for later updates on the generic factory-mode firmware. The package updates P4 only and requires a compatible C6 ESP-Hosted SDIO radio. Read the manual and preserve the original firmware before flashing. No private, already-configured tablet image is distributed.


## 1. Install the companion

### HACS custom repository

1. Open HACS in Home Assistant, select the three-dot menu → Custom repositories.
2. Add `https://github.com/abastian75/native-home-panel` and select **Integration**.
3. Open **Native Home Panel** in HACS and download the release.
4. Restart HA. Add **Native Home Panel** in Settings → Devices & services, then open **Native Panel** in the sidebar. Existing installations should retain their integration and stored configuration.

[Open repository in HACS](https://my.home-assistant.io/redirect/hacs_repository/?owner=abastian75&repository=native-home-panel&category=integration)

### Manual installation

1. Back up Home Assistant and preserve any unpublished browser draft.
2. Extract the companion ZIP. Copy `custom_components/native_panel` into Home Assistant's configuration directory, inside `custom_components`. Preserve other integrations and the existing integration's stored data.
3. Restart Home Assistant. In Settings → Devices & services → Add integration, choose **Native Home Panel**. If already installed, keep the existing integration; do not delete and re-add it.
4. Open **Native Panel** in the HA sidebar. The page explains pairing when no tablet is connected.

## 2. Prepare a new tablet

1. Match the exact supported board revision. Keep the existing tablet's recovery images. A blank board needs its programming USB/UART0 connection; it cannot receive OTA yet.
2. Use the separate matching clean-install package and its START-HERE instructions. Use the **factory** image for the initial USB installation and an **OTA** image only for a later network update. Never use a private, already-configured device image for somebody else's tablet.
3. On the touchscreen, open Local Setup, join Wi-Fi and set the display name, brightness, volume and display timeout. These remain local device settings.
4. Enter HA's base address, for example `http://homeassistant.local:8123`, without a dashboard path. The panel and HA must be reachable on the same trusted network. HTTPS requires a trusted certificate.
5. In the companion, choose **Pair a touchscreen**. Enter the displayed, expiring pairing code on the tablet and pair. No HA account password needs to be entered into a firmware configuration file.
6. Choose **Refresh panels** and select the new touchscreen. Each tablet has its own configuration.

## 3. Build the layout

1. **Add room:** select an HA area or enter a custom room name. An HA area suggests its controls and systems. Uncheck unwanted items, review, then create the room in the draft. Selected systems are enabled/created and linked as part of that reviewed operation.
2. **Add controls:** from the room or a system group, search this HA room or all entities. Choose the entities and their systems. Adding confirms any proposed system links. Already assigned entities offer Edit assignment rather than being duplicated or silently moved.
3. **Custom systems:** choose Add system inside a room. Pick a discovered category or create a name such as Sprinklers or Aquarium. A category changes grouping, not the real capabilities of the entity.
4. **Edit a control:** select its row or three dots. Set its label, room and Show in systems memberships. A control can appear in several systems within one room; its label, state, order and schedules remain shared.
5. **Organize:** use each system's three dots to change its room-specific name/order. Use Room order to move rooms. The room's three dots offer rename/delete. Deleting a room offers moving its controls or removing only its panel assignments.
6. **Systems tab:** manage global categories and visibility in every room. Persistent tabs keep room-specific controls. Global Disable removes that system's placements throughout the panel after impact review. Re-enabling does not restore removed placements.
7. **Other settings:** configure Security, Alerts, Schedules, Layout, Theme and Photo screensaver. Preview is read-only and sends no device commands. Local Wi-Fi and screen settings remain on the touchscreen.
8. **Review & publish:** inspect the changes, then Publish to panel. Local drafts belong to this browser; publishing stores the configuration in HA for this tablet. Do not clear browser storage before publishing an important draft.

## Searching a large Home Assistant installation

The entity picker initially displays 60 matches. Search covers the full HA entity catalog; Show more reveals another 60 rows. Selected entities remain selected when a search hides them. System choices are computed once for each result batch, and search updates shortly after typing pauses. The existing 64 configured-control limit on the tablet is unchanged.

## Firmware compatibility

Normal room/system editing uses the existing tablet interface. Hiding All systems and using several systems for one entity require firmware advertising those features; older firmware blocks publishing those options with a clear message. The clean-install 0.9.13 development candidate advertises these features, but fresh-board physical validation remains pending. Do not bypass the firmware capability guard.

## Troubleshooting

- No tablet: check Wi-Fi and the HA base address, generate a fresh pairing code, then Refresh panels.
- Missing entity: add the device to HA first, choose All entities, search its entity ID and refresh. HA area assignments are suggestions, not requirements.
- Already assigned elsewhere: Edit assignment and explicitly move its room; the same entity is not duplicated into two rooms.
- Old draft warning: the published revision changed. Restore only after reviewing which layout should win; neither version is silently overwritten.
- Publish blocked: finish/cancel open setup, resolve the first displayed validation error, or use firmware-compatible options.
- Removing a panel control does not turn the actual device off. A separate schedule or automation may still control that device.

## Distribution work remaining

The folder layout supports packaging one HA integration. The repository includes maintainer and support metadata for custom-repository distribution. Default-catalog inclusion and branding submission are separate, unfinished steps. References: [HACS integration requirements](https://hacs.dev/docs/publish/integration/) and [general publication requirements](https://hacs.dev/docs/publish/start/), checked October 31, 2026.

The remaining product gates are a spare-board clean-install/recovery test, diagnosing the original experimental boot failure, complete hardware interaction testing of new firmware features, and a complete new-user acceptance run without developer intervention. No AI should be required for the configuration steps above after a supported, validated firmware is installed.

## Adaptive tiles and control order (0.7.16 / firmware 0.9.13)

Drag the six-dot handle in a room's system group, or focus the handle and use the keyboard's Up/Down arrow keys. Order is shared when the same entity belongs to multiple systems. Thermostats remain featured on the left; other controls follow the saved order to their right. One thermostat plus up to six controls fits a single page. With five or six neighbors, those controls are 136px squares. Regular pages keep the four-card baseline, then shrink to squares for five through ten controls; additional pages preserve the minimum touch sizes. Cover presets remain directly available.

The firmware compatibility check remains enforced. If an older tablet blocks additional systems, update it to supported firmware, then choose Refresh panels; the browser draft is retained. Review & publish is still explicit.

## Compact cover and Security controls (0.7.16 /0.9.13)

Narrow shade tiles show name, status and three dots. Tap the tile or dots to open full cover controls. Position shortcuts use Closed (0%),25%,50%,75% and Open (100%); Stop remains available when supported. Alarm sensor names and badges use explicit14px regular text, independent of the firmware default font. Layout → Show All systems removes the aggregate menu entry without deleting individual systems or controls.

## Default system, clock screensaver and night mode (0.7.17 / firmware 0.9.14)

Layout has a default system and a return delay (0-3600 seconds, 0 = only on wake). The tablet opens that system when it wakes and after the delay without a touch. It keeps the current room if that room has the system, otherwise it opens All rooms when shown. The Screensaver tab adds a clock screensaver and a red, dimmed night mode.

These need firmware 0.9.14 or later, which is not published yet. Tablets on 0.9.13 keep working and their saved layout; the editor blocks publishing only these new options.

## Sunset schedule triggers (0.7.16 /0.9.13)

In Schedules, each On/open and Off/close trigger can use Fixed time, At sunset, Before sunset or After sunset. Choose1–720minutes for before/after; for example, On45minutes before sunset and Off at23:00. The same choices are available when editing schedules on the touchscreen.

Sunset uses Home Assistant's configured latitude, longitude and elevation. Solar events run on the first minute tick at or after the calculated event plus offset. Weekdays/date ranges refer to the on trigger's base date; offsets may cross midnight. Off uses the first resolved occurrence after On. Existing fixed-time rules keep their previous overnight behavior. No sunset on a polar date means there is no corresponding solar edge; no missed events are replayed after downtime. Saving, assigning and enabling are configuration operations and do not immediately run the action.

Sunset triggers require firmware0.9.13 or later; older devices keep their saved layout and show an update warning. Existing fixed-time schedules and their assignments require no migration.
