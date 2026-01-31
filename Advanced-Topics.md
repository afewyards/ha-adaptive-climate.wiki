# Advanced Topics

This guide covers advanced configuration patterns, integration techniques, debugging strategies, and performance tuning for power users.

## Table of Contents

- [Custom Preset Modes](#custom-preset-modes)
- [Detection Features](#detection-features)
- [Integration with Other Systems](#integration-with-other-systems)
- [Debugging and Diagnostics](#debugging-and-diagnostics)
- [Performance Optimization](#performance-optimization)
- [Multiple Heating Systems](#multiple-heating-systems)
- [Complex Zone Setups](#complex-zone-setups)
- [Custom Automations](#custom-automations)
- [Advanced PID Tuning](#advanced-pid-tuning)

## Custom Preset Modes

Preset modes allow quick switching between predefined temperature setpoints (Away, Eco, Boost, Comfort, Home, Activity).

### Configuration

Preset temperatures are configured at the domain level (shared across all zones):

```yaml
adaptive_climate:
  # Define preset temperatures
  away_temp: 14      # Frost protection when away
  eco_temp: 18       # Energy saving mode
  boost_temp: 23     # Quick heating mode
  comfort_temp: 21   # Comfortable temperature
  home_temp: 20      # Normal home temperature
  activity_temp: 20  # Active occupancy temperature

  # Preset synchronization behavior
  preset_sync_mode: none  # "sync" or "none"

  # Special boost mode behavior
  boost_pid_off: false  # Disable PID in boost mode
```

### Preset Sync Mode

Controls how preset changes affect the target temperature:

**`none` (default)** - Preset changes do NOT modify the target temperature:
- Preset is stored but target temperature remains independent
- Users can manually adjust temperature while in a preset
- Switching presets updates the preset attribute but not the temperature

**`sync`** - Preset changes synchronize the target temperature:
- Setting a preset immediately updates target temperature to the preset value
- Users can still manually override, but switching presets resets to preset temperature
- Useful when presets should enforce specific temperatures

### Boost PID Off

The `boost_pid_off` parameter disables PID control when boost mode is active:

```yaml
adaptive_climate:
  boost_temp: 23
  boost_pid_off: true
```

**When enabled:**
- Heater runs at maximum power (100%) when in boost mode
- Ignores PID output calculations
- Useful for rapid heating when you need quick temperature recovery
- Respects `min_cycle_duration_pid_off` and `min_off_cycle_duration_pid_off` if configured

**When disabled (default):**
- PID control remains active in boost mode
- Smoother temperature control but slower heating

### Using Presets in Automations

```yaml
automation:
  - alias: "Away Mode at Sunset"
    trigger:
      - platform: sun
        event: sunset
    action:
      - service: climate.set_preset_mode
        target:
          entity_id: climate.living_room
        data:
          preset_mode: "away"

  - alias: "Boost Mode on Wake"
    trigger:
      - platform: time
        at: "06:30:00"
    action:
      - service: climate.set_preset_mode
        target:
          entity_id: all
        data:
          preset_mode: "boost"
      # Revert to comfort after 30 minutes
      - delay: "00:30:00"
      - service: climate.set_preset_mode
        target:
          entity_id: all
        data:
          preset_mode: "comfort"
```

## Detection Features

The adaptive climate includes multiple detection mechanisms to intelligently pause or adjust heating in response to environmental changes. All detection states are exposed via a unified `status` attribute for easy monitoring and automation.

### Unified Status Attribute

All detection mechanisms report through a consolidated `status` attribute on the climate entity:

```yaml
status:
  state: "paused"                           # Current operational state
  conditions: ["humidity_spike", "contact_open"]  # Active conditions
  resume_at: "2024-01-15T10:35:00+00:00"    # When pause ends (optional)
  setback_delta: -3.0                       # Temperature adjustment (optional)
  setback_end: "2024-01-15T07:00:00+00:00"  # When night setback ends (optional)
  # Debug-only fields (when debug: true):
  humidity_peak: 82.5                       # Peak humidity during spike
  open_sensors: ["binary_sensor.window"]    # Triggered contact sensors
```

**State values:**
- `idle` - HVAC off or no active heating/cooling
- `heating` - Actively heating
- `cooling` - Actively cooling
- `paused` - Heating paused by detection mechanism
- `preheating` - Predictive pre-heating active
- `settling` - Cycle settling phase

**Condition values:**
- `contact_open` - Physical contact sensor (window/door) open
- `humidity_spike` - Humidity-based steam detection active
- `open_window` - Algorithmic open window detection active
- `night_setback` - Night setback period active
- `learning_grace` - Learning grace period after transition

### Contact Sensor Detection

Physical window/door sensors that pause or adjust heating when open. See [Contact Sensors](Contact-Sensors) for full documentation.

**Quick example:**
```yaml
climate:
  - platform: adaptive_climate
    name: Living Room
    contact_sensors:
      - binary_sensor.window_living
      - binary_sensor.door_patio
    contact_delay: 300        # 5 minutes before action
    contact_action: pause     # "pause" or "frost_protection"
```

**Behavior:**
- Delay prevents brief openings from triggering action
- PAUSE action stops heating completely
- FROST_PROTECTION lowers to minimum temp (e.g., 5°C)
- Learning grace period available to avoid interrupting initial learning

### Humidity-Based Steam Detection

Detects shower steam via rapid humidity rise and pauses heating to prevent false temperature readings from condensation. See [Humidity Detection](Humidity-Detection) for full documentation.

**Quick example:**
```yaml
climate:
  - platform: adaptive_climate
    name: Bathroom
    humidity_sensor: sensor.bathroom_humidity
    humidity_spike_threshold: 15      # % rise to trigger
    humidity_absolute_max: 80         # % absolute threshold
    humidity_stabilization_delay: 300 # Wait after drop (seconds)
```

**State machine:**
- NORMAL → PAUSED (on spike detection)
- PAUSED → STABILIZING (humidity drops below threshold)
- STABILIZING → NORMAL (after stabilization delay)

**Key features:**
- PID integral decay during pause (~10%/min) prevents overcorrection
- Re-trigger prevention: lingering post-shower humidity won't re-trigger
- NEW shower detection: rapid spike during stabilizing returns to PAUSED
- 60-minute max pause protection against stuck sensors

### Algorithmic Open Window Detection

**Status:** Planned feature (tests written, implementation pending)

Detects open windows via rapid temperature drop without requiring physical sensors. Based on Danfoss Ally algorithm.

**Planned configuration:**
```yaml
# Domain-level defaults
adaptive_climate:
  open_window_detection:
    temp_drop: 2.0              # °C drop to trigger
    detection_window: 300       # seconds (5 min)
    pause_duration: 900         # seconds (15 min)
    cooldown: 600               # seconds between detections
    action: pause               # "pause" or "notify"

# Entity-level override
climate:
  - platform: adaptive_climate
    name: Bedroom
    open_window_detection: true  # or false to disable
```

**Detection algorithm:**
- Ring buffer tracks temperature over detection window
- Triggers when `oldest_temp - current_temp >= temp_drop`
- Auto-resumes after pause duration expires
- Cooldown prevents immediate re-detection
- Suppression during setpoint changes and night setback transitions

**Precedence:** Contact sensors > entity config > domain config > defaults

### Comparing Detection Methods

| Feature | Contact Sensors | Humidity Detection | Open Window Detection |
|---------|----------------|-------------------|----------------------|
| **Requires sensor** | Yes (binary_sensor) | Yes (humidity %) | No (uses temp sensor) |
| **Detects** | Physical open/close | Shower steam | Rapid temp drop |
| **Configuration** | Entity or domain | Entity-level only | Entity or domain |
| **Action types** | Pause or frost protection | Always pause | Pause or notify (planned) |
| **Delay/grace** | Configurable delay | Built-in stabilization | Cooldown period |
| **False positives** | Very low (physical) | Low (tunable thresholds) | Medium (requires tuning) |
| **Best for** | Intentional ventilation | Bathrooms with showers | Zones without sensors |

### Detection Priority

When multiple detection mechanisms are active, all conditions are reported in `status.conditions`. The thermostat is paused if ANY of the following apply:
1. Contact sensor with PAUSE action triggered
2. Humidity detection in PAUSED or STABILIZING state
3. Algorithmic open window detection active (when implemented)

Night setback is NOT a pause - it adjusts the setpoint instead.

### Automations with Detection Status

**React to any pause condition:**
```yaml
automation:
  - alias: "Alert on heating paused"
    trigger:
      - platform: state
        entity_id: climate.living_room
        attribute: status
    condition:
      - "{{ trigger.to_state.attributes.status.state == 'paused' }}"
    action:
      - service: notify.mobile_app
        data:
          message: >
            Heating paused in {{ trigger.to_state.name }}.
            Conditions: {{ trigger.to_state.attributes.status.conditions | join(', ') }}
```

**Track resume time:**
```yaml
automation:
  - alias: "Notify when heating resumes"
    trigger:
      - platform: template
        value_template: >
          {% set status = state_attr('climate.bathroom', 'status') %}
          {{ status.state == 'paused' and status.resume_at is defined }}
    action:
      - service: notify.mobile_app
        data:
          message: >
            Heating will resume at {{
              as_timestamp(state_attr('climate.bathroom', 'status').resume_at)
              | timestamp_custom('%H:%M')
            }}
```

**Differentiate detection types:**
```yaml
automation:
  - alias: "Contact sensor vs humidity detection"
    trigger:
      - platform: template
        value_template: >
          {{ 'contact_open' in state_attr('climate.bathroom', 'status').conditions }}
        id: contact
      - platform: template
        value_template: >
          {{ 'humidity_spike' in state_attr('climate.bathroom', 'status').conditions }}
        id: humidity
    action:
      - choose:
          - conditions: "{{ trigger.id == 'contact' }}"
            sequence:
              - service: notify.mobile_app
                data:
                  message: "Window or door opened in bathroom"
          - conditions: "{{ trigger.id == 'humidity' }}"
            sequence:
              - service: notify.mobile_app
                data:
                  message: "Shower detected in bathroom"
```

## Integration with Other Systems

### Node-RED Integration

Example Node-RED flow for advanced thermostat control:

```json
[
  {
    "id": "demand_monitor",
    "type": "server-state-changed",
    "name": "Monitor Zone Demand",
    "server": "home_assistant",
    "entityidfilter": "switch.*_demand",
    "outputs": 2,
    "output_only_on_state_change": true
  },
  {
    "id": "aggregate_demand",
    "type": "function",
    "name": "Aggregate Demand",
    "func": "const demands = global.get('zone_demands') || {};\ndemands[msg.entity_id] = msg.payload === 'on';\nglobal.set('zone_demands', demands);\n\nconst totalDemanding = Object.values(demands).filter(d => d).length;\nmsg.payload = { demanding_zones: totalDemanding };\nreturn msg;"
  }
]
```

### Home Assistant Scripts

Advanced heating control script:

```yaml
script:
  smart_heating_control:
    alias: "Smart Heating Control"
    sequence:
      # Check outdoor temperature
      - condition: numeric_state
        entity_id: sensor.outdoor_temp
        below: 15

      # Enable heating in occupied zones only
      - service: climate.set_hvac_mode
        target:
          entity_id: >
            {{ expand('group.occupied_zones')
               | selectattr('state', 'eq', 'off')
               | map(attribute='entity_id')
               | list }}
        data:
          hvac_mode: heat

      # Apply adaptive PID to all zones
      - service: adaptive_climate.apply_adaptive_pid
        target:
          entity_id: all

      # Run health check
      - service: adaptive_climate.health_check
```

### AppDaemon Integration

Monitor actuator wear and send notifications:

```python
import appdaemon.plugins.hass.hassapi as hass

class ActuatorWearMonitor(hass.Hass):
    def initialize(self):
        # Listen for wear sensor updates
        self.listen_state(
            self.check_wear,
            "sensor",
            attribute="maintenance_status"
        )

    def check_wear(self, entity, attribute, old, new, kwargs):
        if new == "maintenance_due":
            wear_pct = self.get_state(entity)
            zone = self.get_state(entity, attribute="zone_name")
            actuator_type = self.get_state(entity, attribute="actuator_type")

            self.call_service(
                "notify/mobile_app",
                title="Actuator Maintenance Required",
                message=f"{zone} {actuator_type} at {wear_pct}% wear"
            )
```

### RESTful API Access

Query thermostat state via Home Assistant REST API:

```bash
# Get current PID parameters
curl -X GET \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  http://homeassistant.local:8123/api/states/climate.living_room

# Apply adaptive PID
curl -X POST \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"entity_id": "climate.living_room"}' \
  http://homeassistant.local:8123/api/services/adaptive_climate/apply_adaptive_pid

# Get PID recommendations
curl -X POST \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  http://homeassistant.local:8123/api/services/adaptive_climate/pid_recommendations
```

## Debugging and Diagnostics

### Debug Mode

Enable detailed PID attributes on climate entities:

```yaml
adaptive_climate:
  debug: true
```

**Additional attributes exposed:**
- `pid_p` - Proportional term output
- `pid_i` - Integral term output
- `pid_d` - Derivative term output
- `pid_e` - External (Ke outdoor compensation) term output
- `pid_output` - Total PID output before clamping
- `pwm_output` - PWM duty cycle percentage
- `error` - Current temperature error (setpoint - current)
- `derivative_raw` - Raw derivative before filtering
- `derivative_filtered` - Filtered derivative term
- `integral_clamped` - Whether integral is at limits

### Inspecting Entity State

Use Developer Tools → States to inspect climate entity attributes:

```yaml
climate.living_room:
  state: heat
  temperature: 20.5
  current_temperature: 19.8

  # Core PID parameters
  kp: 45.2
  ki: 0.85
  kd: 2.1
  ke: 0.42
  ke_wind: 0.018

  # Adaptive learning metrics
  overshoot: 0.15
  settling_time: 42
  oscillations: 0
  cycle_time: 18.5

  # Ke-first learning status
  ke_first_enabled: true
  ke_first_convergence_progress: 87
  ke_first_converged: false
  ke_first_cycles_needed: 2

  # Cycle tracking
  heater_cycle_count: 156
  cooler_cycle_count: 0
  current_cycle_phase: settling

  # Health status
  health_status: healthy
  last_learning_run: "2026-01-15T08:30:00"
```

### Viewing PID Values in Real-Time

Create a custom Lovelace card to monitor PID behavior:

```yaml
type: entities
title: Living Room PID Debug
entities:
  - entity: climate.living_room
    name: Thermostat
  - type: attribute
    entity: climate.living_room
    attribute: kp
    name: "Kp (Proportional)"
  - type: attribute
    entity: climate.living_room
    attribute: ki
    name: "Ki (Integral)"
  - type: attribute
    entity: climate.living_room
    attribute: kd
    name: "Kd (Derivative)"
  - type: attribute
    entity: climate.living_room
    attribute: ke
    name: "Ke (Outdoor)"
  - type: attribute
    entity: climate.living_room
    attribute: pid_output
    name: "PID Output"
  - type: attribute
    entity: climate.living_room
    attribute: error
    name: "Temperature Error"
  - entity: sensor.living_room_duty_cycle
  - entity: sensor.living_room_overshoot
  - entity: sensor.living_room_settling_time
```

### Service Call Testing

Test services from Developer Tools → Services:

```yaml
# Get PID recommendations for all zones
service: adaptive_climate.pid_recommendations

# Check health status
service: adaptive_climate.health_check

# Force physics-based reset for a zone
service: adaptive_climate.reset_pid_to_physics
target:
  entity_id: climate.living_room

# Get energy statistics
service: adaptive_climate.energy_stats
```

### Log Analysis

Enable detailed logging in `configuration.yaml`:

```yaml
logger:
  default: warning
  logs:
    custom_components.adaptive_climate: debug
    custom_components.adaptive_climate.pid_controller: debug
    custom_components.adaptive_climate.adaptive.learning: info
    custom_components.adaptive_climate.managers.cycle_tracker: debug
```

**Key log messages to watch for:**
- PID calculation outputs
- Cycle phase transitions (IDLE → HEATING → SETTLING)
- Adaptive learning recommendations
- Ke-first convergence progress
- Interruption classifications
- Health warnings

### Common Diagnostic Scenarios

**Slow convergence:**
```
1. Check ke_first_convergence_progress attribute
2. Ensure outdoor temperature varies by >5°C
3. Verify outdoor_sensor is providing valid readings
4. Check for frequent cycle interruptions in logs
```

**Unexpected oscillations:**
```
1. Check if PWM mode is active (oscillations are expected)
2. Verify oscillations attribute is >3 (triggers Kd increase)
3. Review derivative_filtered vs derivative_raw in debug mode
4. Check for contact sensor interruptions
```

**Integral wind-up:**
```
1. Check integral_clamped attribute (should be false most of the time)
2. Verify out_clamp_low and out_clamp_high are set correctly
3. Review pid_i value (should not be stuck at max)
4. Check Ke value (high Ke reduces integral headroom)
```

## Performance Optimization

### Control Interval Tuning

The control interval determines how often the PID loop runs:

```yaml
climate:
  - platform: adaptive_climate
    name: Living Room
    control_interval: 60  # seconds (default: auto-derived)
    sampling_period: "00:01:00"  # PID calculation frequency
```

**Recommendations:**
- **Floor heating:** 120-300s (slow thermal response)
- **Radiators:** 60-120s (moderate response)
- **Forced air:** 30-60s (fast response)
- **Valves:** 30-60s (requires frequent updates)

**Trade-offs:**
- Shorter intervals: More responsive, higher CPU usage
- Longer intervals: Lower overhead, slower corrections

### Sampling Period Optimization

Controls how often PID calculations occur:

```yaml
climate:
  - platform: adaptive_climate
    sampling_period: "00:00:00"  # Calculate on every sensor update (default)
    # OR
    sampling_period: "00:05:00"  # Calculate every 5 minutes
```

**When to use fixed sampling:**
- Noisy temperature sensors (reduce calculation frequency)
- Very slow heating systems (avoid over-correction)
- High-frequency sensor updates causing excessive calculations

**When to use sensor-triggered (00:00:00):**
- Fast-response systems requiring immediate correction
- Accurate sensors with clean readings
- Valve control systems

### PWM Period Tuning

PWM period affects actuator wear and temperature stability:

```yaml
climate:
  - platform: adaptive_climate
    pwm: "00:15:00"  # 15 minutes for floor heating
    min_cycle_duration: "00:03:00"  # Minimum on-time
```

**Guidelines:**
- **Longer periods:** Fewer actuator cycles, more temperature ripple
- **Shorter periods:** Smoother temperature, higher wear
- **Minimum on-time:** Prevents rapid cycling, protects actuators

**Optimal values by heating type:**
- Floor hydronic: 15-20 min
- Radiators: 10-15 min
- Convectors: 5-10 min
- Forced air: 3-5 min

### Memory and CPU Optimization

For systems with many zones:

```yaml
adaptive_climate:
  learning_window_days: 5  # Reduce from default 7 to limit memory

climate:
  - platform: adaptive_climate
    # Increase sampling period to reduce calculations
    sampling_period: "00:02:00"

    # Increase control interval
    control_interval: 120
```

## Multiple Heating Systems

### Separate Heaters per Zone

Control multiple heaters independently:

```yaml
climate:
  - platform: adaptive_climate
    name: Living Room
    heater:
      - switch.floor_heating_living
      - switch.radiator_living
    target_sensor: sensor.temp_living
```

**Behavior:**
- All heaters switch together (same PID output)
- Useful for redundant heating or mixed systems
- Central controller aggregates demand from all zones

### Valve Configuration

Direct valve control (0-100%) instead of PWM on/off:

```yaml
climate:
  - platform: adaptive_climate
    name: Zone Valve
    demand_switch: switch.zone_valve
    pwm: 0  # Direct valve positioning
    target_sensor: sensor.temp_zone
```

**Key differences:**
- No PWM cycling (continuous valve positioning)
- PID output directly sets valve position
- Faster response, no actuator wear from cycling
- Requires smart valves supporting percentage control

### Mixed Heating and Cooling

Configure both heating and cooling actuators:

```yaml
climate:
  - platform: adaptive_climate
    name: Multi-Mode Zone
    heater: switch.heating
    cooler: switch.cooling
    target_sensor: sensor.temp_zone
    hot_tolerance: 0.5
    cold_tolerance: 0.5
```

**Behavior:**
- HEAT mode: Only heater active
- COOL mode: Only cooler active
- AUTO mode: Not supported (use separate automations)
- Separate cycle counts and wear tracking

### Demand Switch vs Heater/Cooler

The `demand_switch` parameter is for systems where a single actuator operates in both modes:

```yaml
climate:
  - platform: adaptive_climate
    name: Fan Coil Unit
    demand_switch: switch.fcunit_valve  # Active in both HEAT and COOL
    target_sensor: sensor.temp_fcunit
```

**Use cases:**
- Fan coil units with shared valve
- Zone valves on central hydronic loops
- Systems where mode is determined by central source, not zone valve

## Complex Zone Setups

### Multiple Linked Zones

Create thermal coupling between zones:

```yaml
climate:
  - platform: adaptive_climate
    name: Kitchen
    linked_zones:
      - climate.living_room
      - climate.dining_room
      - climate.hallway
    link_delay_minutes: 20

  - platform: adaptive_climate
    name: Living Room
    linked_zones:
      - climate.kitchen
      - climate.dining_room
    link_delay_minutes: 20
```

**How it works:**
1. Kitchen starts heating
2. Linked zones (living room, dining, hallway) delay their heating by 20 minutes
3. Prevents redundant heating of thermally connected spaces
4. Each zone can define its own linked neighbors

**Best practices:**
- Link zones with open floor plans or connecting doorways
- Set delay based on thermal transfer time (usually 15-30 min)
- Don't create circular dependencies without delays

### Mixed Heating Types

Different heating systems in different zones:

```yaml
climate:
  - platform: adaptive_climate
    name: Ground Floor
    heating_type: floor_hydronic
    area_m2: 35
    pwm: "00:15:00"

  - platform: adaptive_climate
    name: First Floor
    heating_type: radiator
    area_m2: 28
    pwm: "00:10:00"

  - platform: adaptive_climate
    name: Sunroom
    heating_type: forced_air
    area_m2: 12
    pwm: "00:03:00"
```

**Physics-based initialization adjusts for each type:**
- Floor hydronic: Conservative PID, long PWM
- Radiators: Moderate PID, medium PWM
- Forced air: Aggressive PID, short PWM

### Zone Priority with Central Controller

Ensure critical zones are always satisfied:

```yaml
automation:
  - alias: "Priority Zone Control"
    trigger:
      - platform: state
        entity_id: switch.bedroom_demand
        to: "on"
    action:
      # Ensure main heater is on for priority zone
      - service: switch.turn_on
        target:
          entity_id: switch.boiler

      # Delay non-priority zones
      - service: climate.set_hvac_mode
        target:
          entity_id:
            - climate.office
            - climate.guest_room
        data:
          hvac_mode: "off"

      # Re-enable after priority zone satisfied
      - wait_for_trigger:
          - platform: state
            entity_id: switch.bedroom_demand
            to: "off"
            for: "00:10:00"
      - service: climate.set_hvac_mode
        target:
          entity_id:
            - climate.office
            - climate.guest_room
        data:
          hvac_mode: heat
```

## Custom Automations

### Using Demand Switches

Zone demand switches indicate when a zone needs heating:

```yaml
automation:
  - alias: "High Demand Alert"
    trigger:
      - platform: state
        entity_id:
          - switch.living_room_demand
          - switch.bedroom_demand
          - switch.kitchen_demand
        to: "on"
    condition:
      # All zones demanding
      - condition: state
        entity_id: switch.living_room_demand
        state: "on"
      - condition: state
        entity_id: switch.bedroom_demand
        state: "on"
      - condition: state
        entity_id: switch.kitchen_demand
        state: "on"
    action:
      - service: notify.mobile_app
        data:
          message: "All zones demanding heat - check system capacity"
```

### Actuator Wear Monitoring

Create maintenance reminders:

```yaml
automation:
  - alias: "Actuator Maintenance Alert"
    trigger:
      - platform: event
        event_type: adaptive_climate_actuator_maintenance_alert
    condition:
      - condition: template
        value_template: "{{ trigger.event.data.maintenance_status == 'maintenance_due' }}"
    action:
      - service: persistent_notification.create
        data:
          title: "Actuator Maintenance Required"
          message: >
            {{ trigger.event.data.zone_name }} {{ trigger.event.data.actuator_type }}
            has reached {{ trigger.event.data.wear_percentage }}% wear.

            Total cycles: {{ trigger.event.data.total_cycles }} / {{ trigger.event.data.rated_cycles }}

            Schedule maintenance soon to prevent failure.
          notification_id: "actuator_wear_{{ trigger.event.data.climate_entity_id }}"

      - service: calendar.create_event
        target:
          entity_id: calendar.maintenance
        data:
          summary: "Replace {{ trigger.event.data.zone_name }} {{ trigger.event.data.actuator_type }}"
          start_date_time: "{{ now() + timedelta(days=7) }}"
          end_date_time: "{{ now() + timedelta(days=7, hours=1) }}"
```

### Health Warning Responses

React to health check warnings:

```yaml
automation:
  - alias: "Respond to Health Warnings"
    trigger:
      - platform: state
        entity_id: climate.living_room
        attribute: health_status
    condition:
      - condition: template
        value_template: "{{ trigger.to_state.attributes.health_status in ['warning', 'critical'] }}"
    action:
      - choose:
          # Critical cycle time
          - conditions:
              - condition: template
                value_template: "{{ 'cycle_time_critical' in trigger.to_state.attributes.health_warnings }}"
            sequence:
              - service: adaptive_climate.reset_pid_to_physics
                target:
                  entity_id: "{{ trigger.entity_id }}"
              - service: notify.mobile_app
                data:
                  message: "{{ trigger.to_state.name }} cycling too fast - PID reset to physics defaults"

          # High power consumption
          - conditions:
              - condition: template
                value_template: "{{ 'power_high' in trigger.to_state.attributes.health_warnings }}"
            sequence:
              - service: notify.mobile_app
                data:
                  message: "{{ trigger.to_state.name }} consuming high power - check insulation"
```

### Dynamic Setpoint Adjustments

Adjust temperatures based on occupancy or energy prices:

```yaml
automation:
  - alias: "Dynamic Setpoint Based on Energy Price"
    trigger:
      - platform: state
        entity_id: sensor.energy_price
    action:
      - service: climate.set_temperature
        target:
          entity_id: all
        data:
          temperature: >
            {% if states('sensor.energy_price') | float < 0.10 %}
              21  # Cheap energy - comfortable
            {% elif states('sensor.energy_price') | float < 0.20 %}
              20  # Normal price - moderate
            {% else %}
              18  # Expensive - eco mode
            {% endif %}
```

## Advanced PID Tuning

While adaptive learning handles tuning automatically, manual adjustments may be needed in edge cases.

### When to Manually Tune

Manual tuning is rarely necessary, but consider it when:
- Adaptive learning hasn't converged after 20+ cycles
- Unusual zone characteristics (very high ceilings, extreme window area)
- Non-standard heating systems not covered by heating types
- Testing custom control strategies

### Understanding PID Parameters

**Kp (Proportional)** - Immediate response to error:
- Higher Kp: Faster response, more overshoot
- Lower Kp: Slower response, less overshoot
- Typical range: 10-100 for thermostats

**Ki (Integral)** - Eliminates steady-state error:
- Higher Ki: Faster elimination of error, risk of wind-up
- Lower Ki: Slower convergence, less overshoot
- Typical range: 0.01-2.0 for thermostats (v0.7.0+ uses hourly units)

**Kd (Derivative)** - Dampens oscillations:
- Higher Kd: More damping, smoother control
- Lower Kd: Faster response, more oscillation
- Typical range: 0-3.3 (clamped in v0.7.1)

**Ke (Outdoor compensation)** - Reduces integral workload:
- Higher Ke: More outdoor influence, less integral needed
- Lower Ke: More reliance on integral term
- Typical range: 0-2.0 (restored in v0.7.1)

### PID Gains Manager

All PID gain changes are centralized through the PID Gains Manager, which automatically tracks every change with timestamp, reason, and optional metrics.

**Automatic history recording:**
- Every gain change creates a snapshot in `pid_history` attribute
- Tracks who made the change (system, user, or learning algorithm)
- Includes the reason for the change (physics init, adaptive learning, service call, etc.)
- Optional metrics can be attached (e.g., undershoot, overshoot values that triggered the change)

**History visibility:**
The `pid_history` attribute is visible in the climate entity's state attributes:

```yaml
climate.living_room:
  pid_history:
    heating:
      - timestamp: "2024-01-15T10:30:00+00:00"
        kp: 45.2
        ki: 0.85
        kd: 2.1
        ke: 0.42
        reason: physics_init
        actor: system
      - timestamp: "2024-01-15T14:22:00+00:00"
        kp: 40.7
        ki: 0.85
        kd: 2.3
        reason: auto_apply
        actor: learning
        metrics:
          overshoot: 0.35
          settling_time: 45
```

**Change reasons:**
- `physics_init` - Initial calculation from thermal physics
- `physics_reset` - Manual reset to physics baseline
- `adaptive_apply` - Manual application of learned gains
- `auto_apply` - Automatic application by validation manager
- `rollback` - Rollback to previous gains
- `ke_physics` - Ke enabled via physics calculation
- `ke_learning` - Ke adjusted by learning algorithm
- `undershoot_boost` - Ki increased to address undershoot
- `chronic_approach_boost` - Ki increased for persistent failure to reach setpoint
- `service_call` - Manual change via service
- `restore` - State restoration from saved data
- `history_restore` - Restoration from specific history entry

**Using history for diagnostics:**
Track when and why PID parameters changed to diagnose issues or understand system evolution. History is persisted across restarts.

### Setpoint Feedforward (Boost)

The thermostat includes intelligent setpoint feedforward to compensate for the sluggish response inherent in P-on-Measurement (P-on-M) PID control.

**Why it's needed:**
- P-on-M eliminates setpoint kick (prevents overshoot when you change temperature)
- But it also makes the system slow to respond to setpoint changes
- Setpoint boost pre-loads the integral term to accelerate response

**Configuration:**

```yaml
climate:
  - platform: adaptive_climate
    name: Living Room
    setpoint_boost: true           # Enable (default: true)
    setpoint_boost_factor: 25.0    # Override default (optional)
    setpoint_debounce: 5           # Debounce window in seconds
```

**Behavior:**
- **Increase setpoint:** Adds integral boost proportional to the change
  - `boost = delta * boost_factor`
  - Capped at 50% of current integral or 15.0, whichever is larger
  - Prevents excessive boost that could cause overshoot

- **Decrease setpoint:** Decays the integral proportionally
  - `integral *= decay_factor`
  - Prevents overshoot when lowering temperature
  - Decay factor scales with heating system thermal mass

**Debouncing:**
Rapid setpoint changes (e.g., multiple clicks) are debounced over a 5-second window:
- All changes within the window are accumulated into a single delta
- Single boost/decay applied after the window expires
- Prevents excessive integral manipulation from UI noise

**Heating type factors:**

| Type | Boost Factor | Decay Rate |
|------|--------------|------------|
| floor_hydronic | 25.0 | 0.15 |
| radiator | 18.0 | 0.20 |
| convector | 12.0 | 0.25 |
| forced_air | 8.0 | 0.30 |

**Skip conditions:**
- Changes smaller than 0.3°C (noise threshold)
- During night setback (setpoint already managed by schedule)

### Chronic Approach Detection

Detects zones that persistently fail to reach setpoint across multiple consecutive cycles, indicating insufficient heating capacity or integral gain.

**Configuration:**

```yaml
adaptive_climate:
  chronic_approach_historic_scan: false  # Scan existing cycles on startup
```

**Pattern detection:**
The system considers it a chronic failure when:
- `rise_time = None` - Never reached setpoint during heating
- `undershoot >= threshold` - Significant temperature gap remains
- `cycle_duration >= min_duration` - Not a short transient cycle
- Consecutive across N cycles (not isolated events)

**Thresholds by heating type:**

| Type | Min Cycles | Undershoot | Min Duration | Ki Multiplier |
|------|------------|------------|--------------|---------------|
| floor_hydronic | 4 | 0.4°C | 60 min | 1.20 |
| radiator | 3 | 0.35°C | 30 min | 1.25 |
| convector | 3 | 0.30°C | 20 min | 1.30 |
| forced_air | 2 | 0.25°C | 10 min | 1.35 |

**Adjustment behavior:**
- Tracks consecutive failures, resets on any successful cycle
- When pattern detected, applies Ki boost (multiplier above)
- Respects cooldown period between adjustments:
  - Floor hydronic: 24 hours
  - Radiator: 12 hours
  - Convector: 6 hours
  - Forced air: 3 hours
- Cumulative multiplier capped at 2.0x to prevent runaway gain

**Historic scan:**
When `chronic_approach_historic_scan: true`, the detector analyzes all saved cycles on startup to detect patterns that may have developed while the system was offline. Set to `false` after initial scan to avoid re-scanning on every restart.

**Integration with learning:**
- Decreases convergence confidence when adjustment is made (similar to poor cycles)
- Records change to `pid_history` with reason `chronic_approach_boost`
- Persisted across restarts via learner serialization

### Manual Adjustment Services

While not exposed as direct parameters, you can manually set PID values via the developer tools or automations after letting physics-based init provide the starting point.

**Reset to physics baseline:**
```yaml
service: adaptive_climate.reset_pid_to_physics
target:
  entity_id: climate.living_room
```

**Apply adaptive recommendations:**
```yaml
service: adaptive_climate.apply_adaptive_pid
target:
  entity_id: climate.living_room
```

### Troubleshooting Specific Issues

**High overshoot (>1°C):**
- Let adaptive learning reduce Kp automatically (10-15% per cycle)
- Check if heating_type is correct
- Verify area_m2 is accurate

**Slow response (>60 min to reach setpoint):**
- Increase Kp via adaptive learning
- Check if outdoor temperature is very cold (Ke may need tuning)
- Verify heater is sized appropriately for zone

**Persistent oscillations:**
- Adaptive learning will increase Kd by 10-20%
- Check if PWM mode is active (oscillations are normal with on/off control)
- Verify derivative filter is enabled (default)

**Never reaches setpoint (chronic approach):**
- Chronic approach detector will automatically increase Ki after N consecutive failures
- Check if heater capacity is sufficient for the zone
- Verify insulation and heat loss characteristics
- Review `pid_history` to see if Ki boost was applied

**Sluggish response to setpoint changes:**
- Ensure `setpoint_boost: true` is enabled (default)
- Consider increasing `setpoint_boost_factor` for your heating type
- Check that debounce isn't delaying boost application excessively

### Monitoring Tuning Progress

Track adaptive learning effectiveness:

```yaml
type: history-graph
title: PID Tuning Progress
hours_to_show: 168  # 7 days
entities:
  - entity: climate.living_room
    attribute: kp
    name: Kp
  - entity: climate.living_room
    attribute: ki
    name: Ki
  - entity: climate.living_room
    attribute: kd
    name: Kd
  - entity: sensor.living_room_overshoot
  - entity: sensor.living_room_settling_time
  - entity: sensor.living_room_oscillations
```

**Monitor PID history:**
Create a custom card to view recent PID changes:

```yaml
type: markdown
content: |
  ## PID History
  {% for entry in state_attr('climate.living_room', 'pid_history').heating[-5:] %}
  **{{ entry.timestamp | as_timestamp | timestamp_custom('%Y-%m-%d %H:%M') }}** - {{ entry.reason }}
  - Kp: {{ entry.kp }}, Ki: {{ entry.ki }}, Kd: {{ entry.kd }}, Ke: {{ entry.ke }}
  - Actor: {{ entry.actor }}
  {% if entry.metrics %}
  - Metrics: {{ entry.metrics }}
  {% endif %}
  {% endfor %}
```

**Signs of successful tuning:**
- Kp, Ki, Kd values stabilize (small changes)
- Overshoot decreases below 0.2°C
- Settling time reduces to <60 min
- Oscillations stay at 0-1
- No chronic approach adjustments needed

**Signs of tuning issues:**
- Parameters continue changing significantly
- Overshoot increases or remains high
- Settling time increases
- Frequent chronic approach Ki boosts
- Health warnings appear

---

[← Back to Home](Home) | [Migration Guide →](Migration-Guide)
