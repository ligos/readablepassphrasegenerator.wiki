# Pluggable Dictionary loader

Readable Passphrase Generator now provides a plugin interface to load custom dictionaries. 

Rather than creating your own XML dictionary (which of course you can still do if you want) you create your own dictionary in a database, different XML schema, web service or wherever. 
Then define a class to load that dictionary into the standard in memory format.

# How To

* Reference _ReadablePassphrase.Words.dll_
* Implement _IDictionaryLoader_
    * This accepts a dictionary of string -> string. Ie: it accepts an already parsed connection string.
    * Implement whatever mechanism you want to load your dictionary. You can use the _MaterialisedWords_ provided in the main _ReadablePassphrase.dll_ assembly, or implement your own. Either way, your words must inherit from the abstract Word classes in _ReadablePassphrase.Words.dll_
* Your loader can now be used by the console app via the **--loaderdll**, **--loadertype** and **--loaderargs** arguments.
* Provide more convenient overloads for your loader if you want to directly call your loader (ie: if you're writing your own app which references _ReadablePassphrase.dll_.

## Further Details

See the _ExplicitXmlDictionaryLoader_ in the main _ReadablePassphrase.dll_ assembly as an example of how to implement a loader, 
and how I provide a variety of custom overloads for different scenarios (eg: loading from a file, a URL, an arbitrary stream or an XmlReader (the master overload).

An example of how to reference the generator with a custom loader:

``` c#
    // You could add extra arguments to your loader constructor if you want.
    var loader = new MyCustomLoader();    
    // How you get your dictionary source is, of course, totally up to you.
    var source = GetCustomSource();
    // You can either use the connection string style here.
    // Or your own overload based on the type of GetCustomSource().
    var dict = loader.Load(source);
    // Finally, you need to connect the generator and your newly loaded dictionary.
    var generator = new ReadablePassphraseGenerator();
    generator.SetDictionary(dict);
    // Now you're ready to generate readable passphrases!
    var passphrase = generator.Generate();
```

An example of how to use a custom loader from the console app (all on one line):

```
    PassphraseGenerator.exe 
            --loaderdll custom.dll 
            --loadertype Namespace.MyCustomLoader 
            --loaderargs "foo=somewhere;bar=something;"
```