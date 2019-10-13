# Generate Readable Passphrases By Default in KeePass

By default, the Readable Passphrase Generator is an opt-in plugin. That is, you need to explicitly select it when generating a password in KeePass.

To generate readable passphrases by default in KeePass, you should overwrite the _Automatically generated passwords for new entries_ profile.

* In KeePass, Generate a new Password (Tools menu -> Generate Password)
* Select _Generate Using Custom Algorithm_, and select the Readable Passphrase Generator
    * Optionally, configure any options for your default passphrase.
* Click the *Save Profile* button (see screenshot below, as its easy to miss).
* Select the _(Automatically generated passwords for new entries)_ profile.
* Cancel out of the Generate Password screen.

New entries in KeePass should now use the Readable Passphrase Generator by default.

![Select Default Password Profile](img/Generate_Readable_Passphrases_By_Default_in_KeePass_DefaultPasswordProfile.PNG)

Further details can be found on the main KeePass help site: http://keepass.info/help/base/pwgenerator.html (right at the very bottom)

Thanks to VWFeature for letting me know about this. 
https://readablepassphrase.codeplex.com/workitem/23
