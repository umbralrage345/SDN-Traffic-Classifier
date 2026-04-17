# SDN Traffic Classification using Ryu and Mininet

## Overview

This project demonstrates a Software Defined Networking (SDN) based traffic classification and control system using the Ryu controller and Mininet.

The controller dynamically analyzes incoming packets and applies flow rules to allow or block traffic based on predefined conditions.

## Features

* Traffic classification (ARP, ICMP, TCP)
* Dynamic flow rule installation
* MAC learning switch implementation
* Selective traffic forwarding
* Packet blocking for unwanted traffic
* Real-time monitoring using Ryu logs

## Technologies Used

* Python
* Ryu SDN Controller
* Mininet
* OpenFlow Protocol

## Project Structure

```
.
├── traffic_classifier.py
├── README.md
```

## Topology

* 1 Switch (s1)
* 3 Hosts (h1, h2, h3)

## How to Run

### Step 1: Start Ryu Controller

```
cd ~/Desktop
PYTHONPATH=./ryu python3 ryu/ryu/cmd/manager.py traffic_classifier.py
```

### Step 2: Start Mininet

```
sudo mn --topo single,3 --controller remote
```

### Step 3: Test Connectivity

```
mininet> pingall
```

## Traffic Rules

| Traffic Type  | Action  |
| ------------- | ------- |
| ARP           | Allowed |
| ICMP          | Allowed |
| TCP (Port 80) | Allowed |
| Others        | Dropped |

## Results

* Successful packet transmission between hosts
* 0% packet loss after correct flow rule implementation
* Dynamic traffic control achieved

## Future Enhancements

* Add QoS-based traffic prioritization
* Implement DDoS detection
* Integrate machine learning for traffic analysis

## Author

Abhyudaya



