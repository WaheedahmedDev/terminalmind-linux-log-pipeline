# TerminalMind Labs — Linux Shell Log Cleanup Pipeline

A lightweight, single-line Bash pipeline built on a headless Linux environment to filter, deduplicate, and reformat raw server log dumps for an intrusion detection model—using strictly standard GNU core utilities with zero intermediate files.

## One-Liner Pipeline

```bash
cat raw_logs.csv | grep -i "error" | uniq | tr '\n' ',' > output/cleaned_logs.csv
