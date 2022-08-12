# Remotix bought by Acronis

Remotox is now Acronis. Download from this URL
https://www.acronis.com/en-gb/products/cyber-protect-connect/download/

Acronis Cyber Protect Connect Client:
https://go.acronis.com/AcronisCyberProtectConnect_ForMac

Acronis Cyber Protect Connect Agent:
https://go.acronis.com/AcronisCyberProtectConnect_AgentForMac

Acronis Cyber Protect Connect Quick Assist:
https://go.acronis.com/AcronisCyberProtectConnect_QAforMac

## Acronis Cyber Protect Connect Client

`buildLabel.sh` first

```shell
➜  Installomator/utils/buildLabel.sh "https://go.acronis.com/AcronisCyberProtectConnect_ForMac"
Changing directory to /Users/st/Downloads/2022-05-27-16-12-48
Working dir: /Users/st/Downloads/2022-05-27-16-12-48
Downloading https://go.acronis.com/AcronisCyberProtectConnect_ForMac
AcronisCyberProtectConnect_ForMac
Redirecting to (maybe this can help us with version):
HTTP/1.1 302 Found
Server: nginx
Date: Fri, 27 May 2022 14:12:48 GMT
Content-Type: text/html; charset=UTF-8
Connection: keep-alive
Keep-Alive: timeout=20
Cache-Control: private, must-revalidate
Location: https://dl.acronis.com/u/acpc/AcronisCyberProtectConnect-1.0-24704.dmg
pragma: no-cache
expires: -1
Set-Cookie: XSRF-TOKEN=eyJpdiI6IjhHVml6a3B3VGJ4RGdmcUdtMFlwc1E9PSIsInZhbHVlIjoibHlTdzVEd0hYa1J4MFJXSHYyVUl6Y0RGVCtQcjRPRU1jQTlhWWtSWmxWWEpEQVZsZklZTHBhZlhnRjR4SkdFZSIsIm1hYyI6IjU4MjUzNDA0Y2EyZTFlODA4ODZlNWQ5OTEwZmEwNzYxMTZkNGQxNTg5YTZkOWIwODFiYTJjNTZkMzlmMjVjMTYifQ%3D%3D; expires=Fri, 27-May-2022 15:53:41 GMT; Max-Age=7200; path=/; secure
Set-Cookie: laravel_session=eyJpdiI6IjdDMTYzeHE1QUxVekc1dE1BcTExREE9PSIsInZhbHVlIjoiSU9iRU1GMWVMTStCVlNCRkJHTnY1VlVTbDFTd0J1YnhzWGtBa2IrN1JRNVZlZ0lEdmNiYlwvSEo1WGVPQUlaTUIiLCJtYWMiOiJlNmVmZDJhZDMzZGJhY2RkNzg2NTIxYjI1OTI0YjlhNmY2MWMxMGFkNmFiOGUwNGU1M2E5MzlhZmE0NDE1YzM2In0%3D; expires=Fri, 27-May-2022 15:53:41 GMT; Max-Age=7200; path=/; secure; httponly
X-XSS-Protection: 1; mode=block
X-Frame-Options: SAMEORIGIN

HTTP/1.1 200 OK
Accept-Ranges: bytes
Content-Type: application/octet-stream
ETag: "8b1c3b26baa1f5d28e8c9857aa728f04:1651162889.197035"
Last-Modified: Thu, 28 Apr 2022 16:18:27 GMT
Server: AkamaiNetStorage
Content-Length: 17076237
Date: Fri, 27 May 2022 14:12:48 GMT
Connection: keep-alive

  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100   524    0   524    0     0   1308      0 --:--:-- --:--:-- --:--:--  1340
100 16.2M  100 16.2M    0     0  23.1M      0 --:--:-- --:--:-- --:--:-- 64.4M
archiveTempName: AcronisCyberProtectConnect_ForMac
archivePath: https://dl.acronis.com/u/acpc/AcronisCyberProtectConnect-1.0-24704.dmg
Calculated archiveName: AcronisCyberProtectConnect-1.0-24704.dmg
name: AcronisCyberProtectConnect-1.0-24704
archiveExt: dmg
Diskimage found
DMG investigation.
Mounting AcronisCyberProtectConnect-1.0-24704.dmg
Mounted: /Volumes/Acronis Cyber Protect Connect 1
App found: /Volumes/Acronis Cyber Protect Connect 1/Acronis Cyber Protect Connect.app
Application investigation.
Team ID found for app: ZU2TV78AA6
"disk6" ejected.
identifier: acroniscyberprotectconnect

**********

Labels should be named in small caps, numbers 0-9, “-”, and “_”. No other characters allowed.

appNewVersion is often difficult to find. Can sometimes be found in the filename, sometimes as part of the download redirects, but also on a web page. See redirect and archivePath above if link contains information about this. That is a good place to start

acroniscyberprotectconnect)
    name="Acronis Cyber Protect Connect"
    type="dmg"
    downloadURL="https://go.acronis.com/AcronisCyberProtectConnect_ForMac"
    appNewVersion=""
    expectedTeamID="ZU2TV78AA6"
    ;;

Above should be saved in a file with exact same name as label, and given extension “.sh”.
Put this file in folder “fragments/labels”.
```

