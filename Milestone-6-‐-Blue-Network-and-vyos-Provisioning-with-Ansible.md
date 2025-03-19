In this lab, I built on the 480-utils PowerShell module from [Milestone 5](https://github.com/jacobwilliams100/sys-480/wiki/Milestone-5-%E2%80%90-480%E2%80%90utils.psm1) to add some new functions.

# 6.1 BlueX Networking

I added several functions to [480-utils.psm1](https://github.com/jacobwilliams100/sys-480/blob/main/480-utils/480-utils.psm1) to implement the following functions:

* Create a Virtual Switch and Portgroup (Handle-NetworkCreation and New-Network)
* Get the IP, MAC address, and first interface of a named VM (Handle-IPLookup and Get-IP)

Then I modified [480driver.ps1](https://github.com/jacobwilliams100/sys-480/blob/main/480-utils/480driver.ps1) to add options to call these functions.

# 6.2 BlueX-fw and More Utility Functions

# 6.3 Ansible Ping

First, install Ansible on **Xubuntu-WAN** with these commands:

```sudo apt install sshpass python3-paramiko git```

```sudo apt-add-repository ppa:ansible/ansible```

```sudo apt update```

```sudo apt install ansible```

```ansible --version```

![image](https://github.com/user-attachments/assets/0304fe35-3d26-4dd3-a48b-5809ef20a6b0)

Then run these commands to create ansible.cfg (to eliminate the need for host key checking

```
cat >> ~/.ansible.cfg << EOF                                                               
[defaults]
host_key_checking = false
EOF
```

![image](https://github.com/user-attachments/assets/77d39a9e-ccdd-44b2-834c-9d38bfbb6727)

Then we use the Power Management 480-Utils function to Power-On **blue10-fw**

![image](https://github.com/user-attachments/assets/8865ea0e-d7d6-4cda-a0cc-10d41b168927)

And once it is on, we use the Get-IP 480-Utils function to get its IP address and MAC address

![image](https://github.com/user-attachments/assets/9ac39df3-9dbe-4b6d-8ffb-ee28814ff6b5)

And we use this information when crafting an inventory file, **blue10-fw.txt**

![image](https://github.com/user-attachments/assets/671ac34d-67f2-47f9-8681-64559070e528)

![image](https://github.com/user-attachments/assets/ed30578d-ee84-479a-9f74-255b38acfec3)

Then do a test ping to it! Do:

```ansible vyos -m ping -i blue10-fw.txt --user vyos --ask-pass```

![image](https://github.com/user-attachments/assets/880cb5ef-d2ce-4f40-abe0-7312d926f3e3)

# 6.4 Vyos Configurations

Before proceeding, power-down blue10-fw and take a snapshot

![image](https://github.com/user-attachments/assets/ee9645bd-9e2b-4460-ab36-60a183e0cb99)

