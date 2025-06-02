![headerimage](https://github.com/user-attachments/assets/72cee24f-7182-4e79-a5fd-7430815eb99a)
# Quick start guide for creating dot net webapps with VSCODE 

List all the templates from the VsCode terminal prompt.
```sh
>dotnet new -l 
```
To start a new minimal web app (no wwwroot folder)
Create a new folder here `C:\Users\USER1\Documents\VSCode`
open vscode navigate to `file->open folder`. Open your new file
open the vscode terminal `View-> Terminal`.

```sh
>dotnet new create web
```

Add a package
```sh
>dotnet add package Serilog
```
To execute web app and specife the port. If you dont specifie the port vscode applys this for you.
```sh
>dotnet run --urls "http://192.168.1.221:5173"
```

Publish to a folder for realeasing to IIS.
```sh
>dotnet publish -c Release -o ./publish
```
If this is a command line dot net app publish like this. Bear in mind VsCode produces hugh executeables even when you do this. Think I am doing it wrong.

Use your sln solutions file
```sh
>dotnet publish appname.sln -c Release -r win-x64 --self-contained
```
The exe is hugh mind. Find it in your publish folder. The publish command is now.
```sh
>dotnet publish CertFactory.sln -c Release -r win-x64
```
puting this in your csproj file publiheses a single exe and pdb file. The pdb is run time debuging database and is not needed
```sh
<PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net7.0</TargetFramework>
    <PublishSingleFile>true</PublishSingleFile>
    <SelfContained>true</SelfContained>
    <RuntimeIdentifier>win-x64</RuntimeIdentifier>
    <PublishTrimmed>true</PublishTrimmed>
    <PublishReadyToRun>true</PublishReadyToRun>
</PropertyGroup>
```
Deploy to IIS (remember any static files must be manually included in your csproj file, like this)
```sh
<ItemGroup>
    <!--addition packages you might be using. Think this gets auto populated-->
    <PackageReference Include="Serilog" Version="4.2.0" />
    <PackageReference Include="Serilog.Sinks.File" Version="6.0.0" />
    <!--Files to include when publishing this application. Must be done manually-->
    <Content Include="index.html">
      <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
    </Content>
    <Content Include="creds.html">
      <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
    </Content>
    <Content Include="logging.html">
      <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
    </Content>
    <!--Folders to include when publishing this application-->
    <!--plus everything in that folder. <None> as in dont compile folder contents just copy-->
    <None Include="private\**\*">
      <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
    </None>
  </ItemGroup>
```
Download and install .NET Core bundle onto the IIS server that you intend to deploy this app to from Microsoft:

Run the dot net core bundle installer on the IIS server
Restart the server or execute `net stop was /y` followed by `net start w3svc`
On the IIS server, create a folder to contain the app's published folders and files called 'myapp'. In a following step, the folder's path is provided to IIS as the physical path to the app. For more information on an app's deployment folder and file layout, see ASP.NET Core directory structure
In IIS Manager, open the server's node in the Connections panel. Right-click the Sites/default web site folder. Select `Add Application` from the contextual menu
Provide a Site alias and set the Physical path to the app's deployment folder that you created. Keep the Application Pool at the default. Create the application by selecting OK
From the VSCode terminal publish the app to a folder. If the code is already compiled skip this command
```sh
>dotnet publish --configuration Release
```
Move the contents of the bin/Release/{TARGET FRAMEWORK}/publish folder to the IIS site folder on the server, which is the site's Physical path in IIS Manager
Test by browsing to the site

```sh
>dotnet publish -c Release -o ./publish
```
Reading the IIS log files


1. **Enable stdout logging**:
   - In your `web.config` file, set the `stdoutLogEnabled` attribute to `true` and specify the `stdoutLogFile` path. For example:
     ```xml
     <aspNetCore processPath="dotnet" arguments=".\MyApp.dll" stdoutLogEnabled="true" stdoutLogFile=".\logs\stdout" hostingModel="inprocess">
     </aspNetCore>
     ```
   - Ensure the specified path exists and the IIS AppPool user has write permissions to this directory[1](https://learn.microsoft.com/en-us/aspnet/core/host-and-deploy/iis/logging-and-diagnostics?view=aspnetcore-9.0).

2. **View the logs**:
   - The logs will be written to the specified `stdoutLogFile` path with a timestamp and process ID appended to the filename. For example, `stdout_20241228_1234.log`.
   - You can open these log files using any text editor to view the console messages.

3. **Event Viewer**:
   - If `stdoutLogEnabled` is set to `false`, startup errors are captured and emitted to the Windows Event Viewer up to 30 KB. You can access the Event Viewer by typing `eventvwr` in the Run dialog or searching for it in the Start menu[2](https://learn.microsoft.com/en-us/previous-versions/iis/6.0-sdk/ms524984%28v=vs.90%29).

For routine logging, it's recommended to use a logging library like Serilog or NLog, which provides more control over log file size and rotation[1](https://learn.microsoft.com/en-us/aspnet/core/host-and-deploy/iis/logging-and-diagnostics?view=aspnetcore-9.0).
Powershell one liner for counting the lines in your code minus blank lines and comments
```sh
Counts lines, excludes blank lines and comments
(Get-Content .\Program.cs | Where-Object { $_ -notmatch "^\s*$" -and $_ -notmatch "^\s*//" }).Count
```
**Set up an IIS application pool for your app**
Open IIS Manager:

Press `Windows + R`, type `inetmgr`, and press `Enter`. This opens the Internet Information Services (IIS) Manager.
Add a New Application Pool:

In the Connections pane, expand the server node and click on Application Pools.
In the Actions pane on the right, click Add Application Pool.
Configure the Application Pool:

Name: Enter a name for your application pool.
.NET CLR Version: Select the appropriate .NET CLR version. For .NET Core or .NET 5+, choose No Managed Code.
Managed Pipeline Mode: Choose Integrated for most modern applications. Use Classic only if you have specific compatibility requirements.
Set Advanced Settings (Optional):

After creating the application pool, you can configure additional settings by right-clicking the application pool and selecting Advanced Settings. Here, you can adjust settings like Idle Time-out, Recycling, and CPU Usage limits.
Assign the Application Pool to Your Web App:

In the Connections pane, expand the Sites node and select your web application.
In the Actions pane, click Advanced Settings.
Under the General section, find the Application Pool setting and click the ... button.
Select the application pool you created and click OK.
Restart the Application Pool:

After assigning the application pool, you may need to restart it. Right-click the application pool and select Recycle or Stop and then Start

----

## CUCM v12 Ringtones and Hunt groups

Saw some interesting posts about changing the ringtone when a hunt call is placed. Did a real time trace from RTMT and see this in the Call-Info section of the SIP trace.
```sh
Call-Info: < urn:x-cisco-remotecc:callinfo> ;security= Unknown; orientation= from; gci= 1-12051; huntpiloturi=" < sip:55055@10.10.1.4> " ;isVoip;call-instance= 1
Send-Info: conference, x-cisco-conference
Alert-Info: < file://Bellcore-dr1/>
Session-ID: 5eb515d7ad0852ee94d6969a0faaf06b; remote=00000000000000000000000000000000
```
It is the INVITE direct to a phone in the hunt group. Notice the **huntpiloturi** and **Alert-Info: < file://Bellcore-dr1/>**
I tried copying a CUCM rwb file renaming it **Bellcore-dr1** with and without the file extension. Altered the Ringlist-wb.xml to show the new ringtone. Upload the ringtones and amended Ringlist-wb.xml to root on TFTP (NOT tftpsgn directory!!). Restarted TFTP, reset my 8865.

**Bellcore-dr1** appears as a ringtone but only if I use **Bellcore-dr1.rwd** as the filename in Ringlist-wb.xml. Rang the hunt number but get the default ringtone. Then i read the following site [USECALLMANAGER](https://usecallmanager.nz/ring-list-xml.html). Says that **Bellcore-dr1** is shorthand for "play the default ringtone...". 

Only way to do this (that I can think of) is a lau script. There is some talk that Alert-Info is not supported on v11 of CUCM (CSCvq60121) or maybe used in a different fashion. The [Technology or Die](http://technologyordie.com/cucm-sip-normalization-and-transparency-scripting-example) folks have done some interesting SIP normalisation to achieve ringtone changes acording to Alert-Info. A great place to start.

With that in mind here is the lau script for changing the ringer to the **Precedence-Ring** ringtone. I couldn't work out how to use any other ring tone except **Flashonly-Ring** which as the name surgests mutes the ringing. See the excelent [USECALLMANAGER](https://usecallmanager.nz/ring-list-xml.html) for an explanation of these.
This has undergone limited testing with a single 8865 in a lab enviroment. It all feels a bit "legacy" to me, I seriously doubt this would work on endpoints such as Room and Desk registered to CUCM. Apply this script to the SIP profile for the phone in CUCM, the full process is below.
1. Log into CUCM administartion.
2. Navigate to **Device->Device Settings->SIP Normalisation Script**.
3. From here either **Add New** or copy an existing script.
4. Paste the script into the **Content** text field, copy all the other fields from an existing Cisco script except the name and description text boxes.
5. **Save**.

Now navigate to **Device->Device Settings->SIP Profile**
1. Copy the Standard SIP Profile.
2. Give the copy a new name and description.
3. Scroll down to **Normalization Script** group box.
4. In the drop down list select the script from step 4 above.
5. **Save** then **Apply**.

Now navigate to **Device->Phone**
1. Click on the device name of the phone to apply the script to.
2. Scroll down to** Protocol Specific Information**.
3. In the **SIP Profile** drop down box select the profile from step 2 above.
4. **Save** then **Apply**.

If you wanted to deploy this to a bunch of phones look into using **Bulk Administration**.
Here is the script.
```sh
--------------------------------------------------------------------------
-- Adapted from
-- http://technologyordie.com/cucm-sip-normalization-and-transparency-scripting-example
-- trying to change the ringtone for Hunt calls
---------------------------------------------------------------------------
M = {}
function changeHuntRingTone(msg)
  local call = msg:getHeader("Call-Info")
  if call then
    local huntPilotUri = string.find(call, "huntpiloturi")
    if huntPilotUri then
      local alert = msg:getHeader("Alert-Info")
      msg:modifyHeader("Alert-Info", "< file://Precedence-Ring/>")
    end
  end
end

M.outbound_INVITE = changeHuntRingTone

return M
```
Great Lua resource on [YouTube](https://www.youtube.com/watch?v=hVZwumR2Iic)

The SIP Normalisation developer guide is [here](https://d1nmyq4gcgsfi5.cloudfront.net/fileMedia/7e805b95-8bd1-46ea-a759-89797326f58b/9.1(1)_developer_guide_for_sip_transparency_and_normalization.pdf)

Somthing I struggled with from the developer guide. If you want to change atributes in the message handlers important to understand which ones you are targeting or hings might not happen as you expect. For example I thought **outbound_UPDATE** would change stuff in **outbound_200_UPDATE**. It dosn't!
The outher thing is **outbound** is CUCM -> Phone/CUBE/etc **inbound** is Phone/CUBE/etc -> CUCM

Comparing a wire shark SIP trace to the text in the guide helped me get this.

For requests

direction_method

example **outbound_INVITE**

Thats easy to understand, no need to look in the wireshark trace

For responses

direction_response code_method

example **outbound_200_UPDATE**


Have a look in a wirshark trace, scroll down to this line in the 200 OK responding to an UPDATE

Status-Line: SIP/2.0 200 OK

Satus-Code: 200 <-- Here is the response code for your outbound line

Scroll down a bit more

CSeq: 763470666 UPDATE

Sequence Number: 763470666

Method: UPDATE <-- Here is the method for your outbound line. Took me days to figure that out!!


## Upgrading a room kit to Room OS 11.14.5.0
Had an old 2018 Room kit on CE 9.4. Registered it to CUCM and updated to ce9.14 all OK. Decided to try step upgrade both the 9.15.6 and 10.19.5. Both of these disabled the web interface for the Room Kit. Found that I needed to apply a password for admin before the upgrade.
SSH worked with no password but switching versions back didn't copy the password to new image.
```sh
systemtools selectsw image2 ## To view images dont put image2 on the end
```
As SSH was working carried out the following xcommand to set the admin password.
```sh
xCommand UserManagement User Passphrase Set NewPassphrase: "Password123" Username: admin YourPassphrase: ""
```

The speech marks after **yourpassphase** are neede for this command to work. I can now browse to the room kit. Phew!! Must remeber to set the admin password before upgrading!! Finally, you need a modern browser to view the room os web interface. Probably HTML5.

As always the Room OS XAPI site is invaluable for command line [stuff](https://roomos.cisco.com/xapi/Command.UserManagement.User.Passphrase.Set/?search=username)