The download link is probably the same for any version and will probably just be redirected to the newest release in the future. This idea is supported by the extra output we get here, where a version is displayed in the `archivePath`.

We can use `curl` to only return header fields `I` in combination with redirecting `L`.

```shell
➜  curl -fsIL "https://go.acronis.com/AcronisCyberProtectConnect_ForMac"
HTTP/1.1 302 Found
Server: nginx
Date: Fri, 27 May 2022 14:18:54 GMT
Content-Type: text/html; charset=UTF-8
Connection: keep-alive
Keep-Alive: timeout=20
Cache-Control: private, must-revalidate
Location: https://dl.acronis.com/u/acpc/AcronisCyberProtectConnect-1.0-24704.dmg
pragma: no-cache
expires: -1
Set-Cookie: XSRF-TOKEN=eyJpdiI6IlVCc1hINW8ybndaZGFFYzNMcHJ0Snc9PSIsInZhbHVlIjoiN3BHQWxvM2hnZXpDMkM4dDVNZ3kzZk5vTTJXczcxdzZKU0VhZ3RUQWZwTndtblB4dXV6TXdzWDhGVnVBbnAyUyIsIm1hYyI6IjZiNWU3Yzc0NjE5N2Q5YTA4MTYxNGVkYjRjNTIxZDRhNmRjYzVmNjk5ZDc5ZDkyZDRhNTA0YmI0ZjQ2ZTNmN2MifQ%3D%3D; expires=Fri, 27-May-2022 15:59:42 GMT; Max-Age=7200; path=/; secure
Set-Cookie: laravel_session=eyJpdiI6IlwvWUFuM1FaSXpMeFRFRWpcL1wvVW9DWFE9PSIsInZhbHVlIjoiMUJ0M1pGS2Z6bCs4MWtrSU1RditUNWhtdCtYenR0V1VQMW1laDhPcTQ1OVE2Mm1EWnJvOVU1bG1vb2FQcWFwMyIsIm1hYyI6IjE1MWE4ZTQ0ZDhlOWQ2YmVjNDMyMDljOWFhMjMzYTM1NjBiZTM2OGI3ZjI5NjFlNmU0Mzc2YmRlMWY1Y2ExNjEifQ%3D%3D; expires=Fri, 27-May-2022 15:59:42 GMT; Max-Age=7200; path=/; secure; httponly
X-XSS-Protection: 1; mode=block
X-Frame-Options: SAMEORIGIN

HTTP/2 200 
date: Fri, 27 May 2022 14:18:50 GMT
content-type: application/octet-stream
content-length: 17076237
etag: "8b1c3b26baa1f5d28e8c9857aa728f04:1651162889.197035"
last-modified: Thu, 28 Apr 2022 16:18:27 GMT
server: AkamaiNetStorage
age: 0
accept-ranges: bytes
```

