> Note: These are tank-specific features. For generic features please refer to [Aircraft configuration](Aircraft%20configuration%20(YML))
## Tank Features

| Option Name | Description | Type | Range / Notes | Default |
|--------------|-------------|------|----------------|----------|
| WeightType | Determines the tank’s general mass classification and handling characteristics | Enum (`UNKNOWN`, `CAR`, `TANK`) | Case-insensitive | `UNKNOWN` |
| WeightedCenterZ / CenterZ | Adjusts the Z-axis position of the vehicle’s center of mass | Float | `-1000 → 1000` | `0.0` |

---

**Example**

```yaml
TankFeatures:
  WeightType: TANK
  CenterZ: -0.25
