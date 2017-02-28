The structure of a Dictionary XML file is:

~~~~xml
	<fig:dictionary language=" your language code " >

		<entry key=" a key ">  a translation  </entry>
		<entry key=" a key ">  a translation  </entry>
			...

	</fig:dictionary>
~~~~

All the Dictionary files are organized in the following folder structure:

~~~~
  lang
    |- languageCode
    |    |- file.xml
    |    |- file.xml
    |    |- file.xml
    |- languageCode
    |    |- ...
    |- languageCode
    |    |- ...
~~~~

where _lang_ is the folder that you specify in the [[View]]'s _setTranslationPath_ method, and the various _languageCode_ sub-folders are the values you give to _setLanguage_ method before rendering the View.


The entries of a dictionary can contain any HTML parts:

~~~~html
	<entry key="MINIMUM_CHARACTERS_EXPECTED">
		Please enter at least <b>{minChars} characters</b>.
	</entry>
~~~~


Additionally, a [[fig:trans]] tag can contain direct contents, for two purposes:
- avoid to create an explicit dictionary file for your default language,
- provide default value for a key not found.

Example:
~~~~xml
	<fig:trans dict="Errors" key="MINIMUM_CHARS_EXPECTED" source="en" minChars=" 20 " >
		Please enter at least <b>{minChars}</b> characters.
	</fig:trans>
~~~~

This example shows the optional **source** attribute, which tells what the language of your direct content is.
This way, if this language is the same as that of the [[View]] (which your controller specifies before rendering the view), the engine will not try to look up the key. Rather, it will immediately use the specified content.
