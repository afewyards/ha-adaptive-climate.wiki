# Automatic PID Application

By default (`auto_apply_pid: true`), PID parameters are automatically applied when the system reaches sufficient confidence in its recommendations. This feature eliminates the need to manually trigger `apply_adaptive_pid` while including safety measures to prevent runaway tuning.

## How It Works

### Learning Phase
1. System collects heating cycle metrics (overshoot, settling time, oscillations, undershoot, drift)
2. `ConfidenceTracker` calculates convergence confidence:
   - Increases +10% per good cycle (all metrics within thresholds)
   - Decreases -5% per poor cycle
   - Decays -2% per day
3. Confidence increases as cycles consistently meet convergence criteria

### Safety Gate Checks
Before auto-apply can trigger, all safety gates must pass:
1. **Not in validation mode** - No pending validation from previous auto-apply
2. **Lifetime limit** - Max 20 total auto-applies across all modes
3. **Seasonal limit** - Max 5 auto-applies per 90 days
4. **Drift limit** - Max 50% cumulative drift from physics baseline
5. **Seasonal shift block** - 7-day cooldown after 10°C outdoor temp shift
6. **Confidence threshold** - Must reach heating-type-specific threshold
7. **Cooldown period** - Both time AND cycle gates must be satisfied

### Auto-Apply Trigger
When all gates pass and confidence reaches threshold:
1. Current PID values are recorded to history via `PIDGainsManager`
2. New PID values are calculated by `AdaptiveLearner`
3. New values are applied with reason `auto_apply`
4. Learning history is cleared
5. Confidence is reset to 0
6. Auto-apply count is incremented
7. Validation mode begins

### Validation Window
After auto-apply, the system enters a 5-cycle validation window:
- Monitors overshoot compared to baseline (average before apply)
- If overshoot degrades >30%, automatically rolls back to previous PID
- Rollback uses `PIDGainsManager` history
- On success, validation mode exits and normal learning resumes

## Safety Limits

| Limit | Value | Description |
|-------|-------|-------------|
| **Seasonal** | 5 per 90 days | Maximum auto-applies per heating season |
| **Lifetime** | 20 total | Requires manual review after extensive tuning |
| **Drift** | 50% max | PID values can't exceed 1.5× physics baseline |
| **Seasonal Shift** | 7 days | Blocked after large outdoor temperature shift |

## Unified Learning Tiers

Auto-apply uses the same tier system as learning status and night setback. Thresholds scale by heating type to account for thermal mass differences.

| Heating Type | Tier 1 (stable) | Tier 2 (tuned) | Tier 3 (optimized) |
|--------------|-----------------|----------------|-------------------|
| `floor_hydronic` | 32% | 56% | 95% |
| `radiator` | 36% | 63% | 95% |
| `convector` | 40% | 70% | 95% |
| `forced_air` | 44% | 77% | 95% |

### Tier-Based Gating

- **First Auto-Apply**: Requires **Tier 2 (tuned)** status or higher
- **Subsequent Auto-Applies**: Requires **Tier 3 (optimized)** status

This ensures the system is well-tuned before any automatic changes, and requires very high confidence for ongoing refinements.

### Additional Requirements

| Heating Type | Min Cycles | Cooldown (Time) | Cooldown (Cycles) |
|--------------|------------|-----------------|-------------------|
| `floor_hydronic` | 8 | 96h (4 days) | 15 cycles |
| `radiator` | 7 | 72h (3 days) | 12 cycles |
| `convector` | 6 | 48h (2 days) | 10 cycles |
| `forced_air` | 6 | 36h (1.5 days) | 8 cycles |

- **Min Cycles**: Minimum learning cycles before auto-apply can trigger
- **Cooldown (Time)**: Minimum hours between auto-applies (gate 1)
- **Cooldown (Cycles)**: Minimum cycles between auto-applies (gate 2)
  - **BOTH gates must be satisfied** (hybrid rate limiting)

### Confidence Calculation

Confidence is tracked per HVAC mode (heating vs cooling):
- Starts at 0% after auto-apply or history clear
- Increases +10% per good cycle (all convergence criteria met)
- Decreases -5% per poor cycle
- Decays -2% per day to account for drift

## Configuration

### Enabling (Default)
```yaml
climate:
  - platform: adaptive_climate
    name: Living Room
    heater: switch.heating_living
    target_sensor: sensor.temp_living
    heating_type: radiator
    area_m2: 20
    # auto_apply_pid: true  # Default, no need to specify
```

### Disabling
```yaml
climate:
  - platform: adaptive_climate
    name: Living Room
    heater: switch.heating_living
    target_sensor: sensor.temp_living
    heating_type: radiator
    area_m2: 20
    auto_apply_pid: false  # Manual application only
```

With auto-apply disabled, use `adaptive_climate.apply_adaptive_pid` service to manually apply learned values when ready.

## Monitoring

### Entity Attributes

