# Physics-Based Initialization

The Adaptive Climate calculates optimal PID parameters automatically from your zone's physical properties and heating system characteristics. No manual tuning required - just configure your zone dimensions and heating type.

## Overview

Physics-based initialization uses core functions from `adaptive/physics.py` and `adaptive/floor_physics.py`:

1. **`calculate_thermal_time_constant()`** - Estimates how quickly your zone responds to heating changes
2. **`calculate_initial_pid()`** - Uses hybrid multi-point empirical model to calculate Kp, Ki, Kd from thermal time constant
3. **`calculate_floor_thermal_properties()`** - Calculates floor construction thermal mass and tau modifiers for floor heating systems

The system then refines these values through [Adaptive Learning](Adaptive-Learning) as it observes heating cycles.

## Thermal Time Constant (tau)

The thermal time constant represents how quickly a zone responds to heating changes. It's measured in hours and calculated from either:

### Volume-Based Calculation
```python
tau = volume_m3 / 50.0
```
Larger spaces have higher thermal mass and respond more slowly.

### Energy Rating Calculation
If volume isn't provided, tau is estimated from building insulation quality:

| Energy Rating | Base tau (hours) | Description |
|--------------|------------------|-------------|
| A++++ | 10.0 | Outstanding insulation, extremely slow response |
| A+++ | 8.0 | Excellent insulation, very slow response |
| A++ | 6.0 | Very good insulation |
| A+ | 5.0 | Good insulation |
| A | 4.0 | Standard good insulation |
| B | 3.0 | Moderate insulation |
| C | 2.5 | Poor insulation |
| D | 2.0 | Very poor insulation, fast response |

### Window Heat Loss Adjustment
If `window_area_m2` is configured, tau is reduced by up to 40% for high glass area or poor glazing:

```python
window_ratio = window_area_m2 / floor_area_m2
heat_loss_factor = (u_value / 1.1) * (window_ratio / 0.2)
tau_reduction = min(heat_loss_factor * 0.15, 0.4)
tau_adjusted = tau_base * (1 - tau_reduction)
```

**Glazing U-values** (W/m²·K - lower is better):
- `single`: 5.8 - Single pane glass
- `double`, `hr`: 2.8 - Standard double glazing
- `hr+`: 1.8 - Improved double glazing
- `hr++`: 1.1 - High performance (default)
- `hr+++`, `triple`: 0.6 - Triple glazing

## PID Calculation

The `calculate_initial_pid()` function uses a hybrid multi-point empirical model with continuous tau-based scaling.

### Scaling Formulas

When tau is outside the reference profile range, gains are extrapolated using:

- **Kp ∝ 1/(tau × √tau)** - Proportional gain reduces with thermal mass
  - Base: Kp ∝ 1/tau (Ziegler-Nichols for first-order systems)
  - Additional √tau factor accounts for thermal mass damping
  - Higher thermal mass needs proportionally lower Kp to prevent oscillation
- **Ki ∝ 1/tau** - Integral responds slower for high thermal mass systems
- **Kd ∝ tau** - Derivative damping increases with thermal mass

### Reference Profiles by Heating Type

The system interpolates between reference building profiles calibrated from real-world HVAC systems:

#### Floor Hydronic (floor_hydronic)
| tau (hours) | Kp | Ki | Kd | PWM Period |
|-------------|-----|-----|-----|------------|
| 2.0 | 0.45 | 2.0 | 1.4 | 15 min |
| 4.0 | 0.30 | 1.2 | 2.5 | 15 min |
| 6.0 | 0.22 | 0.8 | 3.3 | 15 min |
| 8.0 | 0.18 | 0.6 | 3.2 | 15 min |

**Characteristics:**
- Very conservative PID values (high thermal mass, slow response)
- Very low Ki to avoid integral wind-up
- High Kd to dampen slow oscillations
- Long PWM period (15 min) to minimize valve wear

#### Radiator
| tau (hours) | Kp | Ki | Kd | PWM Period |
|-------------|-----|-----|-----|------------|
| 1.5 | 0.70 | 3.0 | 1.2 | 10 min |
| 3.0 | 0.50 | 2.0 | 2.0 | 10 min |
| 5.0 | 0.36 | 1.3 | 2.8 | 10 min |

**Characteristics:**
- Moderately conservative PID values
- Moderate thermal mass
- Moderate PWM period (10 min)

