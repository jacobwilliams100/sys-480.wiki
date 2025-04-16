In this lab, we will be handling the full automation of a SIEM environment in our BLUE network.

In this lab we automate the deployment and provisioning of a SIEM environment using 480-utils and Ansible. This is an open-ended project in regards to  approach and SIEM choice - this will require some extensive research!

After some thought, I decided to implement [Wazuh](https://wazuh.com/) because I have completed multiple Wazuh projects this assignment in [SEC-350](https://github.com/jacobwilliams100/sec-350/wiki/Wazuh) and while I would love to explore a SIEM I have never used before, we are running out of time and I do not want to risk getting stuck on a project due to lack of knowledge/experience.

# Server Deployment

I started by using my 480-utils function to create a new server, ```Ubuntu-wazuh-server``` on the network ```BLUE10-LAN```

![image](https://github.com/user-attachments/assets/f25c6a06-d038-4a7a-95ce-6dafe6f34376)

![image](https://github.com/user-attachments/assets/bd49e3e5-125e-4b30-b908-7ba6da1b12f2)

![image](https://github.com/user-attachments/assets/bfb0ea20-acb5-45f5-96be-337bf4bae8ca)

# Provisioning Wazuh Server

Early on, I made the decision that the Wazuh SIEM server needed to be provisioned from the ubuntu.server.base image in two stages. The reason for this is something I discovered in [Milestone 7]. If you change a VM's IP address while Ansible is running, the loss of the old address results in the Ansible connection being cutoff, without any immediate ability to reconnect. However, the SIEM (Wazuh) absolutely needs a static IP address so that the client agent's can automatically connect to it. Therefore, the two playbooks are necessary. The first one, wazuh-server-playbook-1.yml which is mostly based on rocky-playbook.yml, covers the basic provisioning as discussed in Milestone 7, and the second one, wazuh-server-playbook-2.yml, handles the installation and setup of the Wazuh server itself.

wazuh-server-playbook-1.yml
![image](https://github.com/user-attachments/assets/866ededa-231d-495f-a541-476c1cc33fd2)

wazuh-server-playbook-2.yml
![image](https://github.com/user-attachments/assets/e1332b85-4c24-4d1c-8a74-a9865b6bfed8)

Both of these stages deploy variables defined in the new inventory file for this milestone, [wazuh-server-inventory.yml]

(This file will also be very relevant in the next step)

![image](https://github.com/user-attachments/assets/612c8a38-1ff2-416e-8f91-73c3ce4a3310)

Both of these

![image](https://github.com/user-attachments/assets/2273b80d-a41b-41b5-a06b-946f12ea10ff)

![image](https://github.com/user-attachments/assets/f8f55302-9a8a-4695-9faf-f7dff4bf0bb6)


