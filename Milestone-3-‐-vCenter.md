# Install vCenter

## Prerequisites

To start, the network interface must use ```10.0.17.4``` as its DNS server and have the ```yourname.local``` search domain

Then make sure ```nslookup vcenter.yourname.local``` resolves properly

![image](https://github.com/user-attachments/assets/2e68590a-355e-412f-8d00-56d4255259a3)

Lastly, make sure ESXi's clock is set to NTP

![image](https://github.com/user-attachments/assets/3205b83f-a6d4-4c37-b458-95b5217200b6)

and manually start the service

![image](https://github.com/user-attachments/assets/1804ed87-d54b-4b3f-9ca1-cba8e7afb9cb)

## Starting the Installer

Then, in the settings for **xubuntu-wan**, set the CD/DVD Drive to **Datastore ISO file->isos->VMWare-VSCA...**

![image](https://github.com/user-attachments/assets/d528db7f-2d22-49c9-8dac-191450c96e7d)

Then, you should be able to load the proper installer with ```/media/yourname/VMWare\ VSCA/vsca-ui-installer/lin64/installer```

![image](https://github.com/user-attachments/assets/d4003bc3-8838-4b7f-97d6-a619abc5d20b)

Pick **Install** and Next until you get to stage 3

Enter ESXi IP or FQDN (doesn't matter) and give it a username and password, Next

![image](https://github.com/user-attachments/assets/93ad9622-8096-452a-b9a4-12a6c1f3e296)

Name it **vcenter**, give it a password, next

![image](https://github.com/user-attachments/assets/2f0fc91b-87b7-4da6-937a-42a5d3bb01e2)

Tiny, default is fine, next

![image](https://github.com/user-attachments/assets/c59c3e0e-3743-4bfc-b8e9-5d41c8da4010)

Step 6: Pick the larger of the two drives and **IMPORTANT: ENABLE THIN DISK MODE!!!**

![image](https://github.com/user-attachments/assets/eb8ad9d4-2230-405d-aa61-cae13a3df7e3)

Step 7: Change network to **480-WAN**, set the IP to **10.0.17.3**, 24-bit netmask, igw to **10.0.17.2** (480-fw) and DNS to **10.0.17.4** (dc01)

![image](https://github.com/user-attachments/assets/ec34a018-4628-46f2-8082-ad88b91de523)

Next, and Finish. Let it run until it is done.

![image](https://github.com/user-attachments/assets/21dc9ea1-aedb-4153-931d-2924b2ff9774)

Set time to **pool.ntp.org**, next, default SSO domain for now (vsphere.local) but later we will join to yourname.local

![image](https://github.com/user-attachments/assets/148f75ca-8016-46de-8a78-e11aa32408a6)

and Finish

![image](https://github.com/user-attachments/assets/44e452ed-9904-4d7f-8d7d-ffb2238ea82b)

Let the next step load...

![image](https://github.com/user-attachments/assets/cbe55ba8-a1f6-434f-9bc9-5b980cca76d3)

## Interacting with vCenter Web Interface

Once its finished, try logging in as **Administrator@vsphere.local**

![image](https://github.com/user-attachments/assets/f8d8dcf0-9970-44f6-bb55-38096fd4b4b1)

If you did everything right, it should work and you should get to a screen like this

![image](https://github.com/user-attachments/assets/41073465-b4b8-4892-92ab-bbba31864f58)

Once you're in, **rightclick vcenter.yourname.local->New Datacenter**

Name it **480-yourname**

![image](https://github.com/user-attachments/assets/b50d2d67-b3bd-4f2a-84f3-69b227caccc9)

Then **Rclick->Add Host**

Enter the **IP of your ESXI host**

![image](https://github.com/user-attachments/assets/77c18821-9ab6-4003-8c10-d89a1c99b193)

Enter your ESXI login info

![image](https://github.com/user-attachments/assets/e35e48f7-5585-4676-8aa6-938f215e51c8)

It should automatically detect the VMs you have set up thus far! 

![image](https://github.com/user-attachments/assets/3859470b-fd7f-4277-90f8-44ad6fb14f3c)

Don't worry about the license for now

![image](https://github.com/user-attachments/assets/2c603aa3-a890-425e-8ffe-0b8e5385941b)

Next for everything else->Finish

Give it a minute, and the list should populate with your VMs!

![image](https://github.com/user-attachments/assets/23ace06a-67f0-4fc0-ba05-ed04f3e4fdf5)

## Reflection

This was actually very easy and straightforward. I had a bit of trouble last time I did this in SYS-350, but thanks to my previous experience in that course, and the care I put in setting up DNS properly in [Milestone 2](https://github.com/jacobwilliams100/sys-480/wiki/Milestone-2-%E2%80%90-AD), it went very smoothly with no problems. Luckily this time, I have plenty of space and do not have to worry about overloading a 500GB hard drive. My vCenter installation appears to be stable so far, fingers crossed. I need to remember not to restart my vCenter appliance under any circumstances because that is when my vCenter issues started in 350. I am looking forward to seeing what we will do with this new environment!