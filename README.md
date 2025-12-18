<p align="center">
<img src="https://i.imgur.com/Clzj7Xs.png" alt="osTicket logo"/>
</p>

<h1>A-Z osTicket Installation</h1>
This tutorial outlines the prerequisites and installation of the open-source help desk ticketing system osTicket.<br />


<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Internet Information Services (IIS)

<h2>Operating Systems Used </h2>

- Windows 10 Enterprise, version 22H2 - x64 Gen2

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
- Download full [zipfile](https://drive.google.com/file/d/10yEPieDKbR5L9EJPtZ99-4y7JNrexsZf/view?usp=sharing) here

<h2>Installation Steps</h2><p>
<img width="1700" height="1008" alt="oin1" src="https://github.com/user-attachments/assets/a9e1d6a3-6036-4406-b4b7-fd89365a7313" />
</p>
<p>
Within the Windows VM via RDP, use the link to download and unzip the osTicket-Installation-Files to the desktop.
</p>
<br />

<p>
<img width="894" height="908" alt="oin2" src="https://github.com/user-attachments/assets/30885f82-6bcd-4f3e-91c9-5879bb0608d3" />
</p>
<p>
Install and enable IIS in Windows with CGI. Search Windows Features in the Windows Search Bar, select Internet Information Services > World Wide Web Services > Application Development Features > check CGI and click OK.
</p>
<br />

<p>
<img width="750" height="606" alt="oin3" src="https://github.com/user-attachments/assets/35ecc182-88cf-4607-848e-3acac17f2c8d" />
<img width="728" height="574" alt="oin4" src="https://github.com/user-attachments/assets/9e96ac73-f54e-4d55-bdc0-d757b3868890" />
</p>
<p>
From the “osTicket-Installation-Files” folder on the desktop, install PHP Manager for IIS and the Rewrite Module
</p>
<br />

<p>
<img width="1032" height="534" alt="oin5" src="https://github.com/user-attachments/assets/c1a97076-825c-49cd-a5fb-a503199de737" />
<img width="1212" height="1010" alt="oin6" src="https://github.com/user-attachments/assets/8140fa92-a9d0-4e2c-9712-d3903411e456" />
</p>
<p>
On the "C drive," create a folder named PHP, then from the “osTicket-Installation-Files” folder, unzip PHP 7.3.8 (php-7.3.8-nts-Win32-VC15-x86.zip) into the “C:\PHP” folder
</p>
<br />

<p>
<img width="710" height="436" alt="oin7" src="https://github.com/user-attachments/assets/b8d02e96-c1d8-45e3-a15b-faf89d18eff3" />
<img width="740" height="584" alt="oin8" src="https://github.com/user-attachments/assets/8cc827b9-b88e-4674-bceb-6a100d78e11c" />
</p>
<p>
From the “osTicket-Installation-Files” folder, install VC_redist.x86.exe. and MySQL 5.5.62 (mysql-5.5.62-win32.msi). During the MySQL 5.5.62 install, at the appropriate sections choose Typical Setup, Launch Configuration Wizard (after install), Standard Configuration. In the Modify Security Settings section, input Username: root, Password: root
</p>
<br />

<p>
<img width="1144" height="1020" alt="oin9" src="https://github.com/user-attachments/assets/519ce02d-17d6-4334-8325-edff9cfdea0b" />
<img width="1788" height="860" alt="oin10a" src="https://github.com/user-attachments/assets/3ed859de-e65e-4192-9716-cf58c7394887" />
</p>
<p>
Now let's open IIS and register the PHP. In the Windows search bar, search for IIS and open it as an administrator. Click on PHP Manager.
</p>
<br />

<p>
<img width="1784" height="1722" alt="oin10bc" src="https://github.com/user-attachments/assets/1dd292a9-6749-4703-bdb0-6026de862465" />
<img width="1912" height="872" alt="oin10d" src="https://github.com/user-attachments/assets/b766c704-5be6-4af4-9386-e59eaed922b8" />
</p>
<p> 
Register new PHP version > enter C:\PHP\php-cgi.exe), Reload IIS by pressing Stop and Start on the right side.
</p>
<br />

