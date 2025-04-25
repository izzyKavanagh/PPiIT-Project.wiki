# Network Simulation Project

## Overview
This is a network simulation project designed to simulate and manage the connections between various network devices, such as routers, switches, computers, DHCP servers, and web servers. It supports multiple modes for interaction and configuration of the network, including Free Mode and Guided Mode. The network is visualized as a topology, with devices being connected through various ports.

The project is organized into several components, including network devices, menus for user interaction, and tools for managing the network configuration and topology.

## Features
* Device Simulation: Simulate devices like routers, computers, switches, web servers, DNS servers, and DHCP servers.

* Network Topology: Manage the topology of the network, track device connections, and visualize them.

* Modes of Interaction:

* Free Mode: Manually configure devices and connections.

* Guided Mode: Follow a step-by-step guide to configure devices and network.

* Static IP Allocation: Use DHCP servers to allocate static IP addresses to devices.

* Device Connectivity: Connect and disconnect devices, visualize the network adjacency list.

## Project Structure
**### Network**
The Network package is responsible for managing the topology of the network and the interactions between the devices.

### Classes:
1. NetworkSimulationRunner
* Main entry point to run the simulation.
* Provides the user interface for selecting modes (Free Mode, Guided Mode, Exit).
* Initializes the network and devices.

2. NetworkManager
* Manages network operations like IP allocation, device configuration, and connection management.

3. Topology
* Stores and manages the network topology, which consists of a list of devices and their connections.
* Provides methods for connecting/disconnecting devices and updating the adjacency list.
* Includes methods for device search based on IP addresses and names.


**### 2. Devices**
The Devices package contains the different types of devices that can be part of the network, such as computers, switches, routers, and servers.

### Classes:
1. Device
* A base class representing a generic network device. It includes basic attributes like name, ipAddress, and totalPorts.
* Router, Switch, Computer, WebServer, DHCPServer, DNSServer
* -> These are subclasses of Device, each representing a specific type of network device with additional features like VLAN configurations, static IP assignments, etc.

2. VLANInterface
* Represents a VLAN interface, which stores an IP address for a specific VLAN.

**### Menus**
The Menus package provides different interfaces for the user to interact with the simulation.

### Classes:
1. MainMenu
* Displays the main menu and handles user input for selecting a mode of operation.

2. FreeModeMenu
* Handles user interaction for the Free Mode, allowing manual configuration of devices and their connections.

3. GuidedModeMenu
* Provides a guided experience for configuring the network step by step.

# Getting Started
## Prerequisites
### To run this simulation, you'll need:
* Java Development Kit (JDK) 8 or higher
* An IDE like Eclipse for easy code editing, or IntelliJ IDEA
* A terminal or command prompt to run the Java files

# Running the Simulation
### Clone the Repository
* git clone https://github.com/izzyKavanagh/PPiIT-Project

### Import the Project
* If using Eclipse, select File > Import > Existing Projects into Workspace and select the project directory.
* Run the NetworkSimulationRunner Class
* In Eclipse, right-click on the NetworkSimulationRunner.java file and choose Run As > Java Application.

### Choose a Mode
* Free Mode: Manually configure the network and devices.
* Guided Mode: Follow step-by-step instructions to configure the network.

# Usage
### Free Mode
In Free Mode, you have full control over the network setup. You can:
* Register devices and connect them.
* Configure IP addresses and VLANs.
* Disconnect devices and view the topology.

### Guided Mode
* In Guided Mode, you are taken through a series of steps to configure the network. This is ideal for users who are not familiar with network configurations and need a structured approach.
