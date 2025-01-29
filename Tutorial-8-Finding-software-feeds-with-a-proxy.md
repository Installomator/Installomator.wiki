Example: You have an app the does have built-in support for in-app update checks. But it does not appear to use Sparkle version checks. How can you find the mysterious feed the app is using to do version checks?
***

**Advanced topic that requires other (potentially paid) tools to accomplish.**  

To pull this off, you will need an application that does on-computer proxy or packet inspection.  
    

**Examples of these applications:** (There are likely others.)
- Proxyman (https://proxyman.com)  
- Charles Proxy (https://www.charlesproxy.com)  
- Fiddler (https://www.telerik.com/fiddler/fiddler-everywhere)  
- Wireshark (https://www.wireshark.org)  

This tutorial will use **Proxyman** for the examples. If you are familiar and comfortable with the ideas presented here, but prefer one of the other tools listed, you should be able to translate to concepts.  
***

1. Launch Proxyman and configure it to do SSL packet inspection. (That is not covered here in their documentation. [https://docs.proxyman.com/debug-devices/macos](https://docs.proxyman.com/debug-devices/macos))  

1. In the Proxyman application, add the application to the list of items that should use the SSL Proxying ([https://docs.proxyman.com/basic-features/ssl-proxying](https://docs.proxyman.com/basic-features/ssl-proxying))  

1. Be aware that sometimes the application you are trying to inspect is not the application that will be doing the update checks. Often times, there is a helper application that the main application calls for that task. You may need to review the running processes to find the other app. You can also look at the base urls that are pulled globally through the proxy and possibly find the app that way.  

1. If you do find another process that is doing the update check, and it is not enabled for SSL Proxying, you need to enable it and then perform the update check again.  

1. Here's an example of a detected URL for 'Delinea Connection Manager' after checking for updates:  
        ![Proxyman](./img/Proxyman.png)  
        The full detected URL is clearly visible. (Because of the SSL proxing going on.)

1. In Proxyman, you can right click on the detection and copy the URL, or even copy the full curl command for the equivalent thing that the app did to do the version check.  

    Example of the curl command for the same 'Delinea Connection Manager' update check copied from Proxyman:  

        curl 'https://downloads.cm.thycotic.com/LatestVersionMacOS.xml?638735787220559470' \
        -H 'Host: downloads.cm.thycotic.com' \
        -H 'Accept: */*' \
        -H 'Accept-Language: en-US,en;q=0.9' \
        -H 'Connection: keep-alive' \
        -H 'User-Agent: Delinea%20Connection%20Manager/1 CFNetwork/1568.300.101 Darwin/24.2.0'

1. Using that URL, you will need to construct the proper `xpath` command, or maybe use the `getJSONValue` function built into Installomator, or some other command line tools built into macOS to decipher the feed and ultimately provide the `appNewVersion` key.  

1. If you have made it this far, I trust that you can figure out the rest. Or you can ask ChatGPT or GitHub CoPilot to help you figure out how to parse the feed. :-)  

1. You can look at [[Tutorial 7|Tutorial-7-adding that appNewVersion sparkle to your label]] for additional hints on using xpath