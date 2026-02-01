# AI-SRE System Monitor

## Overview
This project is a real-time system monitoring tool that tracks CPU and memory usage. It logs system metrics periodically and alerts when thresholds are breached, ensuring proactive management of system health.

## Architecture
- Python script uses psutil for resource monitoring.
- Logs metrics with timestamps and warnings.
- Configurable thresholds and intervals via command line.

## Flow
graph TD
  Start --> Collect[Collect CPU & Memory Usage]
  Collect --> Log[Log Metrics]
  Log --> Alert[Check Thresholds]
  Alert --> Wait[Wait Before Next Check]
  Wait --> Collect

## Usage
1. Install dependencies:
pip install psutil
2. Run the monitor:
python monitor.py --interval 5 --cpu-threshold 80 --mem-threshold 70
3. Check logs in `system_monitor.log`.

## References
- [psutil Documentation](https://psutil.readthedocs.io/)
- [Python Logging Module](https://docs.python.org/3/library/logging.html)

