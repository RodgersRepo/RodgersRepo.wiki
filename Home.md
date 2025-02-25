![headerimage](https://github.com/user-attachments/assets/72cee24f-7182-4e79-a5fd-7430815eb99a)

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
The outher thing is **outbound **is CUCM -> Phone/CUBE/etc **inbound** is Phone/CUBE/etc -> CUCM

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

Satus-Code: 200 <-- Here is the <response code> for your outbound line

Scroll down a bit more

CSeq: 763470666 UPDATE

Sequence Number: 763470666

Method: UPDATE <-- Here is the <method> for your outbound line. Took me days to figure that out!!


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
