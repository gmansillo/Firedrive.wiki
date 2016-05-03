On certain servers the maximum allowed size for uploading files is very low and some users can get some troubles because of this. Although this limit can't be removed, sometimes it can be set to higher values. Here’s how to do it.  

> Note: SimpleFileManager doesn't limit the upload file size: this behavior only depends on PHP global settings and isn't always editable, depending on hosting plan.

### How to increase the maximum upload file size in Apache 
#### Editing PHP.ini
The best way to increase the file upload size is to make changes to your server’s php.ini file. The php.ini file contains all of your PHP’s configuration details. This file is typically stored in a “conf” or “etc” folder under your web server root. 

> Note: Before you start making changes to your server’s configuration, you should make a backup of this file!  

First, find the “memory_limit” value, and change this to the desired value (in megabytes, e.g.: `memory_limit  = 64M`). Next, find the the “post_max_size” and change this to that same value. Finally, find the “upload_max_filesize” and once again change this to te new value. 

> Note: it is important that we use an “M” to define our file size limit in megabytes, instead of the commonly used MB.

You may also want to find the “max_execution_time” variable and set it to something like 300. This will ensure that your site does not time out when uploading larger files. In the end, your values will look like this:

When you save your modifications, it may take a little while for these changes to take effect. If you are on a dedicated server and are able to, you should try restarting your server. If you’re unclear about how to restart your server, check with your web host. Otherwise, make sure your browser and site’s cache is cleared.

#### Uploading your own PHP.ini

If you are unable to find your php.ini file, or if your web host does not give you access to it, you may be able to upload your own file to override the default settings. To do so, create a new file named PHP.ini and paste in the following code:

```
memory_limit = 64M
upload_max_filesize = 64M
post_max_size = 64M
file_uploads = On
max_execution_time = 300
```

Once again, if you have the ability to restart your server you should, then clear your browser and site’s cache.

#### Using .user.ini
If that method still isn’t working for you, you may have another option. This will only work if you are using a version of PHP > 5. Otherwise, you can skip this section.
Create a new file, and this time call it “.user.ini”. In that file, paste the following code:

```
upload_max_filesize = 64M
post_max_size = 64M
memory_limit = 64M
max_execution_time = 300
```
You can change the value of 64M to match your new desired upload limit. Save this file, and then drag it into the root of your web server. If you have the ability to restart your server, you should do so. The changes may take a bit to take effect.

#### Trying .htaccess
If you’ve tried the php.ini solutions, and none of them worked, there may be a solution that lies in your htaccess file. In general, htaccess is used to configure an Apache server. However, it can also be used to change PHP values, if your PHP version is set up as an Apache module.
Before you edit your htaccess file, make sure you have a backup. Changing this has the ability to cause an Internal Server Error or a blank white screen, which can easily be removed by simply re-uploading your original htaccess file.
To access your file go to the root of your web server, then open up the file labeled “.htaccess” to edit. At the bottom of the file, paste in this code:

```
php_value upload_max_filesize 64M
php_value post_max_size 64M
php_value max_execution_time 300
php_value max_input_time 300
```

Then save this back to your server. Visit your site, and look for any errors. If you run into any problems, upload the backup htaccess file you saved locally.

#### Joomla! Config File
If all else fails, there is one more trick you can try. This will require editing your Joomla! files directly.
The first step is to find your Joomla! configuration.php file. Open it up, and at the very top, insert:

```
@ini_set( 'upload_max_size' , '64M' );
@ini_set( 'post_max_size', '64M');
@ini_set( 'max_execution_time', '300' );
```

This may be able to edit your server’s php.ini file at runtime. Historically, this is the most effective solution. But on some older set-ups or shared servers, this can sometimes be effective. Once again, clear your browser and site cache before checking if your new limit has taken effect.

#### Contacting your Web Host
If none of the above solutions work for you, the next step is to contact your web host. Tell them you want to increase the “memory_limit”, “upload_max_size” and “post_max_size” in your php.ini file. Most hosts will not have a problem doing this. If your hosting service will not let you, or are unresponsive, it may be time to find hosting elsewhere.