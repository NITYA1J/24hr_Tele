# Robotaxi telemetry decoder: lesson notes

Built on NextWork's "Build a Vehicle Telemetry Decoder" project
(https://nextwork.ai/projects/17aca6a8-803e-43bb-9e3f-b1ca0b779f29), using your EV_Data workbook.

## What is real and what is synthetic

- **Real:** the fleet. 435 Washington-registered Tesla BEVs (Model 3, Y, S, X) from the
  Clean_data sheet, with DOL Vehicle ID, VIN prefix, model, model year, county, city,
  electric range and registered location.
- **Filled in:** 223 of those vehicles have an electric range of 0 in the state data, which means
  "not researched". They get the median range of their model, marked "imputed (model median)".
- **Synthetic:** every telemetry reading. One day (10 December 2026), a reading every 2 hours,
  5,220 readings in total. EV_Data is registration data, so it has no sensor readings at all.
  The generator is seeded, so every run gives the same numbers.

## Files

| File | What it is |
| --- | --- |
| `build_telemetry.py` | EV_Data -> fleet + synthetic readings -> hex frames |
| `decoder.py` | Hex frames -> readable JSON (the decoder itself) |
| `profiles/robotaxi_profile.json` | The byte map for a 25-byte robotaxi frame |
| `profiles/demo_profile.json` | NextWork's demo layout (`2D96` -> 90 km/h, 75 %) |
| `telemetry.schema.json` | JSON Schema that the readable file must pass |
| `test_decoder.py` | 9 tests |
| `output/telemetry_readable.json` | Vehicles + readings in real units |
| `output/telemetry_frames.json` | The same readings as raw hex frames (what a car would transmit) |
| `output/telemetry_decoded.json` | The frames decoded back to JSON, with labels for codes |

## Run it yourself

```
python3 -m unittest test_decoder.py -v
python3 build_telemetry.py EV_Data.xlsx
python3 decoder.py output/telemetry_frames.json
```

## Lesson 1: one frame, byte by byte

Here is RTX-0001 at 2 PM: `0D4F02E5B3AB06942E420016D97F00D2439A00580506A80100`
(50 hex characters = 25 bytes).

| Bytes | Hex | Raw number | Rule (raw x scale + offset) | Value |
| --- | --- | --- | --- | --- |
| 0 | `0D` | 13 | 13 x 1 | 13 mph |
| 1 | `4F` | 79 | 79 x 0.5 | 39.5 % battery |
| 2-3 | `02E5` | 741 | 741 x 0.1 | 74.1 mi range left |
| 4 | `B3` | 179 | 179 x 0.5 - 40 | 49.5 °F outside |
| 5 | `AB` | 171 | 171 x 1 - 40 | 131 °F drive unit |
| 6-7 | `0694` | 1,684 | 1,684 x 1 | 1,684 rpm |
| 8-9 | `2E42` | 11,842 | 11,842 x 0.1 - 1,000 | 184.2 Nm torque |
| 10-13 | `0016D97F` | 1,497,471 | x 0.1 | 149,747.1 mi odometer |
| 14-17 | `00D2439A` | 13,779,866 | x 0.00001 - 90 | 47.79866 latitude |
| 18-21 | `00580506` | 5,768,454 | x 0.00001 - 180 | -122.31546 longitude |
| 22 | `A8` | 168 | 168 x 0.25 | 42 psi lowest tire |
| 23 | `01` | 1 | label | driving |
| 24 | `00` | 0 | label | no fault |

Try it: `python3 decoder.py 0D4F02E5B3AB06942E420016D97F00D2439A00580506A80100 profiles/robotaxi_profile.json`

## Lesson 2: why offset exists

A byte can't hold a negative number. Torque goes negative when the car brakes and recharges
the battery (regenerative braking). Storing torque + 1,000 keeps every raw number positive,
and the decoder subtracts 1,000 again. Latitude and longitude use the same trick.

## Lesson 3: why some signals take 2 or 4 bytes

One byte stops at 255. Motor rpm reaches about 7,900, so it takes 2 bytes (up to 65,535).
The odometer at 0.1-mile steps needs 4 bytes. Bigger signals cost bandwidth, which is why
engineers pick the smallest size that fits.

## Lesson 4: codes and labels

`drive_state` and `fault_code` are numbers that stand for words. The profile holds the
dictionary (`"labels"`), so the decoder can print "Tire pressure low -> Tire Replacement".
Each fault points at a service type from your Field Service dashboard, which is how
telemetry would feed a robotaxi service queue.

## Lesson 5: the profile is the contract

NextWork's point: `2D96` gives 90 km/h, but the swapped `962D` gives 300 km/h with the same
code. The bytes mean nothing without the profile. Change the vehicle, change the JSON profile,
and leave decoder.py alone.

## Lesson 6: schema and tests

`telemetry.schema.json` describes what a valid file looks like (required fields, allowed ranges,
allowed codes). The tests prove the round trip: every one of the 5,220 readings decodes back
to exactly the value that was encoded.

## What the synthetic day contains

- 52 vehicles raise a fault. Low tire pressure is the most common (137 readings).
- Drive states: 2,366 driving, 2,124 parked, 730 charging readings.
- December weather in WA: 32-50 °F, and range drops about 20% below 40 °F.
