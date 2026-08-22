 Lab Infrastructure: Basic Cisco Network Setup

 1. Lab Overview

This lab demonstrates how to build and configure a basic network using Cisco Packet Tracer.

The lab consists of:

 One Cisco 3650 switch
 Two laptops
 Ethernet connections
 IPv4 configuration
 MAC address configuration
 Subnet mask configuration
 Default gateway configuration
 DNS configuration
 Connectivity testing using `ping`
 DNS testing using `nslookup`

The lab also compares the physical network setup with the simulated Packet Tracer environment. 

---

 2. Network Topology

The final basic topology consists of two laptops connected to one switch:

```text
                    ┌─────────────────┐
                    │    Switch 1     │
                    │   Cisco 3650    │
                    └───────┬─┬───────┘
                            │ │
              G1/0/1       │ │       G1/0/2
                            │ │
                   ┌────────┘ └────────┐
                   │                   │
             ┌─────▼─────┐       ┌─────▼─────┐
             │  Laptop 1 │       │  Laptop 2 │
             │192.168.1.1│       │192.168.1.2│
             └───────────┘       └───────────┘
```

 Network Addressing

| Device   | IP Address  | Subnet Mask   | Default Gateway | DNS     |
| -------- | ----------- | ------------- | --------------- | ------- |
| Laptop 1 | 192.168.1.1 | 255.255.255.0 | 192.168.1.254   | 8.8.8.8 |
| Laptop 2 | 192.168.1.2 | 255.255.255.0 | 192.168.1.254   | 8.8.8.8 |

 MAC Addresses

| Device   | MAC Address    |
| -------- | -------------- |
| Laptop 1 | 0001.4141.4141 |
| Laptop 2 | 0002.2222.2222 |

These MAC addresses are the values configured in the Packet Tracer portion of the lab.  

---

 3. Lab Procedure

 Step 1 — Open Cisco Packet Tracer

Start Cisco Packet Tracer and create a new topology.

The purpose of the exercise is to build the network yourself rather than simply watching someone else build it.

<img width="1917" height="991" alt="Screenshot 2026-08-22 061554" src="https://github.com/user-attachments/assets/a9f2ef54-2b4e-48d4-8a55-5d14ca591186" />


---

 Step 2 — Add the Cisco 3650 Switch

Go to:

Switches → 3650

Add the Cisco 3650 switch to the topology.

The Cisco 3650 is the switch used for this lab.

To configure the switch, select the device and open the CLI.

In the physical environment, the switch must be powered on before it can be configured. 

Screenshot:
📸 Add Screenshot 2 here — Cisco 3650 switch added to Packet Tracer.

---

 Step 3 — Understand Physical and Logical Topology

Packet Tracer provides two important views:

 Physical Topology

Shows the physical representation of the devices and their connections.

 Logical Topology

Shows how the devices are logically connected within the network.

The lab demonstrates both the physical network and its Packet Tracer representation. 

Screenshot:
📸 Add Screenshot 3 here — Physical and Logical views.

---

 Step 4 — Add Two Laptops

Go to:

End Devices → Laptop

Add two laptops to the topology.

Rename the devices:

 `Laptop 1`
 `Laptop 2`

Rename the switch:

 `Switch 1`

The resulting topology contains one switch and two laptops. 

Screenshot:
📸 Add Screenshot 4 here — Two laptops and the switch with their names.

---

 Step 5 — Select the Ethernet Cable

Go to:

Connections

Select:

Copper Straight-Through Cable

This represents a standard Ethernet cable connection. 

Screenshot:
📸 Add Screenshot 5 here — Copper straight-through cable selected.

---

 Step 6 — Connect Laptop 1

Select the copper straight-through cable.

On Laptop 1, select:

`FastEthernet0`

Connect it to the first Ethernet interface on the switch:

`GigabitEthernet1/0/1`

The connection is:

```text
Laptop 1 FastEthernet0
        ↓
Switch 1 GigabitEthernet1/0/1
```

Screenshot:
📸 Add Screenshot 6 here — Laptop 1 connected to GigabitEthernet1/0/1.

---

 Step 7 — Connect Laptop 2

Repeat the same process for Laptop 2.

Select:

`Laptop 2 → FastEthernet0`

Connect it to:

`Switch 1 → GigabitEthernet1/0/2`

The connection is:

```text
Laptop 2 FastEthernet0
        ↓
Switch 1 GigabitEthernet1/0/2
```

At this point, both laptops are connected to the switch. 

Screenshot:
📸 Add Screenshot 7 here — Both laptops connected to the switch.

