# 7.1 Create a Rocky 9.1 Base VM

Start by uploading the [Rocky Minimal ISO](https://rockylinux.org/download) to the ESXi datastore

![image](https://github.com/user-attachments/assets/e077bb40-75d4-4631-94a2-ac3b7aa096cd)

Then create a new VM from the image:

* Select RHEL 9
* 2GB memory is fine
* 20GB storage (THIN PROVISION)
* Throw it on 480-WAN for now.
* Don't forget to load the iso as a virual drive

![image](https://github.com/user-attachments/assets/6c2a2653-5eae-4d02-b49a-6885a0b38b16)

![image](https://github.com/user-attachments/assets/cf8a9a61-715e-4bde-957f-75b6404ab639)

Power-On and begin the install process.