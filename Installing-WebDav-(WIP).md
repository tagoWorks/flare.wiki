# **How to Install and Setup WebDAV on Ubuntu for Data Sharing Website**
View the YouTube video used [here](https://www.youtube.com/watch?v=BqK_2dNxwbk)

> WebDAV (Web Distributed Authoring and Versioning) is an extension of the HTTP protocol that allows users to collaborate and manage files on a remote server. In this guide, you will learn how to install and set up WebDAV on an Ubuntu operating system to create a data sharing website in order to use AKoD, instead of using GitHub and Netlify.

## Update and Upgrade Ubuntu
1. Open the terminal.
2. Update the package list and upgrade the installed packages:
   ```shell
   sudo apt update && sudo apt upgrade
   ```

## Install Apache Web Server
1. Install Apache using the following command:
   ```shell
   Install Apache using the following command:
   ```
2. Verify that Apache is installed by opening a web browser and entering your server's IP address. If you see the Apache default page, Apache is successfully installed.

## Install WebDAV
1. Enable the dav and dav_fs modules for Apache:
   ```shell
   sudo a2enmod dav
   sudo a2enmod dav_fs
   ```
2. Restart Apache to apply the changes:
   ```shell
   sudo systemctl restart apache2
   ```