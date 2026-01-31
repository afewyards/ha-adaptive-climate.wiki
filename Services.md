# Services

The Adaptive Climate integration provides both **entity services** (targeting specific thermostats) and **domain services** (system-wide operations) for controlling and monitoring your heating system.

## Configuration Requirements

Most services require `debug: true` in your domain configuration to be available:

```yaml
adaptive_climate:
  debug: true
  # ... other config
```

**Always Available Services:**
- Entity: `delete_pid_history`, `restore_pid_history`
- Domain: `set_vacation_mode`, `cost_report`, `weekly_report`

**Debug-Only Services:**
- Entity: `reset_pid_to_physics`, `apply_adaptive_pid`, `apply_adaptive_ke`, `clear_learning`, `rollback_pid`
- Domain: `run_learning`, `pid_recommendations`

**Automatic Scheduled Tasks:**
- Daily learning: Runs at 3:00 AM (calls learning analysis)
- Health checks: Run at 0:00, 6:00, 12:00, 18:00 (automated, no manual service)
- Weekly report: Runs Sundays at 9:00 AM

## Entity Services

Entity services target specific thermostat entities. Use the `target` parameter to specify which thermostat to control.

### Debug-Only Entity Services

The following services are only available when `debug: true` is set in your domain configuration.

### reset_pid_to_physics

Recalculates PID values from the zone's physical properties (`area_m2`, `ceiling_height`, `heating_type`) using empirical values calibrated for real-world HVAC systems. Also clears the integral term to avoid wind-up from previous tuning.

**When to use:**
- After changing room configuration or heating equipment
- When PID values have drifted too far from optimal
- As a "factory reset" when tuning has gone wrong
- Before starting a new round of adaptive learning

**Requirements:**
- `area_m2` must be configured for the zone
- `heating_type` must be specified

**YAML Example:**
```yaml
service: adaptive_climate.reset_pid_to_physics
target:
  entity_id: climate.living_room
```

**Automation Example:**
```yaml
automation:
  - alias: "Reset Living Room PID Monthly"
    trigger:
      - platform: time
        at: "03:00:00"
    condition:
      - condition: template
        value_template: "{{ now().day == 1 }}"  # First day of month
    action:
      - service: adaptive_climate.reset_pid_to_physics
        target:
          entity_id: climate.living_room
```

### apply_adaptive_pid

Calculates and applies PID values based on learned performance metrics (overshoot, undershoot, settling time, oscillations). Also clears the integral term to avoid wind-up from previous tuning.

**When to use:**
- After the system has collected at least 3 heating cycles
- When you want to apply learned optimizations manually
- After reviewing PID recommendations from `pid_recommendations` service

**Requirements:**
- Adaptive learning must be enabled for the zone
- At least 3 valid heating cycles must be recorded
- The zone must have an `AdaptiveLearner` instance

**YAML Example:**
```yaml
service: adaptive_climate.apply_adaptive_pid
target:
  entity_id: climate.living_room
```

**Automation Example - Apply After Learning:**
```yaml
automation:
  - alias: "Apply Adaptive PID After Learning"
    trigger:
      - platform: time
        at: "04:00:00"  # After daily learning runs at 03:00
    action:
      # First check if there are recommendations
      - service: adaptive_climate.pid_recommendations
        response_variable: pid_recs

      # Apply if recommendations exist and changes are significant
      - condition: template
        value_template: >
          {{ pid_recs.zones['living_room'].status == 'recommendation_available' and
             (pid_recs.zones['living_room'].changes_percent.kp | abs > 5 or
              pid_recs.zones['living_room'].changes_percent.ki | abs > 5) }}

      - service: adaptive_climate.apply_adaptive_pid
        target:
          entity_id: climate.living_room
```

### apply_adaptive_ke

Applies learned outdoor temperature compensation (Ke) adjustments based on observed correlations between outdoor temperature and heating demand.

**When to use:**
- After the system has collected sufficient outdoor temperature data
- When Ke learning has converged (PID must be stable first)
- To enable outdoor temperature compensation automatically

**Requirements:**
- Outdoor temperature sensor must be configured
- PID parameters must have converged (stable for several cycles)
- Ke learning must be enabled
- `debug: true` in domain configuration

