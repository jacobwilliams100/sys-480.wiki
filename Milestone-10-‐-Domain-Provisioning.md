# 10.1 Users and Groups

Build a CSV file of at least 100 users. There should also be at least two groups.

I created a file, [characters.csv] with a list of a bit over 100 animated TV characters from different studios: Nickelodeon, Cartoon Network, Hanna-Barbera, and FOX.

![image](https://github.com/user-attachments/assets/c3cd40b4-27bb-42c3-bc7a-61e781b600b8)

Then, I built another ansible playbook, [windows-playbook-4.yml]() to complete the following tasks, in-order:
* Reads the CSV File
* Disregard the first (header) line
* Parse the file for a list of unique groups (studios) in the file
* Create a new AD group for each unique group
* Create a file for storing passwords
* Create a user for each character in the file, sequentially
* Randomly generate a password for the user using uppercase & lowercase characters, numbers, and special characters
* Writes the password to the passwords file
* Download the passwords file from the domain controller
* Delete the passwords file from the domain controller
* Display the users created
* Save the passwords file to Desktop

# 10.2 File Services

We start by using **480-utils** to create a new **Linked Clone** of **server.2019.gui.base** called **FS-BLUE10** on the **BLUE10-LAN** network

![image](https://github.com/user-attachments/assets/a22e3c43-66cf-4a47-b3fa-89e88c792113)

![image](https://github.com/user-attachments/assets/f316f85f-e5c4-407d-845f-d3869fa125bd)

![image](https://github.com/user-attachments/assets/118d3c44-8cd0-4ecd-be35-203069650484)

I think something went wrong with sysprep for the Windows Server 2019 Base in an earlier lab because when joining the domain later, I got all kinds of errors about the SID already being in use on the network. I solved this by powering-on, remote-ing in, opening Administrative Command Prompt, running ```C:\Windows\System32\Sysprep\Sysprep.exe``` and setting the options like this:

![image](https://github.com/user-attachments/assets/7bc36ab8-6599-4933-b730-a15eaf282654)

Then we use **480-utils** again to **Power-On** and give it a **static IP** (I chose 10.0.5.6). Choose **DC-BLUE10** (10.0.5.5) as DNS server because it will need this to join the domain.

![image](https://github.com/user-attachments/assets/ef70b454-a292-4da4-83f8-d10fce5d3b7c)

![image](https://github.com/user-attachments/assets/739fdf67-10aa-46ba-b740-85efd7ee8e4d)


# 10.3 Windows 10