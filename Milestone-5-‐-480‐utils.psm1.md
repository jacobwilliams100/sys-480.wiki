# Prerequisites:

vCenter and vSphere must be licensed before anything else.

![image](https://github.com/user-attachments/assets/0030825b-7b4e-4e01-9b76-0a21342b50a0)

Then on your **xubuntu-wan VM** install VSCode with ```sudo snap install code --classic```

![image](https://github.com/user-attachments/assets/4d8b46bb-56b8-4932-8383-6796fd0ace1f)

# Module Skeleton

Create a basic directory structure for your program with ```mkdir -p modules/480-utils/```

From the 480-utils directory, create a module manifest with:

```New-ModuleManifest -Path .\480-utils.psd1 -Author 'Your Name' -CompanyName 'sys-480' -RootModule '480-utils.psm1' -Description 'vsphere automation module for SYS-480'```

![image](https://github.com/user-attachments/assets/a1922779-4b80-4533-9662-63e645f5dc32)

Then create the psm1 file with ```touch 480-utils.psm1```

![image](https://github.com/user-attachments/assets/16c31e9d-0a63-47e2-8e0b-7712c8316a18)

Then do ```cd ..``` twice and then ```code .``` to open VSCode in the current location

![image](https://github.com/user-attachments/assets/9912b83b-d38f-47d9-96e8-c3f51252e40a)

Go ahead and install the PowerShell extension

![image](https://github.com/user-attachments/assets/50907d6f-eac9-4573-a4f0-dddcef4797db)

## Profile Adjustment

from your powershell environment, in the terminal screen, change directory to modules and enter ```$profile``` then ```code $profile```

Then in ```Microsoft.VSCode_profile.ps1``` add this line:

```$env:PSModulePath = $env:PSModulePath + ":(modules path)"```

![image](https://github.com/user-attachments/assets/e5919f95-b0c6-4443-bd11-665c27f64365)

Save, close VSCode, and reopen from the GUI menu

When you get back in, import the module with ```Import-Module '480-utils' -Force```

# 480-utils

Now we can go ahead and begin the assignment



# Version Control

I was having some very strange issues with Git and VSCode, so I had to resort to uploading the programs manually.

![image](https://github.com/user-attachments/assets/6e43a9f6-d8b6-4401-b108-ee096f3d2620)

![image](https://github.com/user-attachments/assets/4d92fb8e-d823-4da0-98ef-e0d312f189b3)

# Reflection