#### Convector
| tau (hours) | Kp | Ki | Kd | PWM Period |
|-------------|-----|-----|-----|------------|
| 1.0 | 1.10 | 6.0 | 0.7 | 5 min |
| 2.5 | 0.80 | 4.0 | 1.2 | 5 min |
| 4.0 | 0.60 | 2.8 | 1.8 | 5 min |

**Characteristics:**
- Standard (baseline) PID values
- Low thermal mass, faster response
- Shorter PWM period (5 min)

#### Forced Air
| tau (hours) | Kp | Ki | Kd | PWM Period |
|-------------|-----|-----|-----|------------|
| 0.5 | 1.80 | 12.0 | 0.4 | 3 min |
| 1.5 | 1.20 | 8.0 | 0.8 | 3 min |
| 3.0 | 0.85 | 5.5 | 1.3 | 3 min |

**Characteristics:**
- Aggressive PID values (very low thermal mass, fast response)
- High Ki for quick setpoint tracking
- Low Kd (minimal damping needed)
- Very short PWM period (3 min)

### Power and Supply Temperature Scaling

If `max_power_w` or `supply_temperature` is configured, PID gains are scaled based on actual system capacity:

```python
power_factor = baseline_power_w_m2 / actual_power_w_m2
temp_factor = reference_ΔT / actual_ΔT  # where ΔT = supply_temp - 20°C
combined_scaling = power_factor * temp_factor
# Clamped to 0.25x - 4.0x range
```

**Baseline power densities** (W/m²):
- floor_hydronic: 20 W/m² (reference supply: 45°C)
- radiator: 50 W/m² (reference supply: 70°C)
- convector: 60 W/m² (reference supply: 55°C)
- forced_air: 80 W/m² (reference supply: 45°C)

**Example:**
- 50m² zone with floor_hydronic (baseline 20 W/m², reference 45°C)
- 500W heater installed (10 W/m² actual), 35°C supply temp
- power_factor = 20 / 10 = 2.0
- temp_factor = (45-20) / (35-20) = 25 / 15 = 1.67
- combined = 2.0 × 1.67 = 3.33 (higher gains for low-temp undersized system)

Lower power density or supply temp → higher gains needed (slower response)
Higher power density or supply temp → lower gains needed (faster response)

**Note:** Kd is NOT scaled - derivative term responds to rate of change, not absolute heating capacity or supply temperature.

## Outdoor Temperature Compensation (Ke)

The `calculate_initial_ke()` function estimates outdoor temperature impact:

```python
Ke = base_ke × window_factor × heating_type_factor
```

### Base Ke from Energy Rating

| Energy Rating | Ke | Insulation Quality |
|--------------|-----|-------------------|
| A++++ | 0.1 | Outstanding - extremely minimal outdoor impact |
| A+++ | 0.15 | Excellent - minimal outdoor impact |
| A++ | 0.25 | Very good insulation |
| A+ | 0.35 | Good insulation |
| A | 0.45 | Standard good insulation (default) |
| B | 0.55 | Moderate insulation |
| C | 0.7 | Poor insulation - significant outdoor impact |
| D | 0.85 | Very poor insulation |
| E | 1.0 | Minimal insulation |
| F | 1.15 | Below minimum standards |
| G | 1.3 | No effective insulation |

### Window Factor Adjustment

Higher window ratio and worse glazing increases outdoor impact:
```python
window_factor = (u_value / 1.1) * (window_ratio / 0.2)
base_ke *= (1.0 + min(window_factor * 0.25, 0.5))  # Up to +50%
```

### Heating Type Factor

Slower systems benefit more from outdoor compensation:

| Heating Type | Factor | Rationale |
|-------------|--------|-----------|
| floor_hydronic | 1.2 | Slow response - more benefit from Ke |
| radiator | 1.0 | Baseline |
| convector | 0.8 | Faster response - less Ke needed |
| forced_air | 0.6 | Fast response - minimal Ke needed |

**Typical Ke values:**
- Well-insulated buildings: 0.1 - 0.8
- Poorly insulated buildings: 0.8 - 1.5

**Note:** Ke acts like an integral term with faster response, automatically adjusting for outdoor temperature drift.

### Wind Speed Compensation (Ke_wind)

