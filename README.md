<p align="center">
<img src="https://i.imgur.com/Clzj7Xs.png" alt="osTicket logo"/>
</p>

<h1>osTicket - Prerequisites and Installation</h1>
This tutorial walks through setting up the open-source help desk ticketing system osTicket from scratch: creating a Windows virtual machine in Azure, installing a web server (IIS), PHP and MySQL, and running the osTicket installer.<br />

<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Internet Information Services (IIS)
- PHP, MySQL and HeidiSQL

<h2>Operating Systems Used </h2>

- Windows 11 Pro

<h2>List of Prerequisites</h2>

- An Azure account with an active subscription
- Azure Virtual Machine (Windows 11 Pro, Standard D2s v3)
- IIS with CGI enabled
- PHP Manager for IIS and the IIS URL Rewrite Module
- PHP 7.3.8 (Non Thread Safe, x86) and the Visual C++ Redistributable (x86)
- MySQL 5.5.62
- HeidiSQL (to create the osTicket database)
- osTicket v1.15.8

<h2>Installation Files</h2>

All files are downloaded **inside the VM** (Step 4). Official download pages:

| File | Where to get it |
|---|---|
| PHP Manager for IIS | [github.com/phpmanager/phpmanager/releases](https://github.com/phpmanager/phpmanager/releases) |
| IIS URL Rewrite Module | [iis.net/downloads/microsoft/url-rewrite](https://www.iis.net/downloads/microsoft/url-rewrite) |
| PHP 7.3.8 (NTS, x86 zip) | [windows.php.net/downloads/releases/archives](https://windows.php.net/downloads/releases/archives/) |
| Visual C++ Redistributable (x86) | [learn.microsoft.com Visual C++ downloads](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist) |
| MySQL 5.5.62 | [downloads.mysql.com/archives/installer](https://downloads.mysql.com/archives/installer/) |
| HeidiSQL | [heidisql.com/download.php](https://www.heidisql.com/download.php) |
| osTicket v1.15.8 | [github.com/osTicket/osTicket/releases/tag/v1.15.8](https://github.com/osTicket/osTicket/releases/tag/v1.15.8) |

<h2>Installation Steps</h2>

<h3>Part 1: Create the virtual machine</h3>

<h3>Step 1. Create a resource group</h3>
<p>
<img src="images/01-resource-group.png" height="80%" width="80%" alt="The osticket-vm resource group in East US 2 with its resources"/>
</p>
<p>
In the <a href="https://portal.azure.com">Azure Portal</a>, search for <b>Resource groups</b> and click <b>+ Create</b>.
<ul>
<li><b>Subscription:</b> your subscription</li>
<li><b>Resource group name:</b> <code>osticket-vm</code></li>
<li><b>Region:</b> <code>East US 2</code></li>
</ul>
Click <b>Review + create</b>, then <b>Create</b>. A resource group is a folder that keeps everything for this project together, so it can all be deleted at once later.
</p>
<br />

<h3>Step 2. Create the Windows 11 virtual machine</h3>
<p>
<img src="images/02-vm-overview.png" height="80%" width="80%" alt="osticket-vm overview showing Windows, Standard D2s v3 and East US 2"/>
<img src="images/02-vm-rdp-rule.png" height="80%" width="80%" alt="Network settings showing the inbound RDP rule on port 3389"/>
</p>
<p>
Search for <b>Virtual machines</b> and click <b>+ Create → Azure virtual machine</b>. On the <b>Basics</b> tab:
<ul>
<li><b>Resource group:</b> the one from Step 1</li>
<li><b>Virtual machine name:</b> <code>osticket-vm</code></li>
<li><b>Region:</b> same region as the resource group</li>
<li><b>Image:</b> Windows 11 Pro</li>
<li><b>Size:</b> Standard D2s v3 (2 vCPUs, 8 GiB memory)</li>
<li><b>Username:</b> <code>labuser</code></li>
<li><b>Password:</b> a strong password, saved somewhere safe (you need it for Remote Desktop)</li>
<li><b>Inbound ports:</b> allow <b>RDP (3389)</b></li>
<li><b>Licensing:</b> check the box confirming an eligible Windows license</li>
</ul>
Leave the other tabs on their defaults, click <b>Review + create</b>, then <b>Create</b>. Wait for the deployment to finish, then open the VM to confirm the settings. Under <b>Networking → Network settings</b> you can see the inbound <b>RDP</b> rule on port 3389 that lets us connect.
</p>
<br />

<h3>Step 3. Connect to the VM with Remote Desktop</h3>
<p>
<img src="images/03-rdp-connect.png" height="80%" width="80%" alt="The Connect page showing the public IP, port 3389 and username labuser"/>

</p>
<p>
Open the VM in Azure and click <b>Connect</b>. The page shows the VM's <b>public IP address</b>, port 3389 and the username <code>labuser</code>. Copy the public IP. On your own computer, open <b>Remote Desktop Connection</b> (press Windows key, type "Remote Desktop"), paste the IP and click <b>Connect</b>. Enter the username <code>labuser</code> and the password from Step 2, accept the certificate warning and click <b>Yes</b>. You are now working inside the VM. Every step from here on is done inside the VM.
</p>
<br />

<h3>Part 2: Prepare the web server</h3>

<h3>Step 4. Download the installation files</h3>
<p>
Inside the VM, open a browser and download each file from the <b>Installation Files</b> table above. Save them all in one folder on the desktop called <code>osTicket-Installation-Files</code> so they are easy to find.
</p>
<br />

<h3>Step 5. Enable IIS with CGI</h3>
<p>
<img src="images/02-iis-cgi.png" height="80%" width="80%" alt="Windows Features with CGI enabled under IIS"/>
</p>
<p>
osTicket is a web application, so the VM needs a web server. Press the Windows key, type <b>Turn Windows features on or off</b> and open it. Check <b>Internet Information Services</b>, then expand <b>World Wide Web Services → Application Development Features</b> and check <b>CGI</b> (CGI lets IIS run PHP). Click <b>OK</b> and wait for Windows to finish. To confirm, open a browser and go to <code>http://127.0.0.1</code>. The default IIS welcome page should load.
</p>
<br />

<h3>Step 6. Install PHP Manager and the URL Rewrite Module</h3>
<p>
From the installation files folder, run the <b>PHP Manager for IIS</b> installer and accept the defaults. Then run the <b>URL Rewrite Module</b> installer and accept the defaults. PHP Manager lets us control PHP from inside IIS, and URL Rewrite lets osTicket use clean web addresses.
</p>
<br />

<h3>Step 7. Create the PHP folder and unzip PHP</h3>
<p>
<img src="images/03-php-folder.png" height="80%" width="80%" alt="The C:\PHP folder with PHP 7.3.8 files"/>
</p>
<p>
Open File Explorer, go to the <code>C:\</code> drive and create a new folder called <code>PHP</code>. Unzip the PHP 7.3.8 zip file into <code>C:\PHP</code> so that files like <code>php-cgi.exe</code> sit directly inside it.
</p>
<br />

<h3>Step 8. Install the Visual C++ Redistributable</h3>
<p>
Run the <b>Visual C++ Redistributable (x86)</b> installer, agree to the license terms and click <b>Install</b>. PHP needs these Microsoft libraries to run.
</p>
<br />

<h3>Step 9. Install MySQL</h3>
<p>
Run the <b>MySQL 5.5.62</b> installer and choose <b>Typical</b> setup. When it finishes, leave <b>Launch the MySQL Instance Configuration Wizard</b> checked and click <b>Finish</b>. In the wizard choose <b>Standard Configuration</b>, keep the defaults, then set a <b>root password</b> and save it (you need it in Steps 14 and 16). Click <b>Execute</b> and wait for all the checkmarks. MySQL is the database that stores all of osTicket's tickets, users and settings.
</p>
<br />

<h3>Step 10. Register PHP in IIS</h3>
<p>
<img src="images/04-php-manager.png" height="80%" width="80%" alt="PHP Manager in IIS showing php-cgi.exe registered"/>
</p>
<p>
Press the Windows key, search for <b>IIS</b>, right-click <b>Internet Information Services (IIS) Manager</b> and choose <b>Run as administrator</b>. Click the server name on the left, open <b>PHP Manager</b> and click <b>Register new PHP version</b>. Browse to <code>C:\PHP\php-cgi.exe</code> and click <b>OK</b>. Then click the server name again and click <b>Restart</b> on the right, so IIS picks up the change.
</p>
<br />

<h3>Part 3: Install osTicket</h3>

<h3>Step 11. Copy osTicket into the web root</h3>
<p>
<img src="images/05-osticket-folder.png" height="80%" width="80%" alt="osTicket folder inside C:\inetpub\wwwroot"/>
</p>
<p>
Unzip <b>osTicket v1.15.8</b>. Inside it, copy the <code>upload</code> folder to <code>C:\inetpub\wwwroot</code>. Rename the copied folder from <code>upload</code> to <code>osTicket</code> (exactly, with no spaces). <code>wwwroot</code> is where IIS serves websites from. Go back to IIS Manager and click <b>Restart</b> again.
</p>
<br />

<h3>Step 12. Open osTicket in the browser</h3>
<p>
In IIS Manager, expand <b>Sites → Default Web Site → osTicket</b>, then click <b>Browse *:80</b> on the right. The osTicket installer page opens at <code>http://localhost/osTicket</code>. Notice that some PHP extensions are marked as missing (red X). We fix that next.
</p>
<br />

<h3>Step 13. Enable the required PHP extensions</h3>
<p>
<img src="images/05-php-extensions.png" height="80%" width="80%" alt="PHP Manager with php_imap, php_intl and php_opcache enabled"/>

</p>
<p>
In IIS Manager, go back to the <b>osTicket</b> site, open <b>PHP Manager</b> and click <b>Enable or disable an extension</b>. Right-click and <b>Enable</b> each of these:
<ul>
<li><code>php_imap.dll</code></li>
<li><code>php_intl.dll</code></li>
<li><code>php_opcache.dll</code></li>
</ul>
Refresh the osTicket page in the browser. The extensions that were missing should now show as enabled.
</p>
<br />

<h3>Step 14. Rename the configuration file</h3>
<p>
<img src="images/06-include-folder.png" height="80%" width="80%" alt="ost-config.php in the osTicket include folder"/>
</p>
<p>
In File Explorer, go to <code>C:\inetpub\wwwroot\osTicket\include</code>. Rename <code>ost-sampleconfig.php</code> to <code>ost-config.php</code>. osTicket saves its settings to this file during installation.
</p>
<br />

<h3>Step 15. Give osTicket permission to write the config file</h3>
<p>
<img src="images/06-config-permissions.png" height="80%" width="80%" alt="ost-config.php Security tab with Everyone set to Full control"/>
</p>
<p>
Right-click <code>ost-config.php</code> → <b>Properties → Security → Advanced</b>. Click <b>Disable inheritance</b> and choose <b>Remove all inherited permissions</b>. Click <b>Add → Select a principal</b>, type <code>Everyone</code>, click <b>Check Names</b> and <b>OK</b>. Check <b>Full control</b>, then click <b>OK → Apply → OK</b>. This is temporary: the installer needs to write to the file, and we lock it back down in Step 19.
</p>
<br />

<h3>Step 16. Install HeidiSQL and create the database</h3>
<p>
Run the <b>HeidiSQL</b> installer with the defaults and open it. Click <b>New</b> to create a session, keep the host as <code>127.0.0.1</code>, enter user <code>root</code> and the root password from Step 9, then click <b>Open</b>. In the left panel, right-click the connection → <b>Create new → Database</b>, name it <code>osTicket</code> and click <b>OK</b>.
</p>
<br />

<h3>Step 17. Fill in the osTicket installer</h3>
<p>
Back in the browser, click <b>Continue</b> on the osTicket installer and fill in:
<ul>
<li><b>Helpdesk Name:</b> a name for the help desk</li>
<li><b>Default Email:</b> the email that receives new tickets</li>
<li><b>Admin user:</b> first name, last name, email, username and password (this is the login for the agent panel)</li>
<li><b>MySQL Hostname:</b> <code>localhost</code></li>
<li><b>MySQL Database:</b> <code>osTicket</code></li>
<li><b>MySQL Username / Password:</b> <code>root</code> and the root password from Step 9</li>
</ul>
Click <b>Install Now</b>.
</p>
<br />

<h3>Step 18. Confirm osTicket is running</h3>
<p>

<img src="images/07-support-center.png" height="80%" width="80%" alt="The osTicket Support Center page running on localhost"/>
</p>
<p>
The installer shows <b>Congratulations!</b> when it finishes. osTicket is now live:
<ul>
<li><b>Agent / admin login:</b> <code>http://localhost/osTicket/scp/login.php</code></li>
<li><b>End-user support portal:</b> <code>http://localhost/osTicket/</code></li>
</ul>
Log in to the agent panel with the admin account from Step 17 to make sure it works.
</p>
<br />

<h3>Part 4: Secure the installation</h3>

<h3>Step 19. Clean up for security</h3>
<p>

<img src="images/08-config-readonly.png" height="80%" width="80%" alt="ost-config.php Security tab with Everyone set to Read only"/>
</p>
<p>
Delete the folder <code>C:\inetpub\wwwroot\osTicket\setup</code> so nobody can rerun the installer. Then right-click <code>ost-config.php</code> → <b>Properties → Security → Advanced</b>, select <b>Everyone</b>, click <b>Edit</b>, uncheck everything except <b>Read</b>, and click <b>OK → Apply → OK</b>. The configuration file can no longer be changed.
</p>
<br />

<h2>Summary</h2>
<p>
I built a working help desk from an empty Azure VM: I set up IIS as the web server, installed and registered PHP, created a MySQL database with HeidiSQL, ran the osTicket installer and then locked the installation down.
</p>
