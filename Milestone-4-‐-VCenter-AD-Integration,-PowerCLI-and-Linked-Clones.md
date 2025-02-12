# 4.2: Powershell, PowerCLI, and a Clone

Ansible and PowerCLI Dependencies

We need these to use PowerCLI. Run the following commands:

### Ansible:

```sudo apt install sshpass python3-paramiko git```

```sudo apt-add-repository ppa:ansible/ansible```

```sudo apt update```

```sudo apt install ansible```

```ansible --version```

The last command will confirm whether you installed ansible properly

![image](https://github.com/user-attachments/assets/3b797db5-101b-4b51-a0d2-ba564629a7e4)

Then do:

```
cat >> ~/.ansible.cfg << EOF                                                               
[defaults]
host_key_checking = false
EOF
```

![image](https://github.com/user-attachments/assets/e8619248-7e64-4d12-b1d7-6d52db28b274)

Then ```logout``` and relog before doing the PowerCLI dependencies

### PowerCLI:

Do:

```sudo snap install powershell --classic```

```pwsh```

The powershell terminal should open. run a test command like ```Write-Host $PSVersionTable```

![image](https://github.com/user-attachments/assets/d74c92e7-df2b-4dc5-bb56-fe9c6a3d10f8)

Then finish installing the PowerCLI dependencies with:

```Install-Module VMware.PowerCLI -Scope CurrentUser```

```Get-Module VMware.PowerCLI -ListAvailable```

```Set-PowerCLIConfiguration -InvalidCertificateAction Ignore```

```Set-PowerCLIConfiguration -Scope User -ParticipateInCEIP $false```

## Connecting to vCenter

Start powershell with ```pwsh``` if you aren't already in

Then enter ```$vcenter="vcenter.(yourname).local"``` and ```Connect-VIServer -Server $vcenter``` to connect to your vcenter instance

Then pull a list of VMs with ```Get-VM```

![image](https://github.com/user-attachments/assets/ac5a7be1-2eaa-433c-af5a-3101fc51ac59)

## Extracting Base Snapshots from VMs

To start, define a VM (let's start with DC1) with ```$vm = Get-VM -Name winsrv2019```

![image](https://github.com/user-attachments/assets/de728786-e8bf-4507-87c8-3f867d8ec2ca)

Then we establish a new variable to grab the snapshot with ```$snapshot = Get-Snapshot -VM $vm -Name "Base"```

Then define a new variable for your vmware host: ```$vmhost=Get-VMHost -Name "esxi.yourname.local"```

![image](https://github.com/user-attachments/assets/a6abb385-ff2a-471e-b3fc-d6e3f8f49b4a)

Then define another variable for your datatore: ```$ds = Get-DataStore -Name "datastore1-super10"```

![image](https://github.com/user-attachments/assets/9b143828-7ff4-4f78-ab6a-840ce7f8190b)

Then another variable for the linked clone with ```$linkedClone = "{0}.linked" -f $vm.name```

![image](https://github.com/user-attachments/assets/a51fce81-644a-4260-a081-9a010f824ff7)

Then set up the linked clone with: ```$linkedvm = New-VM -LinkedClone -Name $linkedClone -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ds```

And make a new VM from that linked clone with: ```$newvm = New-VM -Name "server.2019.gui.base" -VM $linkedvm -VMHost $vmhost -Datastore $ds```

![image](https://github.com/user-attachments/assets/ff78e0ce-0167-4ec7-8fd6-95b9f63fd2d1)

And create a new "Base" snapshot with ```$newvm | New-Snapshot -Name "Base"```

![image](https://github.com/user-attachments/assets/4e24da7d-e9ce-4f75-a5b8-a21a937af21f)

Lastly , we can get rid of ```winsrv2019.linked```. Do ```$linkedvm | Remove-VM```

![image](https://github.com/user-attachments/assets/f14be79d-4489-4574-824d-596d05a27651)




# 4.3: Ubuntu Server Base VM and Linked Clone

We will start by creating a new VM, an **Ubuntu Server**

**Rclick ESXI->New Virtual Machine** and "Create a new virtual machine"

![image](https://github.com/user-attachments/assets/79f1220d-45eb-49c5-9420-60fe592a169a)

Call it **ubuntu.server.base**

![image](https://github.com/user-attachments/assets/de9cbc87-08c7-4335-ba1e-864b372f99c4)

Put it on **datastore1**

![image](https://github.com/user-attachments/assets/da105118-1391-4e6c-8ffb-338b6beb1720)

Make sure to select **Ubuntu Linux (64-Bit)**

![image](https://github.com/user-attachments/assets/98566f13-9289-4708-ac82-292e8ac78784)

Give it:

* 2 vCPU
* 2GB RAM
* 20GB storage (THIN PROVISION)
* 480-WAN Network
* CD/DVD Drive: Ubuntu Server iso (you will need to upload it if its not on there yet, just pick the most recent LTS server)

![image](https://github.com/user-attachments/assets/7d848a56-e963-4bb7-98e5-263c9c1d75ad)

Then Power it up, and begin running through the install with default options

Turn on DHCP

![image](https://github.com/user-attachments/assets/3039bd81-b5c3-46ba-ae48-362b68bf929f)

Update to the new installer

![image](https://github.com/user-attachments/assets/455e19cb-1acf-4454-85d3-269e1f42a677)

Create a new rangeuser sudo user

![image](https://github.com/user-attachments/assets/1cbeb605-447b-46fd-8ad0-becd18f4161e)

Install OpenSSH server

![image](https://github.com/user-attachments/assets/19e07ec8-556f-4070-a9db-360673ee6633)

Once it finishes installing, log in and run these commands to disable IPV6:

```sudo sysctl -w net.ipv6.conf.all.disable_ipv6=1```

```sudo sysctl -w net.ipv6.conf.default.disable_ipv6=1```

```sudo sysctl -w net.ipv6.conf.lo.disable_ipv6=1```

![image](https://github.com/user-attachments/assets/1d03120a-58c6-4039-a12f-f1fb8413c9f3)

Lastly, run the sysprep script available here:

https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/ubuntu-server.sh

![image](https://github.com/user-attachments/assets/4c4eea60-7962-4bf0-ba5d-ef411001af73)

Then you can ```shutdown now``` and take a new snapshot called **Base**

![image](https://github.com/user-attachments/assets/66c35c31-e099-4375-8c12-e77b6eb362a9)

### Automated Script

Then I created an automated script for this, [4point2.ps1](https://github.com/jacobwilliams100/sys-480/blob/main/4point2.ps1)

```
# Drafted with assistance from ChatGPT
# Hardcoded variable for vcenter.jake.local because it is our only server.
$vserver = "vcenter.jake.local"

# Connect to vCenter
Connect-VIServer -Server $vserver

# List all VMs
$allVMs = Get-VM
$allVMNames = $allVMs | Select-Object -ExpandProperty Name

Write-Host "Available VMs:"
$allVMNames | ForEach-Object { Write-Host "$($_)" }

# Prompts uset to select one
$vmName = Read-Host "Enter the name of the Source VM for full clone"

# Ensure the VM exists in the list
if ($allVMNames -contains $vmName) {
    # Prompt for Snapshot name and Full Clone VM name after selecting the source VM
    $snapshotName = Read-Host "Enter the Snapshot name"
    $fullCloneName = Read-Host "Enter the name for the Full Clone VM"

    # Get the source VM and snapshot from user prompt
    $vm = Get-VM -Name $vmName
    $snapshot = Get-Snapshot -VM $vm -Name $snapshotName

    # Hardcoded ESXi host and datastore (just easier for now)
    $vmhost = Get-VMHost -Name "esxi.jake.local"
    $ds = Get-Datastore -Name "datastore1-super10"

    # Check if the ESXi host is connected.
    if ($vmhost.ConnectionState -ne 'Connected') {
        Write-Host "Host is not connected. Please try again"
    }

    # Create a linked clone
    $linkedName = "$vmName.linked"
    $linkedVM = New-VM -LinkedClone -Name $linkedName -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ds

    # Create a full clone from the linked clone
    $newVM = New-VM -Name $fullCloneName -VM $linkedVM -VMHost $vmhost -Datastore $ds

    # Create a snapshot on the new VM
    $newVM | New-Snapshot -Name "Base"

    # Remove the temporary linked clone
    $linkedVM | Remove-VM -Confirm:$false

    # Disconnect from vCenter
    Disconnect-VIServer -Confirm:$false
} else {
    Write-Host "The VM name entered is not valid. Exiting script."
    Disconnect-VIServer -Confirm:$false
}
```

# Linked Clone

Now we will create a linked clone of **ubuntu.server.base**

Back on **xubuntu-wan**, open ```pwsh```again

Start by connecting to vcenter again with:

```$vcenter="vcenter.yourname.local"```

and

```Connect-VIServer -Server $vcenter```

![{DDBB01B1-18E5-4C5D-89C8-EFCA6744DC85}](https://github.com/user-attachments/assets/40c59a88-2440-4795-ab00-cc22360bb952)

Define a new variable for the VM with ```$vm = Get-VM -Name "ubuntu.server.base"```

Like last time, define the ESXi host with ```$vmhost = Get-VMHost -Name "esxi.yourname.local"```

Again, define the datastore with ```$ds = Get-DataStore -Name "datastore1-superX"```

Defined the linked clone name with ```$linkedclone="awx"```

Define the Base snapshot with ```$snapshot = Get-Snapshot -VM $vm -Name "Base"```

And finally, set up the linked clone with:

```$linkedvm = New-VM -LinkedClone -Name $linkedclone -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ds```

![{DEB4E4EF-DD0B-47E8-ADE0-CF868DD515F3}](https://github.com/user-attachments/assets/ff87df46-cb3a-4cb9-b669-b07eef9bc0b5)

### Automated Script

Then I created another automated script to do this part, [4point3.ps1](https://github.com/jacobwilliams100/sys-480/blob/main/4point3.ps1)

```
# Drafted with assistance from ChatGPT
# Hardcoded variable for vcenter.jake.local because it is our only server.
$vserver = "vcenter.jake.local"

# Connect to vCenter
Connect-VIServer -Server $vserver

# List all VMs and prompt user to select one
$allVMs = Get-VM
$allVMNames = $allVMs | Select-Object -ExpandProperty Name

Write-Host "Available VMs:"
$allVMNames | ForEach-Object { Write-Host "$($_)" }

$vmName = Read-Host "Enter the name of the Source VM for linked clone"

# Ensure the VM exists in the list
if ($allVMNames -contains $vmName) {
    # Prompt for Snapshot name and Linked Clone VM name after selecting the source VM
    $snapshotName = Read-Host "Enter the Snapshot name"
    $linkedclone = Read-Host "Enter the name for the Linked Clone VM"

    # Get the source VM and snapshot
    $vm = Get-VM -Name $vmName
    $snapshot = Get-Snapshot -VM $vm -Name $snapshotName

    # Hardcoded ESXi host and datastore (just easier for now)
    $vmhost = Get-VMHost -Name "esxi.jake.local"
    $ds = Get-Datastore -Name "datastore1-super10"

    # Check if the ESXi host is connected
    if ($vmhost.ConnectionState -ne 'Connected') {
        Write-Host "Host is not connected. Please try again."
    }

    # Create a linked clone
    $linkedVM = New-VM -LinkedClone -Name $linkedclone -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ds

    # Create a snapshot on the new VM
    $linkedVM | New-Snapshot -Name "Base"

    # Disconnect from vCenter
    Disconnect-VIServer -Confirm:$false
} else {
    Write-Host "The VM name entered is not valid. Exiting script."
    Disconnect-VIServer -Confirm:$false
}
```

# Reflection

This lab was a lot of work, but I did not run into any significant difficulties. The work I put in to set up DNS, DHCP, and vcenter correctly has been paying off, as my environment is continuing to function smoothly. We did something similar to this lab in SYS-350 with Pyvmomi, which was honestly way harder and much more cumbersome. I like that I can write PowerShell Scripts without a clunky environment like VSC. They can be written in NotepadQQ/nano/etc on the fly. I am looking forward to adding to my scripts in future labs, enhancing functionality over time. 