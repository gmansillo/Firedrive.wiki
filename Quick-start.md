This short guide wil show you how to **setup a download center** after installing Simple.

## Categories
Categories can give you more options for structuring your documents. When you install Simple, it comes with no default category so you need to create a new one. 

To add a new category go to 

>**Components** -> **Documents** -> **Categories**

and then click on the green **New** button in the toolbar. Categories don't have a lot of properties. If you plan to have many categories, you can write a brief description of each one of them in order to avoid mistakes when you add documents to them. However, adding description is not mandatory, so you can simply add a **Title** for your category and press the green **Save** button.

NB. You can use the same interface for editing, managing and deleting categories

## Documents
Once you created at least one category, you can start uploading documents. Documents are items you want to share with your users: they can be pdfs, text files, images, zips or any physical file type.

To upload documents move to:

> **Components** -> **Documents** -> **Documents**

and click on the green "**New**" button in the toolbar. Enter **required params** and **select a document** to upload (nb.: you'll get an alert if selected file exceeds maximum file size supported by **your server**). Finally, click on the green "**Save**" button in order to confirm your settings. Saving will take some time depending on uploaded file size. 

NB. SimpleFileManager doesn't put a limit to upload file size but your provider does. Take a look at [this page](http://stackoverflow.com/questions/2184513/php-change-the-maximum-upload-file-size) to learn more.

## Frontend view
Now that you have uploaded your documents it's time to show them to the world. To make your download center reachable from the frontend, you have to add a Simple menu item in your main menu. A menu item is the most suitable way to reach Simple File Manager sections from the frontend of your site.

To add a new Menu Item open the **Menu manager** and then select a menu from the "Menus" drop-down. From the Menu Manager, click the Edit Menu Item(s) icon for the desired Menu.

    In the Menu Item Manager, click the New toolbar button to open the Menu Item: New screen.
    Select the appropriate menu item type referred to Simple File Manager (category view, etc...). For example to insert a list of documents belonging to a single category, select Simple File Manager > Category.
    Complete the Menu Item Details section as required. The common parameters and Menu Item Details are documented here
    A the end, press the Save and close button

:construction_worker_woman: I'm currently working on this part of the documentation so it could result incomplete. Sorry for the inconvenience
