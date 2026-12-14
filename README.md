# SONOFF TRV-ZBT Schedule Manager

A Home Assistant panel for viewing, creating and copying the weekly heating schedules stored on **SONOFF TRV-ZBT** and compatible models connected through **ZHA**.

> **Not for TRVZB!** This integration is not intended for, and has not been tested with, the older SONOFF **TRVZB** device.

## Scope and Design Philosophy

This integration is exclusively a schedule management tool. It allows users to view, create, edit and copy weekly heating schedules stored directly on supported SONOFF thermostats.

**It does not implement heating control or scheduling logic.** It does not act as an external scheduler, periodically send temperature setpoints, control valve operation or run heating automations.

All schedule execution and temperature regulation are handled autonomously by the thermostat's own firmware:

- The thermostat stores and executes its weekly schedules locally.
- The thermostat determines the target temperature according to the active schedule.
- Its internal control logic manages valve operation and temperature regulation.
- Home Assistant only interacts with the thermostat when a user accesses or modifies schedule data.

Once a schedule has been saved, its execution does not depend on Home Assistant being available. The integration deliberately focuses on schedule management rather than duplicating functionality already implemented by the thermostat.

## Requirements

- Home Assistant 2026.10.0 or newer, with the **ZHA** integration.
- The SONOFF custom ZHA quirk for your model (e.g. `TRV-ZBT.py`). The quirk provides the schedule entities and the private cluster (0xFC11) commands this panel uses. Standard ZHA clusters alone are **not** sufficient.
  - The quirk script is published by SONOFF ([TRV-ZBT_ZHA_Script.zip](https://resource-wangsu.helplook.net/docker_production/a4j0b0/article/D1bJk2PE/attachments/TRV-ZBT_ZHA_Script.zip)). A copy as supplied is included in this repository in the `quirks/` folder for convenience; if in doubt, use the official version from SONOFF.
  - When the quirk is added to ZHA upstream, it will no longer need to be installed separately; this README will be updated accordingly.

Devices are listed in the panel only if ZHA serves them and the quirk cluster is available. A valve without the quirk simply does not appear.

## Installation

### 1. Install the quirk

1. Copy `TRV-ZBT.py` (see [`quirks/`](quirks/)) to a folder such as `/config/custom_zha_quirks/`.
2. Enable it in `configuration.yaml`:

   ```yaml
   zha:
     custom_quirks_path: /config/custom_zha_quirks/
   ```

3. Restart Home Assistant and make sure the valve is (re)loaded by ZHA with the quirk applied.

### 2. Install the integration

**Via Home Assistant Marketplace (recommended)**

Find **SONOFF TRV Schedule Manager** in Marketplace and select **Download**. Restart Home Assistant if requested.

**Via HACS**

1. In HACS open the three-dot menu → **Custom repositories**.
2. Add `https://github.com/3jam3/sonoff-trv-schedule` with category **Integration**.
3. Find **SONOFF TRV Schedule Manager** in HACS, click **Download** and restart Home Assistant.

Or use this button:

[![Open your Home Assistant instance and open this repository in HACS.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=3jam3&repository=sonoff-trv-schedule&category=integration)

**Manually**

Copy `custom_components/sonoff_trv_schedule` to `/config/custom_components/` and restart Home Assistant.

## Configuration

To add the integration to your Home Assistant instance, use this button:

[![Open your Home Assistant instance and start setting up a new integration.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=sonoff_trv_schedule)

If the button does not work:

1. Go to **Settings → Devices & services**.
2. Select **Add integration**.
3. Search for **SONOFF TRV Schedule Manager**.
4. Follow the setup instructions.

A **TRV Schedule** entry appears in the sidebar after setup.

## Usage

Choose a valve, then either fetch an existing day to edit it or create a new schedule. Pick the destination days (and, when editing, the destination schedule and valve) and press **Send & apply**. Each day is written and then read back from the valve to confirm it.

## Important notes

- **Active schedule changes.** Selecting a schedule group to fetch or write activates that group on the valve, even if nothing is written. After using the panel the valve may be left on a different active schedule than before; switch it back in ZHA if needed.
- **No additional permission checks.** The integration does not check permissions of the logged-in user. Any logged-in Home Assistant user, **including accounts in the Read only group**, can open the panel and change schedules. The panel is not restricted to administrators.
- Start times use 30-minute steps, up to 12 periods per day, temperatures 5–30 °C in 0.5 °C steps.

## Troubleshooting

- *"No supported SONOFF TRV devices found."* – ZHA may still be starting, the quirk is not loaded for the valve, or the valve is not served by ZHA.
- *"Unable to load panel translations."* – the integration files are incomplete; reinstall.

## License

The integration code is released under the [MIT License](LICENSE). The SONOFF quirk script in `quirks/` is provided by SONOFF and remains subject to the terms of its author.
