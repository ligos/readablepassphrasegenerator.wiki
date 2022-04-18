# Why Two Different Dictionary Totals?

![Word Count](img/Dictionary_Totals_TwoTotals.png)

Surely there's only one way to count the number of words in the dictionary!?! Right?

Well, as with all things statistical, its not that simple.

In earlier versions of the Readable Passphrase Generator, it reported the total number of words in the dictionary. 
Or more correctly, the total root words. 
That's the first number. 
This is what you'd find if you counted the number of entries in a real dictionary.

From version 0.12, it also counts the number of unique forms of words as well. 
This is what you'd count if you counted the number of words in a word list (like many password crackers use).

What's the difference? 
The former counts _run_, _running_, _will run_ as one word, because it's all the same root: _run_. 
The latter counts 3, because each are different. 
There are many more unique forms than roots.

Of course, some forms of _run_ are the same: 
the singular and plural future tense forms are the same (_will run_),
while the singular and plural past tense are different (_was running_ vs _were running_). 
Words need to be identical down to the letter to be identical.

And sometimes a word will appear as a verb and as an adjective and perhaps even as a noun too. 
The former will count one for each part of speech, the latter counts one in total because they're all identical.

## Fake Words

From version 1.3.0, a number of fake words are included in the dictionary (taken from [ThisWordDoesNotExist.com](https://www.thisworddoesnotexist.com)).
You can exclude these fake words when building a passphrase using the configuration screen in the KeePass plugin, or the `--noFake` option with the console app.
As the fake words are excluded, this reduces the size of the dictionary and the number of possible combinations.

![image](https://user-images.githubusercontent.com/3079652/163799869-65fe450e-1552-4c35-92f1-371066258670.png)

![image](https://user-images.githubusercontent.com/3079652/163799826-f8b71404-54b9-4e69-9d24-6dc1f8e083cf.png)