When a `wind_speed_sensor` is configured, the system adds wind compensation to outdoor temperature effects:

```python
# Outdoor compensation with wind
Ke_total = Ke + (Ke_wind × wind_speed)
```

**Calculation:**
```python
Ke_wind = calculate_ke_wind(energy_rating, window_area_m2, floor_area_m2, window_rating)
```

**Base Ke_wind:** 0.02 per m/s for moderate insulation

**Adjustments:**
- Better insulation → lower wind impact (A++++ = 0.5x, G = 2.0x)
- More windows or worse glazing → higher wind impact (up to +50%)

**Typical Ke_wind values:** 0.01 - 0.03 per m/s

**Example:**
- Building: A++ rating, 4m² windows on 28m² floor, hr++ glazing
- Base Ke_wind = 0.02
- Insulation factor = 0.7 → 0.014
- Window factor = (1.1/1.1) × (4/28 / 0.2) = 0.71 → +18% → 0.017
- At 5 m/s wind: outdoor compensation += 0.017 × 5 = 0.085

This amplifies outdoor temperature impact during windy conditions.

## Floor Construction Thermal Properties

For floor heating systems (`heating_type: floor_hydronic`), you can optionally specify detailed floor construction to fine-tune thermal calculations.

### Floor Construction Configuration

```yaml
climate:
  - platform: adaptive_climate
    heating_type: floor_hydronic
    floor_construction:
      pipe_spacing_mm: 150  # 100, 150, 200, or 300
      layers:
        - type: top_floor
          material: ceramic_tile
          thickness_mm: 10
        - type: screed
          material: cement
          thickness_mm: 50
```

### Pipe Spacing Efficiency

Pipe spacing affects heat distribution efficiency:

| Spacing (mm) | Efficiency | Notes |
|--------------|------------|-------|
| 100 | 0.92 | Best distribution, highest cost |
| 150 | 0.87 | Standard spacing (default) |
| 200 | 0.80 | Lower cost, slightly uneven |
| 300 | 0.68 | Significant temperature variation |

### Top Floor Materials

Thermal properties for common floor finishes:

| Material | Conductivity | Density | Specific Heat | Notes |
|----------|--------------|---------|---------------|-------|
| ceramic_tile | 1.3 W/(m·K) | 2300 kg/m³ | 840 J/(kg·K) | Good thermal conductor |
| porcelain | 1.5 W/(m·K) | 2400 kg/m³ | 880 J/(kg·K) | Better than ceramic |
| natural_stone | 2.8 W/(m·K) | 2700 kg/m³ | 900 J/(kg·K) | Excellent conductor |
| hardwood | 0.15 W/(m·K) | 700 kg/m³ | 1600 J/(kg·K) | Poor conductor, insulating |
| vinyl | 0.19 W/(m·K) | 1200 kg/m³ | 1400 J/(kg·K) | Moderate insulation |
| carpet | 0.06 W/(m·K) | 200 kg/m³ | 1300 J/(kg·K) | High insulation (not recommended) |

**Thickness limits:** 5-25mm

### Screed Materials

Thermal properties for screed/slab layers:

| Material | Conductivity | Density | Specific Heat | Notes |
|----------|--------------|---------|---------------|-------|
| cement | 1.4 W/(m·K) | 2100 kg/m³ | 840 J/(kg·K) | Standard screed (reference) |
| anhydrite | 1.2 W/(m·K) | 2000 kg/m³ | 1000 J/(kg·K) | Self-leveling, faster response |
| lightweight | 0.47 W/(m·K) | 1000 kg/m³ | 1000 J/(kg·K) | Lower thermal mass |
| self_leveling | 1.3 W/(m·K) | 1900 kg/m³ | 900 J/(kg·K) | Similar to cement |

**Thickness limits:** 30-100mm

### Custom Material Properties

You can specify custom materials with explicit properties:

```yaml
floor_construction:
  layers:
    - type: top_floor
      thickness_mm: 12
      conductivity: 1.4    # W/(m·K)
      density: 2200        # kg/m³
      specific_heat: 850   # J/(kg·K)
```

### Thermal Mass Calculation

The system calculates total thermal mass and tau modifier:

```python
# For each layer:
layer_mass = thickness_m × area_m2 × density × specific_heat  # J/K

# Reference mass (50mm cement screed):
reference_mass = 0.05 × area_m2 × 2000 × 1000  # J/K

# Tau modifier:
tau_modifier = actual_mass / reference_mass / spacing_efficiency
```