**YAML Example:**
```yaml
service: adaptive_climate.apply_adaptive_ke
target:
  entity_id: climate.living_room
```

**Automation Example - Apply When Converged:**
```yaml
automation:
  - alias: "Apply Adaptive Ke When Ready"
    trigger:
      - platform: state
        entity_id: sensor.living_room_ke_converged
        to: "true"
    action:
      - service: adaptive_climate.apply_adaptive_ke
        target:
          entity_id: climate.living_room

      - service: notify.mobile_app
        data:
          title: "Heating Optimization"
          message: "Living room outdoor compensation enabled"
```

### clear_learning

Clears all adaptive learning data for the zone and resets PID to physics defaults. Use this to start fresh if learned values are not working well.

**What it clears:**
- All cycle history
- Ke observations
- PID gains (resets to physics-based defaults)
- Learning confidence

**When to use:**
- When learned values are causing poor performance
- After significant changes to room configuration or heating equipment
- To start fresh after troubleshooting issues

**Requirements:**
- `debug: true` in domain configuration

**YAML Example:**
```yaml
service: adaptive_climate.clear_learning
target:
  entity_id: climate.living_room
```

**Automation Example:**
```yaml
automation:
  - alias: "Clear Learning on Major Config Change"
    trigger:
      - platform: state
        entity_id: input_boolean.new_radiator_installed
        to: "on"
    action:
      - service: adaptive_climate.clear_learning
        target:
          entity_id: climate.living_room

      - service: notify.mobile_app
        data:
          title: "Learning Reset"
          message: "Living room learning data cleared - starting fresh"
```

### rollback_pid

Rolls back to the previous PID configuration, clears validation history, and exits validation mode. Use this if newly applied PID values are performing worse than the previous configuration.

**When to use:**
- After applying adaptive PID if performance is worse
- When new PID values cause instability
- To quickly revert to known-good settings

**Requirements:**
- PID history must exist (at least one previous configuration)
- `debug: true` in domain configuration

**YAML Example:**
```yaml
service: adaptive_climate.rollback_pid
target:
  entity_id: climate.living_room
```

**Automation Example - Auto Rollback:**
```yaml
automation:
  - alias: "Auto Rollback on Poor Performance"
    trigger:
      - platform: numeric_state
        entity_id: sensor.living_room_convergence_confidence
        below: 30
        for:
          hours: 6
    condition:
      - condition: template
        value_template: >
          {{ state_attr('climate.living_room', 'pid_history') | length > 0 }}
    action:
      - service: adaptive_climate.rollback_pid
        target:
          entity_id: climate.living_room

      - service: notify.mobile_app
        data:
          title: "PID Rollback"
          message: "Living room PID rolled back due to poor performance"
```

### Always Available Entity Services

The following services are always available regardless of debug mode.

### delete_pid_history

Delete specific entries from PID history for the zone. Useful for cleaning up incorrect or unwanted PID adjustments from history.

**Parameters:**
- `indices` (required): List of indices to delete (0-based, 0 = oldest entry)
- `mode` (optional): Which mode's history to modify - `heat` or `cool` (default: `heat`)

**YAML Example:**
```yaml
service: adaptive_climate.delete_pid_history
target:
  entity_id: climate.living_room
data:
  indices: [0, 1]  # Delete oldest two entries
  mode: heat
```

**Automation Example:**
```yaml
automation:
  - alias: "Clean Up Old PID History"
    trigger:
      - platform: time
        at: "03:00:00"
    condition:
      - condition: template
        value_template: >
          {{ state_attr('climate.living_room', 'pid_history') | length > 10 }}
    action:
      - service: adaptive_climate.delete_pid_history
        target:
          entity_id: climate.living_room
        data:
          indices: [0, 1, 2]  # Remove 3 oldest entries
```

### restore_pid_history

Restore PID gains from a specific history entry. Allows you to revert to any previous PID configuration from history.

**Parameters:**
- `index` (required): History index to restore from (0-based, 0 = oldest entry)
- `mode` (optional): Which mode's history to restore from - `heat` or `cool` (default: `heat`)

