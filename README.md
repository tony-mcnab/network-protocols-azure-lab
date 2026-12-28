# Azure Network Protocols Lab

Azure networking and packet-analysis lab using Wireshark.

## Project Summary

This project is a step-by-step walkthrough of a networking lab I built in Microsoft Azure. I created Windows 10 and Ubuntu Server virtual machines on the same Azure virtual network, captured traffic with Wireshark, tested private and public connectivity, changed a Network Security Group rule to block and restore ICMP traffic, and analyzed SSH, DHCP, DNS, and RDP traffic.

- **Project type:** Networking implementation, troubleshooting, and protocol-analysis walkthrough
- **Languages / scripting:** No programming language was required. Command-line tools used included `ping`, `ssh`, `ipconfig`, and `nslookup`.
- **Environments:** Microsoft Azure, Windows 10, Ubuntu Server 22.04 LTS
- **Technologies / services:** Azure Virtual Machines, Azure Virtual Network, Azure Network Security Groups, Wireshark, RDP, SSH, ICMP, DHCP, DNS, TCP/IP

## Lab Architecture

The lab used two Azure virtual machines connected to the same virtual network and subnet:

- **Resource Group:** `Azure-Network-Lab`
- **Region:** East US
- **Windows VM:** `windows-vm`
- **Windows private IP:** `172.16.0.4`
- **Ubuntu VM:** `linux-vm`
- **Ubuntu private IP:** `172.16.0.5`
- **Virtual Network:** `vnet-eastus-2`
- **Subnet:** `snet-eastus-1` (`172.16.0.0/24`)

![Windows and Linux virtual machines connected to the same Azure subnet](images/azure-vnet-connected-devices.png)

---

# Step-by-Step Demonstration

## Part 1: Build the Azure Network Environment

### Step 1: Create the resource group

1. Sign in to the **Microsoft Azure Portal**.
2. Search for **Resource groups** and select **Create**.
3. Select the subscription being used for the lab.
4. Enter the resource group name:

```text
Azure-Network-Lab
```

5. Select **East US** as the region.
6. Select **Review + create**, then **Create**.

**Expected result:** The `Azure-Network-Lab` resource group is created and ready to contain the lab resources.

### Step 2: Create the Windows 10 virtual machine

1. In the Azure Portal, go to **Virtual machines** and select **Create > Azure virtual machine**.
2. Select the `Azure-Network-Lab` resource group.
3. Set the virtual machine name to:

```text
windows-vm
```

4. Select **East US** as the region.
5. Select **Windows 10 Enterprise N, version 22H2 - x64 Gen2** as the image.
6. Select the available VM size used for the lab: **Standard_D2als_v7**.
7. Create the local administrator account with the username:

```text
labuser
```

8. Allow **RDP (TCP 3389)** as an inbound port so the VM can be accessed remotely.
9. On the **Networking** tab, allow Azure to create the virtual network and subnet used for the lab.
10. Review the configuration and select **Create**.

**Expected result:** `windows-vm` deploys successfully and Azure creates the networking resources used by both VMs.

### Step 3: Create the Ubuntu virtual machine on the same network

1. Return to **Virtual machines** and select **Create > Azure virtual machine**.
2. Select the same `Azure-Network-Lab` resource group and **East US** region.
3. Set the VM name to:

```text
linux-vm
```

4. Select the official Canonical image **Ubuntu Server 22.04 LTS - x64 Gen2**.
5. Select the available VM size used for the lab: **DC1s_v3**.
6. Under **Authentication type**, select **Password**.
7. Set the username to:

```text
labuser
```

8. Allow **SSH (TCP 22)** as an inbound port.
9. On the **Networking** tab, select the existing virtual network:

```text
vnet-eastus-2
```

10. Select the existing subnet:

```text
snet-eastus-1
```

11. Review the configuration and select **Create**.

**Expected result:** `linux-vm` deploys on the same Azure virtual network and subnet as `windows-vm`.

### Step 4: Verify both VMs are on the same subnet

1. In the Azure Portal, open **Virtual networks**.
2. Select `vnet-eastus-2`.
3. Expand **Settings** and select **Connected devices**.
4. Confirm that the network interfaces for both virtual machines are listed.
5. Verify their private IP addresses:
   - Windows: `172.16.0.4`
   - Ubuntu: `172.16.0.5`
6. Confirm that both are connected to `snet-eastus-1`.

**Expected result:** Both VMs appear as connected devices on the same subnet, allowing them to communicate through private IPv4 addresses.

