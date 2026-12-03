<h1>Setting up OsTicket system in Windows Using Azure</h1>

<h2>Summary</h2>

This project will show how to setup a Osticket with azure and to be able to use it as the administrator.<br/>

<h2>Utilities Used</h2>

- <b>Microsoft Azure(VM)</b>
- <b>Remote desktop</b>

<h2>Operating Systems</h2>

- <b>Windows 10 Enterprise<b />

<h2>Simple step by step process</h2>

<p align="center">
  To get started lets login and go to the Virtual Machines(VM) and create one to use the Osticket system on. <br />
<img width="1572" height="835" alt="Screenshot 2026-11-13 111309" src="https://github.com/user-attachments/assets/408806b9-09e3-40a4-8dee-b59d137721c8" /> 
  <br/>
  <br>
  First we create or place a resource group for the VM and label it as the OsTicket-VM(it can be named anything, but i am using this name for the project)
<br/>
<br>
<img width="1055" height="790" alt="Screenshot 2026-11-13 111628" src="https://github.com/user-attachments/assets/ebddb8e8-9178-4253-a3ba-73afbde221dd" />
  <br/>
  <br>
Next we put in the size(it can be anything else but in this i chose windows 10 enterprise) then we choose the image, for the image it can be any but for processing speed and power it should have at least 2cpus and 8GiB or more.
  <br/>
<br><img width="982" height="492" alt="Screenshot 2026-11-13 112006" src="https://github.com/user-attachments/assets/3d8ce32d-167c-4d24-85c0-d2cf99fb3e28" />
  <br/>
  <br>Then next we make a username and password(make sure to remember it as it will be used to login in to the VM) then go straight to the end and press create.
  <br/>
  <br>
<img width="982" height="498" alt="Screenshot 2026-11-13 112258" src="https://github.com/user-attachments/assets/af0e0e08-2353-4125-b72d-d5eca7a71175" />
  <br/>
  <br>
  After creating the VM, go into it and look for the Public IP address to use for the Remote desktop.
  <br/>
  <br>
<img width="1180" height="772" alt="Screenshot 2026-11-14 161602" src="https://github.com/user-attachments/assets/101514c7-9867-4ac3-bee3-1d625372a5d0" />
  <br/>
  <br>
  Go to the remote desktop and login to the VM and then search for the osticket system zip-installation-file and download it.
  <br/>
  <br>
<img width="987" height="782" alt="Screenshot 2026-11-14 162346" src="https://github.com/user-attachments/assets/9513cce6-9926-4755-a844-17bdddc7933a" />
  <br/>
  <br>
  After downloading it go to downloads, then place the folder on the home screen(to keep track of it easier)
  <br/>
  <br>
<img width="1531" height="905" alt="Screenshot 2026-11-15 125516" src="https://github.com/user-attachments/assets/d5221b6b-80d5-4129-abc0-883892929a4c" />
  <br/>
  <br>
  Ten right click it and go to "extract all", and before you press extract make sure that its going to the desktop before pressing it.
  <br/>
  <br>
<img width="802" height="747" alt="Screenshot 2026-11-15 125727" src="https://github.com/user-attachments/assets/f418a5ee-6a5b-4fe7-aabc-a7efbc1dcb9c" />
  <br/>
  <br>
<img width="890" height="695" alt="Screenshot 2026-11-15 125844" src="https://github.com/user-attachments/assets/b1f4b78e-1eba-4a6e-b683-59dc2cb2e070" />
  <br/>
  <br>
 After extracting it you should see the new folder on the home screen. Then go to start and type "control panel"
  <br/>
  <br>
<img width="862" height="877" alt="Screenshot 2026-11-15 133414" src="https://github.com/user-attachments/assets/3ed1393b-d9c3-4016-85da-fce698150d1d" />
  <br/>
  <br>
  Then click "uninstall a program"
  <br/>
  <br>
<img width="862" height="817" alt="Screenshot 2026-11-15 133559" src="https://github.com/user-attachments/assets/e348300c-f1f0-4fb3-9cd1-5519424d3e4b" />
  <br/>
  <br>
  Click on windows features
  <br/>
  <br>
