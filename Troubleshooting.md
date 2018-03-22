## Troubleshooting

### Can't find the New button in Documents list

":heavy_plus_sign: New" button is located at the top left of the page.
If you can't see it, be sure that at least a document category exists and check user rights.  



### Can't upload big files

Edit following values in your php.ini: 
```
memory_limit = 64M
upload_max_filesize = 64M
post_max_size = 64M
file_uploads = On
max_execution_time = 300
```



### Can't find Simple File Manager in installed extensions list

For some 5.1.x releases, you can find it listed as "Documents".



### Can't install Simple File Manager in Joomla! 2.5

Simple File Manager isn't compatible with Joomla! 2.5.



###  I get "SplFileInfo::__construct() expects parameter 1 to be string, array given" error

Disable "Scan uploaded files" in JHackguard global Options.



###  I get "Could not open update site "Simple File Manager Update Site", URL: http://simplefilemanager.eu/releases/update.xml" error

Specified update server refers to an unsupported version. Automatic updates for that version are no longer available.



### Component downloads PDFs instead of showing in browser

Uncheck "Force download" in component options.
If it continue to downlad the document instead of showing it, maybe your browser doen't support this feature. You can try to install a plugin for reading PDFs.



### I get "JFolder::create: Path not in open_basedir paths" error

Comment `open_basedir` directive in php.ini
You can also edit libraries\joomla\filesystem\folder.php commenting the line `$obd = ini_get('open_basedir');` bu in this way you'll have to comment it at any Joomla update.



