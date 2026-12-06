# system-monitor
A minimal system resources monitor.

Reads the contents of `/proc` (UNIX) or uses the Mach API (macOS) to calculate resource usage.
Has optional `curses` output. Snapshots to a `JSON` which can be read by other tools.

## usage
```bash
./sysmon [-h] [-v] [-f filepath]

  -h: help
  -v: ncurses output
  -f: log filepath
```
requires at least one argument.

## output

```bash
system-monitor -- press 'q' to quit.
output ~/monitor.json
uptime  25s: 5m:15h:98d

     cpu =   9.32% [ ||||                                               ]
  memory =  43.81% [ |||||||||||||||||||||                              ]
 load_1m =   1.60% [                                                    ]
 load_5m =   1.82% [                                                    ]
load_15m =   2.45% [ |                                                  ]
```

Output file:
```bash
{
  "cpu_pct": 9.32,
  "mem_used_kb": 3423944,
  "mem_total_kb": 7815440,
  "mem_used_pct": 43.81,
  "load_1m": 1.60,
  "load_5m": 1.82,
  "load_15m": 2.45,
  "timestamp": 1796570270,
  "uptime": "25s: 5m:15h:98d"
}
```
