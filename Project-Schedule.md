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

## Updates after Sprint 1 completed
I have created all the Github repos, schedule, installed and compiled Buildroot with base_externals set up as well. Additionally, I have configured and booted a new Raspberry Pi5.

<img width="800" height="550" alt="image" src="https://github.com/user-attachments/assets/dc7871f2-410e-4e52-aef4-1a8102e85d74" />

<img width="800" height="550" alt="image" src="https://github.com/user-attachments/assets/d24fac66-3b4d-4567-9082-5b003651bf44" />

I attached pictured as well to the Sprint 1 issues.
