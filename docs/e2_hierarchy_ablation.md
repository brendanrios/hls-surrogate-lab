# E2 hierarchy ablation

E2 compares an orderless hierarchy control with LLVM-Hier to test structured block, function and call composition. Two additional ablations remove block-CFG messages or callee-state injection. Contrasts are paired by architecture and training seed; cluster bootstrap intervals describe architecture variation for each fitted pair.

Use `scripts/run_e2.py --help` to configure the manifest, models, seeds and output directory. Use `scripts/analyze_e2_hierarchy.py --help` to compare the resulting predictions with matching LLVM-Hier predictions. Preserve the frozen manifest and vocabulary used by the runs.
