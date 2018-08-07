### Can't find the ":heavy_plus_sign: New" button in Documents list

It's located at the top left of the page. If you can't see it, be sure that at least a document category exists and check user creating rights.  


### Can't upload files that are bigger than "x" MB

This issue is due to a misconfiguration of your server. In order to solve it you have to increase following values in your _php.ini_: 
```
memory_limit = 64M
upload_max_filesize = 64M
post_max_size = 64M
max_execution_time = 300
```
It's possibile that you need to restart your webserver for applying new settings.

Further informations [here](https://github.com/gmansillo/simplefilemanager/wiki/Tricks:-increase-the-maximum-upload-file-size).


### Can't upload some kind of files

Joomla! checks uploaded file extensions and also some compressed package contents in order to avoid security issues. This is a Joomla! safety policy and can't be bypassed. Some kind of files that can't be uploaded are: executable files (.exe, .bin) php scripts (.php, .ph3) and compressed packages (.zip) containing those files.


### Can't find Simple File Manager in installed extensions list

For some 5.1.x releases, you can find it listed as "Documents".


### Can't install Simple File Manager in Joomla! 2.5 or 1.5

Simple File Manager isn't compatible with Joomla! 2.5 and 1.5! Please, upgrade your Joomla! version.


###  I get "SplFileInfo::__construct() expects parameter 1 to be string, array given" error

Try to disable "Scan uploaded files" in JHackguard global Options.


###  I get "Could not open update site "Simple File Manager Update Site", URL: http://simplefilemanager.eu/releases/update.xml" error

Specified update server refers to an unsupported version. Automatic updates for that version are no longer available.


### Simple File Manager downloads PDFs instead of showing them in browser

Uncheck "Force download" flag in component configuration.
If it continues to downlad the document instead of showing it, it's possible that your browser isn't able to show it or doesn't support this feature. You can try to install a plugin for reading PDFs or change browser.


### I get "JFolder::create: Path not in open_basedir paths" error

Comment the `open_basedir` directive in your php.ini
You can also edit libraries\joomla\filesystem\folder.php commenting the line `$obd = ini_get('open_basedir');` but in this way you'll have to comment it at any Joomla update.