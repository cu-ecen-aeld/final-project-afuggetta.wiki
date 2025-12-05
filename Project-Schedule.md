# Project Schedule

Team Members

- Andrea Fuggetta

[GitHub Projects Board](https://github.com/users/afuggetta/projects/2/views/1)

## Sprint breakdown

<table>
 <tr>
   <th>Sprint</th>
   <th>Dates</th>
   <th>Goals</th>
 </tr>
 <tr>
   <td>Sprint 1</td>
   <td>Day 1–3</td>
   <td>Buildroot setup, external tree, Pi boots, wiki pages, issues created</td>
 </tr>
 <tr>
   <td>Sprint 2</td>
   <td>Day 4-7</td>
   <td>Kernel module /dev/envchar, sensor daemon, TCP server extensions</td>
 </tr>
 <tr>
   <td>Sprint 3</td>
   <td>Day 8–10</td>
   <td>Web UI, auto-control logic, testing, documentation, polish</td>
 </tr>
</table>

## Sprint 1

### **Issue #1** – Create Project Overview and Schedule Wiki Pages - [LINK](https://github.com/afuggetta/final-project-assignment-afuggetta/issues/1) [COMPLETE]

DoD:

- [x] Project Overview page created using template provided
- [x] Includes: goals, diagram, build system, hardware, open-source usage, previous assignments, course content, new content, repo layout, team roles
- [x] Schedule page created & linked
- [x] Pages are publicly visible and linked from README.md
- [x] Screenshot of wiki included in repository or issue

### **Issue #2** – Set Up Buildroot External Tree for Raspberry Pi 5 - [LINK](https://github.com/afuggetta/final-project-assignment-afuggetta/issues/4) [COMPLETE]

DoD:

- [x] Buildroot cloned or added as submodule
- [x] br-external/ tree created with at least:
- [x] configs/raspberrypi5_defconfig (or closest Pi supported)
- [x] external.mk
- [x] Config.in
- [x] make raspberrypi5_defconfig followed by make completes without errors
- [x] Resulting SD card image is created in output/images/
- [x] External tree documented in wiki

### **Issue #3** – Boot Baseline Image on Raspberry Pi 5 - [LINK](https://github.com/afuggetta/final-project-assignment-afuggetta/issues/2) [COMPLETE]

**Dependent on Issue #2**

DoD:

- [x] Image flashed to SD card
- [x] Pi 5 boots into a minimal Buildroot shell
- [x] Networking tested (Ethernet or Wi-Fi)
- [x] Boot process documented in wiki
- [x] Photos or logs included

### **Issue #4** – Create GitHub Projects Kanban Board - [LINK](https://github.com/afuggetta/final-project-assignment-afuggetta/issues/3) [COMPLETE]

DoD:

- [x] Public GitHub repo created under personal account
- [x] GitHub Projects board created
- [x] Columns:
   - "Defaults'
   - Sprint
- [x] All Sprint 1 issues added
- [x] Board linked in Schedule page

### Updates after Sprint 1 completed
I have created all the Github repos, schedule, installed and compiled Buildroot with base_externals set up as well. Additionally, I have configured and booted a new Raspberry Pi5.

<img width="800" height="550" alt="image" src="https://github.com/user-attachments/assets/dc7871f2-410e-4e52-aef4-1a8102e85d74" />

<img width="800" height="550" alt="image" src="https://github.com/user-attachments/assets/d24fac66-3b4d-4567-9082-5b003651bf44" />

I attached pictured as well to the Sprint 1 issues.

## Sprint 2

### Implement envchar kernel module skeleton [LINK](https://github.com/afuggetta/final-project-assignment-afuggetta/issues/5) [COMPLETE]
DoD

- envchar.c created inside project_base/package/envchar/
- Implements:
   - module init/exit
   - alloc_chrdev_region()
   - cdev_init() and cdev_add()
   - class_create() & device_create()
   - simple read/write using an in-kernel buffer
- Compiles successfully when run using kernel headers outside Buildroot: `make -C /lib/modules/$(uname -r)/build M=$PWD modules`
- Code reviewed & committed

### Add Buildroot package for envchar module [LINK](https://github.com/afuggetta/final-project-assignment-afuggetta/issues/6) [COMPLETE]
DoD

- envchar.mk created with:
- module build recipe using Kbuild
- install rule that copies envchar.ko into the target at `/lib/modules/<kernel-version>/`
- Config.in updated with: 
```
config BR2_PACKAGE_ENVCHAR
    bool "envchar kernel module"
```
- External tree Config.in sources envchar/Config.in
- make menuconfig shows:
```
External options  --->
    [ ] envchar kernel module
```
- After enabling it, the Buildroot system builds without error

### Rebuild image with envchar and verify loading on Pi [LINK](https://github.com/afuggetta/final-project-assignment-afuggetta/issues/7) [COMPLETE]
DoD

- Buildroot image rebuilt with envchar enabled: `make -j$(nproc)`
- Flash new image and boot Pi 5
- Enable new module. Run:
```
insmod /lib/modules/$(uname -r)/envchar.ko
ls -l /dev/envchar
```
- Confirm /dev/envchar is created:
```
echo "hello" > /dev/envchar
cat /dev/envchar
```
- Evidence attached to issue:
   - picture/screenshot
   - console logs

### Design sensor record format for /dev/envchar [LINK](https://github.com/afuggetta/final-project-assignment-afuggetta/issues/8) [COMPLETE]
DoD

- Defined struct for sensor records documented in the issue, most likely something like the below:
```
struct env_record {
    uint64_t timestamp_ms;
    int proximity_state;  // 0 or 1
    int temperature_mC;   // optional
};
```
- Decision documented whether records are:
   - variable-length strings
   - binary fixed-size entries
- Clarified behavior:
   - buffer overwriting method
   - max record count or circular behavior
- Update the Project Overview page

### Implement minimal sensor_daemon C application [LINK](https://github.com/afuggetta/final-project-assignment-afuggetta/issues/9) [COMPLETE]
DoD

- sensor_daemon.c created in project_base/package/sensor_daemon/
- Includes:
   - main loop
   - periodic sleep (e.g. 1 Hz)
   - read GPIO or placeholder if sensor not connected
   - write formatted string or binary record to /dev/envchar
   - clean shutdown via SIGINT/SIGTERM

### Create Buildroot package for sensor_daemon [LINK](https://github.com/afuggetta/final-project-assignment-afuggetta/issues/10) [COMPLETE]
DoD

- sensor_daemon.mk created with:
- build recipe to compile sensor_daemon using $TARGET_CC
- install rule to copy into: `/usr/bin/sensor_daemon'
- Config.in added:
```
config BR2_PACKAGE_SENSOR_DAEMON
    bool "sensor daemon"
```
- Added to top-level external Config.in
- Appears in `make menuconfig`
- Buildroot builds it successfully
- Binary appears in target rootfs

### Integrate sensor_daemon into init system & autostart [LINK](https://github.com/afuggetta/final-project-assignment-afuggetta/issues/11) [COMPLETE]
DoD

- Startup script added at: `project_base/package/sensor_daemon/S41sensor_daemon`
- Script:
   - starts daemon in background
   - logs to syslog or /var/log
   - supports stop command
- Verified on Pi: `ps | grep sensor_daemon`
- Daemon automatically starts on boot
- Evidence provided in issue comments

### Extend aesdsocket protocol definition for Sprint 3 (next sprint) [LINK](https://github.com/afuggetta/final-project-assignment-afuggetta/issues/12) [COMPLETE]
DoD

- Document the new commands the server will support:
```
GET LAST N
GET MODE
SET MODE AUTO
SET MODE MANUAL
SET OUTPUT ON
SET OUTPUT OFF
```
- Define response formats
- Define threading model (one thread per connection, or command queue)
- Add this protocol specification to a wiki page

### Update Buildroot defconfig [LINK](https://github.com/afuggetta/final-project-assignment-afuggetta/issues/13) [COMPLETE]
DoD

- After all Sprint 2 packages are enabled in Buildroot with `make menuconfig`, enable:
   - ENVCHAR
   - SENSOR_DAEMON
- Save .config
- Export defconfig: `make savedefconfig BR2_DEFCONFIG=../project_base/configs/raspberrypi5_defconfig`
- Commit updated defconfig to your external tree

### Update Schedule & GitHub Project Board [LINK](https://github.com/afuggetta/final-project-assignment-afuggetta/issues/14) [COMPLETE]
DoD

- Update issues accordingly (To Do → In Progress → Done)
- Update Schedule wiki page with:
   - new issue links
   - dependencies
   - updated statuses
- Ensure project board matches actual progress
- Confirm sprint timeline is still accurate

### Updates after Sprint 2 completed
Sprint 2 focused on bringing up the Raspberry Pi 5 hardware using Buildroot, integrating a custom kernel module (envchar), implementing a user-space daemon (sensor_daemon), and preparing the extended command protocol for Sprint 3’s full server implementation.
Major accomplishments in this sprint include full end-to-end data flow from the kernel driver → user-space daemon → device node, along with reproducible Buildroot images. Please follow the issues' links for more details. Some screenshots below.
<img width="1344" height="621" alt="image" src="https://github.com/user-attachments/assets/f6fcfc59-4220-4a98-9684-b304d3ce5fad" />

<img width="719" height="928" alt="image" src="https://github.com/user-attachments/assets/76a49889-9ffd-40f4-be49-69b26c039c85" />

## Sprint 3

### Implement aesdsocket command parser [LINK](https://github.com/afuggetta/final-project-assignment-afuggetta/issues/15)
Implement a line-oriented parser for the extended command protocol defined in Sprint 2. The parser must extract commands, validate syntax, and convert each client request into a structured internal representation.
DoD
- A standalone parse_command() function implemented and unit-testable.
- Extracts command name, arguments, mode/output states.
- Fully validates numeric arguments (e.g., N > 0).
- Integrated into per-connection worker threads.
- Robust against partial reads, trailing whitespace, and extraneous characters.
- Documented in wiki under Sprint 3 – Command Parsing Model.

### Implement aesdsocket command parser [LINK](https://github.com/afuggetta/final-project-assignment-afuggetta/issues/16) [COMPLETE]
DoD
- Correct file reading logic from /dev/envchar.
- Supports arbitrary N (up to available records).
- Handles large buffer sizes safely (line-by-line recommended).
- Thread-safe: multiple clients can issue GET commands concurrently.
- Passed manual tests with real sensor_daemon output.

### Implement MODE commands (GET MODE, SET MODE AUTO, SET MODE MANUAL) [LINK](https://github.com/afuggetta/final-project-assignment-afuggetta/issues/17) [COMPLETE]
DoD
- Shared global state struct created.
- pthread_mutex_t used for synchronization.
- GET/SET mode commands update or query internal state.
- Invalid transitions correctly rejected.
- Added documentation for mode behavior.

### Implement MANUAL output controls (SET OUTPUT ON/OFF) [LINK](https://github.com/afuggetta/final-project-assignment-afuggetta/issues/18) [COMPLETE]
DoD
- Output state (ON|OFF) stored in shared server state.
- Protected by mutex.
- Commands update state only in MANUAL mode.
- Appropriate error returned otherwise.
- Documented in wiki.

### Implement threading model (one thread per client) [LINK](https://github.com/afuggetta/final-project-assignment-afuggetta/issues/19) [COMPLETE]
DoD
- Working multi-threaded server.
- No memory leaks (tested with Valgrind on x86).
- Clean termination on signal.
- Multiple simultaneous clients behave correctly.

### Add connection logging [LINK](https://github.com/afuggetta/final-project-assignment-afuggetta/issues/20) [COMPLETE]
DoD
- Logging prints to stdout or syslog.
- Includes client IPv4/IPv6 address.
- Appears once per connect/disconnect.
- No duplicate entries.

### Create Buildroot package for aesdsocket [LINK](https://github.com/afuggetta/final-project-assignment-afuggetta/issues/21) [COMPLETE]
DoD
- package/aesdsocket/aesdsocket.c added.
- aesdsocket.mk created with proper build/install rules.
- Config.in entry added and included in external Config.in.
- Package selectable under Buildroot menu.
- Builds into rootfs under /usr/bin/aesdsocket.

### Integrate aesdsocket into init system (autostart) [LINK](https://github.com/afuggetta/final-project-assignment-afuggetta/issues/22) [COMPLETE]
DoD
- Script added to overlay: /etc/init.d/S50aesdsocket.
- Starts aesdsocket in background mode.
- Stops successfully during shutdown.
- Verified via reboot test.
- Server accessible on port 9000 automatically.

### Perform full end-to-end system validation [LINK](https://github.com/afuggetta/final-project-assignment-afuggetta/issues/23) [COMPLETE]
DoD
- All tests recorded in wiki.
- Sample client session included.
- Any discovered bugs fixed or documented.

### Update Sprint 3 documentation & wiki [LINK](https://github.com/afuggetta/final-project-assignment-afuggetta/issues/24) [COMPLETE]
DoD
- Updated architecture diagram:
- sensor_daemon → /dev/envchar → aesdsocket → TCP client
- Add threading model diagram
- Add protocol command table
- Add example client interactions
- Update build instructions
- Add Sprint 3 summary

### Updates after Sprint 2 completed

Sprint 3 focused on implementing the full network-facing functionality of the project using the aesdsocket TCP server. This sprint completed the protocol layer, multi-threaded server behavior, shared state management, and integration with the previously developed kernel module (envchar) and sensor daemon (sensor_daemon). The system is now capable of serving real-time environment records and controlling device mode/output over a network interface.
The sensor remained simulated as it would require some voltage adjustment and I didn't have the time to purchase what I needed. I will show the sensor during the demo video.

Below a screenshot of the commands running and their response.
<img width="1196" height="552" alt="image" src="https://github.com/user-attachments/assets/7959486a-5080-4c32-8287-c399761c7662" />

<img width="1185" height="1584" alt="image" src="https://github.com/user-attachments/assets/3f5cbe5c-1e5d-47d7-b95a-d140c1c8b944" />
