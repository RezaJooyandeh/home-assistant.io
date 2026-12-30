---
title: Govee BLE Plug
description: Control the outlets of your Govee H5082 dual smart plug locally over Bluetooth.
ha_release: "2027.1"
ha_categories:
  - plugs_switches
ha_iot_class: Local Push
ha_config_flow: true
ha_codeowners:
  - "@RezaJooyandeh"
ha_domain: govee_ble_plug
ha_integration_type: device
ha_platforms:
  - switch
ha_quality_scale: bronze
ha_bluetooth: true
related:
  - docs: /integrations/bluetooth/
    title: Bluetooth
  - url: https://www.govee.com/
    title: Govee
---

The **Govee BLE Plug** {% term integration %} lets you control the two outlets of a [Govee](https://www.govee.com/) H5082 dual smart plug from Home Assistant.
It talks to the plug directly over Bluetooth, so it works without the Govee app or an internet connection.
For example, you can turn a lamp on at sunset and turn a fan off when you leave home.

## Supported devices

The following devices are known to be supported by the integration:

- Govee H5082 dual smart plug

The integration has been tested with firmware 1.00.12.

## Unsupported devices

The following devices are not supported by the integration:

- Other Govee smart plugs, such as the H5080, H5083, and H5086

## Prerequisites

1. Set up the [Bluetooth](/integrations/bluetooth/) integration with an adapter or a [Bluetooth proxy](/connectivity/bluetooth/#bluetooth-proxies) that can make active connections.
   An adapter that can only listen is not enough.
2. Plug in the H5082 within range of that adapter or proxy.

{% include integrations/config_flow.md %}

After you select the plug, Home Assistant asks you to press either button on the plug.
Press it within 60 seconds to pair.

{% configuration_basic %}
Device:
  description: "The plug to pair. Home Assistant lists the H5082 plugs it can hear that are not set up yet."
{% endconfiguration_basic %}

## Supported functionality

The **Govee BLE Plug** integration provides the following entities.

### Switches

- **Left outlet**
  - **Description**: Turns the left outlet of the plug on or off.
- **Right outlet**
  - **Description**: Turns the right outlet of the plug on or off.

## Govee BLE Plug automation examples

Use the outlets of your plug to switch lamps, fans, or other devices on a schedule or when something happens at home.
Create an automation in {% my automations title="**Settings** > **Automations & scenes**" %} using the following example.

{% include docs/paste_yaml_tip.md %}

### Automation: Turn off a fan when everyone leaves

Avoid leaving a fan running in an empty home.

- **Trigger**: Zone occupancy cleared
  - **Zone**: Home (`zone.home`)
- **Action**: Turn off switch
  - **Target**: Desk plug Right outlet (`switch.desk_plug_right_outlet`)

{% details "YAML example for turning off a fan when everyone leaves" %}

Replace `switch.desk_plug_right_outlet` with the entity ID of the outlet your fan is plugged into.

{% example %}
automation: |
  alias: "Turn off the fan when everyone leaves"
  triggers:
    - trigger: zone.occupancy_cleared
      options:
        zone: zone.home
  actions:
    - action: switch.turn_off
      target:
        entity_id: switch.desk_plug_right_outlet
{% endexample %}

{% enddetails %}

## Data updates

The plug broadcasts the state of its outlets over Bluetooth, and Home Assistant updates the switches as soon as it hears a broadcast.
After you switch an outlet, Home Assistant shows the new state right away and replaces it with the state the plug reports next.
When the plug is set up, Home Assistant also reads its firmware and hardware versions and shows them on the device page.

## Known limitations

- Only the H5082 is supported.
- The plug broadcasts the state of its outlets without encryption, so any Bluetooth device in range can see whether an outlet is on.
  Switching an outlet does require the pairing key.
- Some broadcasts don't include the state of the outlets. Until the plug sends one that does, the switches show an unknown state.
- After Home Assistant connects to switch an outlet, the plug can stop broadcasting for a few seconds.
- The plug returns the same pairing key every time you pair it, and there is no known way to reset it.
  Removing the plug from Home Assistant deletes the key from Home Assistant only.

## Troubleshooting

{% details "The plug is not discovered" %}

### Symptom: The plug doesn't show up under discovered devices

You plugged in the H5082, but Home Assistant doesn't offer to set it up.

#### Description

Home Assistant offers each plug once while it keeps hearing the plug.
If you dismissed or ignored the offer earlier, it doesn't appear again by itself.
Home Assistant also needs an adapter or proxy within range that can make active connections.

#### Resolution

1. Go to {% my integrations title="**Settings** > **Devices & services**" %} and select **Add integration**.
2. Search for and select **Govee BLE Plug**, then select your plug from the list.
3. If your plug is not in the list, move it closer to a Bluetooth adapter or proxy that can make active connections.

{% enddetails %}

{% details "No button press was detected in time" %}

### Symptom: "No button press was detected in time."

When you pair the plug, the form shows this message.

#### Description

The plug only hands out its pairing key after you press one of its buttons.
If you don't press a button within 60 seconds, pairing stops.

#### Resolution

1. Stand next to the plug.
2. Select **Submit** to try again.
3. When Home Assistant asks, press either button on the plug.

{% enddetails %}

{% details "The plug rejected its stored key" %}

### Symptom: "The plug rejected its stored key. Pair it again to continue."

When you switch an outlet, Home Assistant shows this message.

#### Description

The plug no longer accepts the key that Home Assistant stored when you paired it.

#### Resolution

1. Go to {% my integrations title="**Settings** > **Devices & services**" %}.
2. Home Assistant asks you to pair the plug again. Follow that prompt.
3. Select **Submit**, then press either button on the plug.

{% enddetails %}

{% details "The plug did not confirm the command" %}

### Symptom: "The plug did not confirm the command."

When you switch an outlet, Home Assistant shows this message.

#### Description

Home Assistant could not reach the plug, or the plug did not answer in time.

#### Resolution

1. Make sure the plug has power.
2. Move the plug closer to a Bluetooth adapter or proxy that can make active connections, or add a [Bluetooth proxy](/connectivity/bluetooth/#bluetooth-proxies) near it.
3. Try again.

{% enddetails %}

## Removing the integration

This integration follows standard integration removal.

{% include integrations/remove_device_service.md %}

The plug keeps its pairing key after you remove it, so you can pair it again later.
