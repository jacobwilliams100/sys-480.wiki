# 4.2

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

# Connecting to vCenter

Start powershell with ```pwsh``` if you aren't already in

Then enter ```$vcenter-"vcenter.(yourname).local"``` to connect to your vcenter instance

Then pull a list of VMs with ```Get-VM```

![image](https://github.com/user-attachments/assets/ac5a7be1-2eaa-433c-af5a-3101fc51ac59)

# Extracting Base Snapshots from VMs

To start, define a VM (let's start with DC1) with ```$vm = Get-VM -Name winsrv2019```

![image](https://github.com/user-attachments/assets/de728786-e8bf-4507-87c8-3f867d8ec2ca)

Then we establish a new variable to grab the snapshot with ```$snapshot = Get-Snapshot -VM $vm -Name "Base"```

Then define a new variable for your vmware host: ```$vmhost=Get-VMHost -Name "esxi.yourname.local"

![image](https://github.com/user-attachments/assets/a6abb385-ff2a-471e-b3fc-d6e3f8f49b4a)

Then define another variable for your datatore: ```$ds = Get-DataStore -Name "datastore1-super10"

![image](https://github.com/user-attachments/assets/9b143828-7ff4-4f78-ab6a-840ce7f8190b)
