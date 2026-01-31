# Algorithmic Open Window Detection

> **Status:** Planned feature (tests written, implementation pending)
>
> This feature is documented based on the test specification in `tests/test_open_window_detection.py` and CLAUDE.md. The implementation is not yet complete.

## Overview

Algorithmic open window detection identifies open windows through rapid temperature drops without requiring physical sensors. Based on the Danfoss Ally algorithm, this feature analyzes temperature patterns to detect ventilation events and automatically pauses heating to save energy.

**Use case:** Zones without window/door sensors where manual ventilation causes temperature drops that waste heating energy.

**Solution:** Monitor temperature changes over a sliding window. When a rapid drop is detected, pause heating for a configurable duration, then auto-resume.

## Configuration

Multi-level configuration with precedence: Contact sensors > entity config > domain config > defaults.

### Domain-Level (Global Defaults)

```yaml
adaptive_climate:
  open_window_detection:
    temp_drop: 2.0              # °C drop to trigger detection
    detection_window: 300       # Time window in seconds (5 min)
    pause_duration: 900         # Pause time in seconds (15 min)
    cooldown: 600               # Cooldown between detections (10 min)
    action: pause               # "pause" or "notify"
    suppression_duration: 600   # Suppress after setpoint changes (10 min)
```

### Entity-Level (Per-Zone Override)

```yaml
climate:
  - platform: adaptive_climate
    name: Bedroom
    heater: switch.bedroom_heater
    target_sensor: sensor.bedroom_temp
    open_window_detection: true   # Enable (uses domain defaults)
    # OR disable completely:
    # open_window_detection: false

  - platform: adaptive_climate
    name: Living Room
    heater: switch.living_heater
    target_sensor: sensor.living_temp
    # Custom parameters (overrides domain defaults):
    open_window_detection:
      temp_drop: 1.5              # More sensitive
      pause_duration: 1200        # Longer pause (20 min)
```

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `temp_drop` | float | No | 2.0 | Temperature drop (°C) to trigger detection |
| `detection_window` | int | No | 300 | Time window (seconds) for drop calculation |
| `pause_duration` | int | No | 900 | How long to pause heating (seconds) |
| `cooldown` | int | No | 600 | Cooldown period after resume (seconds) |
| `action` | string | No | "pause" | Action type: "pause" or "notify" |
| `suppression_duration` | int | No | 600 | Suppress after setpoint/night setback changes |

### Precedence Rules

1. **Contact sensors:** If physical contact sensors are configured, they take precedence
2. **Entity config:** Entity-level setting overrides domain defaults
3. **Domain config:** Domain defaults apply if entity doesn't specify
4. **Disabled:** Set `open_window_detection: false` at entity level to disable

## Detection Algorithm

Uses ring buffer to track temperature history over `detection_window` seconds.

**Trigger condition:**
```
oldest_temp - current_temp >= temp_drop
```

**State machine:**
```
NORMAL
  ├─ (rapid temp drop detected) ──┐
  │                                │
  v                                │
PAUSED                             │
  ├─ Heater: OFF                   │
  ├─ Duration: pause_duration      │
  │                                │
  ├─ (timer expires) ──────────────┤
  │                                │
  v                                │
COOLDOWN                           │
  ├─ Detection: DISABLED           │
  ├─ Duration: cooldown seconds    │
  │                                │
  ├─ (timer expires) ──────────────┤
  │                                │
  └─ (back to) ────────────────────┘
```

**Example:** With defaults (2°C drop, 5 min window):
- Temp at t=0: 20.5°C
- Temp at t=5min: 18.2°C
- Drop: 2.3°C ≥ 2.0°C → **Detection triggered**
- Heating paused for 15 minutes
- After pause, 10-minute cooldown prevents re-detection

## Behavior Details

### During PAUSED State

1. **Heater control:** Turned off, PID calculation skipped
2. **Timer:** Automatically resumes after `pause_duration` expires
3. **Detection:** Continues monitoring temperature
4. **Max pause:** Safety limit at 60 minutes (override protection)

### During COOLDOWN State

1. **Heater control:** Normal operation resumed
2. **Detection:** Disabled to prevent immediate re-trigger
3. **Purpose:** Allows temperature to stabilize after window closes
4. **Duration:** `cooldown` seconds (default: 10 minutes)

### Suppression Conditions

Detection is temporarily suppressed (disabled) in these cases:

1. **Setpoint decrease:** User lowered target temperature
   - Suppressed for `suppression_duration` seconds (default: 10 min)
   - Prevents false detection during intentional cooldown

2. **Night setback transition:** Entering night setback period
   - Suppressed for `suppression_duration` seconds
   - Prevents detection during scheduled temperature reduction

3. **Manual suppression:** Via `suppress_detection()` method
   - Used by integration for other state transitions

## Action Types

### Pause Action

**Configuration:** `action: pause`

**Behavior:**
- Stops heating completely for `pause_duration` seconds
- PID integral decay disabled (preserves state for quick resume)
- Auto-resumes heating after timer expires
- Default and recommended action

### Notify Action (Planned)

**Configuration:** `action: notify`

**Behavior:**
- Sends notification/event but does NOT pause heating
- Allows external automations to decide response
- Useful for monitoring without automatic intervention
- Event: `adaptive_climate_open_window_detected`

## State Attributes

