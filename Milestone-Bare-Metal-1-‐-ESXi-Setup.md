# Access the server console iKVM

Use the **IPMI** address from the **Network and Hypervisor Assignments** spreadsheet to access your IPMI interface via **web browser**

![{989C0C57-D550-4616-9BF7-93A13C7EBE24}](https://github.com/user-attachments/assets/c9e43281-4d83-49c3-a7d0-7b5ca0a5c56e)

Log in with your **credentials** you should have received via **email**

# Boot to an ESXi8 Installer USB Stick

You will need a **flash drive** to do this. Plug it into your personal computer.

Use **rufus** to create a **bootable ESXi8 flash drive**

![{4504060C-912C-45FD-8E27-7ED78A094BB0}](https://github.com/user-attachments/assets/26f51b3f-408c-478c-9b48-b4d2dfa71b66)

The default settings are fine

* If you lack permissions to use **rufus** on your PC, try using the **portable version** instead

* You can find the **ESXi iso** on the **Cyber X Drive**

Now, back on the IPMI web interface, go to **Remote Control->iKVM/HTML5**

![image](https://github.com/user-attachments/assets/771b017e-5643-4e4b-99c2-76291b6515b2)

Open the **virtual keyboard,** then **Power Control->Set Power On** and immediately start mashing **F11 on the virtual keyboard**

![{BDECEA89-1A15-4F71-BDEE-A0361042C808}](https://github.com/user-attachments/assets/daec854a-ed4f-47e1-a621-0c23ff2de5cb)

Eventually, it should take you to a screen like this

![{9E6CD371-609B-4084-9420-E20249B7D642}](https://github.com/user-attachments/assets/e833f37e-08c7-4bbe-ab93-c6789f94abf7)

The correct option will be the **Bottommost UEFI device,** click **Enter**

# Install ESXi

The **ESXi installer** should start, just let it run

![{A5EEA8CE-DF94-4D0F-B14B-4C04CEEFF816}](https://github.com/user-attachments/assets/644ea121-51c9-4974-aa9b-44a5a262b93f)

You should get to a screen like this eventually

![{DF7AF06E-7F46-464A-8912-020EA7BD2FB1}](https://github.com/user-attachments/assets/55ecd496-7421-4932-99e7-e18b801decfa)

Continue until you get here, **Install on the largest storage device**

* Do NOT install it on the USB device because this will break your install

![{0DF61958-DA56-43A0-813C-C10339832927}](https://github.com/user-attachments/assets/5ada80aa-b4c6-4bed-8f4d-f5fc0528b99f)

If you get a warning like this, just hit enter

![{713246E6-D75D-4589-9445-703830FACAC4}](https://github.com/user-attachments/assets/512586b3-de3a-46d8-a95f-35211aeaf542)

Set a root password you can remember

![{4B273C51-E7E5-4827-945C-297D13433138}](https://github.com/user-attachments/assets/60ecbc01-1dcd-4027-a0f7-a91acf4e319b)

Set the language, and start the install. This may take a few minutes...

![{E20D8BFD-B626-4044-B9E1-D855E813C168}](https://github.com/user-attachments/assets/f345db75-6e3d-49aa-89d1-983eb2f028e8)

You will get to a screen like this. Remove the **flash drive** from your **SuperMicro device** and then hit **enter**

![{93D6EA76-CE3E-4B5E-B30F-8B85D2AA54C3}](https://github.com/user-attachments/assets/678dfd03-12f7-4f71-afce-1ae1388767cc)

If everything worked correctly, it should boot into **VMWare ESXi**

![{7AFBAF3B-2665-4972-B3FC-96C0A223A394}](https://github.com/user-attachments/assets/617f6b1c-a190-4966-b5b6-3d991e920f4d)

# Configure the Management Network

![image](https://github.com/user-attachments/assets/4d61e1f6-d5bc-42aa-ae5f-51884cac2f61)

As we can see, the host has been assigned a **DHCP** address. We need to assign it our **designated static IPV4 address** from the spreadsheet. Hit **F2** and log in.

Go to **IPv4 Configuration** and pick **Set static**

Enter the **IPv4 Address, Subnet Mask, and Default Gateway** from the **Spreadsheet** and hit **Enter**

![{55123CE5-9272-438C-9E9B-3F908DA50662}](https://github.com/user-attachments/assets/4f7e8fcf-e981-49f2-bcdf-93165c657b0a)

Then make sure you **DNS Server** is set to **192.168.4.4** and set your hostname to **Super##** (## from the spreadsheet)

![{0F13B919-2523-4BB7-AAC2-BFF3D3613D78}](https://github.com/user-attachments/assets/b536288d-8902-43eb-913b-47c13a2fac66)

Then **Restart Management Network** to set changes

![{3D31872A-E3BA-403A-B55E-347151962296}](https://github.com/user-attachments/assets/b36585be-6e1a-4529-bd64-75915ebcc8e3)

# Access the ESXi web interface

You should now be able to connect to your **ESXi interface** via **web browser** from your **Personal Computer**

![{2DFD01FA-1C33-4101-B014-919C5EA120E3}](https://github.com/user-attachments/assets/6ccb0789-69c1-4b5b-b3d2-07afb88035d6)

Go ahead and log in, you should get to a screen like this

![{0FC22B7B-206C-4EE2-9B3F-62CF170E8AB4}](https://github.com/user-attachments/assets/19064880-7670-4f0a-a039-9639b694dea0)











