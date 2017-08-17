# Hello World ARM Cortex-M C/C++ Project
From the Eclipse CDT IDE menu
When you move to **[File] - [New] - [C Project]**, the following screen appears.

![](http://postfiles5.naver.net/MjAxNzA1MThfMTQ0/MDAxNDk1MDc3MjUyNTY5.WiH-ijesdhXrBLWJPdVChxr6uwfgXuRa7Yq6XjB3JsEg.-FxYHJTikq_jVwkf6FJYsgZaayyGErC-2agjqYzvq08g.PNG.opusk/01.png?type=w773)

Select **Hello World ARM Cortex-M C/C++ Project** as shown above.

Select **Cross ARM GCC** as Toolchains. 

Enter the project name and click the **[Next>]** button.

---
<br>

# Target processor settings
In the above screen, make settings for the target processor after the next. 

Since the W7500 uses the Cortex-M0 architecture, it chooses Cortex-M0. 

The basic guide to other settings follows the screen below.

![](http://postfiles13.naver.net/MjAxNzA1MTdfMjM0/MDAxNDk0OTkwOTcwMDA4.wQ7FdFZc4PD9fR8PAHGb83OrhR27SgLLaeK52hCypb0g.hZzoTZgaM_vBq2MDOalNEsiqoD7Z6eLZz6JN60_R0VYg.PNG.opusk/02.png?type=w773)

Then click **[Next>]**.

---
<br>

# Define the project folders
Define the folders in the project. 

You can change it according to the user, but for convenience, change only the necessary part from the default value. 

Change the **Vendor CMSIS name to W7500x** as shown in the screen below.

![](http://postfiles8.naver.net/MjAxNzA1MTdfMTkw/MDAxNDk0OTkwOTY5OTk1.Be6lhJlXdP2ekJA11x5dIxalrhjMRsvOP70DxyFDbr8g.mWlkv00pdrzHh0ROijVAOex7R6nSaM8k3DEJDaS2tPIg.PNG.opusk/03.png?type=w773)

Then click **[Next>]**.

---
<br>

# Configuration
Proceed with the basic settings for the project. 

Debug, Release, and **[Advanced settings ... ]** Button to make detailed settings before project creation.

![](http://postfiles9.naver.net/MjAxNzA1MTdfMTE3/MDAxNDk0OTkwOTcwMDAy.ncjLWD001yMPETAj9QHmpsF2D3PqsVVoM6ZvKRTAz5Yg.FENmpTkOczRwszQDeanZZSyR7kmqZfK6PP_3BS6IfMMg.PNG.opusk/04.png?type=w773)

You can modify it later, so just click **Next>]**. 

If you have registered the path of GNU ARM Toolchain in System path, you can skip the following and complete by pressing **[Finish]** button. 

If not, click **[Browse ... ]** Button to specify the Path.

![](http://postfiles13.naver.net/MjAxNzA1MTdfMjQ3/MDAxNDk0OTkwOTY5OTg4.hJs5sSw7FeZB1kjIE-u44ExusGFU2_4hbVKNnmz-Yccg.7exwOesR7t_83B6mZOClWedTTCTi_eT_ZfP1swKTFH0g.PNG.opusk/05.png?type=w773)

Click the **[Finish]** button. 

Then you can see that the project is created as below.

![](http://postfiles12.naver.net/MjAxNzA1MTdfMTg0/MDAxNDk0OTkwOTcwMDQ2.gWWkSxaq5adYsyIiGNA5ZaIFcvm22Qn0Sle4FEEb1EMg.srZiuWFqetidSKwDkJpx4rLjuB8at6VKSsN5dMQTsR8g.PNG.opusk/06.png?type=w773)

---
<br>

# Download W7500x Library
Now that you have a complete development environment, you just need a library. 

Since the library is managed by GitHub, you can download it to the desired directory through the Git command or download it as a compressed file from the web.
```
$ mkdir ~/Lib
$ cd ~/Lib
$ git clone https://github.com/Wiznet/W7500.git
```
The repository maintains libraries for various development environments. 

If you want to use this library as it is, please refer to the following URL and proceed with the rest.

[How to make a new eclipse project for W7500 on ubuntu](https://javakys.wordpress.com/2016/05/25/w7500-how-to-make-a-new-eclipse-project-for-w7500-on-ubuntu/)
	
If you want to simply copy/paste, please download **[W7500_Eclipse_without_ioLib]** or **[W7500_Eclipse_with_ioLib]** from [other repository](https://github.com/OpusK/W7500x).

The only difference is whether ioLibrary is included.
	
There are **[src]** folder and **[system]** folder inside the above folders. 

This structure is the same as the folder structure of the project we created. 

So just copy it into the project folder as shown below. 

In this case, all duplicate files should be replaced.

![](http://postfiles5.naver.net/MjAxNzA1MTdfNTYg/MDAxNDk0OTkwOTcwMDg3.YziOfjzThqEMbWmptKvEmRTJfx8TI-6kvZRfgYGmltYg.sFDrN2YB3k6otwfOf-ZGI2V4m6ztHHi_LkarYUQfpOMg.PNG.opusk/08.png?type=w773)

---
<br>

# Project Advanced Setting
When you select a project in Eclipse and type **[Alt + Enter]**, the Properties window for that project pops up.

Here you can set the details. 

**If you were using the library as it is**, you would have specified one library path through [the URL](https://javakys.wordpress.com/2016/05/25/w7500-how-to-make-a-new-eclipse-project-for-w7500-on-ubuntu/) given above. 

Otherwise, **if you copied/pasted the folder like this instruction**, just add path of ioLibrary.

### Add ioLibrary path (Optional)
Please refer to the following only if you download and copy **[W7500_Eclipse_with_ioLib]**. 

If not, please proceed to the next section.

1. Go to **[Properties] - [C/C ++ Build] - [Settings]** of the project

2. On the **[Tool Settings]** tab, click **[Cross ARM GNU C Compiler] - [Incldues]**

3. In **[Include paths]**, select **[Add...]** Button to add each ioLibrary path

- ioLibrary/Ethernet
- ioLibrary/MDIO
- ioLibrary/Internet/DHCP
- ioLibrary/Internet/DNS
- ioLibrary/Internet/httpServer
- ioLibrary/Application/loopback

![](http://postfiles7.naver.net/MjAxNzA1MTdfMTEy/MDAxNDk0OTkwOTcwMjM1.PFyA4ASavNUfeAU0xK4z5NhXKF8uy05dMuZzs0OUCv4g.MZTlDVv9QIaMI_EeN99SyB4hv1_2rBwtEeFUDdK2QSYg.PNG.opusk/12.png?type=w773)

### Change output file format (Optional)
When you build, a Bin or Hex file is created. 

The default is Hex, which you can change in the following locations:

1. Go to **[Properties] - [C/C ++ Build] - [Settings]** of the project

2. Click *[Cross ARM GNU Create Flash Image]** on the **[Tool Settings]** tab.

3. Select the desired format in Output file format (-O)

![](http://postfiles5.naver.net/MjAxNzA1MTdfMTg5/MDAxNDk0OTkwOTcwMTUw.Sm-HTjv2ANthXLKjc7STFfhDvSU0IGeLhijChlFGKdEg.G6mzC1SX3KQJo94HmyTyaijUN3IVNG4Dh8J5jffiD1Yg.PNG.opusk/8_2.png?type=w773)

### Object copy option (Optional)
We have chosen to be a binary in the above, but we have some additional files to create. 

At this time, options can be added by the following method.

1. Go to **[Properties] - [C / C ++ Build] - [Settings]** of the project

2. On the **[Build Steps]** tab, in **[Post-build steps]**, add an option to the **[Command]**

Below is an example of options for Hex and srec files.

> arm-none-eabi-objcopy -O ihex "${BuildArtifactFileBaseName}.elf" "${BuildArtifactFileBaseName}.hex";arm-none-eabi-objcopy -O srec "${BuildArtifactFileBaseName}.elf" "${BuildArtifactFileBaseName}.srec"

![](http://postfiles13.naver.net/MjAxNzA1MTdfMTU0/MDAxNDk0OTkwOTcwMTA3.8OndTNAJIqiD6Uc3pucA-zllehiQ2nKZKjRI93gi0HEg.LkoCxhzJCaFO4z5kKYYHZWFgvC5Em5wXHedxFFWN3YYg.PNG.opusk/8_1.png?type=w773)

### Unnecessary file cleanup
Because we created it as a specific project called HelloWorld, we have created another file along with main.c

Removes conflicting files from these files. 

If you just build it, you will get the following error:

![](http://postfiles15.naver.net/MjAxNzA1MTdfMTY3/MDAxNDk0OTkwOTcwMTQ3.LqJ6ZXZ4Y-iRquU3x8zvki80KsEJHEvxmhkIbUikxo8g.8Vo7bawNrMdtusl9nn-c8oI6vNUJJVB1YmOPCGV54cog.PNG.opusk/09.png?type=w773)

Therefore, it treats as follows.

- Delete src/Timer.c
- Delete include/Timer.h
- Other files are optional

Then, if you build after clean, you can see that it is normally built.

---
<br>

# Trouble Shooting

### NewLib printf issue
You have done all of the other setups well, but you might get the following message:

![](http://postfiles4.naver.net/MjAxNzA1MTdfNzgg/MDAxNDk0OTkwOTcwMTU4.SXxHBTJ0IziJtdzLKD3BFdHK8PBRN-pBBc3aBQJJQ5gg.j7X7Jlb3rd50cO5w1jeS1YCQnWR9vz0ldKSSrRNHiUEg.PNG.opusk/10.png?type=w773)

This is a [printf usage issue in NewLib](https://sites.google.com/site/stm32discovery/open-source-development-with-the-stm32-discovery/getting-newlib-to-work-with-stm32-and-code-sourcery-lite-eabi).

The solution for this is shown below.

1. Go to **[Properties] - [C/C++ Build] - [Settings]** of the project

2. Click **[Tool Settings] - [Cross ARM GNU C++ Linker] - [Miscellaneous]**

3. Add the following command to **[Other linker flags]**.

> -specs nosys.specs

[More details… Soultion #1](https://answers.launchpad.net/gcc-arm-embedded/+question/264785)

[More details… Soultion #2](https://answers.launchpad.net/gcc-arm-embedded/+question/250415)

---
<br>

# More details
[Default Library Git Repository](https://github.com/Wiznet/W7500)

[WIZnet Wiki Page](http://wizwiki.net/)