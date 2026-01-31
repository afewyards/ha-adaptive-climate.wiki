# Energy Optimization

## Table of Contents
- [Overview](#overview)
- [Night Setback](#night-setback)
- [Solar Gain Prediction](#solar-gain-prediction)
- [Solar Recovery](#solar-recovery)
- [Contact Sensors](#contact-sensors)
- [Humidity-Based Steam Detection](#humidity-based-steam-detection)
- [Heating Curves (Outdoor Compensation)](#heating-curves-outdoor-compensation)
- [Setpoint Feedforward](#setpoint-feedforward)
- [Auto Mode Switching](#auto-mode-switching)
- [Vacation Mode](#vacation-mode)

## Overview

The Adaptive Climate includes multiple energy-saving features that reduce consumption while maintaining comfort:

- **Night Setback**: Automatic temperature reduction during sleeping hours with predictive preheat
- **Solar Gain Prediction**: Learn solar heating patterns per zone
- **Solar Recovery**: Delay morning heating to let the sun warm the room
- **Contact Sensors**: Pause heating when windows/doors open
- **Humidity-Based Steam Detection**: Pause heating during showers to avoid wasted energy
- **Heating Curves**: Outdoor temperature compensation (Ke parameter)
- **Setpoint Feedforward**: Intelligent integral boost/decay to minimize overshoot and undershoot
- **Auto Mode Switching**: House-wide HVAC mode optimization based on outdoor conditions
- **Vacation Mode**: Frost protection when away

These features work together to minimize energy use without manual intervention.

## Night Setback

Automatically lowers temperature during sleeping hours with intelligent recovery timing.

### Basic Configuration

```yaml
climate:
  - platform: adaptive_climate
    name: Bedroom
    heater: switch.heating_bedroom
    target_sensor: sensor.temp_bedroom
    window_orientation: south  # Required for dynamic end time

    night_setback:
      start: "22:00"  # Fixed time
      delta: 2.0      # Reduce by 2°C
      end: "06:30"    # Optional - if omitted, calculated dynamically
```

### Dynamic End Time

When `end` is omitted, the system calculates optimal wake time based on sunrise and window orientation.

**Base calculation:**
```python
end_time = sunrise + 60 minutes
```

**Orientation offsets** (applied to base calculation):

| Orientation | Offset | Rationale |
|-------------|--------|-----------|
| south | -30 min | Gets strong morning sun, can warm naturally |
| southeast | -25 min | Gets early morning sun |
| east | -20 min | Gets direct morning sun |
| southwest | -5 min | Gets some late morning sun |
| northeast | +5 min | Less direct sun, needs earlier start |
| west | +20 min | Afternoon sun only, needs heating |
| northwest | +25 min | Minimal morning sun |
| north | +30 min | No direct sun, needs earliest start |
| roof | 0 min | Overhead sun, neutral |

**Example:**
```yaml
night_setback:
  start: "22:00"
  delta: 2.0
  window_orientation: south
  # end automatically calculated
```

On a winter day with sunrise at 07:30:
```
Base end time: 07:30 + 60 min = 08:30
South orientation: 08:30 - 30 min = 08:00
Final end time: 08:00
```

South-facing room benefits from morning sun, so heating can start later.

### Recovery Deadline

Override dynamic calculation with guaranteed wake-up time:

```yaml
night_setback:
  start: "22:00"
  delta: 2.0
  recovery_deadline: "08:00"
  # end: omitted for dynamic calculation
```

**Logic:**
```python
if recovery_deadline and recovery_deadline < calculated_end_time:
    end_time = recovery_deadline
else:
    end_time = calculated_end_time
```

**Use cases:**
- Ensure room is warm by work/school time regardless of sunrise
- Override solar calculations on cloudy days
- Guarantee comfort on weekday mornings

**Example:**

Summer day: sunrise 05:30 → calculated end 06:00 → use recovery_deadline 08:00 (don't wake early)
Winter day: sunrise 08:00 → calculated end 08:30 → use recovery_deadline 08:00 (heat earlier)

### Sunset-Relative Start

Start night setback relative to sunset:

```yaml
night_setback:
  start: "sunset+30"  # 30 minutes after sunset
  delta: 2.0
```

**Format:** `"sunset+MM"` or `"sunset-MM"` where MM is minutes.

**Use cases:**
- Adapt to seasonal sunset changes automatically
- Earlier setback in summer (late sunset)
- Later setback in winter (early sunset)

### Predictive Pre-Heating

Learns your system's heating rate and starts recovery early so the room reaches target temperature exactly at the scheduled recovery time. Based on Netatmo Auto-Adapt / Tado Early Start.

```yaml
night_setback:
  start: "22:00"
  delta: 2.0
  recovery_deadline: "07:00"
  preheat_enabled: true       # Enable predictive pre-heating
  max_preheat_hours: 3.0      # Optional cap (defaults per heating_type)
```

**How it works:**
- Records heating observations (start/end temp, duration) after each successful cycle
- Bins observations by temperature delta (0-2, 2-4, 4-6, 6+°C) and outdoor temp (cold/mild/moderate)
- After 3+ observations, uses learned heating rate to calculate start time
- Falls back to per-heating-type default rates until sufficient data

**Requirements:** `recovery_deadline` must be set. `preheat_enabled` defaults to `true` when `recovery_deadline` is present.

**Default max_preheat_hours by heating type:**
- floor_hydronic: 4.0 hours
- radiator: 3.0 hours
- convector: 2.0 hours
- forced_air: 1.5 hours

**Binning strategy:**
- Temperature delta bins: 0-2°C, 2-4°C, 4-6°C, 6+°C
- Outdoor temperature bins: cold (<5°C), mild (5-12°C), moderate (>12°C)
- Requires 3+ observations per bin for learned rate
- Stores up to 30 observations per bin, expires after 90 days

### Complete Night Setback Example

```yaml
climate:
  - platform: adaptive_climate
    name: Bedroom
    heater: switch.heating_bedroom
    target_sensor: sensor.temp_bedroom
    window_orientation: south

    night_setback:
      start: "sunset+30"           # 30 min after sunset
      delta: 2.5                   # Reduce by 2.5°C
      recovery_deadline: "07:00"   # Heat by 7 AM on weekdays
      preheat_enabled: true        # Start heating early to reach target by 7 AM
      solar_recovery: true         # Auto-enabled if window_orientation set
      min_effective_elevation: 10  # Sun must be >10° above horizon
```

### Learning Grace Period

Night setback transitions are excluded from adaptive learning to avoid confusion.

**Grace period:** 60 minutes after transition (start or end).

**Why?**
- Large intentional temperature changes would be misinterpreted as overshoot/undershoot
- Prevents learning from non-representative cycles
- Ensures PID tuning is based on normal operation only

**Visible in attributes:**
```yaml
night_setback_active: true
learning_grace_period: true
```

## Solar Gain Prediction

The system learns how much solar heating each zone receives based on window orientation, season, and cloud coverage.

### How It Works

**Data collection:**
```python
for each sunny day:
    record temperature rise during sun hours
    correlate with:
        - window orientation
        - season (sun angle)
        - cloud coverage
```

**Prediction:**
```python
predicted_solar_gain = base_gain × orientation_factor × season_factor × (1 - cloud_coverage)
```

### Orientation Factors

Solar gain relative to south-facing:

| Orientation | Factor | Description |
|-------------|--------|-------------|
| south | 1.0 | Maximum solar gain |
| southeast | 0.9 | Strong morning sun |
| southwest | 0.9 | Strong afternoon sun |
| east | 0.7 | Morning sun only |
| west | 0.7 | Afternoon sun only |
| northeast | 0.5 | Weak morning sun |
| northwest | 0.5 | Weak afternoon sun |
| north | 0.2 | Minimal direct sun |
| roof | 1.2 | Overhead sun (skylights) |

### Season Factors

Solar intensity varies by season:

| Season | Factor | Sun Angle |
|--------|--------|-----------|
| Summer | 1.0 | High in sky |
| Spring/Fall | 0.7 | Medium angle |
| Winter | 0.4 | Low in sky |

### Cloud Coverage

From weather entity:

```python
cloud_adjustment = 1 - (cloud_coverage / 100)
```

- 0% clouds → 1.0 factor (full sun)
- 50% clouds → 0.5 factor (half intensity)
- 100% clouds → 0.0 factor (no solar gain)

### Configuration

```yaml
adaptive_climate:
  weather_entity: weather.home  # For cloud coverage

climate:
  - platform: adaptive_climate
    window_orientation: south
    window_area_m2: 6.0  # Larger windows = more solar gain
```

### Using Predictions

Solar gain predictions inform:
- Night setback recovery timing (solar recovery feature)
- PID output adjustments (reduce heating when sun expected)
- Energy reports (estimated solar contribution)

## Solar Recovery

Delays morning heating to let the sun warm the zone naturally. Uses accurate sun position calculations when Home Assistant location is configured.

### How It Works

**Dynamic sun position calculation:**
1. Calculate when sun will illuminate window based on azimuth (direction)
2. Check sun elevation meets minimum threshold (default 10°)
3. If sun will warm the room soon, delay heating
4. If sun won't help, heat normally

**Requirements:**
- Home Assistant location configured (latitude/longitude)
- `window_orientation` set on zone
- Clear enough weather for effective solar gain

### Configuration

```yaml
climate:
  - platform: adaptive_climate
    name: Living Room
    window_orientation: southeast

    night_setback:
      start: "22:00"
      delta: 2.0
      solar_recovery: true  # Auto-enabled if window_orientation set
      min_effective_elevation: 10  # Minimum sun angle (degrees)
```

**Parameters:**

- `solar_recovery`: Enable/disable feature (default: auto-enabled if window_orientation set)
- `min_effective_elevation`: Minimum sun elevation for effective heating (default: 10°)

### Sun Position Criteria

**Azimuth (direction):**
Sun must be within ±45° of window's facing direction.

| Window Orientation | Azimuth Range (°) |
|-------------------|------------------|
| north | 315-45 |
| northeast | 0-90 |
| east | 45-135 |
| southeast | 90-180 |
| south | 135-225 |
| southwest | 180-270 |
| west | 225-315 |
| northwest | 270-360 (0) |

**Elevation (height):**
Sun must be above `min_effective_elevation` (default 10°).

- Below 10°: Sun too low, blocked by buildings/trees
- Above 10°: Effective heating through windows

### Seasonal Adaptation

Solar recovery automatically adapts to seasons:

**Summer:**
- Sunrise in northeast (azimuth ~60°)
- Southeast window gets sun around 07:00
- South window waits until 09:00
- Earlier recovery for east-facing

**Winter:**
- Sunrise in southeast (azimuth ~120°)
- Southeast window gets sun around 08:30
- South window gets sun around 10:00
- Later recovery (need more pre-heating)

### Fallback to Static Offsets

If Home Assistant location not configured, falls back to static orientation offsets (from Night Setback section).

### Example

**Southeast-facing bedroom in winter:**

```yaml
night_setback:
  start: "22:00"
  delta: 2.5
  solar_recovery: true
  min_effective_elevation: 10
```

**On a clear winter morning:**
1. Sunrise: 07:45
2. Sun reaches southeast azimuth (135°): 08:15
3. Sun reaches 10° elevation: 08:30
4. Night setback ends: 08:30 (when sun will warm the room)

**On a cloudy morning:**
1. Solar recovery detects heavy clouds
2. Falls back to standard recovery timing
3. Heating starts earlier to ensure comfort

## Contact Sensors

Pause heating or switch to frost protection when windows/doors are open.

### Configuration

```yaml
climate:
  - platform: adaptive_climate
    name: Living Room
    heater: switch.heating_living_room
    target_sensor: sensor.temp_living_room

    contact_sensors:
      - binary_sensor.living_window_1
      - binary_sensor.living_window_2
      - binary_sensor.patio_door
    contact_action: pause  # pause, frost_protection, or none
    contact_delay: 120     # Seconds before taking action (default: 120)
```

### Actions

**pause** - Stop heating completely:
```python
if contact_open > contact_delay:
    turn_off_heater()
    pid_output = 0
```

- Use when: Brief ventilation, mild weather
- Pros: Maximum energy savings
- Cons: Temperature drops if open too long

**frost_protection** - Maintain minimum safe temperature:
```python
if contact_open > contact_delay:
    setpoint = 5°C  # Frost protection threshold
    continue_pid_control()
```

- Use when: Longer opening, cold weather
- Pros: Prevents freezing pipes, faster recovery
- Cons: Some energy use continues

**none** - No action (log only):
```python
if contact_open:
    log_warning("Contact sensor open, continuing heating")
    continue_pid_control()
```

- Use when: Monitoring only, complex manual automations
- Pros: Full control via automations
- Cons: No automatic protection

### Contact Delay

Grace period before action triggers:

```yaml
contact_delay: 120  # 2 minutes
```

**Why delay?**
- Prevents reaction to brief openings (checking weather, quick exit)
- Avoids unnecessary heater cycling
- Allows time to close window if accidental

**Typical values:**
- 60 seconds: Quick response, less tolerance
- 120 seconds: Balanced (default)
- 300 seconds: Tolerant of longer openings

### Grace Period for Learning

Contact sensor interruptions use grace period (5 minutes) to decide cycle validity:

```python
if contact_open_duration > 300:  # 5 minutes
    abort_cycle()  # Opening invalidates thermal model
else:
    continue_cycle()  # Brief opening, cycle still valid
```

This prevents learning from distorted cycles while tolerating quick openings.

### Multiple Sensors

All listed sensors are monitored:

```yaml
contact_sensors:
  - binary_sensor.window_1
  - binary_sensor.window_2
  - binary_sensor.door
```

**Logic:** Any sensor open → action triggers (after delay).

### State Attributes

```yaml
contact_sensors_open: ["binary_sensor.window_1"]
contact_action_active: true
contact_open_duration: 180  # seconds
```

## Humidity-Based Steam Detection

Detects shower steam in bathrooms and pauses heating to avoid wasting energy heating moisture-laden air. Resumes heating after humidity stabilizes.

### How It Works

**Detection algorithm:**
- Monitors humidity rate of change over a rolling window
- Triggers when spike ≥ `humidity_spike_threshold`% OR absolute ≥ `humidity_absolute_max`%
- Exit when humidity < `humidity_exit_threshold`% AND dropped ≥ `humidity_exit_drop`% from peak
- Ring buffer tracks humidity over `detection_window` for accurate rate calculation

**State machine:**
```
NORMAL ──(spike)──> PAUSED ──(drop)──> STABILIZING ──(delay)──> NORMAL
                    (off, decay)       (off)
```

**Energy savings:**
- Avoids heating air that will quickly escape through ventilation
- Prevents unnecessary cycling during short-duration steam events
- Allows integral term to decay during pause (~10%/min) to prevent stale buildup

### Configuration

Entity-level only (no domain-level configuration):

```yaml
climate:
  - platform: adaptive_climate
    name: Bathroom
    heater: switch.heating_bathroom
    target_sensor: sensor.temp_bathroom

    # Humidity detection
    humidity_sensor: sensor.bathroom_humidity
    humidity_spike_threshold: 15       # % rise to trigger (default: 15)
    humidity_absolute_max: 80          # % absolute cap (default: 80)
    humidity_detection_window: 300     # seconds for rate calc (default: 300)
    humidity_stabilization_delay: 300  # seconds after drop (default: 300)
    humidity_exit_threshold: 70        # % absolute for exit (default: 70)
    humidity_exit_drop: 5              # % drop from peak for exit (default: 5)
```

### Parameters

**Detection thresholds:**
- `humidity_spike_threshold`: Percentage rise that triggers pause (default: 15%)
- `humidity_absolute_max`: Absolute humidity cap that triggers pause (default: 80%)
- `humidity_detection_window`: Time window for rate calculation in seconds (default: 300s)

**Exit conditions:**
- `humidity_exit_threshold`: Absolute humidity level for exit consideration (default: 70%)
- `humidity_exit_drop`: Required drop from peak to exit (default: 5%)
- `humidity_stabilization_delay`: Wait time after exit conditions met (default: 300s)

### Safety Features

**Maximum pause duration:** 60 minutes
- Prevents indefinite pause if sensor fails or humidity stays high
- Heating resumes automatically after timeout

**Preheat interaction:**
- No preheat starts while paused (avoids conflict)
- Preheat can resume after stabilization

**Integral decay:**
- PID integral term decays ~10%/min during pause
- Prevents stale integral buildup from pre-shower conditions
- Allows fresh PID response after humidity clears

### Example Scenario

**Bathroom shower detection:**

```yaml
climate:
  - platform: adaptive_climate
    name: Bathroom
    humidity_sensor: sensor.bathroom_humidity
    humidity_spike_threshold: 15
    humidity_absolute_max: 75
```

**Timeline:**
1. 07:00 - Humidity at 45%, heating normally
2. 07:05 - Shower starts, humidity rises to 70% (+25%) in 5 minutes → PAUSED
3. 07:05-07:20 - Heating off, integral decay active
4. 07:20 - Shower ends, humidity at 75% (peak)
5. 07:25 - Humidity drops to 68% (< 70% threshold, 7% drop) → STABILIZING
6. 07:30 - Stabilization delay complete → NORMAL, heating resumes

**Energy saved:** ~15-25 minutes of unnecessary heating

### State Attributes

Visible in consolidated `status` attribute:

```yaml
status:
  state: "paused"
  conditions: ["humidity_spike"]
  resume_at: "2024-01-15T07:30:00+00:00"
  # Debug-only (when debug: true in domain config):
  humidity_peak: 75.0
```

## Heating Curves (Outdoor Compensation)

The Ke (outdoor compensation) parameter adjusts heating output based on outdoor temperature, reducing the work the integral term must do.

### Theory

**Without Ke:**
```
On a cold day, more heating needed → integral accumulates
On a warm day, less heating needed → integral decreases
Integral is always playing catch-up with weather
```

**With Ke:**
```
E = Ke × (target_temp - outdoor_temp) + Ke_wind × wind_speed × (target_temp - outdoor_temp)
PID output = P + I + D + E

Ke pre-compensates for outdoor temperature
Integral only handles residual error
Faster convergence, more stable control
```

### Configuration

```yaml
adaptive_climate:
  outdoor_sensor: sensor.outdoor_temp  # Enables Ke learning
  wind_speed_sensor: sensor.wind_speed_mps  # Optional, enables Ke_wind
```

Ke uses physics-based initialization and is fine-tuned after PID converges (see [Adaptive Learning](Adaptive-Learning#ke-learning-process) page).

### Initial Ke Values

Based on house energy rating:

| Energy Rating | Initial Ke | Rationale |
|---------------|-----------|-----------|
| A+++, A++, A+ | 0.003 | Excellent insulation, low outdoor impact |
| A | 0.004 | Very good insulation |
| B | 0.005 | Good insulation |
| C | 0.006 | Average insulation (typical new builds) |
| D | 0.007 | Below average insulation |
| E | 0.008 | Poor insulation |
| F | 0.009 | Very poor insulation |
| G | 0.010 | Extremely poor insulation |

### Wind Speed Sources

Wind speed for Ke_wind compensation uses a two-tier fallback:

1. **Primary**: Dedicated sensor via `wind_speed_sensor` (if configured)
2. **Fallback**: `weather_entity`'s `wind_speed` or `native_wind_speed` attribute

If neither is available, wind compensation defaults to 0 m/s (no effect).

**Configuration options:**

```yaml
# Option 1: Use weather entity (simplest - also enables solar gain)
adaptive_climate:
  weather_entity: weather.home  # Wind speed extracted automatically

# Option 2: Dedicated sensor (more accurate, higher update frequency)
adaptive_climate:
  wind_speed_sensor: sensor.outdoor_wind_speed
  weather_entity: weather.home  # Still needed for solar gain
```

### Wind Compensation

Wind amplifies heat loss, particularly through windows:

```python
base_ke_wind = 0.02  # per m/s wind speed

# Adjust for energy rating
energy_factor = {
    'A+++': 0.5, 'A++': 0.6, 'A+': 0.7, 'A': 0.8,
    'B': 1.0, 'C': 1.2, 'D': 1.4, 'E': 1.6, 'F': 1.8, 'G': 2.0
}

# Adjust for window area
window_factor = 1.0 + (window_area_m2 / zone_area_m2) * 0.3

Ke_wind = base_ke_wind × energy_factor × window_factor
```

**Example:**
- House rating: B (factor 1.0)
- Zone: 20 m² with 4 m² windows (factor 1.06)
- Ke_wind = 0.02 × 1.0 × 1.06 = 0.0212

**On a 10 m/s (36 km/h) wind day:**
```
Wind compensation = 0.0212 × 10 × (20 - 0) = 4.24% additional output
```

### Learning Process

Ke learning runs automatically in phases:

1. **Startup**: Physics-based Ke calculated from energy rating, window area, heating type
2. **Waiting**: Ke learning remains disabled until PID converges (3 consecutive converged cycles)
3. **Enablement**: When PID converges, Ke learning auto-enables and physics-based Ke is applied
4. **Phase 1** (steady state): System records observations when at steady state (5+ min at target)
5. **Phase 2** (ongoing): Ke fine-tuned via correlation analysis (5+ observations, 48h cooldown)

**Why wait for PID convergence?**
- Ke observations require stable PID control to be meaningful
- If Kp/Ki/Kd are still adjusting, outdoor correlations are unreliable
- Physics-based Ke provides good starting point until learning begins

See [Adaptive Learning - Ke Learning Process](Adaptive-Learning#ke-learning-process) for details.

### Verification

**Check Ke values:**
```yaml
# Climate entity attributes
ke: 0.0045
ke_wind: 0.0212
external_term: 1.2  # Current E contribution (%)
```

**Check learning progress:**
```yaml
ke_first_convergence_progress: 100  # 0-100%
ke_first_converged: true
ke_learning_cycles: 15
```

## Setpoint Feedforward

Intelligently boosts or decays the PID integral term when setpoint changes, reducing overshoot/undershoot and saving energy.

### The Problem

Standard PID uses **Proportional-on-Measurement (P-on-M)** to eliminate setpoint kicks (sudden output changes when you adjust temperature). However, P-on-M makes the controller sluggish when responding to setpoint changes - it relies entirely on integral accumulation, which is slow.

**Without setpoint feedforward:**
- Increase setpoint by 2°C → slow ramp up, user may increase again → overshoot
- Decrease setpoint by 2°C → slow ramp down, integral still high → continued heating → overshoot

**Result:** Wasted energy and poor comfort.

### The Solution

Setpoint feedforward detects setpoint changes and pre-loads the integral term:

- **Setpoint INCREASE**: Add boost to integral → faster response, less undershoot
- **Setpoint DECREASE**: Decay integral → faster response, less overshoot

### How It Works

**Detection:**
- Monitors setpoint changes with debouncing (5 second window)
- Accumulates rapid clicks (5 clicks in 3s → single boost for total delta)

**Boost calculation (setpoint increase):**
```python
boost = min(delta * boost_factor, max(integral * 0.5, 15.0))
integral += boost
```

**Decay calculation (setpoint decrease):**
```python
integral *= max(0.3, 1.0 - abs(delta) * decay_rate)
```

**Skip conditions:**
- `abs(delta) < 0.3°C` - Change too small to matter
- Night setback active - Already has reduced setpoint
- Humidity/contact pause active - Waiting for resume

### Configuration

```yaml
climate:
  - platform: adaptive_climate
    name: Living Room
    heater: switch.heating_living_room
    target_sensor: sensor.temp_living_room

    setpoint_boost: true          # Enable (default: true)
    setpoint_boost_factor: 25.0   # Override factor (optional)
    setpoint_debounce: 5          # Debounce window seconds (default: 5)
```

### Heating Type Defaults

Different heating systems have different thermal mass, so boost/decay factors vary:

| Heating Type | Boost Factor | Decay Rate | Rationale |
|--------------|--------------|------------|-----------|
| floor_hydronic | 25.0 | 0.15 | High mass, needs strong boost |
| radiator | 18.0 | 0.20 | Moderate mass |
| convector | 12.0 | 0.25 | Low mass, responds quickly |
| forced_air | 8.0 | 0.30 | Very low mass, minimal boost needed |

### Energy Savings

**Scenario 1: User increases setpoint**
- Without feedforward: 30 min to reach target, user increases again → overshoot → 10 min extra heating
- With feedforward: 15 min to reach target, no second adjustment → save 10 min

**Scenario 2: User decreases setpoint**
- Without feedforward: Integral still high, heater runs 15 min extra → overshoot → window opened
- With feedforward: Integral decays, heater stops quickly → minimal overshoot

**Typical savings:** 10-20% reduction in setpoint-change-related overshoot/undershoot cycles.

### Example

**Floor hydronic system (boost_factor=25.0):**

User increases setpoint from 20°C to 22°C (delta=2.0°C):
```
Current integral: 10.0
Boost: min(2.0 * 25.0, max(10.0 * 0.5, 15.0)) = min(50.0, 15.0) = 15.0
New integral: 10.0 + 15.0 = 25.0
```

Result: Heating output increases immediately, reaching target 10-15 minutes faster.

### State Attributes

No dedicated attributes - changes are reflected in standard PID state:

```yaml
integral: 25.0  # After boost applied
control_output: 45.0  # Increased output
```

## Auto Mode Switching

House-wide automatic HVAC mode switching (HEAT/COOL) based on outdoor temperature vs zone setpoints, with seasonal locking and forecast lookahead.

### How It Works

**Basic logic:**
- Outdoor temp < median setpoint - threshold → HEAT
- Outdoor temp > median setpoint + threshold → COOL
- In between → stay in current mode (hysteresis)

**Season locking:**
- Winter (forecast median < 12°C) → only HEAT allowed
- Summer (forecast median > 18°C) → only COOL allowed
- Shoulder (12-18°C) → both allowed

**Forecast override:**
- When in hysteresis zone, checks forecast for next N hours
- If forecast shows trend past threshold, switches proactively

### Configuration

Domain-level only:

```yaml
adaptive_climate:
  weather_entity: weather.home  # Required for forecast
  auto_mode_switching:
    enabled: true
    threshold: 2.0              # °C delta from median setpoint (default: 2.0)
    min_switch_interval: 3600   # seconds between switches (default: 1 hour)
    forecast_hours: 6           # lookahead hours (default: 6)
    season_thresholds:
      winter_below: 12.0        # forecast median < this = winter
      summer_above: 18.0        # forecast median > this = summer
```

### Parameters

**threshold:**
- Temperature delta from median setpoint for mode switching
- Larger = more hysteresis, less frequent switching
- Smaller = more responsive, may switch more often
- Default: 2.0°C

**min_switch_interval:**
- Minimum time between mode switches
- Prevents rapid cycling
- Default: 3600s (1 hour)

**forecast_hours:**
- How far ahead to check forecast
- Enables proactive switching before conditions change
- Default: 6 hours

**season_thresholds:**
- Define winter/summer boundaries
- winter_below: Below this = locked to HEAT
- summer_above: Above this = locked to COOL
- Defaults: 12.0°C / 18.0°C

### Energy Savings

**Prevents mode conflicts:**
- Without auto-switching: Some zones in HEAT, others in COOL → central controller confusion
- With auto-switching: All zones switch together → efficient operation

**Proactive switching:**
- Forecast shows cold front arriving in 4 hours → switch to HEAT early
- Avoids scrambling to heat when temp already dropped

**Shoulder season optimization:**
- Outdoor 15°C, setpoints 20°C → HEAT
- Outdoor 15°C, setpoints 12°C → stay in current mode (hysteresis)

**Typical savings:** 5-10% reduction in mode-switching-related inefficiency.

### Example Scenarios

**Scenario 1: Spring morning**
```
Time: 06:00
Outdoor: 8°C
Median setpoint: 20°C
Forecast (6h median): 16°C
Action: HEAT (8°C < 20°C - 2°C)
Season: Shoulder (12-18°C forecast) → both modes allowed
```

**Scenario 2: Fall afternoon**
```
Time: 14:00
Outdoor: 18°C
Median setpoint: 20°C
Current mode: HEAT
Hysteresis zone: 18°C to 22°C
Forecast (6h median): 14°C
Action: Stay in HEAT (forecast shows cooling, no switch needed)
```

**Scenario 3: Summer heat wave**
```
Time: 10:00
Outdoor: 28°C
Median setpoint: 22°C
Forecast (6h median): 30°C
Action: COOL (28°C > 22°C + 2°C)
Season: Summer (30°C > 18°C) → COOL locked
```

### Integration

**Coordinator:**
- Listens to outdoor temperature changes from weather entity
- Calculates median setpoint across all zones
- Propagates mode to all non-OFF zones via service calls

**Zone behavior:**
- Individual zones cannot override auto mode switching
- Turning zone OFF does not affect other zones
- Turning zone back ON inherits current house mode

### State Attributes

House-level (visible in coordinator attributes):

```yaml
auto_mode_switching_enabled: true
current_hvac_mode: heat
outdoor_temperature: 8.0
median_setpoint: 20.0
season_lock: "winter"
next_switch_allowed_at: "2024-01-15T11:00:00+00:00"
```

## Vacation Mode

Frost protection mode when away for extended periods.

### Activation

```yaml
service: adaptive_climate.set_vacation_mode
data:
  enabled: true
  target_temp: 12  # Frost protection temperature
```

### Behavior

**When enabled:**
- All zones switch to vacation setpoint (default 12°C)
- Adaptive learning disabled (vacation cycles not representative)
- PID continues controlling to vacation setpoint
- Prevents frozen pipes and mold

**When disabled:**
```yaml
service: adaptive_climate.set_vacation_mode
data:
  enabled: false
```

- Zones return to previous setpoints
- Adaptive learning re-enabled
- Normal operation resumes

### Recommended Settings

**Frost protection only:**
```yaml
target_temp: 10  # Minimum safe temperature
```

**Light protection (plants, humidity):**
```yaml
target_temp: 15  # Prevent excessive cold
```

**Short absence (weekend):**
Don't use vacation mode, use Away preset instead:
```yaml
service: climate.set_preset_mode
target:
  entity_id: climate.living_room
data:
  preset_mode: away
```

### State Attributes

```yaml
vacation_mode: true
vacation_temp: 12
learning_disabled: true
```

### Automation Example

**Enable vacation mode via presence detection:**

```yaml
automation:
  - alias: Enable Vacation Mode
    trigger:
      - platform: state
        entity_id: input_boolean.vacation_mode
        to: "on"
    action:
      - service: adaptive_climate.set_vacation_mode
        data:
          enabled: true
          target_temp: 12

  - alias: Disable Vacation Mode
    trigger:
      - platform: state
        entity_id: input_boolean.vacation_mode
        to: "off"
    action:
      - service: adaptive_climate.set_vacation_mode
        data:
          enabled: false
```

---

**Quick Reference - Energy Features:**

| Feature | Energy Impact | Configuration Level | Default |
|---------|---------------|---------------------|---------|
| Night Setback | High (10-30%) | Entity | Manual |
| Preheat Learning | Medium (5-15%) | Entity | Auto when recovery_deadline set |
| Humidity Detection | Low (2-5%) | Entity | Manual |
| Ke (Outdoor Comp) | Medium (5-15%) | Domain + Entity | Auto when outdoor_sensor set |
| Setpoint Feedforward | Low (5-10%) | Entity | Enabled |
| Auto Mode Switching | Low-Medium (5-10%) | Domain | Manual |
| Contact Sensors | Variable | Entity | Manual |
| Solar Recovery | Low (2-8%) | Entity | Auto when window_orientation set |

---

[← Back to Multi-Zone Coordination](Multi-Zone-Coordination) | [Next: Actuator Wear Tracking →](Actuator-Wear-Tracking)