**Example:** 50m² zone with 10mm ceramic tile + 50mm cement screed @ 150mm spacing:
- Ceramic layer: 0.01 × 50 × 2300 × 840 = 966,000 J/K
- Cement layer: 0.05 × 50 × 2100 × 840 = 4,410,000 J/K
- Total: 5,376,000 J/K = 5,376 kJ/K
- Reference: 0.05 × 50 × 2000 × 1000 = 5,000,000 J/K
- tau_modifier = 5,376,000 / 5,000,000 / 0.87 = 1.24

This increases the base tau by 24% to account for higher thermal mass and pipe spacing.

## Zone Property Impacts

### Required Properties

**`heating_type`** (required) - Determines baseline PID values and PWM period:
```yaml
heating_type: floor_hydronic  # floor_hydronic, radiator, convector, forced_air
```

**`area_m2`** (required) - Floor area in square meters:
```yaml
area_m2: 28
```
Combined with `ceiling_height`, determines zone volume for tau calculation.

### Optional Properties

**`ceiling_height`** (default: 2.5m) - Ceiling height in meters:
```yaml
ceiling_height: 2.5
```

**`window_area_m2`** - Total window/glass area in square meters:
```yaml
window_area_m2: 4.0
```
Reduces tau (faster heat loss) and increases Ke (more outdoor impact).

**`window_rating`** (default: hr++) - Glazing type:
```yaml
window_rating: hr++  # single, double, hr, hr+, hr++, hr+++, triple
```

**`max_power_w`** - Total heater power in watts:
```yaml
max_power_w: 1000
```
Scales PID gains based on power density (undersized systems get higher gains).

**`supply_temperature`** - Supply water temperature in °C (for hydronic systems):
```yaml
supply_temperature: 35.0
```
Scales PID gains based on deviation from reference supply temp. Lower temps → higher gains needed.

**`floor_construction`** - Detailed floor construction (for floor_hydronic only):
```yaml
floor_construction:
  pipe_spacing_mm: 150
  layers:
    - type: top_floor
      material: ceramic_tile
      thickness_mm: 10
    - type: screed
      material: cement
      thickness_mm: 50
```
Adjusts tau based on actual floor thermal mass and heat distribution efficiency.

## House Energy Rating

Configure at the system level for all zones:

```yaml
adaptive_climate:
  house_energy_rating: A+++  # A++++ to G
```

Used for:
- Tau estimation (when volume not available)
- Ke calculation (outdoor temperature compensation)
- Higher ratings → better insulation → slower thermal response → lower Ke

## PID Safety Limits

All PID values are clamped to safe operating ranges defined in `const.py`:

```python
PID_LIMITS = {
    "kp_min": 10.0,
    "kp_max": 500.0,
    "ki_min": 0.0,
    "ki_max": 1000.0,  # Increased from 100.0 to 1000.0 in v0.7.0 (100x scaling for hourly units)
    "kd_min": 0.0,
    "kd_max": 3.3,     # v0.7.1: 60x total reduction for I/D balance (was 5.0, reduced from 200.0 in v0.7.0)
    "ke_min": 0.0,
    "ke_max": 2.0,     # Restored from 0.02 to 2.0 in v0.7.1 (100x restoration)
}
```

These limits ensure stability even if physics calculations produce extreme values.

## When to Reset to Physics Defaults

Use the `adaptive_climate.reset_pid_to_physics` service to recalculate PID values from zone properties:

```yaml
service: adaptive_climate.reset_pid_to_physics
target:
  entity_id: climate.living_room
```

**Reset when:**
- Initial setup (though automatic at first boot)
- You change `area_m2`, `ceiling_height`, or `window_area_m2`
- You change `heating_type` (e.g., upgraded from radiators to floor heating)
- Adaptive learning has diverged and system is unstable
- You've added `max_power_w` configuration to enable power scaling
- Starting fresh after seasonal changes or major renovations

**What happens:**
1. Recalculates thermal time constant from zone properties
2. Calculates new Kp, Ki, Kd from heating type and tau
3. Calculates new Ke from energy rating and window properties
4. Clears integral term to avoid wind-up
5. Restarts adaptive learning cycle from new baseline

