# E7: hierarchical message operators

E7 compares local message and update operators while holding the hierarchical encoder and training protocol fixed. Candidates include relation mixing, receiver gates, reverse message flow, aggregation changes, recurrent updates and PNA. The screen uses validation architectures; confirmation compares selected candidates with the canonical model on held-out test architectures, paired by architecture and seed.

Use `scripts/run_e7_message_operators.py --help` to select candidates and run a screen or confirmation, and `scripts/analyze_e7_screen.py --help` to analyze a completed screen. A dry run can inspect the job list before training.
