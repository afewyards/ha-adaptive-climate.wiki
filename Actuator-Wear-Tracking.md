# Actuator Wear Tracking

Track actuator lifecycle and predict maintenance needs based on cycle counts.

## What's Tracked

- **On→off cycle counts** - Incremented each time heater/cooler transitions from on to off
- **Separate tracking** - Heater and cooler actuators tracked independently
- **Mode support** - Works in both PWM (on/off switching) and valve control modes

## Wear Sensors

When `heater_rated_cycles` or `cooler_rated_cycles` is configured, wear sensors are automatically created:

- `sensor.{zone}_heater_wear` - Heater wear percentage (0-100%)
- `sensor.{zone}_cooler_wear` - Cooler wear percentage (0-100%)
- **Hidden by default** (`entity_registry_visible_default: false`)
- **Icon changes** based on wear level:
  - `mdi:gauge-low` (0-50%)
  - `mdi:gauge` (50-80%)
  - `mdi:gauge-full` (80-100%)

## Sensor Attributes

Each wear sensor provides detailed lifecycle information:

| Attribute | Description |
|-----------|-------------|
| `total_cycles` | Current cycle count |
| `rated_cycles` | Expected lifetime cycles (from config) |
| `estimated_remaining` | Remaining cycles before end of life |
| `maintenance_status` | `ok`, `maintenance_soon` (≥80%), `maintenance_due` (≥90%), `no_rating` |
| `actuator_type` | `heater` or `cooler` |

## Climate Entity Attributes

Cycle counts are also exposed on the climate entity for easy access:

- `heater_cycle_count` - Total heater on→off cycles
- `cooler_cycle_count` - Total cooler on→off cycles

## Maintenance Events

Automatic maintenance alerts are fired as actuators approach end of life:

**Event:** `adaptive_climate_actuator_maintenance_alert`

**Thresholds:**
- **80% wear** - `maintenance_soon` status
- **90% wear** - `maintenance_due` status

**Event Data:**
```yaml
climate_entity_id: climate.living_room
zone_name: Living Room
actuator_type: heater
total_cycles: 80000
rated_cycles: 100000
wear_percentage: 80.0
maintenance_status: maintenance_soon
```

**Use in Automations:**
```yaml
automation:
  - alias: Actuator Maintenance Alert
    trigger:
      - platform: event
        event_type: adaptive_climate_actuator_maintenance_alert
    condition:
      - condition: template
        value_template: "{{ trigger.event.data.maintenance_status == 'maintenance_due' }}"
    action:
      - service: notify.mobile_app
        data:
          title: "Actuator Maintenance Required"
          message: >
            {{ trigger.event.data.zone_name }} {{ trigger.event.data.actuator_type }}
            has reached {{ trigger.event.data.wear_percentage }}% wear
            ({{ trigger.event.data.total_cycles }} of {{ trigger.event.data.rated_cycles }} cycles).
            Maintenance recommended.
```

## Typical Rated Cycles

Use these values as guidelines when configuring `heater_rated_cycles` and `cooler_rated_cycles`:

| Component Type | Typical Rated Cycles |
|----------------|---------------------|
| Contactors/relays | 100,000 cycles |
| Motorized valves | 50,000 cycles |
| Solid-state relays | 100,000+ cycles |

## State Persistence

- Cycle counts persist across Home Assistant restarts
- No data loss on reboot
- Stored in the climate entity's state attributes

---

[← Back to Home](Home) | [Sensors & Monitoring →](Sensors-&-Monitoring)
