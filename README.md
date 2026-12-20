# OrbitX Space Mission Control Network

CSE421 Computer Networks (Lab) group project, BRAC University.

A network for a fictional space agency, built in Cisco Packet Tracer. It connects six modules (Launch Control, Telemetry, Crew Quarters, Research Lab, Communications and Mars Base) using VLSM addressing, static routing with floating backup routes, RIPv2, DHCP, DNS, web and email services.

## Topology

![OrbitX network topology](OrbitX_Topology.png)

## Files

| File | Description |
| --- | --- |
| `OrbitX.pkt` | Packet Tracer project file (made with Packet Tracer 8.2.1) |
| `OrbitX_Project_Report.pdf` | VLSM, address table, configuration commands, testing and assumptions |
| `OrbitX_Addressing_Table.pdf` | Addressing table of all devices |
| `OrbitX_Work_Distribution.pdf` | Work distribution among group members |
| `OrbitX_Topology.png` | Labeled topology diagram |
| `OrbitX_VLSM_Tree.png` | VLSM tree |

## Base network

Base network is **15.56.0.0/16**, taken from the last four digits of student ID 23301556.

![VLSM tree](OrbitX_VLSM_Tree.png)

## VLSM

| Network | Hosts needed | Address |
| --- | --- | --- |
| Launch Control LAN | 264 | 15.56.0.0/23 |
| Crew Quarters LAN | 183 | 15.56.2.0/24 |
| Telemetry LAN | 143 | 15.56.3.0/24 |
| Mars Base LAN | 114 | 15.56.4.0/25 |
| Research Lab LAN | 92 | 15.56.4.128/25 |
| Communications LAN | 63 | 15.56.5.0/25 |
| LC - Telemetry - CQ shared link | 3 | 15.56.5.128/29 |
| LC - Lab link | 2 | 15.56.5.136/30 |
| LC - Comms link (serial) | 2 | 15.56.5.140/30 |
| LC - Mars link (serial) | 2 | 15.56.5.144/30 |
| Comms - Mars link (serial) | 2 | 15.56.5.148/30 |

## Routing

- **RIPv2** runs on Launch Control, Telemetry and Crew Quarters routers (`network 15.0.0.0`, `no auto-summary`, passive interfaces on LANs). Launch Control redistributes its static routes into RIP.
- **Static routing** is used for Research Lab (default route), Communications and Mars Base.
- **Floating static routes** (AD 10) on Communications and Mars Base give a backup path through the Comms - Mars serial link if a link to Launch Control goes down.

## Services

- **DHCP:** Launch Control router serves the LC, Telemetry, Crew Quarters and Lab LANs (with `ip helper-address` relay). Comms and Mars Base have their own DHCP servers.
- **DNS:** 15.56.0.2
- **Web:** Telemetry (15.56.3.2) and Mars Base (15.56.4.2)
- **Email:** mission server 15.56.0.3 and crew server 15.56.2.2
- **Printers:** one in each module, with static IPs

## How to test

1. Open `OrbitX.pkt` in Packet Tracer 8.2.1 or newer.
2. On any PC, run `ipconfig` to see the DHCP address.
3. Ping a PC in another module, for example from LC-PC0: `ping 15.56.4.132`.
4. On the Telemetry router, run `show ip route` to see the RIP (R) routes.
5. To test failover, shut down `Serial0/3/0` on the Mars router and check that the floating route is installed.

## Note

Packet Tracer's email client does not accept addresses ending in `.space`, so the email client settings use a shorter domain. Details are in the report.

## Group members

| Name | ID | Part |
| --- | --- | --- |
| Nafisa Nawar Adrita | 23301556 | Static routing |
| Maria Zaman Oyshi | 22301344 | DHCP and email |
| Shimla Aktar | 23101522 | Topology, base setup and dynamic routing (RIPv2) |
