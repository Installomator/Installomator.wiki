## WhatRoute

WhatRoute is a network diagnostic utility designed for Apple Macintosh computers. Primarily it provides a Traceroute function, but can also perform Ping, Domain Name Service queries, Whois queries and monitor the traffic to and from your computer. The software also uses a Geo-Location service to provide a geographical view of the paths that packets from your computer take as they traverse the Internet. 

https://www.whatroute.net

https://www.whatroute.net/download.html

https://www.whatroute.net/software/whatroute-2.5.0.zip

```shell
➜  /Users/st/Documents/GitHub/Installomator/utils/buildLabel.sh https://www.whatroute.net/software/whatroute-2.5.0.zip
Changing directory to /Users/st/Downloads/2022-05-24-21-57-11
Working dir: /Users/st/Downloads/2022-05-24-21-57-11
Downloading https://www.whatroute.net/software/whatroute-2.5.0.zip
whatroute-2.5.0.zip
Redirecting to (maybe this can help us with version):
HTTP/1.1 400 Bad Request
Date: Tue, 24 May 2022 19:57:12 GMT
Server: Apache
Connection: close
Content-Type: text/html; charset=iso-8859-1

  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100 37.5M  100 37.5M    0     0   332k      0  0:01:55  0:01:55 --:--:--  386k
archiveTempName: whatroute-2.5.0.zip
archivePath: https://www.whatroute.net/software/whatroute-2.5.0.zip
Calculated archiveName: whatroute-2.5.0.zip
name: whatroute-2.5.0
archiveExt: zip
Compressed file found
App found: /Users/st/Downloads/2022-05-24-21-57-11/WhatRoute.app
Application investigation.
Team ID found for app: H5879E8LML
identifier: whatroute

**********

Labels should be named in small caps, numbers 0-9, “-”, and “_”. No other characters allowed.

appNewVersion is often difficult to find. Can sometimes be found in the filename, sometimes as part of the download redirects, but also on a web page. See redirect and archivePath above if link contains information about this. That is a good place to start

whatroute)
    name="WhatRoute"
    type="zip"
    downloadURL="https://www.whatroute.net/software/whatroute-2.5.0.zip"
    appNewVersion=""
    expectedTeamID="H5879E8LML"
    ;;

Above should be saved in a file with exact same name as label, and given extension “.sh”.
Put this file in folder “fragments/labels”.
```

Look in the app in Info.plist, any app casts?

Yes: https://www.whatroute.net/whatroute2appcast.xml

Let's see this:

```xml
➜  curl -fs https://www.whatroute.net/whatroute2appcast.xml
<?xml version="1.0" encoding="utf-8"?>
<rss version="2.0" xmlns:sparkle="http://www.andymatuschak.org/xml-namespaces/sparkle"
				   xmlns:dc="http://purl.org/dc/elements/1.1/">
	<channel>
		<title>WhatRoute Changelog</title>
		<link>https://www.whatroute.net/whatroute2appcast.xml</link>
		<description>Most recent changes.</description>
		<language>en</language>
		<item>
			<title>WhatRoute Version: 2.5.0</title>
			<description>
				<![CDATA[
				<h4>Changed</h4>
				<ul>
					<li>Added MAC Address command to display vendor detail.</li>
					<li>Refactored Location Services lookups.</li>
					<li>Added WiFi monitor popup to display BSSID vendor detail.</li>
					<li>Sparkle Updater - Upgrade to version 2.1.0.</li>
				</ul>
				]]>
			</description>
			<pubDate>Thu 31 Mar 2022 14:31:34 NZDT</pubDate>
			<enclosure url="https://www.whatroute.net/software/whatroute-2.5.0.zip"
					   sparkle:shortVersionString="2.5.0"
					   sparkle:version="11793"
					   sparkle:dsaSignature="MC0CFGB0Gq6PpOXTJeO8C6N67cF00k5zAhUAglRfav4xB+DZfo3mkhX8YgAhC7M="
					   sparkle:edSignature="YwINODuMGSlJ8x7tZeQWaj+dWyltnD84nD+HbDYE2MGX6HIZ1FQNPfwYeIwSVmNFH8JfOx3KF0bPx8/h3wH7BA==" length="39349245"
					   type="application/octet-stream"
			/>
		</item>
	</channel>
</rss>
```

`xpath` is a great tool for xml

For `downloadURL`we can do:

```shell
➜  curl -fs https://www.whatroute.net/whatroute2appcast.xml | xpath -e '(//rss/channel/item/enclosure/@url)[1]' 2>/dev/null | cut -d '"' -f2
https://www.whatroute.net/software/whatroute-2.5.0.zip
```

For `appNewVersion`:

```shell
➜  curl -fs https://www.whatroute.net/whatroute2appcast.xml | xpath -e '(//rss/channel/item/enclosure/@sparkle:shortVersionString)[1]' 2>/dev/null | cut -d '"' -f2
2.5.0
```

Result:

```shell
whatroute)
    name="WhatRoute"
    type="zip"
    downloadURL="$(curl -fs https://www.whatroute.net/whatroute2appcast.xml | xpath '(//rss/channel/item/enclosure/@url)[1]' 2>/dev/null | cut -d '"' -f2)"
    appNewVersion="$(curl -fs https://www.whatroute.net/whatroute2appcast.xml | xpath '(//rss/channel/item/enclosure/@sparkle:shortVersionString)[1]' 2>/dev/null | cut -d '"' -f2)"
    expectedTeamID="H5879E8LML"
    ;;
```

I recommend to add this to the script in 

### Temporary label

In order to use this right away and not wait until a new release of Installomator is ready, either add this to you own script or call `Installomator` with the label `valuesfromarguments`, like this:

```shell
installomator.sh valuesfromarguments name=WhatRoute type=zip downloadURL=https://www.whatroute.net/software/whatroute-2.5.0.zip appNewVersion=2.5.0 expectedTeamID=H5879E8LML
```

This way the URL and version have to be updated manually.
