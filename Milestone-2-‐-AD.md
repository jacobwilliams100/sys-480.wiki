# Installing Windows Server 2019

Upload the **Windows Server 2019 iso** to your ISOs directory on the datastore if you haven't already

![{AA969EB8-76EE-4578-988C-6085DF1D1140}](https://github.com/user-attachments/assets/81e22081-55de-4e93-846e-72cea6668c37)

Then we create a new Virtual Machine using this iso

![{7640242A-7EFC-48E8-9509-82201ACDA85A}](https://github.com/user-attachments/assets/7b37f130-08d6-41d9-b2f3-0bd8938fec77)

datastore2 for now

![{1D08A039-F310-46B8-893E-F69D00DEED08}](https://github.com/user-attachments/assets/2da8c8c7-b8b5-455b-9057-5325239023d6)

For settings, give it:
* 2vCPU
* 4GB RAM
* 90GB storage (THIN PROVISION!)
* 1 Network Adapter on **VM Network**
* Boot from Server19 iso

![{1EB35C64-A691-4E7A-9870-FA06CD505BEA}](https://github.com/user-attachments/assets/64b32154-d983-4fa9-b3a6-294669d334ee)

![{7560A2CD-B15D-4221-AD06-918F8273704E}](https://github.com/user-attachments/assets/b350b0a1-9419-4217-b899-b7806e4c5836)

Then start it up and begin the setup

Pick **Standard Desktop Experience**

![{F18D122D-B1D0-41F6-B678-D45A7B27DAEA}](https://github.com/user-attachments/assets/ef4383cb-8bae-4569-b936-af62f0bc2030)

![{98AFBBB4-F870-4C59-A6D4-DA1A8FB718C8}](https://github.com/user-attachments/assets/3ff8ddb2-9b30-48d6-a53b-6843adadc943)

When you get to this screen, just do **CTRL + SHIFT + F3*** to skip account creation and enter audit mode

![{98AFBBB4-F870-4C59-A6D4-DA1A8FB718C8}](https://github.com/user-attachments/assets/c4fc6468-90bd-45fc-a2b2-b30d8d0fe565)

Do **NOT** interact with or close the System Preparation Tool box for now.

![{B097ADB2-BB18-47ED-BFE3-FE8A80B35AB6}](https://github.com/user-attachments/assets/2890d7cf-3dec-4ccb-bff0-77810d510900)

Open **Administrative PowerShell** and enter **sconfig**

* Change Windows updates to Manual
* Change Timezone to EST
* Only after previous two, download and install updates

![{54140039-3AC5-4E9A-99B9-C0DFF8E8A3D8}](https://github.com/user-attachments/assets/c6688902-07ec-4a43-8c6b-4574a500961d)

**This may take a while** 

After rebooting, repeat the update process until there are no more updates

![{B5719B87-E2B5-4655-A0F7-DC603A69A485}](https://github.com/user-attachments/assets/d4baf872-6af6-44ff-bd59-0edb4b9a0152)

Mine took **2** cycles

## Install VMware tools

Back in ESXi, go to VMs, Rclick winserv2019->Guest OS->Install VMWare Tools

![{BCCC38C8-74F0-4360-9F26-38F6F87BE295}](https://github.com/user-attachments/assets/f82749dc-b2ec-4c1b-84ba-bbd0e6c23c0f)

Then on Winserv2019, run **Setup64.exe**

Typical is fine

![{835C07F0-359C-458F-A1B9-18DCD32EE7EC}](https://github.com/user-attachments/assets/ba29af04-85b9-45d4-bed9-0cc2b2a141d7)

Go ahead and restart once complete

![{B0147792-294A-465A-8595-9DA012FC51E8}](https://github.com/user-attachments/assets/9472ae30-8585-4aeb-9a28-f4d2ecf7aa3b)

## Sysprep script

Open PowerShell, ```cd``` to the Downloads directory, and run ```wget -O windows-prep.ps1 https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/windows/windows-prep.ps1``` to download the sysprep script

![{2B21F4C0-DB86-4676-8890-A48AB9173CBA}](https://github.com/user-attachments/assets/3099d6cb-bec4-4e33-b68b-46690236df2e)

However, instead of running the script, we will just run each line individually in order, uncommenting and copy-pasting as we go.

![image](https://github.com/user-attachments/assets/447cd67c-8328-4163-9f1d-b153cbb7f75e)

When you get an error like this, restart, and resume at that command

![{CB4A21BD-8904-4969-BA21-2FDD4AAAB628}](https://github.com/user-attachments/assets/983958f7-57fb-4956-abd5-087b4aeb4661)

When it starts back up, it should now bring you to a login screen. That means it is done.

![image](https://github.com/user-attachments/assets/97204bde-19be-4196-bb5a-1d07fbf5c0c9)

Shut it down, remove the CD/DVD from the VM

![image](https://github.com/user-attachments/assets/69cb74ff-226b-4efb-84ae-ef1b42725609)

Then create a snapshot called "Base"

![image](https://github.com/user-attachments/assets/25afd742-d506-4770-9634-b0235220dadd)

## AD Setup

Start winsrv2019 back up, and then set an administrator password, and change the network to 480-WAN

![image](https://github.com/user-attachments/assets/4bbbcd0e-e9e4-43a0-934c-a4b097c53d85)

And give it the following IP Settings:

![image](https://github.com/user-attachments/assets/544ac4c0-9109-4133-9168-3d25022bd9bd)

From this point on, everything will be accomplished using SSH from xubuntu-wan. Open a session with ```ssh deployer@10.0.17.4``` (you should have set the password during sysprep

![image](https://github.com/user-attachments/assets/800aa945-1dbf-44fd-ad68-2ba4352352c5)

Change the hostname to "dc" with ```Rename-Computer -NewName "dc1" -Force -Restart

![image](https://github.com/user-attachments/assets/b944b560-918e-4556-a04c-1c19e11b7dd2)

It will disconnect while it restarts, give it a second and open a new session

Then install Active Directory Domain Services with ```Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools```

Then promote dc1 to Domain Controller and start your domain  (with DNS) with ```Install-ADDSForest -DomainName "yourname.local" -DomainNetbiosName "YOURNAME" -SafeModeAdministratorPassword (ConvertTo-SecureString "YourSecurePassword" -AsPlainText -Force) -Force -InstallDns```

Then restart for good measure with ```Restart-Computer -Force```

And once it startbs back up, verify it was set up properly with ```Get-ADDomainController```

![image](https://github.com/user-attachments/assets/ad0b1ac0-1efc-4463-9835-b67cd5a8f0db)

![image](https://github.com/user-attachments/assets/dbbb98ce-f4e3-4769-b9a6-4191e0f655da)

![image](https://github.com/user-attachments/assets/62d63bed-c343-47c6-8096-716c53007d41)

### DNS

Before we start adding records, we must add a reverse lookup zone with ```Add-DnsServerPrimaryZone -NetworkId 10.0.17.0/24 -ZoneFile "17.0.10.in-addr.arpa.dns"```

Then we can add all the A records:

```Add-DnsServerResourcRecordA -Name "vcenter" -ZoneName "jake.local" -IPv4Address "10.0.17.3"```
```Add-DnsServerResourcRecordA -Name "480-fw" -ZoneName "jake.local" -IPv4Address "10.0.17.2"```
```Add-DnsServerResourcRecordA -Name "xubuntu-wan" -ZoneName "jake.local" -IPv4Address "10.0.17.100"```

Then the PTR records:

```Add-DnsServerResourceRecordPtr -Name "3" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "vcenter.jake.local"```
```Add-DnsServerResourceRecordPtr -Name "2" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "480-fw.jake.local"```
```Add-DnsServerResourceRecordPtr -Name "100" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "xubuntu-wan.jake.local"```
```Add-DnsServerResourceRecordPtr -Name "4" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "dc1.jake.local"```

![image](https://github.com/user-attachments/assets/7dad8b2a-ca04-4fac-b15d-2f38d0000c72)

### Remote Desktop

Enable Remote Desktop with ```Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server\' -Name 'fDenyTSConnections' -Value 0```

Then you need to allow it through the firewall with ```Enable-NetFirewallRule -DisplayGroup "Remote Desktop"```

![image](https://github.com/user-attachments/assets/3b8a0a48-0b87-41ce-890f-712deb8766c6)

### DHCP

Start by installing it with ```Install-WindowsFeature -Name DHCP -IncludeManagementTools```

Create the scope with ```Add-DhcpServerV4Scope -Name "480-wan-dhcp" -StartRange 10.0.17.101 -EndRange 10.0.17.150 -SubnetMask 255.255.255.0```

Set the Router and DNS Server with:

```Set-DhcpServerV4OptionValue -ScopeId 10.0.17.0 -Router 10.0.17.2```

and

```Set-DhcpServerV4OptionValue -ScopeId 10.0.17.0 -DnsServer 10.0.17.4```

Activate with ```Set-DhcpServerv4Scope -ScopeId 10.0.17.0 -State Active``` and start the service with ```Start-Service -Name DHCPServer```

![image](https://github.com/user-attachments/assets/5c8b5dcd-6fd0-4c73-a812-9ec68891ae4e)

![image](https://github.com/user-attachments/assets/f92de82e-0140-440d-b9f3-963922bafb27)

### Create a Named Domain Admin

Lastly, we will create a named domain admin account with:

```New-ADUser -Name "yourname-admin" -SamAccountName "yourname-admin" -UserPrincipalName "yourname-admin@yourname.local" -Path "CN=Users,DC=jake,DC=local" -AccountPassword (ConvertTo-SecureString "yourpassword" -AsPlainText -Force) -Enabled $true```

```Add-ADGroupMember -Identity "Domain Admins" -Members "yourname-admin"```

# Reflection

This lab was a bit tedious, but nothing especially challenging. Ordinarily, I prefer to use the GUI for initial set up of an AD domain. I think this is the first time I (successfully) did a whole domain setup using only PowerShell, so that was a good learning experience. Everything appears to be working properly so far. I hope I don't run into issues down the road from something I configured wrong with DNS or DHCP using PowerShell. From SYS-350, vcenter was probably my least favorite virtualization platform because I kept having issues with my installation. I hope I can get that right the first time, and that my setup continues functioning properly as long as I need it to.