# 7.1 Create a Rocky 9.1 Base VM

Start by uploading the [Rocky Minimal ISO](https://rockylinux.org/download) to the ESXi datastore

![image](https://github.com/user-attachments/assets/e077bb40-75d4-4631-94a2-ac3b7aa096cd)

Then create a new VM from the image:

* Select RHEL 9
* 2GB memory is fine
* 20GB storage (THIN PROVISION)
* Throw it on 480-WAN for now.
* Don't forget to load the iso as a virual drive

![image](https://github.com/user-attachments/assets/6c2a2653-5eae-4d02-b49a-6885a0b38b16)

![image](https://github.com/user-attachments/assets/cf8a9a61-715e-4bde-957f-75b6404ab639)

Power-On and begin the install process.

![image](https://github.com/user-attachments/assets/c3d248e1-4efe-4fe1-b725-1223786b0a38)

![image](https://github.com/user-attachments/assets/df4c90bb-5863-433c-87b2-6ab9f7f98376)

Once its back on, create a user account with ```adduser deployer```

set password with ```passwd deployer```

and make it a sudoer with ```usermod -aG wheel deployer```

![image](https://github.com/user-attachments/assets/5a3c4f75-3bd3-462b-806f-46850ec974e1)

Then follow these steps to run the sealer script as root:

```dnf install wget```

```wget https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/rhel-sealer.sh```

```sudo chmod +x rhel-sealer.sh```

```./rhel-sealer.sh```

Then do ```shutdown now``` and after power off, take a snapshot named ```Base```

![image](https://github.com/user-attachments/assets/062240b1-54da-4366-82aa-b2c7cfff4745)

## 7.2 DHCP on fw-blue1 and a static (or dynamic) route on 480-fw

## Static Route

Create a static route on 480-fw such that 480-WAN traffic destined to the BLUE network. IP space (10.0.5.0/24) is routed to the fw-blue1's eth0 interface. To do this, open the console and do:

```configure```

```set protocols static route 10.0.5.0/24 next-hop 10.0.17.200```

```commit```

```save```

![image](https://github.com/user-attachments/assets/3a7acaf7-04fd-4889-93d9-acaa9af4dd04)

## Using an ansible playbook, create the DHCP pool on fw-blue1

Start by setting up the new inventory YAML file, replacing the old .txt file.

[blue10-fw-vars.yml](https://github.com/jacobwilliams100/sys-480/blob/main/ansible/inventories/blue10-fw-vars.yml)

![image](https://github.com/user-attachments/assets/aed95634-f185-4aeb-9ae4-3bc7beea1281)

It includes some new variables necessary for setting up DHCP on **blue10-fw** including dhcp nameserver, and shared network name.

Then, a new playbook for the commands for setting up DHCP on **blue10-fw**, called [vyos-blue.yml](https://github.com/jacobwilliams100/sys-480/blob/main/ansible/vyos-blue.yml) which loads values from **blue10-vars.yml**

![image](https://github.com/user-attachments/assets/3225c694-66b1-4a33-9f9c-69c6032fee10)

```show-service``` BEFORE RUNNING ```vyos-blue.yml```

![image](https://github.com/user-attachments/assets/aed846e4-10fc-4b5a-9cf8-edf4cacf7857)

running ```vyos-blue.yml```

![image](https://github.com/user-attachments/assets/1b0c53d4-d990-4976-949c-e89920991132)

A result like this means it's probably good.

![image](https://github.com/user-attachments/assets/06238272-29b5-4bcc-88ca-f86efd569963)

```show-service``` AFTER RUNNING ```vyos-blue.yml```

![image](https://github.com/user-attachments/assets/05b740c5-9cb5-4302-ac73-d71e154a05eb)

## Using your version of 480-utils, create 3 rocky linked clones that land on the BLUE network, picking up a DHCP address.

This should be easy, assuming your 480-utils script works properly.

![image](https://github.com/user-attachments/assets/2c25c798-49df-4890-b3b2-ccf1c4bfc498)

![image](https://github.com/user-attachments/assets/0f2b4b8b-1dd2-4c48-8d19-45b60869d5de)

Do this step three times to create rocky.1, rocky.2, and rocky.3.

![image](https://github.com/user-attachments/assets/4467855c-b8a6-4cfd-944f-ab4d1fbb7e80)

Power them on, and they should automatically grab an IP 10.0.5.75-125 (if done correctly)

![image](https://github.com/user-attachments/assets/2d158ec3-a993-407f-9ce0-cb7cc0fe013c)

![image](https://github.com/user-attachments/assets/092c65e9-307c-424b-8828-05249a31f414)

![image](https://github.com/user-attachments/assets/c7ca05bd-f27b-46c4-8ea0-d4f8910034fc)

# 7.3 Post Provisioning Rocky-1-3 with Ansible

More or less, we will be repeating the provisioning setup but with Rocky.1-3 instead of blue10-fw. The process is the same, but the details are very different. This will require a new inventory, [linux.yml](https://github.com/jacobwilliams100/sys-480/blob/main/ansible/inventories/linux.yml) with details from all three hosts, including starting IP, new static IP, hostname, adapter name, domain, nameserver, gateway, netmask, ansible user, and SSH key.

![image](https://github.com/user-attachments/assets/4837abce-c523-42cb-a2e5-689b1c35909b)

To get the SSH key, you will need to generate it by opening a new terminal and typing ```ssh-keygen``` then outputting it to the terminal with ```cat /home/(user)/.ssh/id_rsa.pub```

![image](https://github.com/user-attachments/assets/d2716697-5ac9-4a79-a840-e4cf9e63f413)

Then, a new playbook is created to handle the post-provisioning itself, [rocky-playbook.yml](https://github.com/jacobwilliams100/sys-480/blob/main/ansible/rocky-playbook.yml). It will pass values from ```linux.yml```

![image](https://github.com/user-attachments/assets/0efbcd89-b5e2-4b80-857e-73139233869b)

It will handle the following tasks:

* create .ssh directory
* create authorized keys file
* copy over SSH key
* create drop-in entry in /etc/sudoers.d/480
* set hostname
* add hostname to hosts file
* run nmcli, configuring...
  * static ipv4
  * gateway
  * DNS
* restart the VM

Successful run of the playbook should look like this:

![image](https://github.com/user-attachments/assets/581ac9d4-7c23-4e09-a589-cc7d7ee5d2af)

![image](https://github.com/user-attachments/assets/9f8c1428-ff06-4b60-bc97-e5ffa22d001f)

## 7.4  Post Provisioning Ubuntu 1-2 with Ansible

More or less, we will be doing the same thing as **7.3** but with Ubuntu Server instead of Rocky.

Creating ubuntu.1 and ubuntu.2

![image](https://github.com/user-attachments/assets/2731887d-2f9a-4eb1-b398-c42b28083fcc)

![image](https://github.com/user-attachments/assets/d125a367-57ae-4429-a978-fd1f4c12e305)

To keep things compartmentalized and simple, I decided to create a new inventory file, [ubuntu.yml](https://github.com/jacobwilliams100/sys-480/blob/main/ansible/inventories/ubuntu.yml) to store variables about the ubuntu configurations, even though many of them are shared with the **linux.yml** inventory used for rocky.

![image](https://github.com/user-attachments/assets/cd7ca606-f191-42d8-add5-29d951d18212)

I also created a new playbook for provisioning the ubuntu VMs and applying these variables, [ubuntu-playbook.yml](https://github.com/jacobwilliams100/sys-480/blob/main/ansible/ubuntu-playbook.yml). I created it by starting with ```rocky-playbook.yml``` and modifying the things that didn't work. 

![image](https://github.com/user-attachments/assets/118ee82d-3e59-4f45-8540-444f71dd9f53)

Due to the many difficulties I had getting netplan configured properly, I introduced one more file for this section, [netplan.j2](https://github.com/jacobwilliams100/sys-480/blob/main/ansible/netplan.j2), a Jinja2 template (Ansible's template module) to create a netplan file that automatically configures itself to the desired variables for the target computer.

![image](https://github.com/user-attachments/assets/e17d136f-a0da-4c58-8359-c20a8c4d5a9a)

Successful run of the playbook should look like this:

![image](https://github.com/user-attachments/assets/a83fec03-fbb1-4c42-abeb-4f72a47bae6e)

![image](https://github.com/user-attachments/assets/86bd4ae1-e05d-4f39-bab4-46210d46f624)

# Reflection

This milestone was significantly more difficult than I thought it would be. I encountered significant challenges with all three post-provisionings. For VyOS, the ```set service dhcp-server global-parameters 'local-address {{ lan_ip }};'``` line took a long time to get right due to a misplaced apostrophe. For Rocky, I could not get it to retain the changed hostname after reboot; it turns out Linux does not like dots in hostnames because they are mostly used for FQDNs. For Ubuntu, the netplan section caused a great deal of aggravation. First, it would mess up the formatting when transferred, which I fixed by storing the netplan as a j2 file. My biggest issue with Ansible is that it often does not give useful feedback on why an action is failing. I kept finding my self entering the console to troubleshoot things like netplans and hostnames simply because I could get better debug information there. In spite of everything, this lab definitely helped me improve my Ansible skills, and I feel more prepared to tackle large-scale Ansible projects.