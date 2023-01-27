# What you will need to run MuehleOnline on your local machine

## What will we need

You will need following Tools:

- [php](https://www.php.net/) 8.0 or higher
- [Composer](https://getcomposer.org/) 2.4 or higher
- [node.js](https://nodejs.org/en/) 18.12 or higher


## Install the Frontend


## Install the Backend

### Install php on Windows

First you are going to download the php zip file from [the official php page](https://windows.php.net/download). We recommend downloading the **thread save** version. After unpacking und saving the files to fitting directory, you should register php to the **Windows environment variables** in the path variable. To see if you successfully installed php you can run the **php get version command**:
```
php -v
```
If this command return a php version, you installation was successful. For more details please checkout [this GeeksForGeeks dokumentation](https://www.geeksforgeeks.org/how-to-install-php-in-windows-10/).


### Install Composer on Windows

First you can download the **Composer installation wizard** from [the official composer page](https://getcomposer.org/download/). Now you can just click through the installer until a selection for php versions comes up, there you should chose your newly installed php version.
After you are done clicking through the rest of the installer, you can check if your installation was successful by running this command in a newly opened console.
```
composer
```
If a composer version and some details how to use, show up, your installation was successful. For more details please checkout [this GeeksForGeeks dokumentation](https://www.geeksforgeeks.org/how-to-install-php-composer-on-windows/).