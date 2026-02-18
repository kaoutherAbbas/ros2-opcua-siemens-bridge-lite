# ros2-opcua-siemens-bridge-lite
# ROS2 ↔ Siemens PLC OPC UA Bridge (Lite)

This project provides a lightweight and reusable communication framework between **ROS2** and **Siemens S7-1500 PLC** using **OPC UA**.

It is designed as a clean PLC-side API (DB + UDT + Handshake) and a ROS2-side client node.

---

## Features

- OPC UA based communication
- Standard Command / Status / Vision structures
- Valid/Ack handshake protocol
- Connection watchdog (ROS Alive monitoring)
- Command buffering with CmdID
- Status publishing with StatusID

---

## PLC Side (TIA Portal)

### Included blocks
- `UDT_ROS2_Command`
- `UDT_ROS2_Status`
- `UDT_ROS2_Handshake`
- `UDT_ROS2_VisionObject`
- `DB_ROS2_OPCUA`
- `FB_ROS2_ConnectionMonitor`
- `FB_ROS2_CommandReceiver`
- `FB_ROS2_StatusPublisher`

### Handshake Logic

ROS writes:
- `Handshake.ROS_Alive`
- `Handshake.ROS_Cmd_Valid`
- `Handshake.LastCmdID`
- `Command`

PLC writes:
- `Handshake.PLC_Cmd_Ack`
- `Handshake.PLC_Status_Valid`
- `Handshake.LastStatusID`
- `Status`

---

## ROS2 Side

The ROS2 node connects to the PLC OPC UA server and allows:
- Publishing PLC status to ROS2 topics
- Sending commands from ROS2 to PLC
- Monitoring PLC connection

---

## Quick Start

### 1. PLC Setup
- Enable OPC UA Server in CPU settings
- Import UDT/FB blocks
- Create `DB_ROS2_OPCUA` in non-optimized mode
- Expose DB tags in OPC UA communication settings

### 2. ROS2 Setup
```bash
pip3 install asyncua
colcon build
source install/setup.bash
ros2 run opcua_ros2_bridge bridge_node