**YAML Example:**
```yaml
service: adaptive_climate.restore_pid_history
target:
  entity_id: climate.living_room
data:
  index: 2  # Restore third oldest entry
  mode: heat
```

**Automation Example:**
```yaml
automation:
  - alias: "Restore Best PID Configuration"
    trigger:
      - platform: state
        entity_id: input_button.restore_best_pid
    action:
      # Assuming you've identified index 3 as the best configuration
      - service: adaptive_climate.restore_pid_history
        target:
          entity_id: climate.living_room
        data:
          index: 3

      - service: notify.mobile_app
        data:
          title: "PID Restored"
          message: "Living room PID restored from history"
```

---

## Domain Services

Domain services operate system-wide without requiring entity targeting.

### Debug-Only Domain Services

The following services are only available when `debug: true` is set in your domain configuration.

Domain services operate on all zones system-wide without requiring entity targeting.

### run_learning

Triggers adaptive learning analysis for all zones. Analyzes heating cycles and calculates recommended PID adjustments based on observed performance metrics. Results are returned and also logged for review.

**When to use:**
- On-demand analysis of recent heating performance
- Before manually applying adaptive PID adjustments
- To check learning status across all zones

**Requirements:**
- `debug: true` in domain configuration

**Returns:**
- `zones_analyzed`: Number of zones processed
- `zones_with_recommendations`: Number of zones with PID recommendations
- `zones_skipped`: Number of zones skipped (learning disabled or insufficient data)
- `zone_results`: Detailed results for each zone

**YAML Example:**
```yaml
service: adaptive_climate.run_learning
```

**Automation Example - Weekly Learning Check:**
```yaml
automation:
  - alias: "Weekly Learning Check"
    trigger:
      - platform: time
        at: "10:00:00"
    condition:
      - condition: time
        weekday:
          - sun
    action:
      - service: adaptive_climate.run_learning
        response_variable: learning_results

      - service: notify.mobile_app
        data:
          title: "Weekly Learning Report"
          message: >
            Analyzed {{ learning_results.zones_analyzed }} zones.
            {{ learning_results.zones_with_recommendations }} have recommendations.
```

**Note:** Learning runs automatically at 3:00 AM daily. This service allows manual triggering for on-demand analysis.

### pid_recommendations

Returns current and recommended PID values for all zones based on physics and adaptive learning. This is a read-only service - it does not apply any changes.

**When to use:**
- To preview what `apply_adaptive_pid` would do before applying
- To monitor learning progress across all zones
- To build dashboards showing current vs recommended PID values

**Requirements:**
- `debug: true` in domain configuration

**Returns:**
- `zones`: Dictionary of zone PID data
  - `status`: `recommendation_available`, `insufficient_data`, `learning_disabled`, or `entity_not_found`
  - `cycle_count`: Number of cycles recorded
  - `current_pid`: Current Kp, Ki, Kd values
  - `recommended_pid`: Recommended Kp, Ki, Kd values (if available)
  - `changes_percent`: Percentage change for each parameter
- `zones_with_recommendations`: Count of zones with recommendations
- `zones_insufficient_data`: Count of zones needing more cycles
- `zones_error`: Count of zones with errors

**YAML Example:**
```yaml
service: adaptive_climate.pid_recommendations
```

**Automation Example - Notification When Ready:**
```yaml
automation:
  - alias: "PID Recommendations Ready"
    trigger:
      - platform: time
        at: "09:00:00"
    action:
      - service: adaptive_climate.pid_recommendations
        response_variable: recs

      - condition: template
        value_template: "{{ recs.zones_with_recommendations > 0 }}"

      - service: notify.mobile_app
        data:
          title: "PID Tuning Ready"
          message: >
            {{ recs.zones_with_recommendations }} zone(s) have new PID recommendations.
            Living Room: Kp={{ recs.zones.living_room.recommended_pid.kp | round(1) }}
            ({{ recs.zones.living_room.changes_percent.kp | round(1) }}% change)
```