**Note:** Physics-based values are typically conservative. The system will refine them through [Adaptive Learning](Adaptive-Learning) over 3+ heating cycles.

## Cooling Mode Physics

The system supports cooling mode with separate PID calculations optimized for cooling dynamics.

### Cooling Time Constant

Cooling systems typically respond faster than heating due to different convection patterns. The cooling tau is estimated from heating tau using a tau_ratio:

```python
cooling_tau = heating_tau × tau_ratio
```

**Cooling type tau ratios:**

| Cooling Type | tau_ratio | Notes |
|-------------|-----------|-------|
| forced_air | 0.3 | AC/heat pump - very fast cooling (3x faster than heating) |
| mini_split | 0.4 | Ductless mini-split - fast cooling |
| radiator | 0.5 | Fan coil units - moderate cooling |
| convector | 0.6 | Convector-based cooling |
| chilled_water | 0.6 | Chilled water system |
| floor_hydronic | 0.8 | Floor cooling - slow response (high thermal mass) |

### Cooling PID Calculation

Cooling requires higher Kp and Ki (typically 1.75x baseline) due to different heat transfer characteristics:

```python
# Get base PID from heating equivalent at cooling tau
base_kp, base_ki, base_kd = calculate_initial_pid(cooling_tau, heating_type_equivalent)

# Apply cooling multipliers
Kp = base_kp × 1.75 × cooling_pid_modifier
Ki = base_ki × 1.75 × cooling_pid_modifier
Kd = base_kd  # Not multiplied - damping is important for all systems
```

**Cooling type PID modifiers:**

| Cooling Type | pid_modifier | PWM Period | Min Cycle |
|-------------|--------------|------------|-----------|
| forced_air | 1.0 | 10 min | 3 min (compressor protection) |
| mini_split | 0.9 | 0 (inverter) | 3 min |
| chilled_water | 0.7 | 15 min | 0 (no compressor) |
| radiator | 0.7 | 10 min | 0 (fan coil units) |
| convector | 1.0 | 5 min | 0 |
| floor_hydronic | 0.5 | 15 min | 0 (valve-based) |

### Cooling Configuration Example

```yaml
climate:
  - platform: adaptive_climate
    name: Living Room
    heater: switch.heating_living_room
    cooler: switch.cooling_living_room
    target_sensor: sensor.temp_living_room

    # Heating physics
    heating_type: radiator
    area_m2: 28
    max_power_w: 1200  # Heating power

    # Cooling physics
    cooling_type: forced_air  # AC system
    # Cooling tau calculated automatically: heating_tau × 0.3
    # Cooling PID: base × 1.75 × 1.0 (forced_air modifier)
```

**Physics calculation for cooling:**
1. Calculate heating_tau = 1.4 hours (from volume/energy rating)
2. Calculate cooling_tau = 1.4 × 0.3 = 0.42 hours
3. Get base PID for forced_air at tau = 0.42 hours (extrapolated from tau 0.5 reference)
4. Apply cooling multiplier: gains × 1.75 × 1.0 = 1.75x base
5. Set PWM period to 10 minutes, min cycle to 3 minutes (compressor protection)

## Heating Type Characteristics Constants

Reference table from `const.py`:

```python
HEATING_TYPE_CHARACTERISTICS = {
    "floor_hydronic": {
        "pid_modifier": 0.5,      # Very conservative
        "pwm_period": 900,        # 15 minutes
        "derivative_filter_alpha": 0.05,  # Heavy filtering
        "baseline_power_w_m2": 20,
        "description": "Floor heating with water - high thermal mass, slow response",
    },
    "radiator": {
        "pid_modifier": 0.7,      # Moderately conservative
        "pwm_period": 600,        # 10 minutes
        "derivative_filter_alpha": 0.10,  # Moderate filtering
        "baseline_power_w_m2": 50,
        "description": "Traditional radiators - moderate thermal mass",
    },
    "convector": {
        "pid_modifier": 1.0,      # Standard baseline
        "pwm_period": 300,        # 5 minutes
        "derivative_filter_alpha": 0.15,  # Light filtering
        "baseline_power_w_m2": 60,
        "description": "Convection heaters - low thermal mass, faster response",
    },
    "forced_air": {
        "pid_modifier": 1.3,      # Aggressive
        "pwm_period": 180,        # 3 minutes
        "derivative_filter_alpha": 0.25,  # Minimal filtering
        "baseline_power_w_m2": 80,
        "description": "Forced air heating - very low thermal mass, fast response",
    },
}
```