---

 Step 8 — Add Custom Interface Labels

Packet Tracer can automatically display interface labels.

However, the lab demonstrates creating custom labels using Place Note.

Add labels such as:

```text
G1/0/1
G1/0/2
FastEthernet0
```

Then go to:

Options → Preferences

Disable:

Always Show Port Labels in Logical Workspace

This allows the custom interface labels to remain visible without displaying the default Packet Tracer labels. 

Screenshot:
📸 Add Screenshot 8 here — Clean topology with custom interface labels.

---

 Step 9 — Physical Laptop Connection

The lab also demonstrates how the Packet Tracer topology relates to physical equipment.

Modern laptops may not have built-in Ethernet ports.

In that situation, a:

 USB-to-Ethernet adapter
 USB-C-to-Ethernet adapter

can be used.

The Ethernet cable connects the adapter to the switch.

Two physical laptops can therefore be connected to the physical switch in a similar way to the Packet Tracer topology. 

Screenshot:
📸 Add Screenshot 9 here — Physical laptop and Ethernet adapter setup.

---

 Step 10 — View IP and MAC Information

Open the laptop configuration in Packet Tracer.

The Ethernet interface provides information such as:

 MAC address
 IP address

The lab also demonstrates that IP and MAC information can be viewed on physical devices such as Windows computers and phones. 

 IP Address

An IP address is used to identify a device on an IP network.

 MAC Address

A MAC address is normally assigned to the network interface by the manufacturer.

The lab also demonstrates that MAC addresses can be changed in Packet Tracer. 

Screenshot:
📸 Add Screenshot 10 here — IP and MAC configuration screen.

---

 Step 11 — Configure Static IP Addressing

The switch in this lab is not configured to provide DHCP.

Therefore, the IP addresses need to be manually configured.

This is called static IP addressing.

The lab uses the following network:

```text
Network: 192.168.1.0/24
Subnet Mask: 255.255.255.0
```

Laptop 1:

```text
192.168.1.1
```

Laptop 2:

```text
192.168.1.2
```

The transcript explains that DHCP normally allows a router or other device to automatically assign IP addresses, but manual configuration is used here. 

Screenshot:
📸 Add Screenshot 11 here — Static IP configuration.

---

 Step 12 — Configure Laptop 1

Configure Laptop 1 with:

```text
IP Address:       192.168.1.1
Subnet Mask:      255.255.255.0
Default Gateway:  192.168.1.254
DNS Server:       8.8.8.8
```

The MAC address is configured as:

```text
0001.4141.4141
```

The MAC address consists of hexadecimal values.  

Screenshot:
📸 Add Screenshot 12 here — Complete Laptop 1 configuration.

---

 Step 13 — Verify Laptop 1 Using `ipconfig`

Open:

Desktop → Command Prompt

Run:

```cmd
ipconfig
```

This displays:

 IP address
 Subnet mask
 Default gateway

Then run:

```cmd
ipconfig /all
```

This provides additional information, including:

 IP address
 Subnet mask
 Default gateway
 DNS server
 Physical/MAC address

The transcript specifically emphasizes knowing these commands for networking and the CCNA exam. 

Screenshot:
📸 Add Screenshot 13 here — Laptop 1 `ipconfig` and `ipconfig /all` results.

---

 Step 14 — Configure Laptop 2

Configure Laptop 2 with:

```text
IP Address:       192.168.1.2
Subnet Mask:      255.255.255.0
Default Gateway:  192.168.1.254
DNS Server:       8.8.8.8
```

Configure its Packet Tracer MAC address as:

```text
0002.2222.2222
```

The two different MAC addresses make it easier to distinguish the two laptops. 

Screenshot:
📸 Add Screenshot 14 here — Complete Laptop 2 configuration.

---

 Step 15 — Verify Laptop 2

Open:

Desktop → Command Prompt

Run:

```cmd
ipconfig
```

Then:

```cmd
ipconfig /all
```

Verify:

```text
IP Address
Subnet Mask
Default Gateway
DNS Server
MAC Address
```

Screenshot:
📸 Add Screenshot 15 here — Laptop 2 verification.

---

 Step 16 — Configure a Physical Windows Computer

The lab demonstrates configuring a physical Windows computer using Control Panel.

Go to:

```text
Control Panel
      ↓
Network and Internet
      ↓
Network and Sharing Center
      ↓
Change Adapter Settings
```

Select the appropriate Ethernet adapter.

Then:

```text
Properties
      ↓
TCP/IP
```

Configure the IPv4 information manually.

