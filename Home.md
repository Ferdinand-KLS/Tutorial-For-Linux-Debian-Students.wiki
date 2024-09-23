Welcome to the Tutorial-For-Linux-Debian-Students wiki!
I'm a high school student from Indonesia, and I want to share my knowledge with the world, especially for those trying to configure Debian 10 on VMware. In this guide, I will show you how to install Debian 10 on VMware.
# First, Download the Debian
you need to go to the Linux official site [Linux.org](https://www.linux.org/pages/download/) in there you'll see many types of Linux

![image](https://github.com/user-attachments/assets/dd74e9ec-f12e-43ec-93fa-fedbd33d1f0d)

Make sure that the link you're visiting is the official one to avoid downloading from untrusted sources. After that, click on 'Download Debian,' and you will be directed to the official Debian site, where you can download the latest version. 

![image](https://github.com/user-attachments/assets/16ec1dea-96f3-455f-b5bb-77930950aaf3)

The file you're looking for is the ISO/CD-DVD image, which is the format you'll need for VMware.

![image](https://github.com/user-attachments/assets/2dbd6bfa-cfe5-4d25-aee7-dfc1a27d9b02)

Here, you'll need to choose the version based on your processor, either AMD or Intel, and ensure it's compatible with your system.

After you've downloaded the Debian ISO/CD-DVD, the next step is to open VMware.

# Second, open VMware.
First, click on 'File' and then select 'New Virtual Machine' in VMware.

![image](https://github.com/user-attachments/assets/c953b6aa-9a35-421f-bb43-a5c441c343b2)

Then, select 'Typical' and click 'Next.' After that, choose 'Installer disc image file (iso).

![image](https://github.com/user-attachments/assets/1ce04c3f-661f-4e70-aecd-746c857d1058)

Then, click 'Browse' to find the Debian DVD file, which should end with '.iso.' Click 'Open,' and then you'll return to the previous screen. Click 'Next.'

![image](https://github.com/user-attachments/assets/71a58113-fe97-46e4-a0a4-1be5e238da51)

After that, rename the Debian virtual machine to avoid confusion or loss, and then click 'Next.

![image](https://github.com/user-attachments/assets/9078e405-9ada-4345-82ad-1b8f80bad489)

Next, go to the Disk Capacity section and set it according to your needs.

![image](https://github.com/user-attachments/assets/fafc4f7e-770b-4c94-85cd-db522878c511)

Here, you'll find the description. You can click 'Customize Hardware' if you need to allocate more resources for Debian.

![image](https://github.com/user-attachments/assets/3992a36c-13d5-4202-bb5e-2f6a20993624)

"Once finished, you will see a screen like this. Choose between 'Graphical Install' for a GUI or 'Install' for a more code-focused setup. Since I will be using 'Install,' I will select 'Install.'"

![image](https://github.com/user-attachments/assets/d01e003b-d401-4a2b-8c11-fa5e7ab6e37d)

After that, a screen will appear asking you to choose a language. Select 'English' as it is the international language, then press Enter to continue.

![image](https://github.com/user-attachments/assets/8032e41e-6740-4b81-8eed-02510abc341d)

Next, select your country. To navigate down, press 'PgDn,' and to go up, press 'PgUp.

![image](https://github.com/user-attachments/assets/acec9562-1ffe-47c0-848d-8589ebd358bf)

After that, select your continent or region

![image](https://github.com/user-attachments/assets/5fd7bff8-b72f-4dc5-bfb4-7a068f7c2446)

Next, select your country or territory.

![image](https://github.com/user-attachments/assets/ab49be23-c603-44d4-b944-aa1fa5d70679)

If your country and language combination is not listed, you will be prompted to select an available option that is suitable for your location.

![image](https://github.com/user-attachments/assets/6706b6ae-5d13-44c9-909f-ab389fae0f61)

Then, select the 'Keymap,' which refers to the keyboard language you are using. You can choose 'American English' or select another option that suits your needs.

![image](https://github.com/user-attachments/assets/2419ec3a-bf59-453a-866c-353d63ef1e98)

After that, it will start loading. A screen will appear where you can change the hostname, but you can also keep it as 'Debian.' Then, click 'Continue. The hostname is a single word that identifies your system on the network. If you're unsure what your hostname should be, consult your network administrator. If you're setting up your own home network, you can choose any name you like.

![image](https://github.com/user-attachments/assets/94be0fd7-63c6-484f-8c87-a2d781fc6d8f)

You need to set a password for 'root,' the system administrator account. Choose a strong password that’s hard to guess—avoid dictionary words or personal associations. A good password includes a mix of letters, numbers, and punctuation, and should be changed regularly.

Leaving the password empty disables the root account, allowing the initial user to gain root access via 'sudo.' Note that you won't see the password as you type it.

![image](https://github.com/user-attachments/assets/b8a58748-38fa-4066-9218-f74c87dab435)

You will be prompted to enter the password again for confirmation.

![image](https://github.com/user-attachments/assets/3596e693-aa39-42b2-b118-5a85701160df)

A user account will be created for non-administrative activities instead of using the root account. Please enter the real name for this user. This name will be used as the default origin for emails sent by this user and in programs that display the user's real name. Your full name is a reasonable choice.

![image](https://github.com/user-attachments/assets/573587f5-259c-452f-927d-46e51198471a)

In this section, enter a password for the user account. This password is different from the root password, and you will be prompted to enter it again for confirmation.

![image](https://github.com/user-attachments/assets/68a17999-41e4-4996-b2d6-76f264df41c0)

next, select your country or city.

![image](https://github.com/user-attachments/assets/7e0cf34d-da3e-46f9-b64a-4ebaaf201551)

The installer can guide you through partitioning a disk using standard schemes, or you can do it manually if you prefer. With guided partitioning, you will have a chance later to review and customize the results.

If you choose guided partitioning for the entire disk, you will be asked to select which disk to use.

![image](https://github.com/user-attachments/assets/4c210c96-88b3-4f99-a6f3-de67df7ab9ed)

And then next.

![image](https://github.com/user-attachments/assets/22069494-34e4-48ce-a40a-bb9d7361e16e)

Next, choose the option that suits your needs. If you're a beginner, select the recommended option.

![image](https://github.com/user-attachments/assets/a7c2218c-d1f0-4dd1-9160-f87bc634d7d6)

Select 'Yes' for this option.

![image](https://github.com/user-attachments/assets/b07db4bb-dd57-4e37-bb88-954860b783d9)

This section is for if you need data from another Debian DVD. Since we don’t need it, select 'No.' If you do require data from another source, you can select 'Yes' to scan for it.

![image](https://github.com/user-attachments/assets/3adb81d3-ed50-4c5c-80aa-2497bb379554)

A network mirror can supplement the software included on the CD-ROM and may provide newer versions of software.

Even though the DVD contains a wide selection of packages, some may be missing. If you have a good Internet connection, using a mirror is recommended, especially if you plan to install a graphical desktop environment. it's up to you to choose

![image](https://github.com/user-attachments/assets/f47f7d94-bc58-4b86-af6a-87982db8bb37)

For this option, you can uncheck it by pressing the space bar. Select according to your needs, then click 'Continue.

![image](https://github.com/user-attachments/assets/7afdef61-bfa4-45e1-a009-0e8cc0bae643)

Installing the GRUB boot loader is important because it allows your computer to recognize and manage different operating systems. GRUB (Grand Unified Bootloader) is responsible for loading your operating system during startup. By installing it to the master boot record, you ensure that your system can boot into Debian smoothly.

If you plan to use multiple operating systems, GRUB provides a menu at startup, letting you choose which one to boot. Even if Debian is currently the only OS, having GRUB installed prepares your system for future installations or configurations.

![image](https://github.com/user-attachments/assets/db0a039f-86c8-405c-907d-12207c694d91)

Choose between /dev/sda or select 'Manual' to specify where to place the boot loader. This is where you'll determine the location for the boot loader installation.

![image](https://github.com/user-attachments/assets/f115b459-09be-4f10-a88c-223f5c43cb17)

And you’re finished! Congratulations! You can now configure anything on your Debian system. Thank you for reading the tutorial. Stay tuned, as I will upload more about Debian configuration for beginners!
