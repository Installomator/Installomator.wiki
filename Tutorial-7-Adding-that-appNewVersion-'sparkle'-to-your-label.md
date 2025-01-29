Example: You have an app the does have built-in support for in-app update checks. How can you find the feed that app uses, so that Installomator version checks can use the same feed?

### Beginners option (You still need to understand xpath and the terminal to pull this off.)

Inspect the application to find the Sparkle feed.

One of the most popular tools that developers use to support update checking in their apps is an opensource framework called [Sparkle](https://sparkle-project.org).  

Sparkle has been around for almost 20 years and has effectively become the de-facto standard for macOS application updates

Some developers will try to obfuscate the update feed in their app, but most don't. You can often just inspect the Info.plist inside the application bundle to find the XML formatted update feed.
  
***
### Real Life Example:  

Here's an example of what the key looks like for **NetNewsWire.app**.

/Applications/NetNewsWire.app/Contents/Info.plist

	<key>SUFeedURL</key>
	<string>https://ranchero.com/downloads/netnewswire-release.xml</string>

Now that you have the XML feed, you should take a look at the feed with curl in the terminal:

**Terminal Command:**
`curl "https://ranchero.com/downloads/netnewswire-release.xml"`

The command will result in a whole lot of XML formatted text that starts out like this:
```<?xml version="1.0" encoding="utf-8"?>
<rss version="2.0" xmlns:sparkle="http://www.andymatuschak.org/xml-namespaces/sparkle" xmlns:dc="http://purl.org/dc/elements/1.1/">
    <channel>
        <title>NetNewsWire Releases</title>
        <link>https://ranchero.com/downloads/netnewswire-release.xml</link>
        <description>Most recent NetNewsWire releases (not test builds).</description>
        <language>en</language>

<item>
    <title>NetNewsWire 6.1.9</title>
    <description><![CDATA[
        <ul>
        <li>Fix some glitches in the default article theme</li>
        <li>Fix an issue with slow updates for some feeds (by not paying attention to http Cache-Control response headers [except for openrss.org])</li>
        </ul>
    ]]></description>
    <pubDate>Sun, 12 Jan 2025 12:30:00 -0800</pubDate>
    <enclosure url="https://github.com/Ranchero-Software/NetNewsWire/releases/download/mac-6.1.9/NetNewsWire6.1.9.zip" sparkle:version="6135" sparkle:shortVersionString="6.1.9" length="10086716" type="application/zip" />
    <sparkle:minimumSystemVersion>13.0.0</sparkle:minimumSystemVersion>
</item>
```

Looking closely at the XML that comes back, we can see that all the information we want is in the `<enclosure>` key. We can see that key contains https links to zip files and version infomation.

**All of the enclosure keys:**  
Lets append an xpath command to the previous curl command to look at just all the enclosure keys.  
`curl "https://ranchero.com/downloads/netnewswire-release.xml" | xpath -q -e '//rss/channel/item/enclosure'`

Now we can see that the all enclosure keys, coming back from the XML feed, we can see they are sorted newest version at the top, to oldest version at the end. *(Not displayed here for brevity. Try the command yourself if you are curious.)*

So, in this case all we really care about is the first enclosure key. But be aware that some spakle feeds sort things oldest to newest, in the exact opposite order.  

Luckily, xpath has an easy way to drill down even further to the key you want.

**First item xpath: (In this case, we want this one)**  
`curl -fsL "https://ranchero.com/downloads/netnewswire-release.xml" | xpath -q -e '//rss/channel/item[1]/enclosure'`  
**Last item xpath:**  
`curl -fsL "https://ranchero.com/downloads/netnewswire-release.xml" | xpath -q -e '//rss/channel/item[last()]/enclosure'`  
***

### Now that we have the correct enclosure key, what is next?
**First enclosure key:**  
`<enclosure url="https://github.com/Ranchero-Software/NetNewsWire/releases/download/mac-6.1.9/NetNewsWire6.1.9.zip" sparkle:version="6135" sparkle:shortVersionString="6.1.9" length="10086716" type="application/zip" />`  

Looking at the enclosure key, in this case, we need the attributes for **url** and for **sparkle:shortVersionString**. These attribute keys are decided on by the individual developers, so a different app might put the value you want into a different attribute name. For example, we might instead need to use `sparkle:version` for a different app.  

Now, to get those attributes, we need to further enhance our xpath command. Lets add some more things to the command:  

To get to the attributes inside the enclosure key, we use the `@` sign.

**URL item xpath:**  
`curl -fsL "https://ranchero.com/downloads/netnewswire-release.xml" | xpath -q -e '//rss/channel/item[1]/enclosure/@url'`  

**Version item xpath:**  
`curl -fsL "https://ranchero.com/downloads/netnewswire-release.xml" | xpath -q -e '//rss/channel/item[1]/enclosure/@sparkle:shortVersionString'`  

Full XPath Breakdown:  
The command `xpath -e '//rss/channel/item[1]/enclosure/@url'` does the following:
1. `//rss`: Selects the root `<rss>` element.
1. `/channel`: Selects the `<channel>` child element of `<rss>`.
1. `/item[1]`: Selects the first `<item>` child of `<channel>`.
1. `/enclosure`: Selects the `<enclosure>` child element of the first `<item>`.
1. ` @url`: Selects the url attribute of the `<enclosure>` element.
***
### Now we have the correct keys to implement our Installomator label, what do we do with them?


**Our current terminal command:**  
`curl -fsL "https://ranchero.com/downloads/netnewswire-release.xml" | xpath -q -e '//rss/channel/item[1]/enclosure/@sparkle:shortVersionString'`

**Now looks like this in the terminal output:**  
`` sparkle:shortVersionString="6.1.9"``  
    
    
*But, all we want to see it the version number, not the key name.*  

Lets tell xpath that we just want the string value of the key back. We can do it by enclosing the xpath path in string(). Then our command looks like this:  

**Our key value in string only terminal command:**  
`curl -fsL "https://ranchero.com/downloads/netnewswire-release.xml" | xpath -q -e 'string(//rss/channel/item[1]/enclosure/@sparkle:shortVersionString)'`  

**Now looks like this in the terminal output:**  
``6.1.9``
***
### Yes! That is the value we need to be output for our `appNewVersion` key to work correctly.  

But don't jump too quickly, there's one more thing you need to do to make it ready for Installomator.  

First a little background: Installomator started out as a project in early 2020. It was coded to support macOS versions available at that time. The xpath binary command line parameters changed between Catalina and Big Sur.  

To enable Installomator to function no matter the OS version, a built in xpath function was added to account for the different ways you needed to address the binary depending on the OS version of the Mac.


```
# Handling of differences in xpath between Catalina and Big Sur
xpath() {
	# the xpath tool changes in Big Sur and now requires the `-e` option
	if [[ $(sw_vers -buildVersion) > "20A" ]]; then
		/usr/bin/xpath -q -e $@
	else
		/usr/bin/xpath -q $@
	fi
}
```  
So, when you are calling `xpath` in one of the Installomator labels, you are not calling the xpath binary, you are calling the xpath function. That function then calls the xpath binary correctly, no matter the OS version running on the Mac. *(Totally clear right?)*

If we want our now perfectly running in the terminal command that finds the appNewVersion to run inside an Installomator label, we simply need to remove the -q -e from the command and let Installomator put it back in when needed.  

**Our final lines to insert into the label:**  
``appNewVersion=$(curl -fsL "https://ranchero.com/downloads/netnewswire-release.xml" | xpath 'string(//rss/channel/item[1]/enclosure/@sparkle:shortVersionString)')``  

``downloadURL=$(curl -fsL "https://ranchero.com/downloads/netnewswire-release.xml" | xpath 'string(//rss/channel/item[1]/enclosure/@url)')``  

**Bonus tip:**  
To really make the label need less resources, we could NOT call the XML feed twice. That should speed it up ever so slightly and also cut down ever so slightly on network traffic. (Some servers can also be slow to respond to the request.)  

To do that, we would introduce a new variable into the label that retrieves the sparkle feed. Then that variable is re-used for the other label variables that need it.  

That might look something like this:  
``netnewswireSparkle=$(curl -fsL "https://ranchero.com/downloads/netnewswire-release.xml")``  

``appNewVersion=$(echo "${netnewswireSparkle}" | xpath 'string(//rss/channel/item[1]/enclosure/@sparkle:shortVersionString)')``  

``downloadURL=$(echo "${netnewswireSparkle}" | xpath 'string(//rss/channel/item[1]/enclosure/@url)')``  
  
  
**That's it. You are now an expert for creating labels using the Sparkle feeds for updates.**