<p>
<<img width="1646" height="690" alt="oin10e" src="https://github.com/user-attachments/assets/5dcac09c-fc7c-47a1-992c-be56c8662fe9" />

</p>
<p>
Now let's install osTicket v1.15.8. From the “osTicket-Installation-Files” folder, unzip “osTicket-v1.15.8.zip”.
</p>
<br />

<p>
<img width="1192" height="804" alt="oin10f" src="https://github.com/user-attachments/assets/f6d9e07d-7526-4048-a77c-69c4034dc107" />
<img width="1186" height="828" alt="oin10gh" src="https://github.com/user-attachments/assets/7794c194-5573-4e10-b7d2-b9ec0903abab" />
</p>
<p>
Copy “Upload” folder into “c:\inetpub\wwwroot”. Within “c:\inetpub\wwwroot”, rename “Upload” to “osTicket”. Reload IIS by pressing Stop and Start on the right side.
</p>
<br />

<p>
<<img width="1928" height="1975" alt="oin11ab" src="https://github.com/user-attachments/assets/d2e9f220-b31b-4b55-a7b0-fa8e2c26d2ac" />
</p>
<p>
Now we need to enable some extensions that are not enabled. Go back to IIS, sites -> Default Web Site > select PHP Manager > Under PHP Extensions select "Enable or disable an extension". Find and 
Enable: php_imap.dll > php_intl.dll > php_opcache.dll
</p>
<br />

<p>
<img width="1676" height="958" alt="oin12a" src="https://github.com/user-attachments/assets/e0c70306-a3b7-48f3-9a47-1da27aef7ec8" />
<<img width="1874" height="850" alt="oin13" src="https://github.com/user-attachments/assets/0c2db344-9124-4039-b3d3-6487734f1651" />
</p>
<p>
Now we need to rename ost-sampleconfig.php and change the permissions. In C:\inetpub\wwwroot\osTicket\include, change the file ost-sampleconfig.php to ost-config.php exactly. Now, right-click on the file and select permissions > the "Security tab" > Advanced > Disable inheritance -> Remove All > Add > input: Everyone > Apply > OK
</p>
<br />

<p>
<img width="1110" height="1424" alt="oin14" src="https://github.com/user-attachments/assets/d3a2e86c-95bc-4ac8-9841-e83daa7c39e9" />
</p>
<p>
Now we finish setting up osTicket in the browser. In IIS, go to sites -> Default -> osTicket > On the right, click “Browse *:80”. Now fill in the blank fields with the desired information (The Default email receives email from customers). Then, click "Install Now" at the bottom.
</p>
<br />

<p>
<<img width="890" height="684" alt="oin15" src="https://github.com/user-attachments/assets/317e8141-4a16-45b6-97f6-c46eadf551ad" />
<img width="1038" height="724" alt="oin16a" src="https://github.com/user-attachments/assets/7d28fea0-6d8f-424b-a5d9-d3e34b12905d" /> 
</p>
<p>
Time to install HeidiSQL. From the “osTicket-Installation-Files” folder, install HeidiSQL. Click "New" to create a new session.
</p>
<br />

<p>
<img width="1022" height="730" alt="oin16b" src="https://github.com/user-attachments/assets/0965e9e7-7cb6-413d-bf3f-3cb42a71ea56" />
<img width="1447" height="882" alt="oin17" src="https://github.com/user-attachments/assets/6ba7b670-bf69-4962-aeef-a01da90c7ece" />
</p>
<p>
In the Password field, enter: root and then click Open to connect. Now, let's create our database. Right-click in Unnamed > Create New > Database. Enter "osTicket" exactly, then OK
</p>
<br />

<p>
<img width="2785" height="1200" alt="oin18" src="https://github.com/user-attachments/assets/b4e42818-96fc-4cf0-be5c-0bb323cd235c" />
</p>
<p>
We are now able to submit and manage tickets. Admin Helpdesk URL: http://localhost/osTicket/scp/login.php, End Users osTicket URL: http://localhost/osTicket/
</p>
<br />


