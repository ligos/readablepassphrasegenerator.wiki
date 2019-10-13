# KeePass Plugin - Details

The KeePass plugin is usable out of the box. Just select the _readable passphase generator_ as your custom algorithm.

![Generate](img/KeePass_Plugin_Details_KeePass_Generate_Circled.png)

Then generate some phrases on the _Preview_ tab and choose one from KeePass's list.

![Preview](img/KeePass_Plugin_Details_KeePass_Preview_Circled.png)

## Customisation and Advanced Settings

You can access some advanced options to customise your passphrase.

![Options](img/KeePass_Plugin_Details_KeePass_Generate_OptionsCircled.png)

![Custom Options](img/KeePass_Plugin_Details_KeePass_Custom_Options.png)

Most of these options are self-explanatory. Although a few deserve special mention:

* The [Mutators](Complying-with-Complexity-Rules-(Mutators)) section allows you to change letters to upper case and add numbers to your passphrase. Which helps comply with password strength requirements.
* The combinations uses the selected dictionary and phrase strength to count all possible combinations of words. This gives you an idea of how strong your passphrase is. See [Combination Counting](Combination-Counting) for all the detail behind these numbers.
* If you select strength _custom_ you can edit your phrase in detail. See [Custom Phrase Description](Custom-Phrase-Description) for exactly how this works.
* These options are saved in your KeePass config file and will be remembered next time you start.