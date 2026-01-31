# Migration Guide

This guide covers migrating to Adaptive Climate from other thermostat integrations and upgrading between versions.

## Table of Contents

- [Migration from HASmartThermostat](#migration-from-hasmarttherm)
- [Migration from generic_thermostat](#migration-from-generic_thermostat)
- [Version Upgrade Guide](#version-upgrade-guide)
  - [v0.7.0 Breaking Changes](#v070-breaking-changes)
  - [v0.7.1 Breaking Changes](#v071-breaking-changes)
- [State Persistence](#state-persistence)
- [Backup Recommendations](#backup-recommendations)

---

## Migration from HASmartThermostat

Adaptive Climate is a fork of [HASmartThermostat](https://github.com/ScratMan/HASmartThermostat) with extensive enhancements. The configuration is largely compatible, but there are important changes and new features.

### What Changed

**Major Enhancements:**
- **Adaptive Learning** - Automatic PID tuning from heating cycles (new)
- **Physics-Based Initialization** - Auto-calculate PID from `heating_type` and `area_m2` (new)
- **Ke Learning** - Physics-based init, then fine-tuned after PID converges (new)
- **Multi-Zone Coordination** - Central heat source control, mode sync, zone linking (new)
- **Night Setback** - Dynamic sunrise-based end time with solar recovery (enhanced)
- **Contact Sensors** - Window/door pause with configurable actions (enhanced)
- **Actuator Wear Tracking** - Cycle counting with maintenance alerts (new)
- **Wind Compensation** - Ke_wind parameter for windy conditions (new)
- **Analytics** - Performance sensors, health monitoring, weekly reports (new)

**Configuration Changes:**
- Platform name changed from `smart_thermostat` to `adaptive_climate`
- New required parameter: `heating_type` (replaces manual PID tuning)
- New recommended parameter: `area_m2` (for physics-based initialization)
- PID parameters (`kp`, `ki`, `kd`) now optional (auto-calculated if omitted)
- Night setback moved to nested `night_setback:` block
- System-level configuration via `adaptive_climate:` domain key

### Side-by-Side Configuration

#### HASmartThermostat (Old)
```yaml
climate:
  - platform: smart_thermostat
    name: Living Room
    heater: switch.heating_living
    target_sensor: sensor.temp_living
    min_temp: 7
    max_temp: 28
    target_temp: 20

    # Manual PID tuning required
    kp: 100
    ki: 0.04
    kd: 5000

    # PWM control
    pwm: "00:10:00"
```

#### Adaptive Climate (New)
```yaml
climate:
  - platform: adaptive_climate
    name: Living Room
    heater: switch.heating_living
    target_sensor: sensor.temp_living
    min_temp: 7
    max_temp: 28
    target_temp: 20

    # Physics-based initialization (replaces manual tuning)
    heating_type: radiator  # floor_hydronic, radiator, convector, forced_air
    area_m2: 20

    # PWM control (same)
    pwm: "00:10:00"
```

### Migration Steps

1. **Backup Configuration** - Save your current `configuration.yaml`

2. **Uninstall HASmartThermostat**
   ```bash
   # Remove old integration
   rm -rf config/custom_components/smart_thermostat
   ```

3. **Install Adaptive Climate** - Via HACS or manual installation (see [Home](Home#installation))

4. **Update Configuration**
   ```yaml
   # Old platform name
   - platform: smart_thermostat

   # New platform name
   - platform: adaptive_climate
   ```

5. **Add Required Parameters**
   ```yaml
   # Add heating_type and area_m2
   heating_type: radiator  # Choose appropriate type
   area_m2: 20  # Your zone area
   ```

6. **Remove Manual PID Values** (Optional)
   ```yaml
   # Old: Manual tuning
   kp: 100
   ki: 0.04
   kd: 5000

   # New: Auto-calculated (remove these lines)
   # PID values calculated automatically
   ```

   **Note:** You can keep manual PID values if you prefer. They will be used as initial values, then refined by adaptive learning.

7. **Update Night Setback** (If Used)
   ```yaml
   # Old: Flat configuration
   night_setback_enabled: true
   night_setback_start: "22:00"
   night_setback_delta: 2.0

   # New: Nested block
   night_setback:
     start: "22:00"
     delta: 2.0
     # end: auto-calculated based on sunrise + orientation
   ```

8. **Add System Configuration** (Optional but Recommended)
   ```yaml
   adaptive_climate:
     house_energy_rating: A  # A+++ to G (for Ke calculation)
     outdoor_sensor: sensor.outdoor_temp  # For outdoor compensation
     weather_entity: weather.home  # For solar gain prediction
     learning_window_days: 7  # Adjustable learning window
   ```

9. **Restart Home Assistant**

10. **Verify Operation**
    - Check climate entity loads without errors
    - Verify PID values in entity attributes (`kp`, `ki`, `kd`)
    - Monitor `sensor.{zone}_pid_performance` for first few cycles

### What Survives Migration

**Preserved:**
- Entity IDs (e.g., `climate.living_room` stays the same)
- Target temperature
- HVAC mode (heat/cool/off)
- Preset mode (away/eco/comfort)

**Reset:**
- PID integral term (starts fresh at 0)
- PID gains (recalculated from physics, recorded in pid_history with reason "physics_init")
- Learning history (no prior cycle data)
- pid_history (starts with single physics_init entry)

---

## Migration from generic_thermostat

Adaptive Climate provides PID control with automatic tuning, replacing the simple on/off hysteresis of `generic_thermostat`.

### Key Differences

| Feature | generic_thermostat | Adaptive Climate |
|---------|-------------------|---------------------|
| **Control Algorithm** | Simple on/off hysteresis | PID with adaptive tuning |
| **Temperature Stability** | ±0.5°C typical oscillation | ±0.1°C typical stability |
| **Overshoot Prevention** | None (always overshoots) | Derivative term + learning |
| **Outdoor Compensation** | None | Ke parameter (feed-forward) |
| **Multi-Zone Coordination** | None | Central controller + mode sync |
| **Tuning Required** | None (hysteresis only) | Automatic (physics-based) |
| **Learning** | None | Cycle analysis + adaptive PID |
| **Energy Optimization** | Basic on/off | Night setback, solar gain, etc. |

### Side-by-Side Configuration

#### generic_thermostat (Old)
```yaml
climate:
  - platform: generic_thermostat
    name: Living Room
    heater: switch.heating_living
    target_sensor: sensor.temp_living
    min_temp: 7
    max_temp: 28
    target_temp: 20

    # Hysteresis control
    cold_tolerance: 0.3
    hot_tolerance: 0.3

    # No PID, no learning, no optimization
```

#### Adaptive Climate (New)
```yaml
climate:
  - platform: adaptive_climate
    name: Living Room
    heater: switch.heating_living
    target_sensor: sensor.temp_living
    min_temp: 7
    max_temp: 28
    target_temp: 20

    # PID control (auto-tuned)
    heating_type: radiator
    area_m2: 20

    # Optional: Keep hysteresis for comparison
    cold_tolerance: 0.3  # Still supported
    hot_tolerance: 0.3

    # PWM modulation (smooth on/off cycling)
    pwm: "00:10:00"  # 10-minute cycle period
```

### New Required Parameters

When migrating from `generic_thermostat`, you must add:

1. **`heating_type`** - Determines PID characteristics
   - `floor_hydronic` - Underfloor water heating (slow response)
   - `radiator` - Traditional radiators (medium response)
   - `convector` - Convection heaters (fast response)
   - `forced_air` - Forced air / HVAC (very fast response)

2. **`area_m2`** - Zone floor area in square meters
   - Used to calculate thermal mass and time constants
   - Affects proportional and integral gain scaling

### Migration Steps

1. **Backup Configuration**

2. **Install Adaptive Climate** (see [Home](Home#installation))

3. **Replace Platform Name**
   ```yaml
   # Old
   - platform: generic_thermostat

   # New
   - platform: adaptive_climate
   ```

4. **Add Required Parameters**
   ```yaml
   # Required for PID initialization
   heating_type: radiator  # Choose appropriate type
   area_m2: 20  # Measure your zone
   ```

5. **Optional: Add PWM Modulation**
   ```yaml
   pwm: "00:10:00"  # Recommended for smooth control
   ```

   **PWM vs On/Off:**
   - **Without PWM** (`pwm: 0` or omitted): Direct on/off like `generic_thermostat`
   - **With PWM** (e.g., `pwm: "00:10:00"`): Proportional on/off cycling (e.g., 30% power = 3 min on, 7 min off)

6. **Optional: Keep Hysteresis Temporarily**
   ```yaml
   # Keep for initial testing
   cold_tolerance: 0.3
   hot_tolerance: 0.3
   ```

   Once you trust PID control, you can remove `cold_tolerance` and `hot_tolerance` for pure PID operation.

7. **Restart Home Assistant**

8. **Monitor Initial Behavior**
   - First heating cycle will use physics-based PID values
   - After 3-5 cycles, adaptive learning will refine PID parameters
   - Check `sensor.{zone}_pid_performance` for cycle metrics
   - Check entity attributes for `kp`, `ki`, `kd` values

### Expected Behavior Changes

**First 24-48 Hours:**
- Temperature may overshoot or undershoot as PID learns
- Heating patterns will differ from simple on/off
- System collects thermal characteristics

**After Learning Converges:**
- Tighter temperature control (±0.1-0.2°C)
- Reduced overshoot
- Smoother heating curves
- Better energy efficiency

---

## Version Upgrade Guide

### v0.47.0 Current Release

**Release Date:** 2026-01-30

v0.47.0 introduces centralized PID gains management with automatic history recording.

#### Changes

1. **PID Gains Moved to pid_history**
   - **Old:** kp, ki, kd, ke exposed as top-level state attributes
   - **New:** PID gains stored authoritatively in `pid_history` list
   - **Migration:** Automatic - gains restored from last pid_history entry on startup
   - **User Action:** Check `pid_history` attribute instead of individual gain attributes

2. **PID History Always Includes Physics Baseline**
   - **New:** First history entry always records physics-calculated gains (reason: "physics_init")
   - **Effect:** Provides baseline reference for all future adjustments
   - **User Action:** None required

3. **New PID History Services**
   - `delete_pid_history`: Remove specific history entries by index
   - `restore_pid_history`: Restore gains from a specific history entry
   - **Use Case:** Easy rollback to previous gain configurations

**Example pid_history Format:**
```yaml
pid_history:
  - timestamp: "2026-01-30T08:00:00+00:00"
    kp: 15.0
    ki: 3.0
    kd: 2.5
    ke: 0.5
    reason: "physics_init"
    actor: "system"
  - timestamp: "2026-01-30T14:30:00+00:00"
    kp: 13.5
    ki: 3.8
    kd: 2.5
    ke: 0.5
    reason: "auto_apply"
    actor: "learning"
```

#### Verification Steps

1. **Check pid_history Exists**
   ```yaml
   # In Developer Tools > States > climate.living_room
   attributes:
     pid_history: [...]  # Should have at least one entry
   ```

2. **Verify Current Gains**
   - Current gains are in the LAST entry of `pid_history`
   - Check `reason` field to see what triggered the change
   - Check `actor` field to see if it was manual or automatic

---

### v0.46.0 Breaking Changes

**Release Date:** 2026-01-30

v0.46.0 introduces chronic approach failure detection and PID history management services.

#### Changes

1. **Chronic Approach Detector**
   - **New:** Detects persistent inability to reach setpoint (rise_time=None across multiple cycles)
   - **Effect:** Automatically boosts Ki when pattern detected
   - **Configuration:** Optional `chronic_approach_historic_scan: true` to scan existing cycles on startup
   - **User Action:** None required - works automatically

2. **Learning Data Format v7**
   - **Old:** Learning data stored in v6 format
   - **New:** v7 format includes chronic approach detector state
   - **Migration:** Automatic backward compatibility
   - **User Action:** None required

---

### v0.45.0 Breaking Changes

**Release Date:** 2026-01-30

v0.45.0 introduces centralized PID gains management.

#### Changes

1. **PIDGainsManager Introduction**
   - **New:** Single entry point for all PID gain mutations
   - **Effect:** Better attribution via reason/actor tracking, Ke included in history
   - **Migration:** Automatic
   - **User Action:** None required

---

### Older Versions (Pre-v0.45.0)

For migration from versions older than v0.45.0, the system will automatically handle state restoration with backward compatibility. No manual intervention required.

**Note:** If you're upgrading from a very old version (pre-v0.40.0), consider reviewing the full CHANGELOG for significant feature changes.

---

## State Persistence

Adaptive Climate inherits from `RestoreEntity`, preserving state across Home Assistant restarts.

### What Survives Restarts

**Always Persisted:**
- Target temperature
- HVAC mode (heat/cool/off)
- Preset mode (away/eco/comfort/etc.)
- PID history (`pid_history`) - includes all gain changes with timestamps
- PID integral term (`integral`)
- Actuator wear (heater/cooler cycle counts)
- Outdoor temperature lag state
- Learning data (cycles, convergence confidence, detector states)

**Never Persisted:**
- Current temperature (re-read from sensor on startup)
- PID proportional term (recalculated from error)
- PID derivative term (requires time delta)
- Heater/cooler on/off state (re-synced on startup)
- Cycle tracking state (resets to IDLE)
- Learning grace period timers

### What Resets on Configuration Changes

**Resets PID State (Triggers Fresh Learning):**
- Changing `heating_type`
- Changing `area_m2`, `ceiling_height`, `window_area_m2`
- Changing manual `kp`, `ki`, `kd`, `ke` values
- Changing `house_energy_rating` (system-level)

**Preserves PID State:**
- Changing target temperature
- Changing preset temperatures (away/eco/comfort)
- Enabling/disabling night setback
- Changing contact sensor configuration
- Changing PWM period

### Manual State Reset

**Reset PID to Physics-Based Values:**
```yaml
# Call service via Developer Tools > Services
service: adaptive_climate.reset_pid_to_physics
target:
  entity_id: climate.living_room
```

**Restore PID from History:**
```yaml
# Restore gains from first history entry (physics baseline)
service: adaptive_climate.restore_pid_history
data:
  index: 0  # 0 = first entry (usually physics_init)
target:
  entity_id: climate.living_room
```

**Delete Problematic History Entry:**
```yaml
# Delete a specific history entry
service: adaptive_climate.delete_pid_history
data:
  index: 2  # Delete the 3rd entry (0-indexed)
target:
  entity_id: climate.living_room
```

---

## Backup Recommendations

### Before Upgrading

1. **Backup Home Assistant**
   ```bash
   # Full backup via Supervisor
   Settings > System > Backups > Create Backup
   ```

2. **Export Current State**
   ```bash
   # Developer Tools > States > Filter "climate."
   # Copy all climate entity attributes to a text file
   ```

3. **Document PID History**
   ```yaml
   # Save current pid_history before upgrade
   climate.living_room:
     pid_history:
       - timestamp: "2026-01-30T10:30:00+00:00"
         kp: 50
         ki: 3.0
         kd: 2.5
         ke: 0.5
         reason: "physics_init"
   ```

4. **Test in Non-Production Environment** (If Possible)
   ```bash
   # Use Home Assistant test instance
   docker run -d --name ha-test homeassistant/home-assistant:latest
   ```

### After Upgrading

1. **Verify Migration Completed**
   - Check pid_history exists and has at least one entry
   - Verify most recent pid_history entry has expected gains
   - Check logs for any migration warnings

2. **Monitor Initial Operation**
   - Watch first 3-5 heating cycles
   - Check for overshoots or undershoots
   - Verify heater/cooler control works

3. **Create Post-Upgrade Backup**
   ```bash
   # After confirming stable operation
   Settings > System > Backups > Create Backup
   ```

### Rollback Procedure

If you need to rollback to a previous version:

1. **Restore Backup**
   ```bash
   Settings > System > Backups > [Select Backup] > Restore
   ```

2. **Or Manual Rollback**
   ```bash
   # Uninstall current version
   rm -rf config/custom_components/adaptive_climate

   # Reinstall previous version via HACS
   HACS > Integrations > Adaptive Climate > Reinstall > [Select Version]

   # Restart Home Assistant
   ```

3. **Restore Manual PID Values** (If Needed)
   ```yaml
   # Use service to restore from backup values
   service: adaptive_climate.set_pid_gain
   data:
     kp: 50
     ki: 3.0
     kd: 2.5
     ke: 0.5
   target:
     entity_id: climate.living_room
   ```

4. **Clear State** (If Migration Corruption)
   ```bash
   # Stop Home Assistant
   ha core stop

   # Edit core.restore_state file (caution!)
   # Remove entries for climate.{entity_id}

   # Start Home Assistant
   ha core start
   ```

---

[← Back to Home](Home) | [Development →](Development)