![Windows and Linux virtual machines connected to the same Azure subnet](images/azure-vnet-connected-devices.png)

---

## Part 2: Capture and Analyze ICMP Traffic

### Step 5: Connect to the Windows VM with Remote Desktop

1. Open **Remote Desktop Connection** on the local Windows computer.
2. In the Azure Portal, open `windows-vm` and copy its public IP address.
3. Enter that address in Remote Desktop Connection.
4. Sign in using the `labuser` account created for the Windows VM.

**Expected result:** The Windows 10 desktop opens in an active RDP session.

### Step 6: Install Wireshark

1. Inside `windows-vm`, open Microsoft Edge.
2. Go to the official Wireshark download page and download the **Windows x64 installer**.
3. Run the installer and keep the standard Wireshark components selected.
4. When prompted, install **Npcap**, which Wireshark uses for packet capture.
5. Skip **USBPcap**, because USB traffic is not required for this lab.
6. Complete the installation and open Wireshark.

**Expected result:** Wireshark opens and displays the Windows VM's available network interfaces.

### Step 7: Start a packet capture and filter for ICMP

1. In Wireshark, identify the active **Ethernet** interface by its activity graph.
2. Double-click the Ethernet interface to begin capturing packets.
3. In the display filter bar, enter:

```text
icmp
```

4. Press **Enter** to apply the filter.

**Expected result:** Wireshark displays only ICMP packets generated during the following ping tests.

### Step 8: Test private connectivity to the Ubuntu VM

1. On `windows-vm`, open **Command Prompt**.
2. Run:

```cmd
ping 172.16.0.5
```

3. Observe the command output and the Wireshark capture.

**Expected result:** Command Prompt receives four successful replies with 0% packet loss, while Wireshark shows ICMP Echo Requests from `172.16.0.4` to `172.16.0.5` and Echo Replies returning from `172.16.0.5`.

![ICMP traffic between the Windows and Ubuntu virtual machines](images/icmp-private-ip-ping.png)

### Step 9: Test ICMP connectivity to a public host

1. Leave Wireshark capturing with the `icmp` filter applied.
2. In Command Prompt, run:

```cmd
ping -4 google.com
```

3. Observe the resolved IPv4 address, ping replies, and corresponding Wireshark packets.

**Expected result:** The Windows VM resolves `google.com`, receives ICMP replies from the public host, and Wireshark shows the request/reply traffic.

![ICMP traffic between the Windows VM and a public host](images/icmp-public-host-ping.png)

---

## Part 3: Test Network Security Group Behavior

### Step 10: Start a continuous ping to the Ubuntu VM

1. In Command Prompt on `windows-vm`, run:

```cmd
ping 172.16.0.5 -t
```

2. Leave the command running while making the Azure Network Security Group change.

**Expected result:** Successful replies continue to appear until ICMP is blocked by the NSG.

### Step 11: Block inbound ICMPv4 on the Ubuntu VM

1. In the Azure Portal, open **linux-vm**.
2. Open **Networking > Network settings**.
3. Open the Network Security Group attached to the Linux VM.
4. Expand **Settings** and select **Inbound security rules**.
5. Select **Add**.
6. Configure the rule with:
   - **Source:** Any
   - **Source port ranges:** `*`
   - **Destination:** Any
   - **Service:** Custom
   - **Destination port ranges:** `*`
   - **Protocol:** ICMPv4
   - **Action:** Deny
   - **Priority:** `200`
   - **Name:** `Deny-ICMP`
7. Select **Add** to save the rule.
8. Return to the continuous ping and Wireshark capture.

**Expected result:** The Windows ping changes from successful replies to `Request timed out`. Wireshark continues to show outgoing Echo Requests but no Echo Replies return from the Ubuntu VM.

![ICMP traffic blocked by an Azure Network Security Group](images/icmp-nsg-blocked.png)

### Step 12: Restore ICMP traffic

1. Return to the Ubuntu VM's **Inbound security rules**.
2. Open the `Deny-ICMP` rule.
3. Change **Action** from **Deny** to **Allow**.
4. Save the change.
5. Return to the continuous ping.

**Expected result:** Successful replies from `172.16.0.5` resume automatically, and Wireshark again shows both ICMP Echo Requests and Echo Replies.

![ICMP traffic restored after changing the NSG rule](images/icmp-nsg-restored.png)

6. Stop the continuous ping with **Ctrl+C**.

---

## Part 4: Analyze SSH Traffic