<img width="1075" height="807" alt="Screenshot 2026-11-15 133622" src="https://github.com/user-attachments/assets/3b766005-1155-4986-ab34-08e7026584b2" />
  <br/>
  <br>
  Then toggle the internet information services box and expand it.
  <br/>
  <br>
  <img width="1111" height="522" alt="Screenshot 2026-11-15 133716" src="https://github.com/user-attachments/assets/7c2bc3e5-39e7-4ae3-aa19-4070cd1ca919" />
  <br/>
  <br>
  Once you expand it, go to World Wide Web services, then to Application Development Features and then click on CGI and press ok to install it.
  <br/>
  <br>
  <img width="747" height="515" alt="Screenshot 2026-11-16 101614" src="https://github.com/user-attachments/assets/8d353e79-e1a9-46ab-994e-c80146b74039" />
  <br/>
  <br>
  After installing the CGI, open the osticket installation folder and click on PHPmanager
  <br/>
  <br>
  <img width="1292" height="762" alt="Screenshot 2026-11-17 141305" src="https://github.com/user-attachments/assets/20fabfcd-0507-43d1-a959-6316a7fb985b" />
  <br/>
  <br>
  Click next and then press agree to install it
  <br/>
  <br>
  <img width="1057" height="500" alt="Screenshot 2026-11-17 142103" src="https://github.com/user-attachments/assets/46f672cc-638f-41ec-93e1-aab141f64da2" />
  <br/>
  <br>
  After installing it go to the rewrite and then click install
  <br/>
  <br>
  <img width="703" height="707" alt="Screenshot 2026-11-23 100037" src="https://github.com/user-attachments/assets/5307fed6-6eb4-4775-b406-ceaec7044eb6" />
  <br/>
  <br>
  Once its done create a new folder and new it PHP, then go back to the installation file and extract it into the new folder
  <br/>
  <br/>
  <img width="1035" height="730" alt="Screenshot 2026-11-23 111553" src="https://github.com/user-attachments/assets/1abab09d-5832-4bd2-8791-d3cbb7038305" />
  <br/>
  <br>
  Next we are going to install Microsoft visual
  <br/>
  <br>
  <img width="1197" height="622" alt="Screenshot 2026-11-23 114603" src="https://github.com/user-attachments/assets/d475d6dd-b71d-49bd-9fe9-ace8635c8c9d" />
  <br/>
  <br>
  next we start the setup program, go the the MySQL and continue through it and then click on typical setup then install.
  <br/>
  <br>
  <img width="1197" height="717" alt="Screenshot 2026-11-25 130813" src="https://github.com/user-attachments/assets/25329676-179c-4319-9410-e0b2f365cb33" />
  <br/>
  <br>
  once its done you click next and then on standard and then next
  <br/>
  <br>
  <img width="997" height="616" alt="Screenshot 2026-11-25 141548" src="https://github.com/user-attachments/assets/9ca92e5c-fb82-416d-8bb3-ade24a43f9aa" />
  <br/>
  <br>
  In this part you put in the username and password (keep in mind that you must never forget it) then press next and then execute, once its done press finish in the end
  <br/>
  <br>
  <img width="875" height="650" alt="Screenshot 2026-11-25 143057" src="https://github.com/user-attachments/assets/14769b81-ccfc-488f-b8df-6db1c40e1df6" />
  <br/>
  <br>
  Next we are going to for IIS and setup the PHP are the program. So go to start and search for IIS and run it as admin
  <br/>
  <br>
  <img width="957" height="835" alt="Screenshot 2026-11-25 145723" src="https://github.com/user-attachments/assets/f0d2d731-08aa-4d17-8137-4640c01bbbb5" />
  <br/>
  <br>
  Now we go into IIS as an administrator to registor it as a web server
  <br/>
  <br>
  <img width="1002" height="720" alt="Screenshot 2026-12-02 094539" src="https://github.com/user-attachments/assets/fe93ed09-a2a7-48f7-9e38-9e7fdbe82ec6" />
  <br/>
  <br>
  Then we go to PHP manager and click on register new PHP version and then click on the three dots to the side of it.
  <br/>
  <br>
  <img width="970" height="572" alt="Screenshot 2026-12-02 094619" src="https://github.com/user-attachments/assets/1ac77c2f-c592-48f1-81f5-d810c9c68ba4" />
  <br/>
  <br>
  Then you go to the PHP folder that we created on the C drive and then click on php-cgi to open it and then press ok to finish it.
  <br/>
  <br>
  <img width="812" height="515" alt="Screenshot 2026-12-02 094814" src="https://github.com/user-attachments/assets/6b47b008-87a5-404d-bdee-aaf0b3b2025e" />
  <br/>
  <br>
  Now on connections, click on it to go back to the main menu and then press stop and go to refresh the web servers, to get it started
  <br/>
  <br>
  <img width="1222" height="731" alt="Screenshot 2026-12-02 095809" src="https://github.com/user-attachments/assets/491659c0-4142-44c8-b083-96f37ae2893c" />
  <br/>
  <br>
  Now go into the osticket installation folder and unzip the folder
  <br/>
  <br>
  <img width="937" height="620" alt="Screenshot 2026-12-02 100614" src="https://github.com/user-attachments/assets/1dc395bb-cf18-403d-81f7-06b5c0b9d180" />
  <br/>
  <br>
  Then go into the installation file and copy the upload folder into the wwwroot folder, once its done being copied rename the folder to osticket.
  Then go back to IIS and restart the web server.
  <br/>
  <br>
  <img width="1065" height="727" alt="Screenshot 2026-12-02 103944" src="https://github.com/user-attachments/assets/1601e449-22ac-46ce-8ac4-5ff2bdb5d966" />
  <br/>
  <br>
  Once that's done go back into IIS and then click on osticket and go to its site to check that its working.
  <br/>
  <br>
  <img width="921" height="687" alt="Screenshot 2026-12-02 114158" src="https://github.com/user-attachments/assets/9f1f6472-4bb9-491b-aa2c-8988722edae3" />
  <br/>
  <br>
  Once you checked that the osticket is working, go back to IIS and go to the osticekt PHP manager to enable a few more features for the system.
  <br/>
  <br>
  <img width="782" height="580" alt="Screenshot 2026-12-02 115736" src="https://github.com/user-attachments/assets/f91db0ad-47be-4077-ac4b-2f374c8da075" />
  <br/>
  <br>
  Then enable these three extensions: php_imap.dll, php_intl.dll and php_opcache.dll. Then go back to the browser and refresh it to make sure that is worked
  <br/>
  <br>
  <img width="591" height="562" alt="Screenshot 2026-12-02 132223" src="https://github.com/user-attachments/assets/48d6234e-1dbd-49db-8274-33edb24a89ec" />
  <br/>
  <br>
  Next you go back to the wwwroot folder and rename "ost-sampleconfig.php" to "ost-config.php"
  <br/>
  <br>
  <img width="970" height="602" alt="Screenshot 2026-12-02 135834" src="https://github.com/user-attachments/assets/af63ae75-86c2-42ca-a3eb-cb87b7a081b6" />
  <br/>
  <br>
  Now on the file we right click it to go to its property settings and then go to the security and disable inheritence, then click on remove all, and then click on the bottom option.
  <br/>
  <br>
  <img width="972" height="661" alt="Screenshot 2026-12-02 160842" src="https://github.com/user-attachments/assets/558a3453-9d8e-432f-a73f-609d312a86cb" />
  <br/>
  <br>
  Then click on add and then on select principal and the put in the space the ones who will have that access to it,(note: this is only an example, do not put everyone by mistake, so keep that in mind), then once thats done click accept and then press full access and applie
  <br/>
  <br>
  <img width="997" height="662" alt="Screenshot 2026-12-02 161609" src="https://github.com/user-attachments/assets/a997b5c6-0a6b-4897-9b92-f1c568d5b819" />
  <br/>
  <br>
  Before setting up the username, passwords and emails on the osticket browser, first set up the HeidiSQL system, click on it and press on next all the way to the end and press install and finish.
  <br/>
  <br>
  <img width="1042" height="781" alt="Screenshot 2026-12-02 182350" src="https://github.com/user-attachments/assets/6caef1dd-dcd9-474a-89a2-9109026d692c" />
  <br/>
  <br>
  Once its all done itt will open up to this page and then you click on new and then on root session to open it
  <br/>
  <br>
  <img width="832" height="550" alt="Screenshot 2026-12-02 183341" src="https://github.com/user-attachments/assets/7b2b3530-7261-4eac-92c8-14b058c8ee50" />
  <br/>
  <br>
  Then on this page, right click on unnamed, then on new and click on database.
  <br/>
  <br>
  <img width="775" height="697" alt="Screenshot 2026-12-02 183746" src="https://github.com/user-attachments/assets/afdac63f-7908-4495-b8fa-096d44c9972b" />
  <br/>
  <br>
  Make sure not to miss spell anything as it will put data into this section.
  <br/>
  <br>
  <img width="612" height="440" alt="Screenshot 2026-12-02 184100" src="https://github.com/user-attachments/assets/45a0b448-18ff-46bc-95bd-04dc59f012b9" />
  <br/>
  <br>
  Then go back to the browser and finish the setup and then press install
  <br/>
  <br>
  <img width="862" height="687" alt="Screenshot 2026-12-02 184455" src="https://github.com/user-attachments/assets/9213fc7e-0c14-4108-8777-1e8e64b4dd80" />
  <br/>
  <br>
  Once you see this page, its all done and ready to go.
  <br/>
  <br>
  <img width="1043" height="758" alt="Screenshot 2026-12-02 184812" src="https://github.com/user-attachments/assets/314e7bfb-56d5-46d2-a4e5-9ed0fa999c06" />
  <br/>


</p>



