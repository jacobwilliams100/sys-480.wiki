In this lab, we will be handling the full automation of a SIEM environment in our BLUE network.

In this lab we automate the deployment and provisioning of a SIEM environment using 480-utils and Ansible. This is an open-ended project in regards to  approach and SIEM choice - this will require some extensive research!

After some thought, I decided to implement [Wazuh](https://wazuh.com/) because I have completed multiple Wazuh projects this assignment in [SEC-350](https://github.com/jacobwilliams100/sec-350/wiki/Wazuh) and while I would love to explore a SIEM I have never used before, we are running out of time and I do not want to risk getting stuck on a project due to lack of knowledge/experience.

# Server Deployment

I started by using my 480-utils function to create a new server, ```Ubuntu-wazuh-server``` on the network ```BLUE10-LAN```

![image](https://github.com/user-attachments/assets/f25c6a06-d038-4a7a-95ce-6dafe6f34376)

![image](https://github.com/user-attachments/assets/bd49e3e5-125e-4b30-b908-7ba6da1b12f2)

![image](https://github.com/user-attachments/assets/bfb0ea20-acb5-45f5-96be-337bf4bae8ca)

# Provisioning Wazuh Server

Early on, I made the decision that the Wazuh SIEM server needed to be provisioned from the ubuntu.server.base image in two stages. The reason for this is something I discovered in [Milestone 7](https://github.com/jacobwilliams100/sys-480/wiki/Milestone-7-%E2%80%90-Deploying-&-Post-Provisioning-of-BlueX-Linux-Servers). If you change a VM's IP address while Ansible is running, the loss of the old address results in the Ansible connection being cutoff, without any immediate ability to reconnect. However, the SIEM (Wazuh) absolutely needs a static IP address so that the client agent's can automatically connect to it. Therefore, the two playbooks are necessary. The first one, [wazuh-server-playbook-1.yml](https://github.com/jacobwilliams100/sys-480/blob/main/ansible/wazuh-server-playbook-1.yml) which is mostly based on rocky-playbook.yml, covers the basic provisioning as discussed in Milestone 7, and the second one, [wazuh-server-playbook-2.yml](https://github.com/jacobwilliams100/sys-480/blob/main/ansible/wazuh-server-playbook-2.yml), handles the installation and setup of the Wazuh server itself.

**[wazuh-server-playbook-1.yml](https://github.com/jacobwilliams100/sys-480/blob/main/ansible/wazuh-server-playbook-1.yml)**

![image](https://github.com/user-attachments/assets/866ededa-231d-495f-a541-476c1cc33fd2)

wazuh-server-playbook-2.yml is all new stuff. It starts by updating its repos for Aptitude. Then it uses Aptitude to download and install the Wazuh server dependencies curl, gnupg, and apt-transport-https. It downloads the install script for Wazuh server and runs it. It displays the result of the installation to the user, and then it changes the Wazuh admin password to one defined in [wazuh-server-inventory.yml](https://github.com/jacobwilliams100/sys-480/blob/main/ansible/inventories/wazuh-server-inventory.yml).

![image](https://github.com/user-attachments/assets/e1332b85-4c24-4d1c-8a74-a9865b6bfed8)

Both of these stages deploy variables defined in the new inventory file for this milestone, [wazuh-server-inventory.yml](https://github.com/jacobwilliams100/sys-480/blob/main/ansible/inventories/wazuh-server-inventory.yml)

(This file will also be very relevant in the next step)

![image](https://github.com/user-attachments/assets/612c8a38-1ff2-416e-8f91-73c3ce4a3310)

Running the two stages of the playbook resulted in the Wazuh SIEM server going up.

![{68347AEA-6EA0-4EF4-8165-003A5D8F01C7}](https://github.com/user-attachments/assets/8f18d1ca-8d32-43de-94d1-b016deccb49c)

![{FBD47D08-51D3-4C6F-91EF-91BF9ADC3C3E}](https://github.com/user-attachments/assets/9c51eab6-a6b7-4474-a146-774b9933b21e)

Then, using 480-utils, I spun up a quick temporary clone of xubuntu.base called ```wazuh-gui-tester``` simply to access the Wazuh web interface using a graphical web browser.

![image](https://github.com/user-attachments/assets/f4b6a0a9-2ad2-4374-93f6-ea3fd390828b)

Once this is set up, connect to the Wazuh server's IP over HTTPS: https:10.0.5.20

![{EFC7C420-D658-456C-85E6-DCFD5355B7AF}](https://github.com/user-attachments/assets/d2a3b0a6-22c6-4027-8d24-a17ea7cf8040)

The first logon will look like this, just wait for it.

![{E0502B2F-782C-42A5-A439-E0E21F3570B2}](https://github.com/user-attachments/assets/f223863d-e1a9-496e-9609-201e45aaa7e2)

# Deploying Wazuh Agents

Because I already had five linux servers deployed and provisioned from Milestone 7, I decided to use Ansible to deploy agents to all five of them (Rocky1-3, Ubuntu 1&2)

Go to Agents->Deploy, and choose the options for the target system's OS, the wazuh server's IP address (10.0.5.20 in this case), default group is fine. It will dynamically generate commands for setting up the Wazuh agent on the target system. This is what it looks like for the Rocky VMs:

![image](https://github.com/user-attachments/assets/2273b80d-a41b-41b5-a06b-946f12ea10ff)

![image](https://github.com/user-attachments/assets/f8f55302-9a8a-4695-9faf-f7dff4bf0bb6)

This is what it looks like for Ubuntu VMs:

![{51B29F7E-6BB1-49F6-A2EA-6B1C12716C7D}](https://github.com/user-attachments/assets/1b4536f8-32cd-4abb-8726-3d82ca290ab3)

![{CB42FF28-318A-4AC9-A3A3-9A186A34221B}](https://github.com/user-attachments/assets/fd6711c6-dbcd-40ca-ae4a-9c88cf8fac3c)

We use these commands to craft another playbook, [wazuh-agent-playbook.yml](https://github.com/jacobwilliams100/sys-480/blob/main/ansible/wazuh-agent-playbook.yml)

Essentially, we just run these commands through the ```ansible.builtin.shell```. In this case, the most straightforward approach ended up being the best.

![image](https://github.com/user-attachments/assets/4e4d6ac7-1ff0-4fef-bdf9-852798ce3493)

This playbook will automatically deploy Wazuh agents to Rocky1-3 and Ubuntu1&2 separately. A successful run should look like this:

![image](https://github.com/user-attachments/assets/f91efe41-81c4-49aa-9b95-44abda1dd084)

![image](https://github.com/user-attachments/assets/25d753d6-ba73-485d-b40c-aa2d39b9c345)

Now, back in the web interface, we can see that agents from all five Linux hosts registered with the server automatically.

![image](https://github.com/user-attachments/assets/2536b539-d92e-43dc-bac8-caa97f87582e)

### Testing

We run a test against ```rocky-1```, trying to SSH into it as a user that doesn't exist

![image](https://github.com/user-attachments/assets/8b195baa-336e-4a5e-a2ea-85d6971b82c5)

And we see an alert appears in Wazuh's Security Events screen, saying ```sshd: Attempt to login using a non-existent user```

![image](https://github.com/user-attachments/assets/d1bc6295-8d44-47d4-8312-e90e6c5409cb)

We repeat the test against an Ubuntu host

![image](https://github.com/user-attachments/assets/ca003635-670e-4610-be4c-15bdc3ae8945)


# Reflection

This lab was a real challenge. Even with my previous experience with Wazuh, getting the playbook to run correctly was fraught with errors that required significant time spent troubleshooting. To start, I was originally trying to set up Wazuh server on a dynamic IP, which is not a good practice because the agents need to always connect to the same IP, which created the need for the 2-stage deployment. A bunch of tasks would not succeed until I enabled sudo with the ```become: true``` line. I encountered numerous syntax errors due to incorrect placement of variables in the inventory file. The Wazuh server install script would not run until I made it ignore compatibility checks with the ```-i``` flag. The password requirements for Wazuh server also introduced some challenges, because I kept trying to use passwords with ```@``` or ```%``` which are not allowed characters for some reason. Lastly, making the agent deployment simultaneously compatible with Rocky and Ubuntu was a bit of a challenge. In spite of everything, I am very satisfied with the SIEM system I deployed, and I definitely improved my Ansible skills in the process.
