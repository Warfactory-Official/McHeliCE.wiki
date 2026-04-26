> Note: This page documents tank-specific YAML keys. Generic keys are in [Aircraft configuration (YML)](Aircraft-configuration-(YML)).

## TankFeatures

| Option Name | Type | Notes |
|---|---|---|
| `WeightType` | `Enum` | Allowed: `UNKNOWN`, `CAR`, `TANK`. |
| `WeightedCenterZ` / `CenterZ` | `Number` | Intended center-of-mass Z offset. Current parser clamps but does not assign value (no runtime effect in current build). |

**Example**

```yaml
TankFeatures:
  WeightType: TANK
  CenterZ: -0.25
```
