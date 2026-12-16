# SWD® Starter Kit – Commissioning
 
Configuration files, Python scripts and documentation for commissioning the **SWD®** motors of the ez-Wheel Starter Kit (left and right drive wheels).
 
Repository: <https://github.com/ezWheelSAS/swd-starter-kit-config>
 
---
 
## Table of Contents
 
1. [Overview](#overview)
2. [Repository Structure](#repository-structure)
3. [Node ID Assignment](#node-id-assignment)
4. [Safety and General Notes](#safety-and-general-notes)
5. [Method 1: Config Tool](#method-1-commissioning-using-the-config-tool)
6. [Method 2: Python Scripts](#method-2-commissioning-using-python-scripts)
7. [Configurable Parameters](#configurable-parameters)
8. [Verifying the Commissioning](#verifying-the-commissioning)
9. [Troubleshooting](#troubleshooting)
10. [References](#references)
 
---
 
## Overview
 
Two methods are available to commission the SWD motors:
 
| | Method 1 | Method 2 |
|---|----------|----------|
| **Tool** | Config Tool (GUI) | Python scripts + `ezw-smc-service` |
| **Configuration source** | `SWD_Left` / `SWD_Right` device configuration files | `swd_left_4_commissioning.py` / `swd_right_5_commissioning.py` |
| **Platform** | Computer running the Config Tool | Linux with SocketCAN (`can0`) |
| **Best for** | Quick, guided setup | Scriptable, repeatable, version-controlled setup |
 
Both methods result in the same outcome: each SWD gets its target Node ID and motor parameters.
 
> ⚠️ **CAUTION**
> Make sure all controllers are stopped and the motors are not operating before commissioning. Verify all wiring carefully to prevent incorrect configuration or unexpected motor operation.
 
---
 
## Repository Structure
 
```
swd-starter-kit-config/
├── README.md
└── commissioning/
    ├── StarterKit_IDEC.hucx             # Device configuration file
    ├── check_commissioning.py           # Checks the commissioning result
    ├── commissioning.py                 # Main script – parameters common to both SWDs
    ├── swd_left_4_commissioning.py      # Left SWD only  (Node ID 0x04)
    └── swd_right_5_commissioning.py     # Right SWD only (Node ID 0x05)
```
 
- **`commissioning.py`** – main script containing the parameters common to both SWDs.
- **`swd_left_4_commissioning.py`** – parameters specific to the left SWD.
- **`swd_right_5_commissioning.py`** – parameters specific to the right SWD.
 
---
 
## Node ID Assignment
 
| Motor | Node ID |
|-------|---------|
| SWD_Left | `0x04` |
| SWD_Right | `0x05` |
| Factory default (new SWD) | `0x10` |
 
A new SWD always starts with the factory-default Node ID `0x10`. Commission **one SWD at a time**, otherwise two new units will answer on the same ID.
 
---
 
## Safety and General Notes
 
- Keep all controllers stopped throughout commissioning.
- Always use the correct file/script for the matching motor (left vs right).
- Do not interrupt the configuration while it is being applied.
- Verify the final configuration before enabling motor operation.
 
---
 
## Method 1: Commissioning Using the Config Tool
 
### Prerequisites
 
- All electrical and communication connections completed according to the wiring instructions.
- The Config Tool is installed and ready.
- The `SWD_Left` and `SWD_Right` configuration files are available (clone or download this repository).
- All controllers are stopped.
 
### Procedure
 
1. **Verify the connections** – check that power and communication wiring are correct.
2. **Launch the Config Tool** – open it and make sure communication with the SWD is established.
3. **Select the Node ID** – choose the Node ID of the connected SWD (`0x10` for a new unit).
4. **Import the device configuration** – click **Import Device Configuration** (download icon), browse to the provided files and select:
   - `SWD_Left` for the left motor
   - `SWD_Right` for the right motor
5. **Review and modify parameters** – check the loaded values, change them if your application requires it, and confirm they match the intended motor.
6. **Apply the configuration** – click **Apply** at the bottom of the Config Tool and wait for it to finish.
7. **Verify** – confirm the new Node ID: `0x04` for SWD_Left, `0x05` for SWD_Right.
 
Repeat for the second motor.
 
---
 
## Method 2: Commissioning Using Python Scripts
 
### Prerequisites
 
- Linux computer with `git`, Python 3 and `sudo` rights.
- A **CAN-to-USB converter** and the SWD **IO cable**.
- ez-Wheel SMC services installed under `/opt/ezw/` (`ezw-smc-service`).
- All controllers stopped.
 
### Step 1: Clone the repository
 
```bash
git clone https://github.com/ezWheelSAS/swd-starter-kit-config.git
cd swd-starter-kit-config/commissioning
```
 
### Step 2: Edit the parameters
 
Open the script of the motor you want to commission and edit the values inside the `def main(argv):` function (see [Configurable Parameters](#configurable-parameters)).
 
```bash
nano swd_left_4_commissioning.py     # left SWD
nano swd_right_5_commissioning.py    # right SWD
```
 
### Step 3: Power up and connect the SWD
 
Power up the SWD and connect it to your computer with the IO cable and the CAN-to-USB converter.
 
### Step 4: Bring up the CAN interface
 
```bash
sudo ip link set can0 up type can bitrate 1000000 restart-ms 100
```
 
### Step 5: Start the SMC services
 
Follow the official documentation:
<https://github.com/ezWheelSAS/swd-services/blob/main/docs/md/usage.md>
 
**or** follow these manual steps:
 
**5.1 Configure the CAN bus on the Linux socket** (optional if already configured)
 
```bash
sudo ip link set down can0
sudo ip link set can0 up type can bitrate 1000000 restart-ms 100
sudo ip link set can0 txqueuelen 1000
```
 
**5.2 Configure a D-Bus session** (optional if one already exists)
 
```bash
unset LD_LIBRARY_PATH
/usr/bin/dbus-launch > /tmp/SYSTEMCTL_dbus.id
```
 
**5.3 Start `ezw-smc-service`**
 
```bash
export $(cat /tmp/SYS*.id)
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/opt/ezw/usr/lib
/opt/ezw/usr/bin/ezw-smc-service /opt/ezw/usr/etc/ezw-smc-core/drive_config.ini
```
 
The services started successfully if you see these logs in the terminal:
 
```
Initialize PDO success.
Initializing dbus service!
```
 
Keep this terminal open and use a **new terminal** for the next step. In the new terminal, export the same D-Bus session variables (`export $(cat /tmp/SYS*.id)`) if the script cannot reach the service.
 
### Step 6: Run the commissioning script
 
Run the script you edited, one SWD at a time:
 
```bash
# Left SWD (Node ID 0x04)
python3 swd_left_4_commissioning.py
 
# Right SWD (Node ID 0x05)
python3 swd_right_5_commissioning.py
```
 
> Confirm the exact invocation (arguments, Python version, required packages) against the scripts in the repository.
 
### Step 7: Verify the result
 
Check the commissioning with the provided script:
 
```bash
python3 check_commissioning.py
```
 
---
 
## Configurable Parameters
 
These values are set in `def main(argv):` of each script.
 
| Parameter | Description | SWD_Left | SWD_Right |
|-----------|-------------|----------|-----------|
| `instance_id` | Instance name | `"swd_left"` | `"swd_right"` |
| `node_id` | CANopen Node ID | `0x4` | `0x5` |
| `polarity` | Velocity demand / motor revolution increments are multiplied by -1 if `True` | `True` | `False` |
| `vl_acc_delta_speed` | Acceleration speed | `1500` | `1500` |
| `vl_dec_delta_speed` | Deceleration speed | `1500` | `1500` |
| `restart_acknowledge_behavior` | Restart acknowledgment behavior | `False` | `False` |
| `sls_1_vl_limit` | SLS-1 velocity limit | `680` | `680` |
| `sls_1_vl_time_monitoring` | SLS-1 time monitoring | `1000` | `1000` |
| `sls_2_vl_limit` | SLS-2 velocity limit | `850` | `850` |
| `sls_2_vl_time_monitoring` | SLS-2 time monitoring | `1000` | `1000` |
 
The left and right SWDs have opposite polarity because they are mounted mirrored on the robot. Values shown are the repository defaults at the time of writing; always check the scripts for the current ones.
 
---
 
## Verifying the Commissioning
 
After a successful commissioning (either method):
 
- SWD_Left is configured with Node ID `0x04`.
- SWD_Right is configured with Node ID `0x05`.
- The motor parameters from the configuration file or script are applied.
 
Verify the configuration before enabling motor operation.
 
---
 
## Troubleshooting
 
| Symptom | Things to check |
|---------|-----------------|
| Config Tool / script cannot find the SWD | Check power, IO cable and CAN wiring; confirm Node ID (`0x10` on a new unit). |
| `can0` not found | Check the CAN-to-USB converter is detected (`ip link`), then rerun the `ip link set can0 up ...` command. |
| SMC service shows no `Initialize PDO success.` log | Re-do the CAN setup (step 5.1), restart the D-Bus session and the service. |
| Script cannot connect to the service | Make sure `ezw-smc-service` is still running and the D-Bus variables are exported in the terminal running the script. |
| Two motors answer on the same ID | Commission one SWD at a time. |
| Motor spins in the wrong direction | Check `polarity` for that motor and that the left/right script was not swapped. |
 
---
 
## References
 
- Commissioning repository: <https://github.com/ezWheelSAS/swd-starter-kit-config>
- SWD services usage: <https://github.com/ezWheelSAS/swd-services/blob/main/docs/md/usage.md>
 
