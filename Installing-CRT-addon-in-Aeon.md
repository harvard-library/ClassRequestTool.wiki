## Load Class Request Tool Addon Files:

Locate master files. These files are available [via Atlas Systems](https://prometheus.atlas-sys.com/display/ILLiadAddons/Aeon+Class+Request+Tool+Addon). There should be four and all are required:


* Layout.xml
* ClassRequestTool.lua
* Config.xml
* DataMapping.lua


Save these files in C:\Users\[USER]\Documents\Aeon\Addons

Open the Config.xml file and change the values for username and password:
 
<Setting name="Username" value="INSERT USERNAME HERE" type="string">
      <Description>CRT Username</Description>
</Setting>
 <Setting name="Password" value="INSERT PASSWORD HERE" type="string">
 <Description>CRT Username password</Description>
 </Setting>
 
Save updated file.

Close out Aeon or reset cache if open and test by opening a new Activity form. Select class from Dashboard and click “Import” button from the show page for the class. Toggle back to the Event form in Aeon to check for successful import.