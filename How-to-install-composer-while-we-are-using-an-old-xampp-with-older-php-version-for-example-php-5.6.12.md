Welcome to the composer_for_php5.6.12 wiki!

This is for windows user.

The steps is as follows:
1. download the installable composer file from getcompser.org for windows.
2. we need the composer to be working with older xampp (with php version for example php 5.6.12)
   the create a json file with this codes inside:

   {
    "name": ".../...",
    "config": {
        "platform": {
            "php": "5.6.12"
        }
    },
    "require": {
        ...
    }
   }
  save the file as composer.json in the xampp\php folder.

3. run or double click the installer you just downloaded above.
4. put the installation folder in xampp\php\php.exe
5. follow these steps and the latest composer will be working well with older xampp.