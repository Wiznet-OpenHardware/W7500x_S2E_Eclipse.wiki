# Overview
|category|version|
|:---:|:---:|
|OS|Windows7,10 64bit|
|JAVA JRE|version 8|
|GNU ARM ToolChain|v5.4 2016q2|
|Windows Build Tools|v2.8|
|Eclipse IDE|Eclipse Neon CDT|
|GNU ARM Eclipse Plugin|v3.3.1|
|OpenOCD|v0.10.0|

Proceed in the above order.
<br>

---
<br>

# JAVA JRE
Install JAVA JRE for Eclipse execution.

You only need the JRE to run, but you can install the JDK because the JDK contains the JRE.

### Download & Install
[Oracle JAVA JRE 8 Download](http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html)

Download file from the above URL and install it.

### Add environment variables
Add the following to the system variable of the environment variable:
- Variable name : JAVA_HOME
- Variable value : Path where Java is installed
> ex) C:\Program Files\Java\jre1.7.0_55

![](http://postfiles16.naver.net/MjAxNzA1MTVfMTAx/MDAxNDk0ODM3MDkyNTk0.zysb8QrkFbVIlezUcNAzcjbqeIx8hoYsHmiEOBh_P8Ug.XyRTxt25uE6z80ZMi7tyyPGV1ogb8OcI0mBmx88TGg0g.PNG.opusk/addjava.png?type=w773)

Next, add the name of the variable you added to the Path variable in the system variable.
- Variable value : %JAVA_HOME%\bin;
> (It is only adding the variable value to the Path variable that already exists)

![](http://postfiles7.naver.net/MjAxNzA1MTVfMTM1/MDAxNDk0ODM3Mzc5NTU4._uDGWY-nR2CZHWWfMAoFrpn_r0GUcm3Lx-E-bui5Sj8g.BZPBQU-OcLeB6RbHHBf5-xv2vVypFTISRUr8Hqr77rkg.PNG.opusk/addjava2.png?type=w773)
---
<br>

# GNU ARM ToolChain
Required to compile ARM architecture.

### Downlaod & Install
[GNU ARM ToolChain 5.4 2016q2 Download](https://launchpad.net/gcc-arm-embedded/5.0/5-2016-q2-update)

Download the file from the above URL and install or unzip it.

### Add environment variables (Optional)
- Variable value : (Installation directory)\bin; 
> ex) D:\Workspace\gcc-arm-none-eabi-5_4-2016q2\bin;

If you are wondering how to add Paths to your Eclipse project without adding them as system variables, please see [here](http://gnuarmeclipse.github.io/toolchain/path/).

 - [more details](http://gnuarmeclipse.github.io/toolchain/install/)
---
<br>

# Windows Build Tools
Use make when compiling and building. 

Therefore, you need to install related files. 

These files are called Windows Build Tools.

### Downlaod & Install
[Windows Build Tools v2.8 download](https://github.com/gnuarmeclipse/windows-build-tools/releases/tag/v2.8)

Download the file from the above URL and install or unzip it.

### Copy files
Copy the files needed for build to the previously installed ARM ToolChain folder as shown below.
- Copy folder files in (Windows Build Tools's path)/bin to (GNU ARM ToolChain's path)/bin

![](http://postfiles5.naver.net/MjAxNzA0MTdfMTY4/MDAxNDkyNDAxNzY2NjMw.0BOgQnc0K5rcI_WhQb_h4_jNEaJlLY9OVg299wkGMw8g.iiHvYBoFGlNQdmuBG49z8_UzDB-OJU1mz4WhCV9kpcsg.PNG.opusk/Install_Windows_Build_Tools.png?type=w773)

You can use it separately by specifying the Build tool Path.

But I don't want increase unnecessary paths, so I merged into one.

 - [more details](http://gnuarmeclipse.github.io/windows-build-tools/install/)
---
<br>

# Eclipse CDT
There are various versions of Eclipse. 

Due to embedded characteristic, I mainly develop C, so I install CDT.

### Downlaod & Install
[Eclipse Neon CDT Download](http://www.eclipse.org/downloads/packages/eclipse-ide-cc-developers/neon3rc3)
Download the file from the above URL and install or unzip it.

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