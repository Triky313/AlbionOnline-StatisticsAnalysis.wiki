# Which operating system is supported?
:white_check_mark:﻿ Windows 10 or 11 (home, pro, enterprise)

:x:﻿ Windows XP, Vista, 7 and 8 are not supported!

:x:﻿ Linux is currently not supported!

:x:﻿ Mac is currently not supported!

# Can I use the tool with ExitLag or VPN?
Yes, VPN or ExitLag can generally be used. 
In most cases this should work without problems. In the event of problems, it can help if you deactivate network filtering in the tool settings. 
If that doesn't help, a proxy redirect can help.

More information about filtering the right network data with VPN and ExitLag is available here: ⁠:small_blue_diamond:│faq⁠

# Can I use the tool with Geforce Now?
No, unfortunately this is not technically possible.

# Can I use the tool even if the game is not started?
Yes, but not all features are available. 
It is only important that the game is installed, as the tool requires information from the game files, even if the game is not running.

# App throw error .NET?
Possibly, you download SDK, instead of Desktop Runtime: https://dotnet.microsoft.com/en-us/download/dotnet/8.0/runtime
Download link for x64: https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/runtime-8.0.0-windows-x64-installer

# Tool tracking isn't working?
There can be various reasons for this.

## Change the map
If you want the tool to work correctly, you have to start the tool and change the map once in the game. (e.g. run from Martlock to the bank)
If everything has worked correctly, a green text will appear at the top of the tool header and the tool should be fully functional.

## Change package provider
### Sockets
By default, the package provider is set to Sockets in the settings. 
In order for the tool to receive data via sockets, the tool must be run as an administrator.

### NPcap
Alternatively, there is also NPcap, which requires the extra tool NPcap, which you can download and install here. 
If you select this option, the tool no longer needs to be started as an administrator.

You need Npcap (version 1.7 or higher): https://nmap.org/npcap/ 
Download link for Npcap: https://npcap.com/dist/npcap-1.71.exe

### Packet Filter
If these first options do not work, it may be because you are using a VPN.
In this case, you can empty the Packet Filter field completely for test purposes, save it and restart the tool. If the tool now works, you need to find out which IP the game server has and then set this in the filter.
Under no circumstances should you leave the filter empty, as this will place a heavy load on the tool and may cause it to crash.

Albion's original IP's start with 5.45.187.X for East or 5.188.125.Xfor West. But sometimes it can happen that these IP's are changed by a VPN or ExitLag. Then only the filter needs to be adjusted and everything works again.

You can find more information on filtering here https://wiki.wireshark.org/DisplayFilters

# Where can I find and download the tool?
Repository: https://github.com/Triky313/AlbionOnline-StatisticsAnalysis 
Download: https://github.com/Triky313/AlbionOnline-StatisticsAnalysis/releases

# My damage meter is not working, but everything else is, what can I do?
At the top left of the damage meter is a button that can be used to switch the damage meter on and off.

# I have a virus/trojan alert, what can I do?
Currently some of you seem to have problems with virus or Trojan messages.

## Why is that?
There can be various reasons for this.
- Signature change in the antivirus database
- Heuristic analysis: Tools with unusual behavior, e.g. access to files, network communication, or the use of certain APIs.
- False alarms 
- Compression or packing
- Missing code signature
To name just a few.

One reason for triggering the alarm is likely that the tool has access to network traffic and can load and save data on your system. So, it's completely normal at first that an antivirus program thinks something might be wrong here.

The last changes I made were the following:
https://github.com/Triky313/AlbionOnline-StatisticsAnalysis/commit/3ede20c49a4b0e55c84a5563244bfd5056dea504
After that there was only the version update, so you can all get the update automatically.

VirusTotal unfortunately also shows some hits, which was never the case before:
https://www.virustotal.com/gui/file/0b878417717f2ffbab14b7ccb9325e234f63750d5c1f2e081459db21d5ecc497
In addition, the pre-release update URL, which is located directly at github, seems to have been reported, which is also not good. However, there is no Trojan or virus in the file itself.
https://raw.githubusercontent.com/Triky313/AlbionOnline-StatisticsAnalysis/main/src/StatisticsAnalysisTool/ao-pre-release-update-check.xml

## From my side, I can tell you that under no circumstances will I install viruses or other shady software in the tool, ever.

> If some people are still not sure, there is currently no other option than to avoid the tool.

> For those who want to continue using the tool, the tool must be allowed in the AntiVirus program. Preferably on a whitelist.
> This is different for every anti-virus program, so I can't give you an exact description.