| Attribute | Description |
|-----------|-------------|
| `auto_apply_pid_enabled` | Whether auto-apply is enabled for this zone |
| `auto_apply_count` | Number of times PID has been auto-applied (heating mode) |
| `validation_mode` | `true` when validating newly applied PID |
| `convergence_confidence_pct` | Current confidence level (0-100%) |
| `learning_status` | Current learning tier: collecting, stable, tuned, or optimized |
| `cycles_collected` | Number of complete cycles observed |
| `pid_history` | Last 10 PID configurations with timestamps and reasons |

### Example Dashboard Card

```yaml
type: entities
title: Auto-Apply Status
entities:
  - entity: climate.living_room
    type: attribute
    attribute: auto_apply_pid_enabled
    name: Auto-Apply Enabled
  - entity: climate.living_room
    type: attribute
    attribute: auto_apply_count
    name: Auto-Apply Count
  - entity: climate.living_room
    type: attribute
    attribute: validation_mode
    name: Validation Mode
  # convergence_confidence_pct requires debug: true in domain config
  - entity: climate.living_room
    type: attribute
    attribute: convergence_confidence_pct
    name: Confidence
```

## Manual Rollback

If auto-applied values aren't performing well, use the rollback service:

```yaml
service: adaptive_climate.rollback_pid
target:
  entity_id: climate.living_room
```

This:
- Reverts PID to the previous configuration from history
- Clears learning history
- Exits validation mode
- Sends a notification confirming rollback

## Notifications

The system sends persistent notifications for:
- **Auto-Apply Success**: Shows old and new PID values, validation cycle count
- **Validation Failure**: Indicates automatic rollback occurred
- **Manual Rollback**: Confirms rollback was successful

## Special Learning Adjustments

In addition to regular auto-apply, the system can make targeted Ki adjustments for specific failure patterns:

### Undershoot Ki Boost

Detects persistent temperature deficit with thermal debt accumulation. Applies gradient-based Ki increases (6-100%) independently of regular auto-apply when sustained undershoot is detected.

### Chronic Approach Ki Boost

Detects persistent inability to reach setpoint across multiple consecutive cycles. When the pattern is detected:
- Ki is boosted by heating-type multiplier (20-35%)
- Convergence confidence is decreased (similar to poor cycles)
- Cooldown period prevents repeated adjustments
- Cumulative cap prevents runaway gain (max 2.0x)

These adjustments use PID change reasons `undershoot_ki_boost` and `chronic_approach_ki_boost`, visible in `pid_history`.

## Troubleshooting

### Auto-Apply Not Triggering

1. Check `learning_status` attribute - must reach required tier
   - First apply: requires "tuned" status (Tier 2)
   - Subsequent: requires "optimized" status (Tier 3 / 95%)
2. Verify `auto_apply_pid_enabled` is `true`
3. Check if safety limits are hit:
   - `auto_apply_count` near 5 (seasonal) or 20 (lifetime)
   - Recent seasonal shift may have triggered 7-day blocking period
   - Cumulative drift from physics baseline near 50%
4. Ensure minimum cycles collected (6-8 depending on heating type)
5. Check if in validation mode from previous auto-apply
6. Verify cooldown period has passed (both time AND cycle gates)

### Frequent Rollbacks

If validation frequently fails:
1. Check for external disturbances (windows opening, drafts)
2. Verify `heating_type` matches actual system
3. Consider disabling auto-apply and using manual service

### Understanding PID History

The `pid_history` attribute shows recent PID configurations with detailed tracking:
```json
[
  {
    "timestamp": "2026-01-19T14:30:00+00:00",
    "kp": 85.2,
    "ki": 0.012,
    "kd": 45.1,
    "ke": 0.5,
    "reason": "auto_apply",
    "actor": "learning",
    "metrics": {"overshoot": 0.15, "confidence": 0.82}
  },
  {
    "timestamp": "2026-01-18T09:15:00+00:00",
    "kp": 92.0,
    "ki": 0.010,
    "kd": 50.0,
    "ke": 0.48,
    "reason": "physics_reset",
    "actor": "user"
  }
]
```

### PID Change Reasons

Changes are tracked with reason and actor for full traceability:

| Reason | Actor | Description |
|--------|-------|-------------|
| `physics_init` | system | Initial physics calculation |
| `physics_reset` | user | Manual reset to physics |
| `adaptive_apply` | user | Manual apply learned gains |
| `auto_apply` | learning | Automatic application (validation manager) |
| `rollback` | user | Rollback to previous gains |
| `undershoot_ki_boost` | learning | Ki boost for persistent undershoot |
| `chronic_approach_ki_boost` | learning | Ki boost for chronic approach failure |
| `ke_physics` | system | Ke enabled via physics |
| `ke_learning` | learning | Ke adjusted via learning |
| `service_call` | user | Manual set via service |
| `restore` | system | State restoration |

**Actors:**
- `user` - Manual changes via services or UI
- `learning` - Automatic adjustments by adaptive learning system
- `system` - Initialization and restoration operations