### Step 13: Establish an SSH session and observe encrypted traffic

1. In Wireshark, replace the display filter with:

```text
ssh
```

2. Open a new Command Prompt on `windows-vm`.
3. Connect to the Ubuntu VM using:

```cmd
ssh labuser@172.16.0.5
```

4. If prompted to trust the host fingerprint, type:

```text
yes
```

5. Enter the Ubuntu VM password.
6. Once connected, run:

```bash
whoami
pwd
ls
```

7. Observe the SSH packets in Wireshark.

**Expected result:** The terminal shows a successful session as `labuser` on `linux-vm`, while Wireshark shows SSHv2 traffic between `172.16.0.4` and `172.16.0.5`. The contents are encrypted rather than readable as plain-text commands.

![Encrypted SSH traffic between the Windows and Ubuntu virtual machines](images/ssh-traffic-analysis.png)

8. Type `exit` to close the SSH session.

---

## Part 5: Analyze DHCP Traffic

### Step 14: Renew the Windows VM's DHCP configuration

1. In Wireshark, change the display filter to:

```text
dhcp
```

2. Open **PowerShell as Administrator** on the Windows VM.
3. Run:

```powershell
ipconfig /renew
```

4. Review the renewed IPv4 configuration and Wireshark packets.

**Expected result:** Wireshark captures a DHCP Request followed by a DHCP ACK. The Windows VM retains `172.16.0.4` with subnet mask `255.255.255.0` and default gateway `172.16.0.1`.

![DHCP request and acknowledgement captured in Wireshark](images/dhcp-traffic-analysis.png)

---

## Part 6: Analyze DNS Traffic

### Step 15: Perform DNS lookups

1. In Wireshark, change the display filter to:

```text
dns
```

2. In PowerShell or Command Prompt, run:

```cmd
nslookup google.com
```

3. Then run:

```cmd
nslookup disney.com
```

4. Compare the DNS results in the terminal with the query and response packets in Wireshark.

**Expected result:** The command line displays resolved IP addresses for both domains while Wireshark captures the corresponding DNS queries and responses.

![DNS queries and responses captured in Wireshark](images/dns-traffic-analysis.png)

---

## Part 7: Analyze RDP Traffic

### Step 16: Filter the active Remote Desktop session

1. Leave the Remote Desktop session to `windows-vm` active.
2. In Wireshark, change the display filter to:

```text
tcp.port == 3389
```

3. Move the mouse or interact with the remote desktop for several seconds.
4. Observe the continuous stream of packets using TCP port 3389.

**Expected result:** Wireshark displays continuous bidirectional TCP/TLS traffic associated with the active RDP session, demonstrating that the remote desktop continuously exchanges data for screen updates and user input.

The public IP address used by the RDP connection is redacted from the portfolio screenshot.

![RDP traffic on TCP port 3389 captured in Wireshark](images/rdp-traffic-analysis.png)

---

## Part 8: Lab Cleanup

### Step 17: Delete the Azure lab resources

1. Stop the Wireshark capture.
2. Close the Remote Desktop session.
3. In the Azure Portal, open **Resource groups**.
4. Select:

```text
Azure-Network-Lab
```

5. Select **Delete resource group**.
6. Enter the resource group name when Azure asks for confirmation.
7. Confirm the deletion.
8. Return to the Resource Groups page and verify that `Azure-Network-Lab` is no longer present after deletion completes.

**Expected result:** The Windows VM, Ubuntu VM, network interfaces, public IPs, Network Security Groups, virtual network, and other resources inside the lab resource group are removed so they no longer consume Azure resources.

---

## Skills Demonstrated

- Creating and configuring Microsoft Azure virtual machines
- Configuring Azure virtual networks and subnets
- Working with private IPv4 addressing
- Connecting to Windows systems using Remote Desktop
- Connecting to Linux systems using SSH
- Installing and using Wireshark and Npcap
- Capturing and filtering network traffic
- Identifying ICMP Echo Request and Echo Reply traffic
- Creating and modifying Azure Network Security Group rules
- Troubleshooting blocked network connectivity
- Observing encrypted SSH traffic
- Analyzing DHCP lease-renewal traffic
- Analyzing DNS queries and responses
- Identifying RDP traffic on TCP port 3389
- Cleaning up Azure resources after lab completion

## Lab Context

This project was completed as part of my CourseCareers IT Support training and documented as a hands-on portfolio project. The screenshots and walkthrough reflect the Azure environment, commands, protocol captures, and troubleshooting steps I performed during the lab.