This is the full output. On some servers the version can be it's own field, but here it is part of the redirected URL in the `Location` field (some servers has capital L in location, others not).

I want to know how the software is versioned in the “Info.plist” file. So I mount the DMG file and locate the file in the app bundle here: `/Volumes/Acronis Cyber Protect Connect/Acronis Cyber Protect Connect.app/Contents/Info.plist` and open it in a text editor:

```json
{	BuildMachineOSBuild = "19H2";
	CFBundleDevelopmentRegion = "English";
	CFBundleDisplayName = "Acronis Cyber Protect Connect";
	CFBundleDocumentTypes = (
		{	CFBundleTypeExtensions = ( "vncloc" );
			CFBundleTypeIconFile = "InternetLocationVNC";
			CFBundleTypeName = "VNC Internet Location";
			CFBundleTypeOSTypes = ( "ilvn" );
			CFBundleTypeRole = "Editor";
			LSTypeIsPackage = :false;
			NSPersistentStoreTypeKey = "XML";
		},
		{	CFBundleTypeExtensions = ( "rxdownload" );
			CFBundleTypeIconFile = "rxdownload";
			CFBundleTypeName = "Remotix File Transfer";
			CFBundleTypeRole = "Editor";
			LSTypeIsPackage = :true;
		},
		{	CFBundleTypeExtensions = ( "rdp" );
			CFBundleTypeIconFile = "rx_rdp";
			CFBundleTypeName = "RDP File";
			CFBundleTypeRole = "Editor";
			LSTypeIsPackage = :false;
			NSPersistentStoreTypeKey = "Binary";
		},
		{	CFBundleTypeExtensions = ( "rxrec" );
			CFBundleTypeIconFile = "rxsession";
			CFBundleTypeName = "Remotix Recording File";
			CFBundleTypeRole = "Editor";
			LSTypeIsPackage = :false;
			NSPersistentStoreTypeKey = "Binary";
		},
		{	CFBundleTypeExtensions = ( "crec" );
			CFBundleTypeIconFile = "rxsession";
			CFBundleTypeName = "Cyber Protect Connect Recording File";
			CFBundleTypeRole = "Editor";
			LSTypeIsPackage = :false;
			NSPersistentStoreTypeKey = "Binary";
		},
	);
	CFBundleExecutable = "Acronis Cyber Protect Connect";
	CFBundleIconFile = "AppIcon.icns";
	CFBundleIdentifier = "com.nulana.remotixmacwild";
	CFBundleInfoDictionaryVersion = "6.0";
	CFBundlePackageType = "APPL";
	CFBundleShortVersionString = "1.0";
	CFBundleSignature = "????";
	CFBundleSupportedPlatforms = ( "MacOSX" );
	CFBundleURLTypes = (
		{	CFBundleURLName = "Cyber Protect Connect vnc URL scheme";
			CFBundleURLSchemes = ( "vnc" );
		},
		{	CFBundleURLName = "Cyber Protect Connect acpc URL scheme";
			CFBundleURLSchemes = ( "acronisconnect" );
		},
		{	CFBundleURLName = "Cyber Protect Connect rdp URL scheme";
			CFBundleURLSchemes = ( "rdp" );
		},
		{	CFBundleURLName = "Cyber Protect Connect remotix URL scheme";
			CFBundleURLSchemes = ( "remotix" );
		},
	);
	CFBundleVersion = "24704";
	DTCompiler = "com.apple.compilers.llvm.clang.1_0";
	DTPlatformBuild = "12D4e";
	DTPlatformName = "macosx";
	DTPlatformVersion = "11.1";
	DTSDKBuild = "20C63";
	DTSDKName = "macosx11.1";
	DTXcode = "1240";
	DTXcodeBuild = "12D4e";
	LSMinimumSystemVersion = "10.11.0";
	NSHighResolutionCapable = :true;
	NSHumanReadableCopyright = "Copyright © 2002-2022 Acronis";
	NSMainNibFile = "MainMenu";
	NSMicrophoneUsageDescription = "Acronis Cyber Protect Connect uses audio capture to transfer sound to remote machine";
	NSPrincipalClass = "RXApplication";
	NSSupportsAutomaticGraphicsSwitching = :true;
}
```

