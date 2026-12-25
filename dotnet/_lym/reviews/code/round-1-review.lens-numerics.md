```yaml
lens: numerics
outcome: reported
```

Task: numerics lens review of the `m3/h` diff (`ff0ed4f3..HEAD`), read-only.

**Checked**

| Item | Case | Result |
|---|---|---|
| Factor, `UnitCatalog.cs:17` | 1 m3/h = 1/3600 m3/s. `1.0 / 3600.0` is floating-point division, not integer division, and is rounded once. | Correct |
| Base unit, `UnitCatalog.cs:3,16` | The flow base is m3/s with factor 1.0, so the new factor is in the same base as `l/s` (0.001) and `l/min` (0.001/60). | Consistent |
| Conversion to `l/s`, `Quantity.cs` `ToBase`/`FromBase` | 36 × (1/3600) = 0.01, and 0.01 / 0.001 = 10. The error is a few ulps, around 1e-15 relative. | Correct |
| Test tolerance, `QuantityTests.cs:43,48` | 1e-9 absolute on 10 is far above rounding error. It is tight enough to fail on a wrong factor, such as 1/60 or a rounded 0.000278 (gives 10.008). | Pins the factor |
| Old test case, `QuantityTests.cs:42` | 60 l/min → 1.0 l/s, still within 1e-9. | Not loosened |
| Round trip, `UnitRegistryTests.cs` `EveryUnitRoundTripsAcrossManyValues` | The largest value is 74,000. Multiplying then dividing by the factor gives an error around 1e-11, against a tolerance of 1e-6. | Holds by reasoning, not run |
| Zero, negative and extreme values | 0 gives 0 and the sign is kept. The factor is below 1, so `ToBase` cannot overflow; `FromBase` overflows only for base values above about 5e304. | No practical risk |
| Equality with `==` | The diff adds no floating-point equality comparison. | None |
| Physical range | The diff accepts no new kind of value. `Quantity` allows negative flow for every unit already, and that is unchanged. | Not in the diff |
| Symbol lookup | `m3/h` does not collide with `m3/s` or any other symbol under the case-insensitive comparison. | Correct |

**Findings**

None.

**Tool calls**

None; the inherited context held everything the lens needed. I created no throwaway repository.