Exposed via the consolidated `status` attribute:

```yaml
status:
  state: "paused"                    # idle | heating | cooling | paused | preheating | settling
  conditions: ["open_window"]        # Active conditions list
  resume_at: "2024-01-15T10:35:00+00:00"  # ISO8601 timestamp (optional)
```

**Debug-only attributes** (when `debug: true`):
- `open_window_state` - Current state: `normal`, `paused`, `cooldown`
- `open_window_resume_in` - Seconds until resume
- `open_window_temp_drop` - Detected temperature drop (°C)

## Validation Rules

1. `temp_drop` must be > 0°C (reasonable: 0.5-5.0°C)
2. `detection_window` must be ≥ 60 seconds (reasonable: 120-600s)
3. `pause_duration` must be ≥ 60 seconds (reasonable: 300-1800s)
4. `cooldown` must be ≥ 0 seconds (reasonable: 300-900s)
5. `action` must be "pause" or "notify"

## Troubleshooting

### False Triggers (Not an Open Window)

**Symptoms:**
- Detections when windows are closed
- Triggers during normal heating cycles
- Random pauses with no pattern

**Check:**
1. Temperature sensor accuracy and placement
2. `temp_drop` may be too sensitive (increase to 2.5-3.0°C)
3. `detection_window` may be too long (try 180s)
4. Suppression after setpoint changes enabled

**Solution:** Increase `temp_drop` threshold or decrease `detection_window`

### Missed Detections (Window Open But No Trigger)

**Symptoms:**
- Window opens but heating continues
- Temperature drops slowly, doesn't trigger

**Check:**
1. `detection_window` may be too short
2. `temp_drop` threshold too high for your climate
3. Good insulation causes gradual drops

**Solution:** Decrease `temp_drop` to 1.5°C or increase `detection_window` to 600s

### Triggers Too Late (Window Already Open)

**Symptoms:**
- Detection happens minutes after window opened
- Significant heating wasted before pause

**Check:**
1. Detection window too long (slow to accumulate history)
2. Temperature sensor response time slow

**Solution:** Decrease `detection_window` to 120-180 seconds

### Resumes Too Early (Window Still Open)

**Symptoms:**
- Heating resumes while window still open
- Repeated detection/pause cycles

**Check:**
1. `pause_duration` too short for typical ventilation
2. Cooldown preventing re-detection

**Solution:** Increase `pause_duration` to 1200-1800s (20-30 min)

## Advanced Tuning

### Tuning by Climate

**Cold climates (outdoor << indoor):**
- Lower `temp_drop` (1.5-2.0°C) - rapid drops expected
- Shorter `detection_window` (180-300s) - fast detection
- Longer `pause_duration` (1200-1800s) - longer ventilation

**Mild climates (smaller temperature delta):**
- Higher `temp_drop` (2.5-3.0°C) - reduce false positives
- Longer `detection_window` (300-600s) - gradual drops
- Shorter `pause_duration` (600-900s) - quick ventilation

### Tuning by Room Type

**High-traffic rooms (bedrooms, offices):**
- Enable detection with standard settings
- Shorter cooldown (300-600s) - allow re-detection

**Low-traffic rooms (guest rooms, storage):**
- Consider disabling (`open_window_detection: false`)
- Use contact sensors instead for rare events

**Bathrooms:**
- Disable open window detection (conflicts with humidity detection)
- Use humidity-based detection instead

## Comparison with Other Features

| Feature | Detection Method | Requires Sensor | Best For |
|---------|------------------|-----------------|----------|
| **Contact Sensors** | Physical state | Yes (binary_sensor) | Reliable, intentional ventilation |
| **Humidity Detection** | Humidity spike | Yes (humidity %) | Bathrooms, steam events |
| **Open Window Detection** | Temperature drop | No (uses temp) | Zones without sensors |

**Recommendation:**
- Use contact sensors where available (most reliable)
- Use humidity detection for bathrooms
- Use open window detection as fallback for unsensored zones

## Integration Points

**Module:** `adaptive/open_window_detection.py` (`OpenWindowDetector` class - planned)

**Key methods (planned):**
- `record_temperature(timestamp, value)` - Add observation to ring buffer
- `should_pause()` - Returns True if heating should be paused
- `get_state()` - Returns current state: "normal", "paused", "cooldown"
- `get_time_until_resume()` - Returns countdown in seconds
- `suppress_detection(reason, current_time)` - Temporarily disable detection
- `reset()` - Clear state and history

**Integration points (planned):**
1. `climate.py` `__init__` - Initialize detector if configured
2. `climate.py` `_async_update_temp` - Feed temperature readings
3. `climate.py` `_async_control_heating` - Check `should_pause()` before PID
4. `managers/status_manager.py` - Aggregate state into unified `status` attribute

**Testing:** `tests/test_open_window_detection.py` (TDD - tests written, implementation pending)

## Related Features

See also:
- **[Contact Sensors](Contact-Sensors)** - Physical window/door sensors (preferred method)
- **[Humidity Detection](Humidity-Detection)** - Steam detection for bathrooms
- **[Night Setback](Night-Setback)** - Scheduled temperature reduction
- **[Advanced Topics: Detection Features](Advanced-Topics#detection-features)** - Comparison and unified status

---

[← Back to Features](Features) | [Advanced Topics →](Advanced-Topics)