**Dashboard Card Example:**
```yaml
type: entities
title: PID Recommendations
entities:
  - type: custom:button-card
    name: Check Recommendations
    tap_action:
      action: call-service
      service: adaptive_climate.pid_recommendations
      response_variable: recs

  - type: conditional
    conditions:
      - entity: sensor.living_room_cycle_count
        state_not: "unavailable"
    row:
      type: markdown
      content: >
        **Living Room:**
        - Cycles: {{ states('sensor.living_room_cycle_count') }}
        - Current Kp: {{ state_attr('climate.living_room', 'kp') }}
        - Status: {{ recs.zones.living_room.status }}
```

### Always Available Domain Services

The following services are always available regardless of debug mode.

### weekly_report

Generates and sends a weekly performance report via the configured notification service. Includes duty cycles, energy usage, zone statistics, and week-over-week comparisons.

**Report includes:**
- Zone duty cycles and activity levels
- Energy consumption (kWh) and costs
- Comfort scores and time at target
- Week-over-week comparison (cost/energy changes)
- Visual charts (if matplotlib available)
- Health status summary

**YAML Example:**
```yaml
service: adaptive_climate.weekly_report
```

**Automation Example - Sunday Morning Report:**
```yaml
automation:
  - alias: "Sunday Heating Report"
    trigger:
      - platform: time
        at: "09:00:00"
    condition:
      - condition: time
        weekday:
          - sun
    action:
      - service: adaptive_climate.weekly_report
```

**Note:** The scheduled weekly report automatically runs on Sundays at 9:00 AM. This service allows manual triggering for on-demand reports.

### cost_report

Generates an energy cost report showing consumption and costs for each zone and the total system. Supports daily, weekly, and monthly periods.

**Parameters:**
- `period` (optional): Reporting period - `daily`, `weekly`, or `monthly` (default: `weekly`)

**Report includes:**
- Total energy consumption (kWh)
- Total cost with currency
- Price per kWh
- Per-zone power consumption or duty cycle
- Estimation notes if scaling from weekly data

**YAML Example:**
```yaml
service: adaptive_climate.cost_report
data:
  period: weekly  # daily, weekly, or monthly
```

**Automation Examples:**

**Monthly Cost Summary:**
```yaml
automation:
  - alias: "Monthly Cost Report"
    trigger:
      - platform: time
        at: "09:00:00"
    condition:
      - condition: template
        value_template: "{{ now().day == 1 }}"  # First day of month
    action:
      - service: adaptive_climate.cost_report
        data:
          period: monthly
```

**Daily Cost Alert (High Usage):**
```yaml
automation:
  - alias: "High Daily Cost Alert"
    trigger:
      - platform: time
        at: "20:00:00"
    action:
      - service: adaptive_climate.energy_stats
        response_variable: energy

      - condition: template
        value_template: "{{ energy.cost_today > 10 }}"  # Alert if over €10/day

      - service: adaptive_climate.cost_report
        data:
          period: daily
```

**Note:** This service is always available and does not require debug mode.

### set_vacation_mode

Enables or disables vacation mode. When enabled, all zones are set to frost protection temperature and learning is paused.

**Parameters:**
- `enabled` (required): `true` to enable, `false` to disable
- `target_temp` (optional): Frost protection temperature in °C (default: 12°C, range: 5-18°C)

**Behavior:**
- All zones set to frost protection setpoint
- Adaptive learning paused (cycles not recorded)
- Mode synchronization disabled
- Reverts to previous setpoints when disabled

**YAML Example:**
```yaml
service: adaptive_climate.set_vacation_mode
data:
  enabled: true
  target_temp: 12  # Optional, defaults to 12°C
```

**Automation Examples:**

**Enable with Input Boolean:**
```yaml
automation:
  - alias: "Enable Vacation Mode"
    trigger:
      - platform: state
        entity_id: input_boolean.vacation_mode
        to: "on"
    action:
      - service: adaptive_climate.set_vacation_mode
        data:
          enabled: true
          target_temp: 10
```

**Disable When Home:**
```yaml
automation:
  - alias: "Disable Vacation Mode on Return"
    trigger:
      - platform: state
        entity_id: person.owner
        to: "home"
    action:
      - service: adaptive_climate.set_vacation_mode
        data:
          enabled: false

      - service: notify.mobile_app
        data:
          title: "Welcome Home"
          message: "Heating restored to normal operation"
```

**Note:** This service is always available and does not require debug mode.

