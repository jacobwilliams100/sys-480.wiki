# Installing Windows Server 2019

Upload the **Windows Server 2019 iso** to your ISOs directory on the datastore if you haven't already

![{AA969EB8-76EE-4578-988C-6085DF1D1140}](https://github.com/user-attachments/assets/81e22081-55de-4e93-846e-72cea6668c37)

Then we create a new Virtual Machine using this iso

![{7640242A-7EFC-48E8-9509-82201ACDA85A}](https://github.com/user-attachments/assets/7b37f130-08d6-41d9-b2f3-0bd8938fec77)

datastore2 for now

![{1D08A039-F310-46B8-893E-F69D00DEED08}](https://github.com/user-attachments/assets/2da8c8c7-b8b5-455b-9057-5325239023d6)

For settings, give it:
* 2vCPU
* 4GB RAM
* 90GB storage (THIN PROVISION!)
* 1 Network Adapter on **VM Network**
* Boot from Server19 iso

![{1EB35C64-A691-4E7A-9870-FA06CD505BEA}](https://github.com/user-attachments/assets/64b32154-d983-4fa9-b3a6-294669d334ee)

![{7560A2CD-B15D-4221-AD06-918F8273704E}](https://github.com/user-attachments/assets/b350b0a1-9419-4217-b899-b7806e4c5836)

Then start it up and begin the setup

Pick **Standard Desktop Experience**

![{F18D122D-B1D0-41F6-B678-D45A7B27DAEA}](https://github.com/user-attachments/assets/ef4383cb-8bae-4569-b936-af62f0bc2030)

![{98AFBBB4-F870-4C59-A6D4-DA1A8FB718C8}](https://github.com/user-attachments/assets/3ff8ddb2-9b30-48d6-a53b-6843adadc943)

When you get to this screen, just do **CTRL + SHIFT + F3*** to skip account creation and enter audit mode

![{98AFBBB4-F870-4C59-A6D4-DA1A8FB718C8}](https://github.com/user-attachments/assets/c4fc6468-90bd-45fc-a2b2-b30d8d0fe565)

Do **NOT** interact with or close the System Preparation Tool box for now.

![{B097ADB2-BB18-47ED-BFE3-FE8A80B35AB6}](https://github.com/user-attachments/assets/2890d7cf-3dec-4ccb-bff0-77810d510900)

Open **Administrative PowerShell** and enter **sconfig**

* Change Windows updates to Manual
* Change Timezone to EST
* Only after previous two, download and install updates

![{54140039-3AC5-4E9A-99B9-C0DFF8E8A3D8}](https://github.com/user-attachments/assets/c6688902-07ec-4a43-8c6b-4574a500961d)

**This may take a while** repeat the update process until there are no more updates
