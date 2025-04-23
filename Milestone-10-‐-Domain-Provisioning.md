# 10.1 Users and Groups

Build a CSV file of at least 100 users. There should also be at least two groups.

I created a file, [characters.csv] with a list of a bit over 100 animated TV characters from different studios: Nickelodeon, Cartoon Network, Hanna-Barbera, and FOX.

![image](https://github.com/user-attachments/assets/c3cd40b4-27bb-42c3-bc7a-61e781b600b8)

## windows-playbook-4.yml

Then, I built another ansible playbook, [windows-playbook-4.yml](https://github.com/jacobwilliams100/sys-480/blob/main/ansible/windows-playbook-4.yml) (using inventory [windows.yml](https://github.com/jacobwilliams100/sys-480/blob/main/ansible/windows-playbook-4.yml)) to complete the following tasks, in-order:
* Reads the CSV File
* Disregard the first (header) line
* Parse the file for a list of unique groups (studios) in the file
* Create a new AD group for each unique group
* Create a file for storing passwords
* Create a user for each character in the file, sequentially
* Randomly generate a password for the user using uppercase & lowercase characters, numbers, and special characters
* Writes the password to the passwords file
* Download the passwords file from the domain controller
* Delete the passwords file from the domain controller
* Display the users created
* Save the passwords file to Desktop

### Successful run of windows-playbook-4.yml

![image](https://github.com/user-attachments/assets/f9272122-89af-4fd5-b24f-eb72f1f6c40c)

![image](https://github.com/user-attachments/assets/7f458b00-c2da-41d0-ad56-b750ed53aa76)

![image](https://github.com/user-attachments/assets/cd5d9b3f-4d5a-4ea5-a60e-6594e9c9d799)

Creation of **character-passwords.csv** on desktop

![image](https://github.com/user-attachments/assets/0f1a45f7-f3e1-4db1-9d8f-b5ba1818a2f7)


# 10.2 File Services

We start by using **480-utils** to create a new **Linked Clone** of **server.2019.gui.base** called **FS-BLUE10** on the **BLUE10-LAN** network

![image](https://github.com/user-attachments/assets/a22e3c43-66cf-4a47-b3fa-89e88c792113)

![image](https://github.com/user-attachments/assets/f316f85f-e5c4-407d-845f-d3869fa125bd)

![image](https://github.com/user-attachments/assets/118d3c44-8cd0-4ecd-be35-203069650484)

I think something went wrong with sysprep for the Windows Server 2019 Base in an earlier lab because when joining the domain later, I got all kinds of errors about the SID already being in use on the network. I solved this by powering-on, remote-ing in, opening Administrative Command Prompt, running ```C:\Windows\System32\Sysprep\Sysprep.exe``` and setting the options like this:

![image](https://github.com/user-attachments/assets/7bc36ab8-6599-4933-b730-a15eaf282654)

Then we use **480-utils** again to **Power-On** and give it a **static IP** (I chose 10.0.5.6). Choose **DC-BLUE10** (10.0.5.5) as DNS server because it will need this to join the domain.

![image](https://github.com/user-attachments/assets/ef70b454-a292-4da4-83f8-d10fce5d3b7c)

![image](https://github.com/user-attachments/assets/739fdf67-10aa-46ba-b740-85efd7ee8e4d)

## windows-playbook-5.yml

Then I created another playbook, [windows-playbook-5.yml](https://github.com/jacobwilliams100/sys-480/blob/main/ansible/windows-playbook-5.yml) with the inventory [fileserver.yml](https://github.com/jacobwilliams100/sys-480/blob/main/ansible/inventories/fileserver.yml) to handle the following tasks:

* Change the hostname
* Join server to the domain
* Create folders for each security group in the GROUPS OU
* Create fileshares from these folders based on the names of the security groups
* Create and apply an ACL rule that grants read and write permissions to the security groups associated with the folders

### Successful run of windows-playbook-5.yml

![image](https://github.com/user-attachments/assets/7e7e572c-9e54-4f35-887a-89cd7b97eaf7)

Unfortunately, I could not figure out the GPO drive mapping, despite spending many hours on it.

# 10.3 Windows 10

## Deploy a Windows 10 Workstation

Since only one is necessary, I just installed a single VM normally.

I started by uploading the Windows 10 ISO to my ESXi ISO datastore

![image](https://github.com/user-attachments/assets/d6f65d33-28fd-4520-b19e-d9f9c207ed4f)

Then I created a VM for it, still in ESXi.

![image](https://github.com/user-attachments/assets/f7cb4c0f-74c1-4e1b-b238-668d7e2ceebc)

* 4 VCPU
* 4GB RAM
* 60 GB storage (thin provision!)
* BLUE10-LAN network

![image](https://github.com/user-attachments/assets/fa12f564-afcb-4c43-8297-727095830d02)

Then use **480-utils** to **power it on**

![image](https://github.com/user-attachments/assets/dcad62b0-3e97-4ff0-ab99-6f5b7f38acff)

Use the console to go through setup, leaving things default and creating a **deployer** user

Make sure to pick **Windows 10 Pro** because you need a version that can join a domain.

![image](https://github.com/user-attachments/assets/6aaf9751-3f36-4cce-aabf-05cb4eadc62a)

![image](https://github.com/user-attachments/assets/96b39da6-d8c7-4300-92f3-2773b1b41c9d)

Create an **Offline Account** called **deployer**

Install OpenSSH server, allow through firewall, start and enable service

![image](https://github.com/user-attachments/assets/27519d39-5007-4be8-9f85-9ef2e5f4b9af)

![image](https://github.com/user-attachments/assets/0ad3b052-ecff-410c-a4df-684c32d3d718)

![image](https://github.com/user-attachments/assets/4e12374a-0a7f-438f-9d1c-d6537344a055)

Then install VMWare Tools (should improve performance massively)

![image](https://github.com/user-attachments/assets/fe7d4d5a-a47b-46cd-946b-2c21bf56fc35)

![image](https://github.com/user-attachments/assets/214e2dab-ecdf-47d3-8bad-e6c76d90d5ec)

Feel free to restart afterwards.

You should now be able to SSH into The Windows 10 VM via its DHCP address.

![image](https://github.com/user-attachments/assets/91fbc5af-7225-42bc-acaf-3b4fa4c4a600)

Lastly, after doing all this, I was still having trouble getting Ansible to work with Windows 10 over SSH, and I neeedd to install WinRM for Ansible to be able to interact with the computer. I ran these commands (through PowerShell) to install WinRM:

```
Set-NetConnectionProfile -NetworkCategory Private

Enable-PSRemoting -Force

Set-Item -Path WSMan:\localhost\Service\AllowUnencrypted -Value $true

Set-Item -Path WSMan:\localhost\Service\Auth\Basic -Value $true

Set-Item -Path WSMan:\localhost\Client\TrustedHosts -Value "*" -Force

Set-Service WinRM -StartupType Automatic

Restart-Service WinRM

winrm get winrm/config

```

## win10-playbook.yml

I created one final playbook, [win10-playbook.yml](https://github.com/jacobwilliams100/sys-480/blob/main/ansible/win10-playbook.yml) (with inventory [win10.yml](https://github.com/jacobwilliams100/sys-480/blob/main/ansible/inventories/win10.yml))

It handles the following tasks:

* Changes the hostname
* reboots
* joins the BLUE.local domain
* reboots again

After all this, it should be ready for testing!

### Testing 

I was able to log into BLUE users such as BLUE\Patchy on the Windows10 workstation

![image](https://github.com/user-attachments/assets/4e9c3a54-3256-44b2-bdc1-793b2daeddab)

And while the drive mappings are not present (couldn't figure it out), we can see that \\FS-BLUE\cn, \HB, and \FOX are inaccessible,...
![image](https://github.com/user-attachments/assets/2e651f05-75b1-458e-8f96-88fd14d0638f)

![image](https://github.com/user-attachments/assets/4ce846ac-6b10-4f86-9ae4-83063052ad81)

...but \\FS-BLUE\Nickelodeon is (because Patchy the Pirate is a Nickelodeon character in the Nickelodeon security group)

![image](https://github.com/user-attachments/assets/259fd6bb-3f38-4b3f-94a5-6533be38a031)

# Reflection

This milestone was the most difficult one in this class by far. Nothing else even came close. Setting up the logic to read the characters.csv file was fairly straightforward and I had fun thinking of different cartoon characters to put in the file, and the logic for creating secure passwords. The real challenge started with part 10.2. Writing the logic to create the fileshares was challenging, and I elected to write it as a PowerShell script first, so I could test it one line at a time (with useful feedback) before turning it into an Ansible playbook with the raw module. Eventually, I figured this part out. I took the same approach for using Group Policy to create drive mappings, but nothing I tried worked. I resorted to trying to create the Group Policy Objects the "normal" way (using the Group Policy Management GUI) and I could not even figure it out this way. I could not even get Group Policies Objects to apply on the workstation PC, no matter what I did. Either I am missing some key element of Group Policy, or there is some issue with Active Directory/Kubernetes applying them. I tried many things, and I still could not figure it out. After spending many hours on this part, I gave up because it is finals week.

If I have time during finals week, I may revisit this and fix the GPO drive mapping and submit an addendum for this assignment, but I have still implemented most of what was required.

Despite all the difficulty, I learned a lot about Group Policy, PowerShell scripting, WinRM, Ansible, and Active Directory. I think this is a great lab, but I would have appreciated a bit more guidance on the Group Policy part specifically.