This is in `json` format, and I look for `CFBundleShortVersionString` as well as `CFBundleVersion`. They both match the numbers in the redirected URL.

I think I prefer `CFBundleVersion`, as that might change, while the other is only 1.0. So I will use `versionKey` to specify that.

```shell
versionKey="CFBundleVersion"
```

I will use `sed` to isolate “24704” from “https://dl.acronis.com/u/acpc/AcronisCyberProtectConnect-1.0-24704.dmg”:

```shell
curl -fsIL "https://go.acronis.com/AcronisCyberProtectConnect_ForMac" | grep -i "^location" | sed -E 's/.*AcronisCyberProtectConnect-[0-9.]*-([0-9]*)\.dmg/\1/g'
```

So now we have this label:

```shell
acroniscyberprotectconnect|\
remotix)
    if [[$label != "acroniscyberprotectconnect"]]; then; printlog "Label has changed to acroniscyberprotectconnect, not $label. Please correct!" WARN; fi 
    name="Acronis Cyber Protect Connect"
    type="dmg"
    downloadURL="https://go.acronis.com/AcronisCyberProtectConnect_ForMac"
    appNewVersion="$(curl -fsIL "$downloadURL" | grep -i "^location" | sed -E 's/.*AcronisCyberProtectConnect-[0-9.]*-([0-9]*)\.dmg/\1/g')"
    versionKey="CFBundleVersion"
    expectedTeamID="ZU2TV78AA6"
    ;;
```

I still use the old label name, and we use the practice to separate them on individual lines.

I have added a `WARN` log line, if the label is called using the old label name, so the admin can know this has changed.

## Acronis Cyber Protect Connect Agent

`buildLabel.sh` first:

