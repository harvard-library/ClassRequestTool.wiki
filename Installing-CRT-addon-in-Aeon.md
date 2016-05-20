## Load Class Request Tool Addon Files:

1. Locate master files. There should be four and all are required:

Layout.xml
ClassRequestTool.lua
Config.xml
DataMapping.lua

Save them in C:\Users\[USER]\Documents\Aeon\Addons

2. Open the Config.xml file and change the values for username and password:
 
 
<Setting name="Username" value="INSERT USERNAME HERE" type="string">
      <Description>CRT Username</Description>
</Setting>
 <Setting name="Password" value="INSERT PASSWORD HERE" type="string">
 <Description>CRT Username password</Description>
 </Setting>
 
3. Save.

4. Close out Aeon if open and test by opening a new Activity form. Select class from Dashboard and click “Import” button from the show page for the class. Toggle back to the Event form in Aeon to check for successful import.