**Calendar-Based Vacation:**
```yaml
automation:
  - alias: "Vacation Mode from Calendar"
    trigger:
      - platform: calendar
        event: start
        entity_id: calendar.vacation
    action:
      - service: adaptive_climate.set_vacation_mode
        data:
          enabled: true
          target_temp: 12

  - alias: "End Vacation Mode"
    trigger:
      - platform: calendar
        event: end
        entity_id: calendar.vacation
    action:
      - service: adaptive_climate.set_vacation_mode
        data:
          enabled: false
```

---

## Common Automation Patterns

### Automated Learning and Application

Complete automated learning cycle that runs daily and applies recommendations when changes are significant:

```yaml
automation:
  # Daily learning at 3 AM
  - alias: "Daily Adaptive Learning"
    trigger:
      - platform: time
        at: "03:00:00"
    action:
      - service: adaptive_climate.run_learning
        response_variable: learning

      - service: notify.mobile_app
        data:
          title: "Learning Complete"
          message: >
            {{ learning.zones_with_recommendations }} zones ready for tuning

  # Apply significant recommendations at 4 AM
  - alias: "Apply Significant PID Changes"
    trigger:
      - platform: time
        at: "04:00:00"
    action:
      - service: adaptive_climate.pid_recommendations
        response_variable: recs

      # Apply to living room if Kp or Ki change > 5%
      - condition: template
        value_template: >
          {{ recs.zones.living_room.status == 'recommendation_available' and
             (recs.zones.living_room.changes_percent.kp | abs > 5 or
              recs.zones.living_room.changes_percent.ki | abs > 5) }}

      - service: adaptive_climate.apply_adaptive_pid
        target:
          entity_id: climate.living_room
```

### Scheduled Reporting

Complete reporting automation with health checks and cost tracking:

```yaml
automation:
  # Morning health check
  - alias: "Morning Health Check"
    trigger:
      - platform: time
        at: "07:00:00"
    action:
      - service: adaptive_climate.health_check

  # Sunday weekly report
  - alias: "Sunday Weekly Report"
    trigger:
      - platform: time
        at: "09:00:00"
    condition:
      - condition: time
        weekday:
          - sun
    action:
      - service: adaptive_climate.weekly_report

  # Evening cost check
  - alias: "Evening Cost Summary"
    trigger:
      - platform: time
        at: "20:00:00"
    action:
      - service: adaptive_climate.cost_report
        data:
          period: daily
```

### Vacation Mode with Calendar Integration

Automatic vacation mode based on calendar events:

```yaml
automation:
  - alias: "Start Vacation Mode"
    trigger:
      - platform: calendar
        event: start
        entity_id: calendar.vacation
        offset: "-1:0:0"  # Start 1 hour before vacation
    action:
      - service: adaptive_climate.set_vacation_mode
        data:
          enabled: true
          target_temp: 10

      - service: notify.mobile_app
        data:
          title: "Vacation Mode Active"
          message: "Heating set to frost protection (10°C)"

  - alias: "End Vacation Mode"
    trigger:
      - platform: calendar
        event: end
        entity_id: calendar.vacation
        offset: "2:0:0"  # Start warming 2 hours before return
    action:
      - service: adaptive_climate.set_vacation_mode
        data:
          enabled: false

      - service: notify.mobile_app
        data:
          title: "Welcome Home Soon"
          message: "Heating restored, warming up for your return"
```

### PID Reset on Configuration Change

**Note:** Requires `debug: true` in domain configuration.

Automatically reset PID when configuration changes:

```yaml
automation:
  - alias: "Reset PID on Config Change"
    trigger:
      # Trigger when area_m2 helper changes
      - platform: state
        entity_id: input_number.living_room_area
    action:
      # Update the thermostat configuration (requires reload)
      - service: homeassistant.reload_config_entry
        target:
          entity_id: climate.living_room

      - delay: "00:00:05"

      # Reset PID to physics after reload
      - service: adaptive_climate.reset_pid_to_physics
        target:
          entity_id: climate.living_room

      - service: notify.mobile_app
        data:
          title: "PID Reset"
          message: "Living room PID recalculated from updated configuration"
```

---

[← Back to Home](Home) | [Troubleshooting →](Troubleshooting)
