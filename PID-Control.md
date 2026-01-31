# PID Control

PID (Proportional-Integral-Derivative) control is the mathematical foundation of the Adaptive Climate. This page explains how PID works in thermostats, the five control terms (P, I, D, E, F), and the different control modes.

## Table of Contents
- [How PID Works in Thermostats](#how-pid-works-in-thermostats)
- [The Five Control Terms](#the-five-control-terms)
- [Setpoint Feedforward (User-Initiated Changes)](#setpoint-feedforward-user-initiated-changes)
- [PWM Mode vs Valve Control](#pwm-mode-vs-valve-control)
- [Output Clamping and Integral Limits](#output-clamping-and-integral-limits)
- [Integral Clamping with External Term](#integral-clamping-with-external-term)
- [Transport Delay (Dead Time) Handling](#transport-delay-dead-time-handling)
- [Heating Type Base Values](#heating-type-base-values)
- [Floor Construction Impact on PID](#floor-construction-impact-on-pid)
- [Code Examples](#code-examples)

## How PID Works in Thermostats

A PID controller continuously calculates an error value as the difference between a desired setpoint (target temperature) and a measured process variable (current temperature). The controller attempts to minimize this error by adjusting the process control inputs (heater power).

The PID controller output is a combination of five terms:

```
Output = P + I + D + E - F
```

Where:
- **P (Proportional)**: Responds to measurement changes (P-on-M)
- **I (Integral)**: Responds to accumulated error over time
- **D (Derivative)**: Responds to rate of change of measurement
- **E (External)**: Responds to outdoor temperature and wind (outdoor compensation)
- **F (Feedforward)**: Responds to thermal coupling from neighboring zones

Each term is calculated every control cycle and combined to produce a power output value from 0-100%.

The controller runs in the main control loop, calculating output every time the temperature sensor updates (or at the configured `sampling_period` if set).

## The Five Control Terms

### P - Proportional Term

The proportional term responds to changes in the measured temperature. The Adaptive Climate uses Proportional-on-Measurement (P-on-M), which provides smoother control for comfort applications.

**Formula (P-on-M):**
```
P = -Kp × (measurement - last_measurement)
```

**Characteristics:**
- Responds to measurement changes, not setpoint changes
- No output spike when user adjusts setpoint (smooth transitions)
- Integral term handles setpoint tracking
- Typical range: Kp = 0.3 to 1.2 depending on heating type

**Example:**
```
Temperature rose 0.2°C since last sample, Kp = 0.5
P = -0.5 × 0.2 = -0.1 (reduces output as temp rises toward setpoint)
```

### I - Integral Term

The integral term accumulates error over time. It eliminates steady-state error by continuously increasing output until the error is zero.

**Formula:**
```
I = I_previous + (Ki × error × dt)
```

**Characteristics:**
- Removes steady-state offset (ensures exact setpoint is reached)
- Accumulates slowly to avoid "integral wind-up"
- Can cause overshoot if too aggressive
- Subject to anti-wind-up clamping (see below)
- Typical range: Ki = 0.012 to 0.08 depending on heating type

**Example:**
```
Error = 0.5°C sustained for 10 minutes, Ki = 0.02
I accumulates: 0.02 × 0.5 × 10 = 0.1 (per minute)
```

**Integral Windup Protection:**
- Integral term is clamped to prevent excessive accumulation
- Clamping limits: `I_min = output_min - E - F`, `I_max = output_max - E - F`
- Ensures total output (P+I+D+E-F) stays within bounds
- Back-calculation anti-windup: prevents accumulation when saturated AND error drives further saturation
- Allows wind-down when error opposes saturation direction

**Asymmetric Integral Decay (Overhang Handling):**

Thermal overhang occurs when temperature overshoots setpoint due to thermal mass (especially in floor heating). The PID uses asymmetric integral decay to accelerate recovery:

- **Normal conditions**: Standard integral accumulation (multiplier = 1.0)
- **Overhang conditions**: Accelerated decay (multiplier > 1.0, configurable)
  - Positive integral (was heating) + negative error (temp above setpoint)
  - Negative integral (was cooling) + positive error (temp below setpoint)

**Exponential decay option**: Can apply additional exponential decay during overhang (`integral *= exp(-dt/tau)`), providing aggressive decay that naturally slows as integral approaches zero.

**Progressive tolerance-based decay (safety net)**: For untuned systems (auto_apply_count == 0), applies progressive decay when:
1. Integral exceeds heating-type threshold (floor: 30%, radiator: 40%, convector: 50%, forced_air: 60%)
2. Temperature within tolerance zone (approaching setpoint)
3. Progress through tolerance zone shapes decay curve (heating-type specific exponent)

This prevents overshoot in untuned systems while allowing learned parameters to operate freely after first auto-apply.

### Transport Delay (Dead Time) Handling

In hydronic heating systems with long pipe runs, there's a transport delay (dead time) between when heat is delivered at the source and when the zone sensor detects a temperature change. During this period, the PID integral would normally wind up excessively.

**Dead Time Compensation:**
- During transport delay, integral accumulates at **25% of normal rate**
- Prevents overshoot from integral windup during dead time
- Normal rate resumes once transport delay expires

**Behavior:**
```
if elapsed_time < transport_delay:
    integral += Ki × error × dt × 0.25  # Reduced rate
else:
    integral += Ki × error × dt × 1.0   # Normal rate
```

**When Dead Time Applies:**
- Zone starts heating AND manifold was cold (inactive > 5 minutes)
- Ends when: elapsed time ≥ calculated transport_delay
- Resets when: heater turns off

See [Configuration Reference - Manifold Transport Delay](Configuration-Reference#manifold-transport-delay-parameters) for setup.

### D - Derivative Term

The derivative term responds to the rate of change of the measurement. It provides damping to reduce overshoot and oscillations.

**Formula:**
```
D = Kd × (measurement - last_measurement) / dt
```

**Characteristics:**
- Predicts future error based on current trend
- Reduces overshoot and settling time
- Dampens oscillations around setpoint
- Sensitive to measurement noise
- Typical range: Kd = 2.0 to 7.0 depending on heating type

**Example:**
```
Temperature rising at 0.5°C/min, Kd = 3.0
D = 3.0 × 0.5 = 1.5 (negative contribution to slow down heating)
```

**Derivative Filtering:**

The derivative term uses an EMA (Exponential Moving Average) filter to reduce sensor noise amplification:
- Filter alpha (default: 0.15) controls smoothing strength
- Lower alpha = more filtering (reduces noise but slower response)
- Alpha = 1.0 disables filtering (raw derivative, sensitive to noise)
- Formula: `D_filtered = alpha × D_raw + (1 - alpha) × D_filtered_prev`

This prevents derivative spikes from sensor noise while maintaining adequate damping.

**Timing Threshold:**

To prevent spikes from rapid non-sensor calls (external sensors, contact sensors, periodic loops), the PID controller only updates integral and derivative terms when `dt >= 5 seconds`:
- Below threshold: I and D freeze at last values
- Above threshold: Normal accumulation/calculation
- Rationale: 5s allows 5s sensor intervals, provides 5:1 SNR for 0.1°C noise

This ensures stable control even with multiple event sources triggering calculations.

### E - External Term (Outdoor Compensation)

The external term (Ke) compensates for outdoor temperature changes, reducing the workload on the integral term.

**Formula:**
```
E = Ke × (setpoint - outdoor_temp) + Ke_wind × wind_speed × (setpoint - outdoor_temp)
```

**Characteristics:**
- Acts like a fast-responding integral term
- Reduces reliance on I term for weather changes
- Physics-based init, then fine-tuned after PID converges (3 cycles + 5 observations)
- Wind compensation (Ke_wind) amplifies effect based on wind speed
- Typical range: Ke = 0.001 to 0.006 (after v0.7.0 scaling change)

**Example:**
```
Indoor setpoint = 20°C, Outdoor = 0°C, Ke = 0.003
E = 0.003 × (20 - 0) = 0.06 (6% base heating power from outdoor compensation)
```

**Outdoor Temperature Lag:**

The outdoor temperature is filtered through an EMA to model thermal lag (building envelope doesn't respond instantly to outdoor changes):
- Default lag tau: 4.0 hours (building responds slowly)
- Formula: `outdoor_lagged = alpha × outdoor_raw + (1 - alpha) × outdoor_lagged_prev`
- Alpha = `dt / (tau × 3600)` (time-weighted, slower updates = less influence)
- First reading initializes filter (no warmup needed)

This prevents the E term from overreacting to momentary outdoor temperature spikes.

**Ke Learning:**

When `outdoor_sensor` is configured, the system uses physics-based initialization, then fine-tunes Ke after PID converges:
- Physics-based Ke calculated from energy rating, window area, heating type at startup
- Ke learning disabled until PID converges (6+ cycles, then 3 consecutive good cycles)
- Correlation analysis of outdoor temp vs PID output at steady state
- Requires 5+ observations over ≥5°C outdoor temp range
- Rate limited: adjustments every 48 hours max
- No configuration needed—enabled by default when `outdoor_sensor` configured at system level

**Wind Compensation:**

Wind speed amplifies heat loss, requiring additional heating power:
- Ke_wind scales outdoor compensation based on wind speed (m/s)
- Base value: 0.02 per m/s, adjusted for energy rating and window exposure
- Configure via `wind_speed_sensor`, or automatically extracted from `weather_entity`
- Gracefully degrades if neither is available (treats as 0 m/s)

Both Ke and Ke_wind are learned automatically. No manual tuning required—just configure `outdoor_sensor` (and optionally `wind_speed_sensor`) at the system level and all zones will automatically use them.

### F - Feedforward Term (Thermal Coupling Compensation)

The feedforward term compensates for thermal coupling between zones, reducing heating demand when neighboring zones are providing heat transfer.

**Formula:**
```
F = feedforward_value (in %)
```

**Characteristics:**
- Set by thermal groups coordinator based on neighbor zone outputs
- Subtracted from PID output (reduces heating demand)
- Prevents overheating in zones receiving heat from neighbors
- Zero when thermal coupling is disabled or no neighboring zones are active
- Accounts for in integral clamping to ensure output stays in bounds

**Example:**
```
Neighboring zones providing 15% heat transfer to this zone
F = 15.0 (reduces this zone's heating output by 15%)
```

**Thermal Coupling:**

Thermal coupling is configured via thermal groups at the domain level:
- Leader zones heat the space, follower zones receive thermal coupling
- Feedforward calculated from leader zone outputs and coupling coefficients
- Integral clamping adjusted: `I_max = output_max - E - F`

See [Multi-Zone Coordination - Thermal Groups](Multi-Zone-Coordination#thermal-groups) for configuration details.

## Setpoint Feedforward (User-Initiated Changes)

**Note:** This is distinct from the F (feedforward) term above. This feature manipulates the integral term directly in response to user setpoint changes, while the F term is a separate PID output term.

Setpoint feedforward detects user-initiated setpoint changes and applies integral boost (for increases) or decay (for decreases) to accelerate PID response. P-on-M eliminates setpoint kicks but causes sluggish response—this compensates by pre-loading the integral term.

**Configuration (entity-level):**
```yaml
climate:
  - platform: adaptive_climate
    setpoint_boost: true          # Enable setpoint feedforward (default: true)
    setpoint_boost_factor: 25.0   # Override default factor (optional)
    setpoint_debounce: 5          # Debounce window in seconds (default: 5)
```

**Behavior:**
- **Debounces rapid clicks**: 5 clicks in 3s → single boost for accumulated delta
- **Boost on setpoint INCREASE**: `boost = min(delta * factor, max(integral * 0.5, 15.0))`
- **Decay on setpoint DECREASE**: `integral *= max(0.3, 1.0 - abs(delta) * decay_rate)`

**Skip conditions:**
- `abs(delta) < 0.3°C` (too small to matter)
- Night setback active (already using reduced setpoint)

**Heating type factors:**

| Type | boost_factor | decay_rate |
|------|--------------|------------|
| floor_hydronic | 25.0 | 0.15 |
| radiator | 18.0 | 0.20 |
| convector | 12.0 | 0.25 |
| forced_air | 8.0 | 0.30 |

Higher thermal mass systems get larger boost factors (slower response needs more help) and lower decay rates (more conservative decay to avoid overcorrection).

## PWM Mode vs Valve Control

The Adaptive Climate supports two fundamentally different actuator control methods.

### PWM Mode (Pulse Width Modulation)

PWM mode is for on/off devices like switches, relays, and contactors. The PID output (0-100%) is converted to on/off cycling.

**How it works:**
1. PID controller calculates output percentage (0-100%)
2. HeaterController converts to on/off timing within PWM period
3. Example: 60% output with 15-min period → 9 min ON, 6 min OFF
4. Cycle repeats continuously to maintain average power

**Configuration:**
```yaml
climate:
  - platform: adaptive_climate
    heater: switch.heating_living_room
    pwm: "00:15:00"  # 15-minute PWM period
```

**PWM Period by Heating Type:**

| Heating Type | Default PWM Period | Rationale |
|--------------|-------------------|-----------|
| `floor_hydronic` | 15 min | Very high thermal mass, slow response |
| `radiator` | 10 min | High thermal mass, moderate response |
| `convector` | 5 min | Moderate thermal mass, faster response |
| `forced_air` | 3 min | Low thermal mass, fast response |

**Characteristics:**
- Simple on/off devices (cheaper, more reliable)
- Actuator wear from frequent cycling (track with `heater_rated_cycles`)
- PWM period should match system thermal lag
- Too short = excessive cycling, too long = temperature oscillations

**Minimum Cycle Duration:**
```yaml
climate:
  - platform: adaptive_climate
    min_cycle_duration: 00:03:00  # Minimum 3 min ON time
    min_off_cycle_duration: 00:02:00  # Minimum 2 min OFF time
```

These parameters prevent excessive actuator wear from rapid cycling.

### Valve Control Mode

Valve control mode is for proportional actuators like motorized valves, dampers, and variable-speed devices.

**How it works:**
1. PID controller calculates output percentage (0-100%)
2. HeaterController directly sets valve position
3. No on/off cycling - smooth continuous control

**Configuration:**
```yaml
climate:
  - platform: adaptive_climate
    heater: climate.valve_actuator  # Or number entity
    pwm: 0  # Disable PWM, use direct valve control
```

**Characteristics:**
- Direct proportional control (no cycling)
- Less actuator wear (but valves have shorter lifetimes than contactors)
- Smoother temperature control
- Requires proportional actuators (more expensive)
- Better for systems with low thermal mass

**Use cases:**
- Motorized zone valves
- Fan coil unit valves
- Variable-speed pumps
- Any actuator accepting 0-100% input

### Demand Switch (Mode-Independent)

The `demand_switch` parameter is for actuators that control flow regardless of heating/cooling mode (e.g., fan coil units, shared hydronic loops).

**Configuration:**
```yaml
climate:
  - platform: adaptive_climate
    demand_switch: switch.fcunit_valve  # Active in both heat and cool modes
    pwm: 0  # Can be PWM or valve control
```

**Difference from heater/cooler:**
- `heater`: Only active in heat mode
- `cooler`: Only active in cool mode
- `demand_switch`: Active in both modes (controlled by PID output in all modes)

Unlike `heater` (active only in heat mode) or `cooler` (active only in cool mode), `demand_switch` is controlled in both modes—useful when the same valve regulates flow from a shared hot/cold source.

### Comparison

| Aspect | PWM Mode | Valve Mode |
|--------|----------|------------|
| Output device | On/off switch | Modulating valve |
| Control signal | Binary (on/off) | Analog (0-100%) |
| Timing | Cyclic within PWM period | Continuous |
| Actuator wear | Higher (cycling) | Lower (positioning) |
| Response time | Depends on PWM period | Immediate |
| Cost | Lower (switches) | Higher (valves) |
| Configuration | `pwm: 00:15:00` | `pwm: 0` |

## Output Clamping and Integral Limits

The PID controller implements multiple levels of output limiting to ensure safe operation and prevent integral wind-up.

### Output Limits

**Hard limits (configured):**
```yaml
climate:
  - platform: adaptive_climate
    output_min: 0     # Minimum PID output
    output_max: 100   # Maximum PID output
```

These define the theoretical range of PID output values.

**Clamping limits (narrower safety bounds):**
```yaml
    out_clamp_low: 0    # Lower clamp limit
    out_clamp_high: 100 # Upper clamp limit
```

**Purpose:**
- Prevent output from exceeding safe operating ranges
- Useful for systems with physical limitations
- Example: Limit valve to 80% max if fully open causes problems

**Application:**
```
Output = clamp(P + I + D + E, out_clamp_low, out_clamp_high)
```

### Integral Anti-Wind-Up

Wind-up occurs when the integral term accumulates beyond useful values (e.g., during prolonged errors like startup). The controller uses back-calculation to prevent this.

**Basic clamping:**
```
I_max = output_max
I_min = output_min
I = clamp(I_previous + Ki × error × dt, I_min, I_max)
```

**Issue:** This allows I to saturate, slowing recovery when error reverses.

**Solution:** Anti-wind-up back-calculation adjusts the integral when output is clamped:
```python
if output > output_max:
    # Output saturated high, reduce integral
    I = I - (output - output_max)
elif output < output_min:
    # Output saturated low, increase integral
    I = I + (output_min - output)
```

### Clamping Hierarchy

Output clamping is applied in this order:

1. **PID Calculation**: `P + I + D + E`
2. **Output Range**: Limit to `[output_min, output_max]`
3. **Clamp Limits**: Apply `[out_clamp_low, out_clamp_high]`
4. **Sensor Stall Check**: Use `output_safety` if sensor failed
5. **Final Output**: Send to HeaterController

### Safety Output

Fallback output when sensor fails:

```yaml
climate:
  - platform: adaptive_climate
    sensor_stall: 06:00:00  # Sensor timeout
    output_safety: 5.0      # Safety output (%)
```

When the temperature sensor hasn't updated for `sensor_stall` duration, the controller switches to `output_safety` to prevent uncontrolled heating/cooling.

### Output Precision

Control decimal precision in output values:

```yaml
climate:
  - platform: adaptive_climate
    output_precision: 1  # 1 decimal place (e.g., 45.3%)
```

Useful for:
- Reducing log noise (fewer insignificant changes)
- Matching actuator precision (some valves only accept integer percentages)

## Integral Clamping with External Term

Version 0.7.0 introduced improved integral clamping to work correctly with the outdoor compensation (E) term.

### The Challenge

The total PID output is:
```
Total = P + I + D + E
```

This total must respect the configured output bounds:
```
output_min ≤ Total ≤ output_max
```

If we only clamp the integral term to `[output_min, output_max]`, the external term E can push the total output out of bounds.

### The Solution (v0.7.0+)

The integral term is clamped dynamically based on the external term:

```python
I_max = output_max - E
I_min = output_min - E
```

This ensures:
```
P + I + D + E ≤ output_max
```

Because:
```
I ≤ I_max = output_max - E
Therefore: I + E ≤ output_max
```

**Formula:**
```
I_max = out_max - E
I_min = out_min - E
```

**Rationale:**
Ensures that `P + I + D + E` respects configured output bounds. The integral headroom is reduced by the E term contribution.

### Practical Impact

**Before v0.7.0:**
- Ke values were 0.1-1.3 (large)
- E term could contribute 10-50% of output range
- This "stole" integral headroom, causing underheating in extreme cold
- Example: Ke=0.5, outdoor=-10°C, setpoint=20°C → E=15% → only 85% headroom for I

**After v0.7.0 (Ke scaling change):**
- Ke values reduced 100x to 0.001-0.013 (small)
- E term typically contributes <1% of output range
- This leaves >99% headroom for integral term
- Example: Ke=0.005, outdoor=-10°C, setpoint=20°C → E=0.15% → 99.85% headroom for I

**Impact:**
The v0.7.0 scaling change resolved the pre-v0.7.0 issue where large Ke values would steal integral headroom, causing underheating in extreme cold conditions. The external term now provides outdoor compensation without limiting the integral's ability to accumulate and reach setpoint.

### Example

**Scenario:** Cold winter day, outdoor temp = -10°C, setpoint = 20°C

**Old behavior (v0.6.x):**
```
Ke = 0.5
E = 0.5 × (20 - (-10)) = 15%
I_max = 100 - 15 = 85%
Integral headroom: Only 85% available
```

**New behavior (v0.7.0+):**
```
Ke = 0.005
E = 0.005 × (20 - (-10)) = 0.15%
I_max = 100 - 0.15 = 99.85%
Integral headroom: Nearly full 100% available
```

The integral term now has almost the entire output range to work with, ensuring adequate heating power even in extreme cold.

### Verification

Check integral clamping in action:

1. Enable debug mode:
```yaml
adaptive_climate:
  debug: true
```

2. Check climate entity attributes:
```yaml
integral_term: 45.3
external_term: 0.2
integral_max: 99.8  # output_max - E
integral_min: -0.2  # output_min - E
```

The `integral_max` and `integral_min` attributes show the dynamic clamping limits.

## Heating Type Base Values

The `heating_type` parameter determines initial PID values using empirical base values calibrated from real-world HVAC systems. These values are adjusted ±30% based on zone thermal time constant (volume and window area).

| Type | Description | Kp | Ki | Kd | PWM Period |
|------|-------------|-----|-------|-----|------------|
| `floor_hydronic` | Underfloor water heating | 0.3 | 0.012 | 7.0 | 15 min |
| `radiator` | Traditional radiators | 0.5 | 0.02 | 5.0 | 10 min |
| `convector` | Convection heaters | 0.8 | 0.04 | 3.0 | 5 min |
| `forced_air` | Forced air / HVAC | 1.2 | 0.08 | 2.0 | 3 min |

**Characteristics:**
- **Floor hydronic**: Very low Ki to avoid integral wind-up, high Kd to dampen slow oscillations
- **Radiator**: Conservative values for moderate thermal mass
- **Convector**: Baseline values (1.0x modifier)
- **Forced air**: Aggressive values for fast-responding systems

**Physics-based adjustment:**

Values are scaled based on thermal time constant:
```
tau = (zone_volume × air_density × specific_heat) / (window_area × u_value)
```

- Higher tau (slow system) → more conservative PID values
- Lower tau (fast system) → more aggressive PID values

**No manual tuning required:** These empirical values are automatically refined through adaptive learning after 3+ heating cycles. Initial values come from the lookup table, then adaptive learning adjusts them based on actual performance.

## Floor Construction Impact on PID

For `floor_hydronic` systems, the optional `floor_construction` parameter adjusts the thermal time constant (tau) based on actual floor mass. This directly influences the physics-based PID initialization.

### Effects on PID Parameters

| Floor Characteristic | Effect on Tau | PID Impact |
|---------------------|---------------|------------|
| **Heavier floors** (thick screed, tile) | Higher tau | More conservative Kp/Ki, higher Kd |
| **Lighter floors** (thin screed, carpet) | Lower tau | More responsive Kp/Ki, lower Kd |
| **Tight pipe spacing** (100mm) | Lower tau | Faster response, more aggressive tuning |
| **Wide pipe spacing** (300mm) | Higher tau | Slower response, more conservative tuning |

### Tau Modifier Calculation

The tau modifier adjusts the base thermal time constant based on actual floor mass relative to a reference configuration:

```
tau_modifier = (floor_thermal_mass / reference_mass) / pipe_spacing_efficiency
```

Where:
- `floor_thermal_mass = Σ(thickness_m × area_m² × density × specific_heat)` for all layers
- `reference_mass` = thermal mass of 50mm cement screed
- `pipe_spacing_efficiency` = efficiency factor from pipe spacing (0.68 to 0.92)

### Reference Configuration

The baseline (tau_modifier = 1.0) is:
- 50mm cement screed
- 150mm pipe spacing

### Example Calculations

**Heavy floor (tile + thick screed):**
- 10mm ceramic tile + 70mm cement screed at 150mm spacing
- Total mass ≈1.4× reference mass
- tau_modifier = 1.4 / 0.87 ≈ 1.61
- Result: 61% slower response, more conservative PID

**Light floor (carpet + thin screed):**
- 8mm carpet + 35mm lightweight screed at 100mm spacing
- Total mass ≈0.4× reference mass
- tau_modifier = 0.4 / 0.92 ≈ 0.43
- Result: 57% faster response, more aggressive PID

### Practical Impact

| Tau Modifier | System Response | PID Behavior |
|--------------|-----------------|--------------|
| < 0.8 | Fast (light floor) | Higher Kp, faster integral action |
| 0.8 - 1.2 | Normal | Baseline tuning |
| 1.2 - 1.6 | Slow (heavy floor) | Lower Kp, slower integral action, higher Kd |
| > 1.6 | Very slow | Very conservative, prioritizes stability |

### Why Specify Floor Construction?

Without floor construction data, the system uses default assumptions. Specifying actual construction:

1. **Prevents overshoot** in heavy floors (thick stone/tile) by using conservative initial tuning
2. **Improves responsiveness** in light floors (carpet/thin screed) by using more aggressive tuning
3. **Reduces learning time** by starting closer to optimal PID values
4. **Accounts for pipe spacing** which affects heat distribution uniformity

See [Configuration Reference - Floor Construction](Configuration-Reference#floor-construction-parameters) for configuration details and material libraries.

## Code Examples

### Creating a PID controller

```python
from custom_components.adaptive_climate.pid_controller import PID

pid = PID(
    kp=0.5,           # Proportional gain
    ki=0.02,          # Integral gain
    kd=5.0,           # Derivative gain
    ke=0.003,         # Outdoor compensation gain
    ke_wind=0.02,     # Wind compensation gain (per m/s)
    out_min=0,        # Minimum output
    out_max=100,      # Maximum output
    heating_type="radiator",  # Heating system type
)
```

### Calculating PID output

```python
import time

# Basic calculation (no outdoor/wind compensation)
output, changed = pid.calc(
    input_val=19.2,      # Current temperature (°C)
    set_point=20.5,      # Target temperature (°C)
    input_time=time.time()  # Timestamp of measurement
)

# With outdoor temperature compensation
output, changed = pid.calc(
    input_val=19.2,
    set_point=20.5,
    input_time=time.time(),
    ext_temp=5.0       # Outdoor temperature (°C)
)

# With outdoor and wind compensation
output, changed = pid.calc(
    input_val=19.2,
    set_point=20.5,
    input_time=time.time(),
    ext_temp=5.0,
    wind_speed=3.5     # Wind speed (m/s)
)

# output is a value from 0-100 (percentage)
# changed is True if output was recalculated, False if using cached value
```

### Managing PID state

```python
# Clear samples (reset temperature history)
pid.clear_samples()

# Set feedforward term for thermal coupling
pid.set_feedforward(15.0)  # 15% reduction from neighbors

# Decay integral (for humidity pause, factor 0-1)
pid.decay_integral(0.9)  # Decay to 90% of current value

# Scale integral when changing Ki (prevents output spike)
old_ki = pid.ki
pid.ki = 0.03  # New Ki
pid.scale_integral(old_ki / pid.ki)  # Compensate integral

# Check if output was clamped (for learning feedback)
if pid.was_clamped:
    print(f"Output clamped: {pid.clamp_reason}")  # 'tolerance' or 'safety_net'
    pid.reset_clamp_state()  # Reset for next cycle
```

### Updating PID gains

```python
# Update individual gains via set_pid_param
pid.set_pid_param(kp=0.6, ki=0.025, kd=6.0, ke=0.004)

# Or update properties directly
pid.kp = 0.6
pid.ki = 0.025
# Note: Use pid_controller.kd property setter if available

# Update via service call (from Home Assistant)
await hass.services.async_call(
    "adaptive_climate",
    "reset_pid_to_physics",
    {"entity_id": "climate.living_room"}
)

# Set transport delay for manifold systems
pid.set_transport_delay(3.5)  # 3.5 minutes delay
# Clear transport delay
pid.reset_dead_time()
```

### Output Formulas

**PID Output (P-on-M with 5 terms):**
```
error = setpoint - measurement
P = -Kp × (measurement - last_measurement)  # Responds to measurement change
I = I_previous + (Ki × error × dt)
D = -Kd × (measurement - last_measurement) / dt
E = Ke × (setpoint - outdoor_temp) + Ke_wind × wind_speed × (setpoint - outdoor_temp)
F = feedforward_value  # Thermal coupling compensation (from thermal groups)

# Clamp integral with headroom for E and F terms
I_max = output_max - E - F
I_min = output_min - E - F
I = clamp(I, I_min, I_max)

output = P + I + D + E - F

# Tolerance-based clamping (gentle coast through tolerance band)
# Uses integral sign to detect mode (positive = heating, negative = cooling)
if integral > 0 and error < -cold_tolerance:  # Heating, temp beyond tolerance above setpoint
    output = min(output, 0)  # Clamp to zero (no heating)
elif integral < 0 and error > hot_tolerance:  # Cooling, temp beyond tolerance below setpoint
    output = max(output, 0)  # Clamp to zero (no cooling)

# Final output bounds clamping
output = clamp(output, out_clamp_low, out_clamp_high)
```

**Bumpless Transfer (OFF→AUTO Transitions):**

When switching from OFF mode back to AUTO, the PID uses bumpless transfer to prevent output jumps:
- Stores output value before switching to OFF
- On first calc() after OFF→AUTO, adjusts integral to maintain same output
- Skipped if setpoint changed >2°C or error >2°C (conditions changed too much)
- Formula: `I_required = last_output - P - E + F`
- Clamped to valid range: `[out_min - E - F, out_max - E - F]`

This ensures smooth transitions without sudden heating/cooling changes.

**Important Notes:**
- All time-based calculations use `dt` in **hours** for dimensional correctness (Ki in %/(°C·hour), Kd in %/(°C/hour))
- P and D terms use negative signs because they respond to measurement changes (P-on-M)
- F term is **subtracted** (reduces output when neighbors provide heat)
- Integral clamping accounts for both E and F to ensure total output respects bounds
- First calc() after reset initializes D to zero, preserves restored I from previous session

**PWM Duty Cycle Conversion:**
```
duty_cycle = output / 100
on_time = duty_cycle × pwm_period
off_time = (1 - duty_cycle) × pwm_period

# Example: output=60%, pwm_period=15min
# on_time = 0.6 × 15min = 9min
# off_time = 0.4 × 15min = 6min
```

## Related Topics

- **[Adaptive Learning](Adaptive-Learning)**: How PID parameters are automatically tuned based on heating cycles
- **[Physics-Based Initialization](Physics-Based-Initialization)**: Initial PID calculation from zone properties
- **[Multi-Zone Coordination](Multi-Zone-Coordination)**: Central heat source control and zone linking
- **[Configuration Reference](Configuration-Reference)**: All PID-related configuration parameters

---

[← Back to Home](Home) | [Adaptive Learning →](Adaptive-Learning)
