<p align="center">
<img src="https://i.imgur.com/Clzj7Xs.png" alt="osTicket logo"/>
</p>

<h1>A-Z osTicket Installation</h1>
This tutorial outlines the prerequisites and installation of the open-source help desk ticketing system osTicket.<br />


<h2>Video Demonstration</h2>

- ### [YouTube: How To Install osTicket with Prerequisites](https://www.youtube.com)

<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Internet Information Services (IIS)

<h2>Operating Systems Used </h2>

- Windows 10</b> (21H2)

<h2>List of Prerequisites</h2>

- PHP Manager for IIS – Allows you to install, configure, and manage PHP versions and settings within Microsoft IIS.
- Rewrite Module – Enables IIS to modify incoming URLs using rules, commonly for clean URLs and redirects. 
- PHP 7.3.8 – The PHP scripting engine used to run PHP-based web applications.
- VC_redist.x86.exe – Installs Microsoft Visual C++ runtime libraries required by many Windows applications.
- MySQL 5.5.62 – A relational database server used to store and manage application data.
- osTicket-v1.15.8.zip – An open-source help desk and ticketing system for managing customer support requests.
- HeidiSQL – A database management tool for browsing, querying, and administering MySQL and other databases.

  
<h2>Top Level Installation Steps</h2>

- Step 1 - Within the Windows VM, download the osTicket-Installation-Files.zip and unzip it onto your desktop.
- Step 2 - Install / Enable IIS in Windows WITH CGI
- Step 3 - Install PHP Manager for IIS
- Step 4 - Install the Rewrite Module
- Step 5 - Create a folder named: PHP on the C drive. C:\PHP
- Step 6 - Unzip PHP 7.3.8 (php-7.3.8-nts-Win32-VC15-x86.zip) into the “C:\PHP” folder
- Step 7 - Install VC_redist.x86.exe
- Step 8 - Install MySQL 5.5.62
- Step 9 - Open IIS as an Admin and Register PHP from within IIS (PHP Manager -> C:\PHP\php-cgi.exe)
- Step 10 - Reload IIS
- Step 11 - Enable some disabled extensions
- Step 12 - Rename: ost-config.php
- Step 13 - Assign Permissions: ost-config.php
- Step 14 - Continue setting up osTicket in the browser
- Step 15 - Install HeidiSQL
- Step 16 - Continue Setting up osTicket in the browser

<h2>Installation Steps</h2><p>
<img src="https://i.imgur.com/DJmEXEB.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
</p>
<p>
Within the Windows VM, Download and Unzip the osTicket-Installation-Files to the desktop. Install and enable IIS in Windows with CGI.
From the “osTicket-Installation-Files” folder, install PHP Manager for IIS and the Rewrite Module.
</p>
<br />
<p>
<img src="https://i.imgur.com/DJmEXEB.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
</p>
<p>
gkutkuuu
</p>
<br />

<p>
<img src="https://i.imgur.com/DJmEXEB.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
</p>
<p>
Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.
</p>
<br />
