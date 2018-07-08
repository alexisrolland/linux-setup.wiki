# Download a Linux Image
You can download an image of any Linux distribution you're familiar with. For this tutorial we'll use **Ubuntu**, in particular because it's quite user friendly for Linux beginners.

* Go to [https://www.ubuntu.com/download/desktop](https://www.ubuntu.com/download/desktop)
* Download the free version of Ubuntu 16.04.3 LTS or later.
* Once the download is complete, you should have an .iso file in the folder where you downloaded it

# Download a Virtualization Software
You can use any virtualization software you want, but for this tutorial we'll use **Oracle VirtualBox**, just because that's the one we're used to work with.

* Go to [https://www.virtualbox.org/wiki/Downloads](https://www.virtualbox.org/wiki/Downloads)
* Download VirtualBox 5.2.6 platform packages or later, for Windows hosts.
* Install VirtualBox.

> Modern CPUs include hardware virtualization features that help accelerate virtual machines created in VirtualBox, VMware, Hyper-V, and other apps. But those features aren’t always enabled by default. You might to enable the Intel VT-x feature in your BIOS.

# Create Your Virtual Machine
Start VirtualBox and follow the steps below:

* Click on the New button and provide the following information:
* Machine name, we will name it linux, feel free to name it what you want.
* Machine type: Linux
* Machine version: Ubuntu (64-bit). Click Next
* Provide sufficient memory size (we recommend >3Gb, depending on how much RAM has your Windows host). Click Next.
* Select Create a virtual hard disk now. Click on Create.
* Select hard disk file type VDI (Virtual Disk Image). Click Next.
* Select storage on physical hard disk as Dynamically allocated. Click Next.
* Keep current file location and select file size as 30Gb. Click Create.
* Click on the Start button to start your virtual machine.
* As a start-up disk select the Ubuntu .iso file you downloaded in the previous step. Click Start.

# Install Ubuntu on Your Virtual Machine
Ubuntu installation process will start automatically from the previous step.

* Select your language and click on Install Ubuntu.
* Select Download updates while installing Ubuntu. Click Continue.
* Select Erase disk and install Ubuntu. Click Install.
* Select your location and click on Continue.
* Select your keyboard layout and click on Continue.
* Create your superuser by filling the form and click on Continue.
* Wait for the installation to complete. Click on Restart now.
* On the screen showing Please remove the installation medium and press Enter, just press Enter.
* Note that Python 3 comes pre-installed with Ubuntu.