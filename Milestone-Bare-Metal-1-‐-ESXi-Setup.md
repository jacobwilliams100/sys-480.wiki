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

# Remove the IPMI interface connection

I chose to leave it up for now as a backup.

# Configure any secondary datastores available

Go to the **Storage** tab on the left

If you have any datastores other than **datastore1**, start by deleting them

![{391D1C05-1B88-4378-9FBD-108090A9F7DD}](https://github.com/user-attachments/assets/1cc02357-de94-4364-97f8-b22a0ebc0d0a)

Rename **datastore1** to **datastore1-super##**

![{2A0758CC-F982-466F-A0F3-E51C773DA9AE}](https://github.com/user-attachments/assets/1ec2ff64-5e2c-454c-ad14-e7cf69b6c4f9)

If you have a **second storage device**, Click **New datastore**

![{C1CDC9C0-6B38-4555-9C89-991B3B2601CF}](https://github.com/user-attachments/assets/105aa77d-19c0-46a9-8cfe-68deaa2d78c4)

Click **Next**

It should automatically recognize the second device. Name it **datastore2-super##**

![{349F49F9-3B18-46B1-BE87-ADB5949A026D}](https://github.com/user-attachments/assets/d026a9d3-cb60-4ec0-8e4a-e407d5985532)

Now, choose **Use full disk** and **VMFS 6** and click **Next**

![{DD923AF0-9FD9-49BE-94D6-1832537B0E56}](https://github.com/user-attachments/assets/efa1a95a-d411-4576-b667-716ddc49a29a)

and **Finish**

## Error caused by vestigial partitions on storage device

![{4E496E95-FBA7-4353-A649-FCA076C33CFB}](https://github.com/user-attachments/assets/82cd8647-3c9f-4795-911c-417d6efe8063)

I encountered this error. I believed that vestigial data on the old installation was preventing me from formatting the drive, so I went in with **GParted** to format the disk first.

![{27854BB5-EB68-4C01-ABB5-AE650EBE9277}](https://github.com/user-attachments/assets/7239d991-c921-4c7b-bc4d-4c2d0e290239)

Be very careful with GParted because it is very easy to accidentally delete something important

For more info, see [SYS350 - SuperMicro Decomission](https://github.com/jacobwilliams100/sys-350/wiki/SuperMicro-Decommission)

Now trying to set up the second Datastore again...

![{54E6C6D8-CF86-4CF3-96CE-D13AC778CB37}](https://github.com/user-attachments/assets/06ede905-2ed6-48d4-b181-1e4c91e02d57)

It worked!

## Creating Directory for .isos

Now that datastore2 is properly configured, we will set up a designated location for disk images

Go to **datastore2** and click **Datastore browser**

![image](https://github.com/user-attachments/assets/31bc7cca-5f0d-4238-9c13-bb132e046fba)

Click **Create Directory** and name it **isos**

![image](https://github.com/user-attachments/assets/a651c5ce-60c1-4ddf-9d58-e39002971b4a)

Then click **Upload** and select the **Xubuntu iso** and **VyOS** iso (may be found on the **Cyber X Drive**)

![image](https://github.com/user-attachments/assets/f584a7b4-72d1-4e11-8a9e-7d0ee0c0efc0)

We will need these for later.

# Create a virtual 480-WAN

Go to the **Networking tab->Virtual Switches->Add standard virtual switch**

* Name it **480-WAN**

* Delete the uplink (we don't need it)

* Click **Add**

Then go to the **Port Groups** tab and click **Add port group**

* Name it **480-WAN**

* For **Virtual Switch** select **480-WAN**

* Click **ADD**

Your network is good-to-go for now

# Deploy your cyber.local gateway system called 480-fw

We will be creating a VyOS Firewall

Go to **Virtual Machines**->**Create /Register VM**

![image](https://github.com/user-attachments/assets/4bf954d3-9c5e-4fe2-9643-e8fc914fa441)

Name it *480-fw** and give it these settings:

![image](https://github.com/user-attachments/assets/a1dff49c-f69f-4a2f-bff9-f2f304830e55)

Leave storage default

Give it:

* 1GB RAM
* 8GB Storage
* Thin Provision
* A second network adapter
* Both Network Adapters on **VM WAN**
* Datastore ISO file: the VYOS ISO you uploaded earlier

![image](https://github.com/user-attachments/assets/c0b5e913-906a-4389-b2aa-ce98104a4212)

![image](https://github.com/user-attachments/assets/6eb7e00c-b5d2-4988-b66c-9a05a5eabd51)

then create it and **Power On** and open the console

![image](https://github.com/user-attachments/assets/4894fdd3-eff1-4abb-83c0-fbe47628f45a)

Log in with default vyos credentials

![image](https://github.com/user-attachments/assets/9e01c32d-8f30-4950-919e-70877c386d82)

Then install it with ```install image```

![image](https://github.com/user-attachments/assets/3f6860d8-5856-4fe8-a4a6-8faf8f8d9d9b)

Leave the options default when prompted, type Y at the end and let it run

![image](https://github.com/user-attachments/assets/a5037f1d-6384-4d70-ace9-db2e358ee77a)

Don't forget to ```reboot```once it completes

Once it starts back up, log in and type ```configure``` then ```delete interfaces eth0 hw-id``` and ```delete interfaces eth1 hw-id```

then ```commit``` and ```save```

![image](https://github.com/user-attachments/assets/d479903b-d389-4593-b3dd-4154c51178a2)

Then ```set interfaces eth0 address dhcp```

then ```set service ssh listen-address 0.0.0.0```

and ```commit``` and ```save``` again

![image](https://github.com/user-attachments/assets/a83a1f52-136f-4189-8e51-7041e44dc2c0)

then ```exit``` and ```poweroff```

Back in ESXi, edit the settings for 480-fw and set the CD drive back to **Host Device**

![image](https://github.com/user-attachments/assets/382614a9-49b3-4f35-858a-d1abee9d6ede)

Then **Rclick 480-fw->Snapshots->Take Snapshot** and take an initial snapshot called **Base**

![image](https://github.com/user-attachments/assets/68e511fb-eeb1-4746-a310-3c2ccf07f051)

Now we can power it back on, and change the **Second Network Adapter** to **480-WAN**

![image](https://github.com/user-attachments/assets/b861409e-84c2-4af2-945b-43cdbe4c480f)

eth0 should now have a DHCP-assigned address. We need to change it to our assigned IPv4 address (pf-350x
eth0 column in the spreadsheet)

![image](https://github.com/user-attachments/assets/43bb533b-61b0-422c-b90a-8074b42c8d30)

Do ```configure``` then ```delete interfaces ethernet eth0 address dhcp```

and ``` set interfaces ethernet eth0 address 192.168.3.#/24```

then ```commit``` and ```save```

![image](https://github.com/user-attachments/assets/40c6ef4b-7fd0-4eb5-ba62-0f2b68dbaece)

Then set the default gateway with ```set protocols static route 0.0.0.0/0 next-hop 192.168.3.250```

set interface descriptions with ```set interfaces ethernet eth0 description CYBERLAB``` and ```set interfaces ethernet eth1 description 480-WAN```

Then set the internal interface with ```set interfaces eth1 address 10.0.17.2/24```

Designate the name server with ```set system name-server 192.168.4.4``` and ```set system name-server 192.168.4.5```

Then configure DNS forwarding with ```set service dns forwarding listen-address 10.0.17.2``` 

and ```set service dns forwarding allow-from 10.0.17.0/24```

and ```set service dns forwarding system```

![image](https://github.com/user-attachments/assets/4adc72f1-7be7-4348-b4ef-63dd0bfe7b28)

And create the necessary NAT masquerade rule with ```set nat source rule 10 source address 10.0.17.0/24```

and ```set nat source rule 10 outbound-interface eth0```

and ```set nat source rule 10 translation address masquerade```

![image](https://github.com/user-attachments/assets/8493c3d1-fdcb-4e75-9258-2b00221d955b)

lastly, set the hostname with ```set system host-name 480-fw```

don't forget to ```commit``` and ```save```

![image](https://github.com/user-attachments/assets/3a967664-0466-454a-a126-9e66e5e98051)

Test by pinging google.com

![image](https://github.com/user-attachments/assets/8d533c1a-1717-4aea-9054-4b97b224805d)

# Deploy a 480-WAN based virtual machine (xubuntu-wan)

Once again, Go to **Virtual Machines->Create/Register VM** and this time name it **xubuntu-wan** and give it these settings:

![image](https://github.com/user-attachments/assets/5b3d7a02-85d8-4985-bbe8-6127de50999c)

Choose whichever datastore you like

![image](https://github.com/user-attachments/assets/84ef47f6-38b4-4fd8-ab55-092d13d6cbb1)

For Settings:
* 2 vCPU
* 4GB RAM
* 30GB Storage
* Thin Provision
* Network Adapter: VM Network
* CD/DVD Drive: datastore iso File, Xubuntu

![image](https://github.com/user-attachments/assets/3a370d8a-ef31-408d-816b-60fccf2b9b2c)

![image](https://github.com/user-attachments/assets/7ea8b560-d486-4543-b347-a27089c94865)

Next, and finish. Start it up. Start moving through the installation

Leave it to miniamal, but keep download updates

![image](https://github.com/user-attachments/assets/3f7700e2-b805-43fb-982c-71864e58c70c)

May be a few minutes, restart at the end

![image](https://github.com/user-attachments/assets/edcdb986-f308-4a1d-83ac-2ae7e987f1c5)

Now we will stage the VM for replication, go ahead and log in.

Staging is as simple as obtaining and running the script from the lab as root.

![image](https://github.com/user-attachments/assets/e551a482-ffe2-4121-b184-35aba9be12d8)

Once it finishes, ```shutdown```

![image](https://github.com/user-attachments/assets/e984df28-9bbc-42f3-9f12-c953420d1c7d)

Then edit the settings to set the CD/DVD back to **Host Device**

![image](https://github.com/user-attachments/assets/e519a2cf-3a91-4cdd-a1ae-a3326468242e)

Then take a **Base Snapshot**

![image](https://github.com/user-attachments/assets/57266444-f7d1-4efb-bd4d-5357301aee5e)

Then switch the **network adapter** to **480-WAN**

![image](https://github.com/user-attachments/assets/b69d46a8-62f7-4766-ab02-70bc908d9f23)

And turn it back on and log in.

Give it a **static IP** (10.0.17.100/24) using ```nmtui```

Add the gateway and DNS (10.0.17.2) while you are at it

![image](https://github.com/user-attachments/assets/b8be0877-3f18-4b28-b4a1-8ef652c288cf)

deactivate and reactivate for good measure

Now, we can test the VM

![image](https://github.com/user-attachments/assets/181c8132-6875-4ae7-a9bc-7ee1f5b5b0f0)

# Reflection

This was fairly straightforward as I had done most of this in SYS-350 already last semester. However, I encountered numerous issues early in the lab which impeded my progress. My SuperMicro server was not connectable and I could not figure out why, even after troubleshooting. After getting assigned a new SuperMicro server, things went much more smoothly. I hit a bit of a speedbump with some leftover files on one of my drives preventing it from being formatted, but I was able to resolve it with GParted. VyOS caused me a little bit of trouble as well, but I was able to fix my mistakes by using previous courses tech journals. Overall, I feel that I have built a solid environment, and I am looking forward to building off the knowledge I gained in SYS-350 and moving forward with future labs.