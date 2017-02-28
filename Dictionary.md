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