The transcript also demonstrates using the modern Windows Settings → Network & Internet → Ethernet method to view/edit the same information. 

Screenshot:
📸 Add Screenshot 16 here — Windows network adapter/IP configuration.

---

 Step 17 — Configure the Physical PC

The physical PC is configured with:

```text
IP Address:       192.168.1.2
Subnet Mask:      255.255.255.0
Default Gateway:  192.168.1.254
DNS Server:       8.8.8.8
```

The transcript explains that an unconfigured interface may receive an address beginning with:

```text
169.254.x.x
```

This indicates that the device does not have the intended manually configured address or a DHCP-provided address. 

Screenshot:
📸 Add Screenshot 17 here — Physical PC after configuration.

---

 Step 18 — Test Connectivity Using Ping

The next step is to test whether the two laptops can communicate.

From Laptop 1, run:

```cmd
ping 192.168.1.2
```

Laptop 2 should respond.

A successful ping means that Laptop 1 sent an echo request and Laptop 2 returned an echo reply.

Then test the reverse direction.

From Laptop 2:

```cmd
ping 192.168.1.1
```

Both devices should be able to communicate with each other because they are configured in the same network. 

Screenshot:
📸 Add Screenshot 18 here — Successful ping from Laptop 1 to Laptop 2 and/or Laptop 2 to Laptop 1.

---

 Step 19 — Understand DNS

Computers communicate using IP addresses, while humans commonly use names such as:

```text
google.com
```

DNS, or Domain Name System, converts a domain name into an IP address.

For example:

```text
google.com
     ↓
DNS
     ↓
IP Address
```

The transcript demonstrates this process using `nslookup`. 

Screenshot:
📸 Add Screenshot 19 here — DNS lookup result.

---

 Step 20 — Use `nslookup`

Open Command Prompt and run:

```cmd
nslookup google.com
```

The command queries the DNS server and returns an IP address associated with the domain.

This demonstrates how a human-readable domain name can be resolved into an IP address. 

Screenshot:
📸 Add Screenshot 20 here — `nslookup google.com` output.

---

 Step 21 — Ping a Domain Name

You can also run:

```cmd
ping google.com
```

The computer first resolves the domain name into an IP address and then communicates using the IP address.

The transcript emphasizes that names are primarily for human convenience, while network communication uses IP addresses. 

Screenshot:
📸 Add Screenshot 21 here — `ping google.com` result.

---

 4. Important Commands

| Command               | Purpose                                                     |
| --------------------- | ----------------------------------------------------------- |
| `ipconfig`            | Displays basic IP configuration                             |
| `ipconfig /all`       | Displays detailed network information including MAC and DNS |
| `ping 192.168.1.2`    | Tests connectivity to Laptop 2                              |
| `ping 192.168.1.1`    | Tests connectivity to Laptop 1                              |
| `ping google.com`     | Tests connectivity using a domain name                      |
| `nslookup google.com` | Resolves a domain name to an IP address                     |

---

 5. Key Concepts of the Lab

 IP Address

A logical address used to identify a device on a network.

 MAC Address

A hardware/interface address associated with a network adapter.

 Subnet Mask

Defines the network portion and host portion of an IPv4 address.

 Default Gateway

The address used to reach another network.

 DHCP

Automatically assigns network configuration to devices.

 Static IP

An IP address manually configured on a device.

 DNS

Converts domain names such as `google.com` into IP addresses.

 Ethernet

A common technology used to connect devices to a wired network.

 Switch

Connects devices within an Ethernet network.

 Ping

Tests whether one network device can communicate with another.

 NSLookup

Checks DNS resolution by converting a domain name into an IP address.

 Physical Topology

Represents the physical devices and connections.

 Logical Topology

Represents how devices are logically connected within the network.

---

 6. Final Lab Summary

In this lab, a basic network was created using Cisco Packet Tracer. A Cisco 3650 switch was connected to two laptops using copper straight-through Ethernet cables. The laptops were manually configured with IPv4 addresses, subnet masks, default gateways, DNS servers, and MAC addresses.

The network configuration was verified using:

```cmd
ipconfig
```

and:

```cmd
ipconfig /all
```

Connectivity was tested using:

```cmd
ping
```

DNS name resolution was demonstrated using:

```cmd
nslookup
```

The lab also showed how the same networking concepts apply to physical Windows computers and modern laptops using USB-to-Ethernet adapters.

The supplied transcript ends as the instructor begins introducing the addition of a web server to make the topology more realistic. Therefore, no web-server configuration steps are included here because they were not present in the provided transcript. 

