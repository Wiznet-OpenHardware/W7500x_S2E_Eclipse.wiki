# Overview
|category|version|
|:---:|:---:|
|OS|Ubuntu 16.04LTS|
|JAVA JRE|version 8|
|GNU ARM ToolChain|v5.4 2016q2|
|Eclipse IDE|Eclipse Neon CDT|
|GNU ARM Eclipse Plugin|v3.3.1|
|OpenOCD|v0.10.0|

Proceed in the above order.

---
<br>

# JAVA JRE
Install JAVA JRE for Eclipse execution.

You only need the JRE to run, but you can install the JDK because the JDK contains the JRE.

### Download & Install
[OpenJDK 8 Installation Guide](http://openjdk.java.net/install/index.html)

[OracleJDK 8 Installation Guide](https://wiki.ubuntuusers.de/Java/Installation/Oracle_Java/Java_8/)

On Linux, the OpenJDK package is prebuilt by default. 

If you want to use OpenJDK as it is, execute the following command.
```
$ sudo apt-get install openjdk-8-jre
```
If you want to use the Oracle JDK, see the Oracle JDK 8 Installation Guide above.

### Add environment variables
Please refer to the following link for adding environment variables.

[How To Install Java with Apt-Get on Ubuntu 16.04](https://www.digitalocean.com/community/tutorials/how-to-install-java-with-apt-get-on-ubuntu-16-04)

---
<br>

# GNU ARM ToolChain
Required to compile ARM architecture.

### Downlaod & Install
[GNU ARM ToolChain 5.4 2016q2 Download](https://launchpad.net/gcc-arm-embedded/5.0/5-2016-q2-update)

Download the file from the above URL and install or unzip it.
```
$ mkdir ~/tools 
$ cd ~/tools
$ wget https://launchpad.net/gcc-arm-embedded/5.0/5-2016-q2-update/+download/gcc-arm-none-eabi-5_4-2016q2-20160622-linux.tar.bz2 
$ tar -xjvf gcc-arm-none-eabi-5_4-2016q2-20160622-linux.tar.bz2
```

### Add environment variables (Optional)
Adding a Path is optional, but not recommended (in the Official Guide). 

The reason is that when using various versions, it is cumbersome to apply different versions when using System Path.

However, if you prefer, see below. 
> 1. Open .bashrc as an editor 
> 2. Add / Save Path at the bottom 
> 3. bashrc reload (Apply changes)

```
$ gedit ~/.bashrc 
```
Add/Save text below
> export PATH=$PATH:$HOME/tools/gcc-arm-none-eabi-5_4-2016q2/bin

```
$ source ~/.bashrc
```

If you are wondering how to add Paths to your Eclipse project without adding them as system variables, please see [here](http://gnuarmeclipse.github.io/toolchain/path/).

### Check Version
```
$ (installation path)/bin/arm-none-eabi-gcc --version
```
If it does not work right here, please check below.

### Precaution
Obviously the file exists and is executed in the correct location, 
You may get an error saying that the file can not be found, as shown below.
> no such file or directory

If the OS is a 64bit system and the toolchain is a 32bit system, this will happen. 

The solution is simple. 
It is solved by installing the 32bit library for your operating system.
- [Related Issue](http://www.linuxquestions.org/questions/ubuntu-63/command-not-found-but-the-file-file-exists-942367/)
- [Official solution](http://gnuarmeclipse.github.io/toolchain/install/#gnulinux)

For Ubuntu 15.04 or later, install the library with the following command.
```
$ sudo apt-get -y install lib32ncurses5
```

 - [more details](http://gnuarmeclipse.github.io/toolchain/install/#gnulinux)

---
<br>

# Eclipse CDT
There are various versions of Eclipse. 

Due to embedded characteristic, I mainly develop C, so I install CDT.

### Downlaod & Install
[Eclipse Neon CDT Download](http://www.eclipse.org/downloads/packages/eclipse-ide-cc-developers/neon3rc3)

Download the file from the above URL and install or unzip it.
```
$ mkdir ~/Workspace
$ wget http://www.eclipse.org/downloads/download.php?file=/technology/epp/downloads/release/neon/3.RC3/eclipse-cpp-neon-3-RC3-linux-gtk-x86_64.tar.gz
$ tar xjvf eclipse-cpp-neon-3-RC3-linux-gtk-x86_64.tar.gz
```

Run it and see if it works. 
If JAVA is not installed, it can not be executed.

![](http://postfiles6.naver.net/MjAxNzA1MTVfNDkg/MDAxNDk0ODM5MDY4MjE4.nxs6I0fhVl0eEhdkyAaJciN3AD9C_a3825soEyNQnjgg.tAulwQfSujvm76JtE1pVyw6P5PwIaoOJJiIzf8aqAQ4g.PNG.opusk/Eclipse_Neon_starting_Logo.png?type=w773)

---
<br>

# GNU ARM Eclipse Plugin
Eclipse requires a plugin to develop ARM.

[GNU ARM Eclipse Plugin v3.3.1 Download link](https://github.com/gnuarmeclipse/plug-ins/releases/tag/v3.3.1-201702251311)(If you necessary v3.3.1)

### Downlaod & Install
You can download the compressed file or use the repository as shown below.

Click **[Help] - [Install New Software]** on the top menu of Eclipse.

In the pop-up window, click **[Add ... ]** Button.

Enter the following in the **[Add Repository]** popup window.
- Name : GNU ARM Eclipse Plug-ins
- Location : http://gnuarmeclipse.sourceforge.net/updates

![](http://postfiles15.naver.net/MjAxNzA0MTdfMjU0/MDAxNDkyNDAyMDY3NTA0.5ZJ18bwctmmQtBxRKReDNaaqoU_qzuNq-iVw8RzwIugg.4v8pwFw7vO_c0cWitd8iA1gNFCsw3isHBlvsuP2rjJcg.PNG.opusk/Add_GNU_ARM_Eclipse_Plugins.png?type=w773)

> For compressed files, click the **[Archive ... ]** Button. (instead of entering the URL address in the Location)

- Check all below and install

![](http://postfiles2.naver.net/MjAxNzA0MTdfMTYx/MDAxNDkyNDAyMTc1NzQ4.3EyMLHrjEp_r0th4jqOnYffDgSLu5-BnYwXaBw0LhYQg.M_X8voOZXjos8t2Gvksc_618bG5Y9hEmBDlk_ys0Qbkg.PNG.opusk/Install_GNU_ARM_Eclipse_Plugins.png?type=w773) 

When you install it, the warning "unsigned content" appears in the middle of the installation. 

If so, press the **[OK]** button to proceed with the installation.

 - [more details](http://gnuarmeclipse.github.io/plugins/install/)

---
<br>

# Finish
Each of the contents was briefly explained. 

For more information, see the more detail link for each item.