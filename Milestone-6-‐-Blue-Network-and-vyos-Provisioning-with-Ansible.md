In this lab, I built on the 480-utils PowerShell module from [Milestone 5](https://github.com/jacobwilliams100/sys-480/wiki/Milestone-5-%E2%80%90-480%E2%80%90utils.psm1) to add some new functions.

# 6.1 BlueX Networking

I added several functions to [480-utils.psm1](https://github.com/jacobwilliams100/sys-480/blob/main/480-utils/480-utils.psm1) to implement the following functions:

* Create a Virtual Switch and Portgroup (Handle-NetworkCreation and New-Network)
* Get the IP, MAC address, and first interface of a named VM (Handle-IPLookup and Get-IP)

Then I modified [480driver.ps1](https://github.com/jacobwilliams100/sys-480/blob/main/480-utils/480driver.ps1) to add options to call these functions.

# 6.2 BlueX-fw and More Utility Functions

