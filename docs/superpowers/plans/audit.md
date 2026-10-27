# Audit

## plan1.md
The plan was reviewed and no problem was found.

## final audit
1. `code/detect_thumbs.py`, line 293: `cv2.waitKey(1)` uses a hard-coded timeout value (1 ms). Rule R0 requires timeouts to be read from configuration, not written as literals.
2. `code/detect_thumbs.py`, line 276: `put_text` uses hard-coded positional and style values (`12`, `14`, `0.45`, `1`). Rule R0 forbids hard-coded UI layout values; they should be in configuration.
3. `code/thumb_detector.py`, line 180: `is_thumb_extended` compares distances without checking for `NaN` or invalid landmark values. If landmarks are corrupted, the comparison silently returns `False` instead of raising an explicit error (Rule R8: no silent fallback).
4. `code/emotion_detector.py`, line 105: `max(scores, key=scores.get)` relies on dictionary insertion order to break ties when all scores are zero. If `min_score` is misconfigured to 0, this arbitrarily returns the first emotion label instead of "neutre". Rule R3 requires explicit error handling for missing or invalid configuration values.
5. `code/detect_thumbs.py`, line 265: `draw_hand` is called without verifying that `hand.landmarks` is non-empty and valid. A malformed hand object could cause a crash or incorrect rendering without a clear error message (missing error path).
