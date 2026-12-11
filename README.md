<p align="center">
<img src="https://i.imgur.com/Clzj7Xs.png" alt="osTicket logo"/>
</p>

<h1>osTicket - Prerequisites and Installation</h1>
This tutorial outlines the prerequisites and installation of the open-source help desk ticketing system osTicket.<br />

<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Internet Information Services (IIS)

<h2>Operating Systems Used </h2>

- Windows 10 (21H2)

<h2>List of Prerequisites</h2>

- Azure Virtual Machine (Windows 10, 4 vCPUs)
- IIS with CGI enabled
- PHP Manager for IIS and the IIS URL Rewrite Module
- PHP 7.3.8 and the Visual C++ Redistributable (x86)
- MySQL 5.5.62
- HeidiSQL (to create the osTicket database)
- osTicket v1.15.8

<h2>Installation Steps</h2>

<h3>1. Create the virtual machine and connect with Remote Desktop</h3>
<p>
<img src="https://i.imgur.com/DJmEXEB.png" height="80%" width="80%" alt="Azure virtual machine"/>
</p>
<!-- SCREENSHOT TO ADD: the osticket-vm overview page in the Azure Portal -->
<p>
I created a Windows 10 virtual machine in Azure named <code>osticket-vm</code> with 4 vCPUs, then logged into it with Remote Desktop. Inside the VM, I downloaded the osTicket installation files and unzipped them to the desktop.
</p>
<br />

<h3>2. Enable IIS with CGI</h3>
<p>
<img src="https://i.imgur.com/DJmEXEB.png" height="80%" width="80%" alt="Enabling IIS with CGI"/>
</p>
<!-- SCREENSHOT TO ADD: Windows Features window with World Wide Web Services > Application Development Features > CGI checked -->
<p>
osTicket is a web application, so the VM needs a web server. I turned on Internet Information Services (IIS) in Windows Features and checked <b>CGI</b> under World Wide Web Services → Application Development Features, which lets IIS run PHP.
</p>
<br />

<h3>3. Install PHP, its IIS tools and MySQL</h3>
<p>
<img src="https://i.imgur.com/DJmEXEB.png" height="80%" width="80%" alt="Installing PHP and MySQL"/>
</p>
<!-- SCREENSHOT TO ADD: the C:\PHP folder, or the MySQL configuration wizard -->
<p>
From the installation files I installed PHP Manager for IIS and the URL Rewrite Module, created the folder <code>C:\PHP</code> and unzipped PHP 7.3.8 into it, then installed the Visual C++ Redistributable. Next I installed MySQL 5.5.62 with a typical setup and the standard configuration. MySQL is the database that stores all of osTicket's tickets and settings.
</p>
<br />

<h3>4. Register PHP in IIS</h3>
<p>
<img src="https://i.imgur.com/DJmEXEB.png" height="80%" width="80%" alt="Registering PHP in IIS"/>
</p>
<!-- SCREENSHOT TO ADD: PHP Manager in IIS showing C:\PHP\php-cgi.exe registered -->
<p>
I opened IIS as an administrator and used PHP Manager to register PHP by pointing it to <code>C:\PHP\php-cgi.exe</code>, then stopped and started the server so the change took effect.
</p>
<br />

<h3>5. Install osTicket and enable the required extensions</h3>
<p>
<img src="https://i.imgur.com/DJmEXEB.png" height="80%" width="80%" alt="osTicket installer and PHP extensions"/>
</p>
<!-- SCREENSHOT TO ADD: the osTicket installer page in the browser showing the extensions -->
<p>
I unzipped osTicket v1.15.8, copied its <code>upload</code> folder into <code>C:\inetpub\wwwroot</code> and renamed it to <code>osTicket</code> (exactly, with no spaces). After restarting IIS, I browsed to the site, which showed that some PHP extensions were missing. In PHP Manager I enabled <code>php_imap.dll</code>, <code>php_intl.dll</code> and <code>php_opcache.dll</code>, then refreshed the page to confirm the change.
</p>
<br />

<h3>6. Prepare the configuration file</h3>
<p>
<img src="https://i.imgur.com/DJmEXEB.png" height="80%" width="80%" alt="ost-config.php permissions"/>
</p>
<!-- SCREENSHOT TO ADD: the Security/Permissions window for ost-config.php -->
<p>
I renamed <code>ost-sampleconfig.php</code> to <code>ost-config.php</code> in the <code>include</code> folder. During installation osTicket needs to write to this file, so I temporarily disabled inheritance and gave Everyone full control of it.
</p>
<br />

<h3>7. Create the database and finish the installer</h3>
<p>
<img src="https://i.imgur.com/DJmEXEB.png" height="80%" width="80%" alt="osTicket installed successfully"/>
</p>
<!-- SCREENSHOT TO ADD: the "Congratulations" page after osTicket finished installing -->
<p>
I installed HeidiSQL, connected to MySQL and created a database called <code>osTicket</code>. Back in the browser, I named the help desk, set the default email, entered the database details and clicked <b>Install Now</b>. osTicket installed successfully. The agent login page is at <code>http://localhost/osTicket/scp/login.php</code> and the end-user portal is at <code>http://localhost/osTicket/</code>.
</p>
<br />

<h3>8. Clean up for security</h3>
<p>
<img src="https://i.imgur.com/DJmEXEB.png" height="80%" width="80%" alt="Clean up"/>
</p>
<!-- SCREENSHOT TO ADD: ost-config.php permissions set to Read only -->
<p>
To lock things down, I deleted the <code>C:\inetpub\wwwroot\osTicket\setup</code> folder and set <code>ost-config.php</code> back to <b>Read</b> only, so nobody can rerun the installer or change the configuration.
</p>
<br />
