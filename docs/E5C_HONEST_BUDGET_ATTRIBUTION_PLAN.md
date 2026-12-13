# E5c: adaptation and representation attribution

E5c evaluates transfer to held-out architectures at target-label budgets of 4, 8, 16, 32 and 64. It compares zero-shot predictions, calibration, frozen pretrained and random features, and head tuning. Five deterministic support orders provide nested support sets; query examples are excluded from adaptation. The random-feature comparison measures the contribution of the pretrained encoder under the matched setup.

See the E5c runner and analysis scripts in `scripts/` for the fit matrix, inputs and outputs. Use each script's `--help` for invocation. Preserve the split manifests and resolved run configurations when interpreting results.
