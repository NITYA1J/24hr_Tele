# Robotaxi Telemetry Decoder

A Python decoder that turns raw hex telemetry frames from a robotaxi fleet into readable JSON.
Based on NextWork's "Build a Vehicle Telemetry Decoder" project, extended to a 25-byte frame
with multi-byte signals, negative values and fault-code labels.

**Data:** the fleet is 435 real Washington-registered Tesla BEVs from the WA State EV
population data (`data/EV_Data.csv`). Every telemetry reading is **synthetic**, simulated for
practice. It is not real vehicle data.

## How it works

```
EV_Data.csv --> build_telemetry.py --> telemetry_readable.json   (real units)
                                   --> telemetry_frames.json     (25-byte hex frames)
                                           |
                                      decoder.py + profiles/robotaxi_profile.json
                                           |
                                   --> telemetry_decoded.json    (back to readable JSON)
```

The profile maps each byte to a signal: `real value = raw x scale + offset`.
Example frame `0D4F02E5...`: `0D` = 13 mph, `4F` = 79 x 0.5 = 39.5 % battery.

## Run it

```
pip install -r requirements.txt
python -m unittest test_decoder.py -v
python build_telemetry.py data/EV_Data.csv
python decoder.py output/telemetry_frames.json
```

Decode a single frame:
```
python decoder.py 0D4F02E5B3AB06942E420016D97F00D2439A00580506A80100 profiles/robotaxi_profile.json
```

Every push also runs all of this on GitHub Actions (see the Actions tab), and the JSON output
is saved as a downloadable artifact.

## Files

| File | Purpose |
| --- | --- |
| `decoder.py` | Loads a profile, decodes frames, encodes frames |
| `build_telemetry.py` | Builds the fleet and its synthetic readings |
| `profiles/robotaxi_profile.json` | 25-byte frame layout |
| `profiles/demo_profile.json` | NextWork's 2-byte demo layout |
| `telemetry.schema.json` | JSON Schema for the readable output |
| `test_decoder.py` | 9 unit tests |
| `LEARN.md` | Step-by-step lessons |
