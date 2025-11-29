# Project Schedule

Team Members

- Andrea Fuggetta

GitHub Projects Board

TBD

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

### **Issue #2** – Set Up Buildroot External Tree for Raspberry Pi 5 - [LINK](https://github.com/afuggetta/final-project-assignment-afuggetta/issues/4)

DoD:

- Buildroot cloned or added as submodule
- br-external/ tree created with at least:
- configs/raspberrypi5_defconfig (or closest Pi supported)
- external.mk
- Config.in
- make raspberrypi5_defconfig followed by make completes without errors
- Resulting SD card image is created in output/images/
- External tree documented in wiki

### **Issue #3** – Boot Baseline Image on Raspberry Pi 5 - [LINK](https://github.com/afuggetta/final-project-assignment-afuggetta/issues/2)

**Dependent on Issue #2**

DoD:

- Image flashed to SD card
- Pi 5 boots into a minimal Buildroot shell
- Networking tested (Ethernet or Wi-Fi)
- Boot process documented in wiki
- Photos or logs included

### **Issue #4** – Create GitHub Projects Kanban Board - [LINK](https://github.com/afuggetta/final-project-assignment-afuggetta/issues/3) [COMPLETE]

DoD:

- [x] Public GitHub repo created under personal account
- [x] GitHub Projects board created
- [x] Columns:
   - "Defaults'
   - Sprint
- [x] All Sprint 1 issues added
- [x] Board linked in Schedule page