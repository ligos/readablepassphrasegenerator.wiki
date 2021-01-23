# KeePass Plugin - Step By Step Guide

Note: this assumes you have already downloaded and installed [KeePass Password Safe](http://keepass.info/index.html).

If you are running Linux, please see [Running Under Linux](Running-Under-Linux)

## Step By Step Guide

**1. Download the plugin** from [Releases](../../releases)

![Download](img/KeePass_Plugin_Step_By_Step_Guide_Github.png)

![Download](img/KeePass_Plugin_Step_By_Step_Guide_Download_Page.png)

**2. Save it in your KeePass program folder.**

![Plugin in KeePass Folder](img/KeePass_Plugin_Step_By_Step_Guide_PluginInFolder.png)

OR from KeePass version 2.34, in the **Plugins** folder. Note you do not need to remove the version number from the `.plgx` file.

![Plugin in KeePass Plugin Folder](img/KeePass_Plugin_Step_By_Step_Guide_PluginInPluginFolder.png)

**2a. Linux Only - Install The Entire Mono Framework**

Eg: `apt-get install mono-complete`. See [Running Under Linux](Running-Under-Linux) for more information.

**3. Open KeePass.** (If KeePass crashes because of the plugin, [whinge and complain](../issues) to me)

![Start KeePass - Windows 10](img/KeePass_Plugin_Step_By_Step_Guide_Windows10_StartKeePass.png) ![Start KeePass - Windows 7](img/KeePass_Plugin_Step_By_Step_Guide_Windows7_StartKeePass.png)

**4. Generate a password.**

![Select Generate](img/KeePass_Plugin_Step_By_Step_Guide_KeePass_GenerateMenu.png)

**5. Select _Readable Password Generator_.**

![Select Readable Password Generator](img/KeePass_Plugin_Step_By_Step_Guide_KeePass_Generate_Circled.png)

**6. Generate your passphrase**

![Passphrases](img/KeePass_Plugin_Step_By_Step_Guide_KeePass_Preview.png)


**Where to From Here?**

Love readable passphrases? [Generate Readable Passphrases By Default in KeePass](Generate-Readable-Passphrases-By-Default-in-KeePass)

Want more options? [KeePass Plugin Details](KeePass-Plugin-Details)

Need numbers or capitals in your password? [Complying with Complexity Rules (Mutators)](Complying-with-Complexity-Rules-(Mutators))

Want to verify your downloads are legit? [Signatures and Hashes](Signatures-and-Hashes)
