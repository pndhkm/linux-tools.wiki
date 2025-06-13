
# Process Analysis

A Linux bash script to analyze and monitor system processes by CPU and Memory usage with detailed process information.

## Features

- View top CPU-consuming processes
- View top Memory-consuming processes
- Detailed process information including:
  - User, PID, PPID
  - CPU and Memory usage percentages
  - Uptime and start time
  - Command and full command line
  - Current working directory
  - Thread count
  - Open file descriptors
  - Child processes count

## Installation

No installation needed! Run directly with:

```bash
bash <(curl -s https://raw.githubusercontent.com/pndhkm/linux-tools/main/process_analysis.sh) [mode] [options]
```

## Usage

### Basic Syntax

```bash
bash process_analysis.sh [cpu|memory] [-n number_of_processes]
```

### Examples

1. **Analyze top CPU-consuming process**:
```bash
bash <(curl -s https://raw.githubusercontent.com/pndhkm/linux-tools/main/process_analysis.sh) cpu -n 1
```

2. **Analyze top 2 Memory-consuming processes**:
```bash
bash <(curl -s https://raw.githubusercontent.com/pndhkm/linux-tools/main/process_analysis.sh) memory -n 2
```

3. **Analyze both CPU and Memory (top 5 processes each - default)**:
```bash
bash <(curl -s https://raw.githubusercontent.com/pndhkm/linux-tools/main/process_analysis.sh)
```

## Options

| Option | Description                          | Default Value |
|--------|--------------------------------------|---------------|
| `cpu`  | Show only CPU analysis               | N/A           |
| `memory` | Show only Memory analysis          | N/A           |
| `-n N` | Number of top processes to display   | 5             |

## Output Includes

For each analyzed process:
- Basic process information (PID, user, CPU%, MEM%)
- Process start time and uptime
- Complete command line
- Current working directory
- Resource utilization details
- Thread and child process count
- Open file descriptors count

## Requirements

- Linux system with `/proc` filesystem
- Bash shell
- Standard GNU utilities (ps, awk, etc.)

## Notes

- Run with `sudo` for complete process information
- Processes that terminate during analysis will be reported as "N/A"
- The script is read-only and makes no system changes
