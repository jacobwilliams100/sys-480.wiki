# 9.1 Server Core Linked Clone & Static IP

We will be using 480-utils to create a new Windows Server 2019 VM which will be the domain controller for the BLUE10 network. It will be called DC-BLUE10. We will also be creating a new 480-utils function to set the static IP of a Windows VM

## Deployment of DC-BLUE10

### 1: We use the 480-utils functions to create a linked clone of the server 2019 core base, drop it on the BLUE-LAN and call it dc-blue1 (Function should exist from prior labs)

![image](https://github.com/user-attachments/assets/1240bfc4-cd15-449f-ad3e-7e7b5529a8b6)

![image](https://github.com/user-attachments/assets/60378235-7d0b-49c8-b06a-7d84ad3214fc)

### 2: Start DC-BLUE10 (Use Start-VM Function from prior lab)

![image](https://github.com/user-attachments/assets/42392614-217d-42e8-837e-d4a5b2ae7370)


After this, it has been properly deployed, so now we can begin writing option 7 for our 480-utils script, **change VM IP (Windows)**

![image](https://github.com/user-attachments/assets/1434d2c3-8a29-4d4e-a105-e5441c5e7cad)

### 3: Create a new function in 480-utils that can set a static ip of for windows systems using the Invoke-VMScript powercli function.  

This involved the addition of **two new functions** for [480-utils.psm1](https://github.com/jacobwilliams100/sys-480/blob/main/480-utils/480-utils.psm1):

**Handle-SetWindowsIP:** This function provides a user-friendly interface for collecting all the necessary information needed to set up a static IP configuration, presenting VM choices and prompting for network parameters before passing them to the main configuration function.

**Set-WindowsIP:** This function remotely configures a static IP address on a Windows virtual machine by executing PowerShell commands through VMware Tools. It handles all the technical details of network configuration including IP address, subnet mask, gateway, and DNS settings.

Both of these functions were added on to **480-utils.psm1** to allow it to do the following things to a Windows VM:

* Get credentials from user via text input and log in
* Calls operating system commands to set network details including:
  * Static IPv4 address
  * Network mask
  * Internet gateway address
  * DNS server address

### Successful run (using **deployer** user from setup)

![image](https://github.com/user-attachments/assets/06ca073c-6c55-4c80-a4d7-a228ba42b2de)

![image](https://github.com/user-attachments/assets/b1553757-b592-48ea-802e-dabe90ca4582)

SSH'ing into **deployer@10.0.5.5**, we can verify the changes

![image](https://github.com/user-attachments/assets/57673785-30cb-4be8-a29f-2e2aeda5d026)

# 9.2 ADDS Deployment over Ansible

For this part of the assignment, I created a set of Ansible playbooks to complete the following tasks:
* Set the local Administrator password
* Set the hostname
  * (followed by reboot)
* Install Active Directory and Create a new AD Forest and Domain
  * (followed by reboot)
* Create The Following OU Structure in AD:
  
* blue10:
  * Accounts
    * Groups
  * Computers
    * Servers
    * Workstations

This involved the development of a 3-stage playboook, with one inventory file:

* [windows-playbook-1.yml]()
  * Sets local admin password
  * Sets hostname to variable from [windows.yml] inventory if it hasn't been changed already
  * Displays results from both operations so success/failure can be verified.
  * Reboots the VM (required after hostname change)

* [windows-playbook-2.yml]()
  * Installs Active Directory Domain Services
  * Creates AD forest (taking domain name and NetBIOS name from **windows.yml**
  * Displays results from both operations so success/failure can be verified.
  * Reboots the VM (required after Domain setup)

* [windows-playbook-3.yml]()
  * Sets up DNS Forwarder (with success/failure results displayed)
  * Creates every OU specified earlier
  * Verifies that each OU was created

## Running Playbooks

Successful results from running the three playbooks should look like this:




# Reflection