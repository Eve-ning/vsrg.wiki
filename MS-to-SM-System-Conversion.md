# Millisecond to StepMania System

## MS to SM

### Early Resets
Sometimes the BPM values don't match up correctly by offset, or when BPM changes on the 1st, 2nd or 3rd beat, that causes the BPM to not be "valid" for SM use.

To fix this, we **override** the BPM used and recalculate a correct one based on how much the beat is mismatched.