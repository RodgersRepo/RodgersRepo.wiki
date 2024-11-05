![headerimage](https://github.com/user-attachments/assets/06daf597-ff80-4be8-9091-0f71d9a17326)
## CUCM v12 Ringtones and Hunt groups

Saw some interesting posts about changing the ringtone when a hunt call is placed. Did a real time trca efrom RTMT and see this in the Call-Info section of the SIP trace.
```sh
Call-Info: < urn:x-cisco-remotecc:callinfo> ;
security= Unknown; orientation= from; gci= 1-12051;
huntpiloturi=" < sip:85016@10.10.1.4> " ;
isVoip;
call-instance= 1 Send-Info: conference, x-cisco-conference Alert-Info: < file://Bellcore-dr1/> Session-ID: 5eb515d7ad0852ee94d6969a0faaf06b;
remote=00000000000000000000000000000000
```
It is the INVITE direct to a phone in the hunt group. Notice the **huntpiloturi** and **Alert-Info: < file://Bellcore-dr1/>**
I tried coping a CUCM rwb file renaming it **Bellcore-dr1** with and without the file extension. Altered the Ringlist-wb.xml to show he new ringtone. Upload the ringtones and amended Ringlist-wb.xml to root on TFTP (NOT TFTPSGN directory!!). Restarted TFTP, reset my 8865.

**Bellcore-dr1** appears as a ringtone but only if I use **Bellcore-dr1.rwd** as the filename in Ringlist-wb.xml. Rang the hunt number butt get the default ringtone. Then i read the following site [USECALLMANAGER](https://usecallmanager.nz/ring-list-xml.html). Says that **Bellcore-dr1** is shorthand for "play the default ringtone...". 

Only way to do this then is a lau script. There is some talk that Alert-Info is not supported on v11 of CUCM (CSCvq60121) or maybe used in a different fashion. The [Technology or Die](http://technologyordie.com/cucm-sip-normalization-and-transparency-scripting-example) folks have done some interesting SIP normalisation to achieve coll ringtone changes acording to Alrt-Info. A great place to start.
