# 9.1 Server Core Linked Clone & Static IP

We will be using 480-utils to create a new Windows Server 2019 VM which will be the domain controller for the BLUE10 network. It will be called DC-BLUE10. We will also be creating a new 480-utils function to set the static IP of a Windows VM

## Deployment of DC-BLUE10

1: We use the 480-utils functions to create a linked clone of the server 2019 core base, drop it on the BLUE-LAN and call it dc-blue1 (Function should exist from prior labs)

![image](https://github.com/user-attachments/assets/1240bfc4-cd15-449f-ad3e-7e7b5529a8b6)

![image](https://github.com/user-attachments/assets/60378235-7d0b-49c8-b06a-7d84ad3214fc)

2: Start DC-BLUE10 (Use Start-VM Function from prior lab)

![image](https://github.com/user-attachments/assets/42392614-217d-42e8-837e-d4a5b2ae7370)

3: Create a new function in 480-utils that can set a static ip of for windows systems using the Invoke-VMScript powercli function.  



# 9.2 ADDS Deployment over Ansible

# Reflection