In this lab, I built on the 480-utils PowerShell module from [Milestone 5](https://github.com/jacobwilliams100/sys-480/wiki/Milestone-5-%E2%80%90-480%E2%80%90utils.psm1) to add some new functions.

# 6.1 BlueX Networking

I added several functions to [480-utils.psm1](https://github.com/jacobwilliams100/sys-480/blob/main/480-utils/480-utils.psm1) to implement the following functions:

* Create a Virtual Switch and Portgroup (Handle-NetworkCreation and New-Network)
* Get the IP, MAC address, and first interface of a named VM (Handle-IPLookup and Get-IP)

Then I modified [480driver.ps1](https://github.com/jacobwilliams100/sys-480/blob/main/480-utils/480driver.ps1) to add options to call these functions.

## Example Usage:

Creation of of New Network (vSwitch and Port Group)

![image](https://github.com/user-attachments/assets/6d02f489-ca84-443b-be0e-d3b554caca6c)

![image](https://github.com/user-attachments/assets/b478f3cd-f216-483c-8f58-057805c7f3b8)

Getting network details of VM:

![image](https://github.com/user-attachments/assets/e65925d0-5ae4-4172-a91f-cb685e2b15b3)

# 6.2 BlueX-fw and More Utility Functions

We use the cloning feature (from [Milestone 5](https://github.com/jacobwilliams100/sys-480/wiki/Milestone-5-%E2%80%90-480%E2%80%90utils.psm1)to create a new linked clone of the vyos base image called blue1-fw

![image](https://github.com/user-attachments/assets/f698a10e-9cb8-4ad4-9d2f-b80c2dd6aeef)

![image](https://github.com/user-attachments/assets/93faaa3c-8227-44d5-acf1-78c9e2e21fa1)

![image](https://github.com/user-attachments/assets/2088387b-59ac-41ab-9b20-de8640c0da66)

Them we create another utility function in 480-utils to allow the user to stop or start a VM (Handle-VMPower, Start-480VM, Stop-480VM).

And one more, that sets a virtual machine network adapter to the network of the user's choice (Handle-SetNetwork, Set-Network).

## Example Usage

Starting a VM

![image](https://github.com/user-attachments/assets/13ecd285-6f81-4329-83e4-dc5605766a5f)

Gracefully Stopping a VM

![image](https://github.com/user-attachments/assets/f2eea4a2-659f-4303-b3ff-4ad4f6c47d9b)

Forcefully Stopping a VM

![image](https://github.com/user-attachments/assets/43aa53bc-3d21-4406-a5bd-bdbd113cd659)

Setting a Network Adapter

![image](https://github.com/user-attachments/assets/86dc4da3-9235-4f15-8adf-c0127bf10173)

![image](https://github.com/user-attachments/assets/383f3031-b9bf-475a-b4b8-077363f4bb8a)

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

It will tell you if it is successful.

# 6.4 Vyos Configurations

Before proceeding, power-down blue10-fw and take a snapshot

![image](https://github.com/user-attachments/assets/ee9645bd-9e2b-4460-ab36-60a183e0cb99)

To deploy VyOS configuration from Xubuntu-WAN to blue10-fw, I replicated the steps from Devin's video first, then changed elements where they didn't work.

This required the creation of two new files:

[config.boot.j2](https://github.com/jacobwilliams100/sys-480/blob/main/ansible/config.boot.j2) a Jinja2 template for storing the structure of the VyOS configuration, loading IP address placeholders, etc from the inventory, **blue10-fw.txt**

[vyos-config.yml](https://github.com/jacobwilliams100/sys-480/blob/main/ansible/inventories/vyos-config.yml) an Ansible playbook file for defining an ansible play to be run on blue10-fw

Lastly, a few modifications were made to finalize[blue10-fw.txt](https://github.com/jacobwilliams100/sys-480/blob/main/ansible/blue10-fw.txt) to work with config.boot.j2 properly.

![image](https://github.com/user-attachments/assets/a938507a-8f21-4413-b55a-2d2d30901d03)

Lastly, once it is all ready, we can run the playbook with ```ansible-playbook -i ansible/blue10-fw.txt --user vyos --ask-pass ansible/inventories/vyos-config.yml``` (context will depend on directory structure, username, etc)

Also, make sure it is on before running the command

![image](https://github.com/user-attachments/assets/a7410db9-4e1a-4c80-8c37-66bee5fef813)

This screenshot indicates a successful run!

Lastly wait a few minutes for it to set itself up, then we can use the Get VM/MAC function to confirm that it ran correctly.

![image](https://github.com/user-attachments/assets/268e03e5-0814-44cd-8646-d1179a829ff8)

# Reflection

This assignment was one of the most challenging I have done for this degree. The four new functions were fairly straightforward to implement, but took a significant amount of time, much of it spent on debugging. After setting these up, using them to clone, power-on, and network-configure the blue10-fw box was very easy. Ansible setup presented a few challenges, such as accidentally doubling all the lines in my .ansible.cfg file, preventing me from using it properly. The most difficult part by far was figuring out how to get my Playbook, Inventory, and Jinja2 template to work properly together. I had to synchronize the names of the variables, and remove the /24 from some of the configuration lines because it was double applying and causing my configuration to fail to load. Lastly, even after spending significant effort troubleshooting, I could not get the encrypted/hashed password function to work correctly, and I had to resort to sending the new password over in plaintext. However, this successfully applied the new password.