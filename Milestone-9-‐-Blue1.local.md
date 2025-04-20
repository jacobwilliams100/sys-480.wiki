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

* [windows-playbook-1.yml](https://github.com/jacobwilliams100/sys-480/blob/main/ansible/windows-playbook-1.yml)
  * Sets local admin password
  * Sets hostname to variable from [windows.yml] inventory if it hasn't been changed already
  * Displays results from both operations so success/failure can be verified.
  * Reboots the VM (required after hostname change)

* [windows-playbook-2.yml](https://github.com/jacobwilliams100/sys-480/blob/main/ansible/windows-playbook-2.yml)
  * Installs Active Directory Domain Services
  * Creates AD forest (taking domain name and NetBIOS name from **windows.yml**
  * Displays results from both operations so success/failure can be verified.
  * Reboots the VM (required after Domain setup)

* [windows-playbook-3.yml](https://github.com/jacobwilliams100/sys-480/blob/main/ansible/windows-playbook-3.yml)
  * Sets up DNS Forwarder (with success/failure results displayed)
  * Creates every OU specified earlier
  * Verifies that each OU was created

* And the inventory file, [windows.yml](https://github.com/jacobwilliams100/sys-480/blob/main/ansible/inventories/windows.yml) which defines connection details and some variables for setting up hostname, directory details, DNS Forwarding, and OU details.

## Running Playbooks

Successful results from running the three playbooks should look like this:

### windows-playbook-1.yml

![image](https://github.com/user-attachments/assets/0ecd3e68-6e30-49cc-9c3c-1555ea286d23)

### windows-playbook-2.yml

![image](https://github.com/user-attachments/assets/2c41d80e-c093-4771-ac73-a5b7e6df4271)

### windows-playbook-3.yml

![image](https://github.com/user-attachments/assets/94db9a53-8869-4906-8949-8d418ce0a74d)

## SSH verification

SSH into the DC-BLUE10 with ```ssh Administrator@10.0.5.5``` and run the following commands to confirm eveyrhting worked:

```hostname```

```whoami```

```Get-ADGroupMember -Identity "Domain Admins"```

```Get-ADOrganizationalUnit -LDAPFilter '(name=*)' -SearchBase 'OU=BLUE10,DC=blue10,DC=local' | Format-Table Name```

![image](https://github.com/user-attachments/assets/fcb18822-70a5-4d79-9444-6efaefa95ce3)

## Server Manager Verification

If you console-in to DC-BLUE10 and open **Server Manager->Active Directory Users and Computers** you can see the OU structure

![image](https://github.com/user-attachments/assets/96cd1844-9bf2-4198-982b-80320bf73c93)

# Reflection

This lab was more challenging than I expected. The creation of the new Handle-SetWindowsIP and Set-WindowsIP functions needed a creative approach of dynamically creating and then running a PowerShell script to configure the network settings. Then, for ADDS deployment, I spent a while trying to use Windows-specific Ansible modules such as WinRM, win_domain, and win_hostname, but they were causing me headaches and I realized I could just push PowerShell commands through Ansible to the VM. Since I had done most of these tasks using PowerShell before, I found this to be the most straightforward, practical way of deploying the domain. I also had a lot of trouble getting Ansible to resume commands after the two reboots necessary (after changing hostname and after creating the AD domain) so I decided the best approach was the one I used in Milestone 8, to simply stage deployment into multiple playbooks. I see no issue with this; if one wanted to do everything in one command, they could run the three playbooks in one Linux commands separated with "&&", and with suitable pauses between playbooks. Despite the difficulties, this lab helped me continue to hone my ansible skills, and I gained proficiency in automating Active Directory deployment.