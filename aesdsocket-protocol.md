# High-level goals
 
- Line-oriented ASCII protocol over TCP (same port 9000 as aesdsocket).
- Primary data source: /dev/envchar records from sensor_daemon.
- Support:
   - querying recent sensor history
   - querying current control mode
   - switching mode (AUTO / MANUAL)
   - forcing output ON/OFF in MANUAL mode

# Commands

All commands are single lines terminated with \n (LF).
Commands and keywords are case-sensitive and must be uppercase as shown.

1. GET LAST N
Return the last N presence records produced by sensor_daemon.
- Request
```
GET LAST <N>\n
```
where <N> is a positive integer.

- Success response
```
OK\n
<record_1>\n
<record_2>\n
...
<record_k>\n
END\n
```
Each <record_i> is exactly one line previously written to /dev/envchar, e.g.: `1970-01-01 00:05:19; presence=1; seq=25`

If fewer than N records exist, all available records are returned.

- Error response (bad N)
```
ERR INVALID_ARGUMENT "N must be a positive integer"\n
```

2. GET MODE
Return the current operating mode.
- Request
```
GET MODE\n
```
- Success response
```
OK MODE AUTO\n
```
or
```
OK MODE MANUAL\n
```

3. SET MODE AUTO
Switch system to automatic mode.
- Request
```
SET MODE AUTO\n
```
- Success response
```
OK MODE AUTO\n
```
- In AUTO mode, the output state is determined solely by the sensor logic (e.g. future rule like “ON if last presence=1 within X seconds”).
- Manual SET OUTPUT commands are ignored / rejected (see below).

4. SET MODE MANUAL
Switch system to manual control mode.
- Request
```
SET MODE MANUAL\n
```
- Success response
```
OK MODE MANUAL\n
```
In MANUAL mode, client SET OUTPUT commands directly control the output state.

5. SET OUTPUT ON
Force the output into ON state (valid only in MANUAL mode).
- Request
```
SET OUTPUT ON\n
```
- Success response (if MANUAL)
```
OK OUTPUT ON\n
```
- Error response (if AUTO mode)
```
ERR INVALID_STATE "Cannot SET OUTPUT while in AUTO mode"\n
```

6. SET OUTPUT OFF
Force the output into OFF state (valid only in MANUAL mode).
- Request
```
SET OUTPUT OFF\n
```
- Success response (if MANUAL)
```
OK OUTPUT OFF\n
```
- Error response (if AUTO mode)
```
ERR INVALID_STATE "Cannot SET OUTPUT while in AUTO mode"\n
```

7. Unknown / malformed commands
For any unrecognized or malformed command: `ERR UNKNOWN_COMMAND "<original line trimmed>"\n`

# Shared server state

Maintained in a global struct protected by a mutex:
```
typedef enum {
    MODE_AUTO = 0,
    MODE_MANUAL = 1
} control_mode_t;

typedef enum {
    OUTPUT_OFF = 0,
    OUTPUT_ON = 1
} output_state_t;

struct server_state {
    control_mode_t mode;
    output_state_t output;
    pthread_mutex_t lock;
};
```

# Threading model
- One thread per client connection (simple and matches aesdsocket pattern):
   - Listener thread accepts TCP connections
   - For each connection:
      - spawn worker thread
      - worker reads line(s), parses commands, writes responses
      - closes socket when client closes connection
- Shared resources:
   - /dev/envchar:
      - opened and read inside the worker handling GET LAST N
   - server_state:
      - protected by a pthread_mutex_t, locked around reads/writes