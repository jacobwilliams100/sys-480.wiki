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

### For Vcenter...

**Rclick esxi->Assign License**

![image](https://github.com/user-attachments/assets/d37d7949-6bc7-49ae-acd5-fe986e68ecf1)

Click **New License** and enter your **provided license**

Name it whatever.

![image](https://github.com/user-attachments/assets/8c7bbb23-d6aa-45bc-8f1d-ac6e06d05786)

### For SuperX...