```shell
➜  Installomator/utils/buildLabel.sh "https://go.acronis.com/AcronisCyberProtectConnect_AgentForMac"
Changing directory to /Users/st/Downloads/2022-05-30-10-59-37
Working dir: /Users/st/Downloads/2022-05-30-10-59-37
Downloading https://go.acronis.com/AcronisCyberProtectConnect_AgentForMac
AcronisCyberProtectConnect_AgentForMac
Redirecting to (maybe this can help us with version):
HTTP/1.1 302 Found
Server: nginx
Date: Mon, 30 May 2022 08:59:38 GMT
Content-Type: text/html; charset=UTF-8
Connection: keep-alive
Keep-Alive: timeout=20
Cache-Control: private, must-revalidate
Location: https://dl.acronis.com/u/acpc/AcronisCyberProtectConnectAgent-1.0-24671.pkg
pragma: no-cache
expires: -1
Set-Cookie: XSRF-TOKEN=eyJpdiI6IlAyTXFzWUFFWTBiOThrdGJjWFEyNlE9PSIsInZhbHVlIjoiZmt5M2dURkZIbVM5aDgwRUs4Y0toYzBWUG5hdElHbjh1SmMyOThtcGEzQUU3V3o5ZEJrZFwvUW5kUXlGb2wyK1ciLCJtYWMiOiI3MzMxOGU2MTA1ZmFjMTQ2YjI0Yjk5NDgzYTA5NTdhZGQ5ODU2ZTllNGE5MjU3NGNkZWJlYWJiMzE0ZGU3ODgyIn0%3D; expires=Mon, 30-May-2022 10:40:27 GMT; Max-Age=7200; path=/; secure
Set-Cookie: laravel_session=eyJpdiI6ImhxcTlrWmdcL2dPOVJKRUQxeUtHMUNRPT0iLCJ2YWx1ZSI6IjlSRmtDSXBpeW9xN2pRaCtDMHFkUUxFNmRxXC9WajBRS0w4SkNDOEFZZU9hSmRKQWNmMGdDcVJrVE5Xa1pPRnkxIiwibWFjIjoiMmQ1MTE4NTY1ZDNlNDBlZjU2YTVlZGE1Mzg2YTAzMzk5NWQ5ZGI0NGE1YzRhYmNmZThkZjQ3ZDBkMzQ5ZGUxYiJ9; expires=Mon, 30-May-2022 10:40:27 GMT; Max-Age=7200; path=/; secure; httponly
X-XSS-Protection: 1; mode=block
X-Frame-Options: SAMEORIGIN

HTTP/2 200 
date: Mon, 30 May 2022 08:59:39 GMT
content-type: application/octet-stream
content-length: 13547466
etag: "fba7224fefcdaa4e384c3e25c7d2d303:1651512043.334007"
last-modified: Mon, 02 May 2022 17:17:14 GMT
server: AkamaiNetStorage
age: 5
accept-ranges: bytes

  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100   544    0   544    0     0   1325      0 --:--:-- --:--:-- --:--:--  1339
100 12.9M  100 12.9M    0     0  14.0M      0 --:--:-- --:--:-- --:--:-- 14.0M
archiveTempName: AcronisCyberProtectConnect_AgentForMac
archivePath: https://dl.acronis.com/u/acpc/AcronisCyberProtectConnectAgent-1.0-24671.pkg
Calculated archiveName: AcronisCyberProtectConnectAgent-1.0-24671.pkg
name: AcronisCyberProtectConnectAgent-1.0-24671
archiveExt: pkg
PKG found: AcronisCyberProtectConnectAgent-1.0-24671.pkg
Package investigation.
Team ID found for PKG: H629V387SY
For PKGs it's advised to find packageID for version checking, so extracting those
<pkg-ref id="agent" auth="root" packageIdentifier="com.nulana.rxagentmac" version="1.0.0" installKBytes="18543">#Agent.pkg</pkg-ref>
<pkg-ref id="daemon" auth="root" packageIdentifier="com.nulana.rxagentmac.daemon" version="1.0" installKBytes="9218">#Daemon.pkg</pkg-ref>
agent
com.nulana.rxagentmac
daemon
com.nulana.rxagentmac.daemon
Above is the possible packageIDs that can be used, and the correct one is probably one of those with a version number. More investigation might be needed to figure out correct packageID if several are displayed.
identifier: acroniscyberprotectconnectagent1024671

**********

Labels should be named in small caps, numbers 0-9, “-”, and “_”. No other characters allowed.

appNewVersion is often difficult to find. Can sometimes be found in the filename, sometimes as part of the download redirects, but also on a web page. See redirect and archivePath above if link contains information about this. That is a good place to start

acroniscyberprotectconnectagent1024671)
    name="AcronisCyberProtectConnectAgent-1.0-24671"
    type="pkg"
    packageID="agent
com.nulana.rxagentmac
daemon
com.nulana.rxagentmac.daemon"
    downloadURL="https://go.acronis.com/AcronisCyberProtectConnect_AgentForMac"
    appNewVersion=""
    expectedTeamID="H629V387SY"
    ;;

Above should be saved in a file with exact same name as label, and given extension “.sh”.
Put this file in folder “fragments/labels”.
```

We get a slightly different result, as this time we download a pkg (not an app).

For pkgs we can use `packageID` to identify the Bundle ID of the package, and see if that was installed. Different Bundle IDs in a pkg can have different versions, so we try to pick the Bundle ID with a matching version that we can find.

I will also investigate the download pkg with Suspicious Package.

I think it's a little dangerous that Acronis reused the old Bundle ID from Remotix pkg (com.nulana.rxagentmac) as the identifier of differently named app as well as use it for the pkg. I'm not sure what version number the old Remotix software had. Also rather strange that the Team ID is different from the previous Acronis package.

So I will rather use the version of the installed app, and that is named “Acronis Cyber Protect Connect Agent.app”, so our `name` variable should contain that without “.app”.

For the version, we need a slight change in the `sed` command:

```shell
curl -fsIL "https://go.acronis.com/AcronisCyberProtectConnect_AgentForMac" | grep -i "^location" | sed -E 's/.*AcronisCyberProtectConnectAgent-[0-9.]*-([0-9]*)\.pkg/\1/g' 
```

