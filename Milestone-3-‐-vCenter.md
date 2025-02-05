# Install vCenter

To start, the network interface must use ```10.0.17.4``` as its DNS server and have the ```yourname.local``` search domain

Then make sure ```nslookup vcenter.yourname.local``` resolves properly

![image](https://github.com/user-attachments/assets/2e68590a-355e-412f-8d00-56d4255259a3)

Lastly, make sure ESXi's clock is set to NTP

![image](https://github.com/user-attachments/assets/3205b83f-a6d4-4c37-b458-95b5217200b6)

and manually start the service

![image](https://github.com/user-attachments/assets/1804ed87-d54b-4b3f-9ca1-cba8e7afb9cb)

Then, in the settings for **xubuntu-wan**, set the CD/DVD Drive to **Datastore ISO file->isos->VMWare-VSCA...**

![image](https://github.com/user-attachments/assets/d528db7f-2d22-49c9-8dac-191450c96e7d)

Then, you should be able to load the proper installer with ```/media/yourname/VMWare\ VSCA/vsca-ui-installer/lin64/installer```

![image](https://github.com/user-attachments/assets/d4003bc3-8838-4b7f-97d6-a619abc5d20b)

Pick **Install** and Next until you get to stage 3

Enter ESXi IP or FQDN (doesn't matter) and give it a username and password, Next

![image](https://github.com/user-attachments/assets/93ad9622-8096-452a-b9a4-12a6c1f3e296)

Name it **vcenter**, give it a password, next

Tiny, default is fine, next

![image](https://github.com/user-attachments/assets/c59c3e0e-3743-4bfc-b8e9-5d41c8da4010)
