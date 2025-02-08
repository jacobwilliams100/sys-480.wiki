# Updating vCenter

In your web browser, go to whatever URL you use to access your vcenter appliance, but **add :5480 on the end**

This brings you to the management interface. Login should be **root** if you have been following the videos so far.

![image](https://github.com/user-attachments/assets/a3dea7b8-2efd-45bf-afe0-3354d149dcd1)

Go to **Update** and **leave the default option ticked** and click **Stage and Install**

![image](https://github.com/user-attachments/assets/d78c2e88-83e2-4121-8c44-b47d95279bb8)

**In my setup, updating vcenter to version 8.0.3.00300 irrecoverably ruined my vcenter installation! BE CAREFUL!!**

Go through the EULA, say no to CEIP, and then **Finish**

![image](https://github.com/user-attachments/assets/f52ae5a9-7a35-48b9-9a46-8f935a7b17dc)

It will take a while, let it run

![image](https://github.com/user-attachments/assets/da878a4e-e576-4b70-a3b9-9a1eee933616)

Upon finishing, you may get an error like this on trying to reconnect. Just wait like 5 minutes and try again, it should be fine

![image](https://github.com/user-attachments/assets/7a30037b-c822-454a-987f-dd0dd3d27834)

# vCenter Config

Once you're back in, rightclick **vcenter.yourname.local->New Datacenter**

![image](https://github.com/user-attachments/assets/e5da8f10-619a-4f3b-a0ce-9e8ae35878ca)

Name it **SYS480**

![image](https://github.com/user-attachments/assets/71e5c670-9266-4b89-889a-159fe7051561)

Then **Rclick->Add Host**

![image](https://github.com/user-attachments/assets/2b11fcd3-342b-4ae7-9c61-0b0ef5c9d5dd)

Enter the FQDN of your ESXI host

![image](https://github.com/user-attachments/assets/2286f3e5-e89e-4ea7-b4dc-36e17ceb3048)

Enter your ESXI login info (should be root)

![image](https://github.com/user-attachments/assets/4bf19dde-ef9d-4f53-a65b-095a7d058199)

It should detect the existing VMs on your ESXi

![image](https://github.com/user-attachments/assets/84715919-1450-45c4-b1bc-123876c579f8)

Next for everything else, Finish

# License vCenter and vSphere:

### For VSphere...

**Rclick esxi->Assign License**

![image](https://github.com/user-attachments/assets/d37d7949-6bc7-49ae-acd5-fe986e68ecf1)

Click **New License** and enter your **Provided License**

Name it whatever.

![image](https://github.com/user-attachments/assets/8c7bbb23-d6aa-45bc-8f1d-ac6e06d05786)

### For vCenter...

Click **vcenter.yourname.local->Actions->Assign License**

**New License**->Enter your **Provided License**

![image](https://github.com/user-attachments/assets/967576be-54ee-4eb3-8bf7-54ba3b0c2d55)


## Deliverable 1.  Provide Screenshots that show:

**Your current vCenter summary page including version (your’s should show an 8.X version that proves you completed an update)**

![image](https://github.com/user-attachments/assets/87dccc04-2d3c-4fdd-870d-5a33d66f6283)

**Summary page that shows active licensing**

![image](https://github.com/user-attachments/assets/7024980e-95b9-4a64-93fd-4eb8f3b5f4dc)

# SSO Integration

This part can be challenging. Start by making sure that your AD Server (DC01) and vCenter are synchronized to the same time

![image](https://github.com/user-attachments/assets/8a4f549e-2f70-409c-9cfb-c9e8d9bca78a)

Then in vCenter, Open the Sidebar, go to **Configuration->Identity Provider->Active Directory Domain->Join AD**

![image](https://github.com/user-attachments/assets/72ece4ac-7d41-47ed-9e64-ac25c2c47e4b)

Then reboot vcenter, but **use the management interface**

![image](https://github.com/user-attachments/assets/5e5882aa-c921-4276-b6ff-1a707d9a7953)

vCenter will be unusable for a few minutes, just wait like 5 minutes and come back, log back in (as Administrator@vsphere.local)

Go back to **Administration->Single Sign On->Configuration**

Add (yourname).local as an **Identity Source**

![image](https://github.com/user-attachments/assets/64bcebbb-65fa-4ad7-95f7-02a73982320f)

Then go to **Users and Groups->Groups**

and click **Administrators** then **EDIT**

![image](https://github.com/user-attachments/assets/ef74b50b-c858-4ff9-8127-27836391b9b2)

And Manually add **yourname.local\Domain Admins** to the Current Members of this group

![image](https://github.com/user-attachments/assets/5801ce33-4ac8-4811-8456-6887d02c812f)

Lastly, restart your vcenter appliance again

![image](https://github.com/user-attachments/assets/82243807-39b2-42fd-9e39-0f065461402f)

Once it is back up, try logging in with your **Domain Administrator** of your **yourname.local** domain

![image](https://github.com/user-attachments/assets/f3ce5676-ea16-4a57-a837-852072b6ef95)


## Deliverable 2:

**Shows you are signed into a named administrator ([yourname-adm@yourname.local](mailto:yourname-adm@yourname.local)) and show me your AD connection and identity provider. Upload this video in your text submission or provide a link to your video hosted on google drive or github.**

![image](https://github.com/user-attachments/assets/69d14ce9-d974-4695-aaed-ee115af71f11)

![image](https://github.com/user-attachments/assets/82a8d0db-f693-44a2-a592-179a24545b11)

![image](https://github.com/user-attachments/assets/8ae3b94a-0c04-4fe3-a3fb-ec537cdbd5c3)

**Show your current updated version**

![image](https://github.com/user-attachments/assets/6e8f9955-430a-4aa4-b2fe-1dc282f59f1b)

Include in your video a walk through of your techjournal

# Reflection

This step was moderately difficult. I did not expect to have so much difficulty updating vcenter, but update version **8.0.3.00300** kept ruining my vCenter installation, even after multiple tried of reinstalling vcenter and updating again. Instead, I went with **8.0.2.00400** which seems to work fine. I do not know why this version does not work. Maybe it has something to do with being an older SuperMicro unit, or it doesn't like the "Tiny" vcenter installation size. I will just keep using 8.0.2.00400 for now. Supringly, SSO setup was compeltely painless this time. My previous attempts at doing this have been arduous, fighting issues with clock synchronization and DNS records. Maybe I am improving at this, maybe I just got lucky this time. Regardless, I am looking forward to moving onto the next assignment, which diverges significantly from what I worked on in SYS-350.