Then I would clean up the name of the label, and we get this result:

```shell
acroniscyberprotectconnectagent|\
remotixagent)
    name="Acronis Cyber Protect Connect Agent"
    type="pkg"
    downloadURL="https://go.acronis.com/AcronisCyberProtectConnect_AgentForMac"
    appNewVersion="$(curl -fsIL "$downloadURL" | grep -i "^location" | sed -E 's/.*AcronisCyberProtectConnectAgent-[0-9.]*-([0-9]*)\.pkg/\1/g')"
    versionKey="CFBundleVersion"
    expectedTeamID="H629V387SY"
    ;;
```

## Acronis Cyber Protect Connect Quick Assist

Again I start with `buildLabel.sh` and get a similar result as previous, also in regards to version. So we have this:

```shell
acroniscyberprotectconnectquickassist)
    name="Acronis Cyber Protect Connect Quick Assist"
    type="zip"
    downloadURL="https://go.acronis.com/AcronisCyberProtectConnect_QAforMac"
    appNewVersion=""
    expectedTeamID="ZU2TV78AA6"
    ;;
```

Again I looked in `Info.plist` and I trust the `CFBundleVersion` field better than the other. Version looks like the previous labels:

```shell
curl -fsIL "https://go.acronis.com/AcronisCyberProtectConnect_QAforMac" | grep -i "^location" | sed -E 's/.*AcronisCyberProtectConnectQuickAssist-[0-9.]*-([0-9]*)\.zip/\1/g'
```

So the full label is:

```shell
acroniscyberprotectconnectquickassist)
    name="Acronis Cyber Protect Connect Quick Assist"
    type="zip"
    downloadURL="https://go.acronis.com/AcronisCyberProtectConnect_QAforMac"
    appNewVersion="$(curl -fsIL "$downloadURL" | grep -i "^location" | sed -E 's/.*AcronisCyberProtectConnectQuickAssist-[0-9.]*-([0-9]*)\.zip/\1/g')"
    versionKey="CFBundleVersion"
    expectedTeamID="ZU2TV78AA6"
    ;;
```

## `valuesfromarguments` label

until we can inlcude these new labels in a new release, the only way to use these is to call Installomator with the label `valuesfromarguments` and then give all the variables as arguments in the call.

It's a bit cumbersome as we have to escape spaces and quotes.

For Acronis Cyber Protect Connect Agent we get this command:

```shell
installomator.sh valuesfromarguments name=\"Acronis\ Cyber\ Protect\ Connect\ Agent\" type=pkg downloadURL=https://go.acronis.com/AcronisCyberProtectConnect_AgentForMac appNewVersion=24671 expectedTeamID=H629V387SY
```

This way the version have to be updated manually.

When Installomator runs it gives this output in the beginning:

```
2022-05-30 16:13:31 : WARN  : valuesfromarguments : setting variable from argument name="Acronis Cyber Protect Connect Agent"
2022-05-30 16:13:31 : WARN  : valuesfromarguments : setting variable from argument type=pkg
2022-05-30 16:13:31 : WARN  : valuesfromarguments : setting variable from argument downloadURL=https://go.acronis.com/AcronisCyberProtectConnect_AgentForMac
2022-05-30 16:13:31 : WARN  : valuesfromarguments : setting variable from argument appNewVersion=24671
2022-05-30 16:13:31 : WARN  : valuesfromarguments : setting variable from argument expectedTeamID=ZU2TV78AA6
2022-05-30 16:13:31 : WARN  : valuesfromarguments : setting variable from argument DEBUG=2
2022-05-30 16:13:31 : REQ   : valuesfromarguments : ################## Start Installomator v. 9.2, date 2022-05-16
2022-05-30 16:13:31 : INFO  : valuesfromarguments : ################## Version: 9.2
2022-05-30 16:13:31 : INFO  : valuesfromarguments : ################## Date: 2022-05-16
2022-05-30 16:13:31 : INFO  : valuesfromarguments : ################## valuesfromarguments
```

