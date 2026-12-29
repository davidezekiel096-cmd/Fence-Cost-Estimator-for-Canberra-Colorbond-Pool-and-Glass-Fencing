# Fence Cost Estimator for Canberra: Colorbond, Pool and Glass Fencing

[Fencing and Fences Canberra](https://www.fencing-fences.com/) publishes per-metre and per-item prices for Colorbond, pool and glass fencing in Canberra, which makes it possible to estimate a fencing budget before requesting a quote: Colorbond from $150 to $230 per lineal metre, Colorbond gates from $900, metal pool fencing from $230 per lineal metre, glass fencing at $300 per lineal metre and pool gates from $450. The locally owned business has been operating for over 10 years in Canberra. This repository documents a simple estimator built on those published figures.

## Purpose

Most homeowners start a fencing project without any idea of cost. They request quotes, wait for site visits and only then find out whether the project fits the budget. Published prices change that. With a fence length, a fence type and a gate count, a reasonable budget range can be calculated in minutes.

This estimator turns the published prices into a repeatable calculation. It is a budgeting tool, not a quote. Final prices depend on site access, ground conditions, the method of fixing posts and installation requirements, and are confirmed with a fixed quote after an onsite consultation.

## Background

[Fencing and Fences Canberra](https://www.fencing-fences.com/) installs Colorbond fencing in 1.5m, 1.8m and 2.1m panel heights, pool fencing in aluminium, metal flat-top, metal loop-top and glass, and glass fencing in frameless and semi-frameless styles. Published prices apply to fences over 20 lineal metres and are subject to change before a fixed quote.

## Price Table

```yaml
colorbond_per_lm:
  "1.5m": 150
  "1.8m": 180
  "2.1m": 230
extras_per_lm:
  sleeper: 20
  removal: 40
colorbond_gates:
  single: 900
  double: 2000
pool_per_lm:
  metal_flat_top: 230
  metal_loop_top: 250
  glass_12mm: 300
pool_gates:
  metal: 450
  glass: 1500
glass_spigot_each: 150
minimum_length_lm: 20
```

## Estimator

```python
import yaml

p = yaml.safe_load(open("prices.yaml"))

def colorbond(length, height="1.8m", sleeper=False, removal=False, single=0, double=0):
    cost = length * p["colorbond_per_lm"][height]
    if sleeper: cost += length * p["extras_per_lm"]["sleeper"]
    if removal: cost += length * p["extras_per_lm"]["removal"]
    cost += single * p["colorbond_gates"]["single"] + double * p["colorbond_gates"]["double"]
    return cost

def pool(length, style="metal_flat_top", gates=1):
    gate = p["pool_gates"]["glass" if style == "glass_12mm" else "metal"]
    return length * p["pool_per_lm"][style] + gates * gate

print(colorbond(30, "1.8m", sleeper=True, removal=True, single=1))  # 8100
print(pool(24, "metal_flat_top", gates=1))                          # 5970
print(pool(24, "glass_12mm", gates=1))                              # 8700
```

Glass fence estimates may also include spigots at $150 each, depending on the fixing method and panel layout.

## Example Results

| Project | Inputs | Estimate |
|---|---|---|
| Colorbond boundary | 30 lm, 1.8m, sleepers, removal, 1 single gate | $8,100 |
| Colorbond privacy fence | 25 lm, 2.1m, removal, no gate | $6,750 |
| Metal pool fence | 24 lm flat-top, 1 gate | $5,970 |
| Glass pool fence | 24 lm 12mm glass, 1 glass gate | $8,700 (plus spigots as required) |
| Colorbond driveway gate | 1 double gate | $2,000 |

## Interpreting the Estimate

The estimate gives a starting range for planning and comparing options. A 1.8m Colorbond boundary with removal and sleepers costs more per metre than the panel price alone, which is why removal and sleepers should always be included in budgets. For pools, the difference between metal and glass is mostly in the per-metre rate and the gate. Sloping blocks, rocky ground, tight access and complex layouts can change the final figure.

## How to Use the Estimator

1. Measure each fence run in lineal metres, rounding up.
2. Choose the fence type and height for each run.
3. Count gates and decide single or double.
4. Decide whether the old fence needs removing and whether sleepers are needed on sloping ground.
5. Run the estimate for each run and add them together.
6. Email the inputs and photos for a ballpark, then confirm with a fixed quote.

Keeping each run separate helps when a property has a mix of fence types, such as Colorbond boundaries and a glass pool barrier, because each has its own per-metre rate and gate price.

## Pool Barrier Check

Any pool fence estimate assumes a compliant barrier. Under AS 1926.1, a pool fence generally needs to be at least 1200mm high, with gaps no wider than 100mm and gates that self-close and self-latch. A pool fence 1100mm high would fall short. Completed barriers should always be checked against the applicable ACT requirements.

## Out of Scope

Timber fences and timber gates are not on the published price list, so they are not included in this estimator. For security fencing needs, 2.1m Colorbond is the tallest published option, and commercial fencing for businesses, developments, schools and subdivisions is quoted on site.

## Quote Workflow

```text
1. Email measurements, an idea of materials, photos  -> ballpark by email
2. Firm quote                                        -> within a few days
3. Onsite consultation (if needed)                   -> $128, deducted from final invoice
4. Work start                                        -> within 4 weeks
```

## Search Terms Covered

```text
fencing Canberra
fences Canberra
fencing and fences Canberra
fencing and fences business Canberra
best Colorbond fencing in Canberra
best colour bond fencing Canberra
Colorbond fence
Colorbond gate
Colorbond gate cost in Canberra
pool fencing contractor in Canberra
swimming pool fence
swimming pool gate
swimming pool fence repairs in Canberra
swimming pool gate repairs
pool fence 1100mm high
glass fence installer in Canberra
security fencing business in Canberra
timber fence
timber gate
```

## FAQ

**How much does a Colorbond gate cost in Canberra?**
$900 for a single gate and $2,000 for a double gate.

**How much does a 30-metre Colorbond fence cost?**
At 1.8m with sleepers, removal and one single gate, about $8,100 using published prices.

**Is glass more expensive than metal pool fencing?**
Yes: $300 per lineal metre for 12mm glass compared with $230 to $250 for metal.

**Are these prices final?**
No. They are confirmed with a fixed quote after an onsite consultation.

## Notes

- Estimates use published prices for fences over 20 lineal metres.
- Site access, ground conditions and post fixing can change the final price.
- For a fixed quote, contact [Fencing and Fences Canberra](https://www.fencing-fences.com/) on 0493 437 749.

## License

Free to reuse for homeowner budgeting.