**Key takeaways:**
- `pid_modifier`: Relative aggressiveness (0.5 = very conservative, 1.3 = aggressive)
- `pwm_period`: On/off cycling period in seconds (longer = less wear, slower response)
- `derivative_filter_alpha`: D-term noise filtering (lower = more filtering)
- `baseline_power_w_m2`: Expected power density for process gain scaling

## Configuration Examples

### Example 1: Radiator System with Power Scaling

```yaml
adaptive_climate:
  house_energy_rating: A+++  # System-level insulation quality
  outdoor_sensor: sensor.outdoor_temp  # For Ke compensation

climate:
  - platform: adaptive_climate
    name: Living Room
    heater: switch.heating_living_room
    target_sensor: sensor.temp_living_room

    # Required for physics init
    heating_type: radiator
    area_m2: 28

    # Optional physics properties
    ceiling_height: 2.5
    window_area_m2: 4.0
    window_rating: hr++
    max_power_w: 1200
    supply_temperature: 65.0  # Lower than reference 70°C

    # Temperature settings
    min_temp: 7
    max_temp: 28
    target_temp: 20
```

**Physics calculation:**
1. Calculate tau from volume (28m² × 2.5m = 70m³ → tau ≈ 1.4 hours)
2. Adjust tau for window heat loss (4m² on 28m² floor with hr++ glazing → ~10% reduction)
3. Look up radiator reference profiles for tau ≈ 1.4 hours
4. Interpolate between reference points (between tau 1.5 and 3.0)
5. Apply power scaling: 1200W / 28m² = 43 W/m² vs 50 W/m² baseline → power_factor = 1.16
6. Apply supply temp scaling: (70-20) / (65-20) = 50 / 45 = 1.11 → temp_factor = 1.11
7. Combined scaling = 1.16 × 1.11 = 1.29 (gains increased 29%)
8. Calculate Ke from A+++ rating, adjusted for window ratio and radiator type
9. Set PWM period to 10 minutes (radiator default)

Result: Conservative initial PID values, increased for undersized/low-temp system, refined through adaptive learning.

### Example 2: Floor Heating with Detailed Construction

```yaml
adaptive_climate:
  house_energy_rating: A++

climate:
  - platform: adaptive_climate
    name: Bathroom
    heater: switch.floor_heating_bathroom
    target_sensor: sensor.temp_bathroom

    heating_type: floor_hydronic
    area_m2: 12
    ceiling_height: 2.4
    supply_temperature: 35.0  # Low-temp floor heating

    floor_construction:
      pipe_spacing_mm: 150
      layers:
        - type: top_floor
          material: ceramic_tile
          thickness_mm: 10
        - type: screed
          material: anhydrite  # Self-leveling screed
          thickness_mm: 45

    min_temp: 7
    max_temp: 28
    target_temp: 22
```

**Physics calculation:**
1. Calculate base tau from volume (12m² × 2.4m = 28.8m³ → tau ≈ 0.58 hours)
2. Adjust for energy rating A++ → tau = 6.0 hours (used instead of volume calc)
3. Calculate floor thermal properties:
   - Ceramic: 0.01 × 12 × 2300 × 840 = 232,320 J/K
   - Anhydrite: 0.045 × 12 × 2000 × 1000 = 1,080,000 J/K
   - Total: 1,312,320 J/K = 1,312 kJ/K
   - Reference (50mm cement): 12 × 0.05 × 2000 × 1000 = 1,200,000 J/K
   - tau_modifier = 1,312,320 / 1,200,000 / 0.87 = 1.26
4. Adjusted tau = 6.0 × 1.26 = 7.56 hours
5. Look up floor_hydronic profiles, interpolate for tau ≈ 7.56 hours
6. Apply supply temp scaling: (45-20) / (35-20) = 25 / 15 = 1.67 → gains increased 67%
7. Calculate Ke from A++ rating
8. Set PWM period to 15 minutes (floor_hydronic default)

Result: Very conservative PID values for slow floor system, increased for low supply temp.

---

[← Back to Home](Home) | [Multi-Zone Coordination →](Multi-Zone-Coordination)
