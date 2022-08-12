# Barco ClickShare

In order to present your screen to a Barco video solution you most often need the ClickShare software, that can also be downloaded from here:

https://www.barco.com/en/clickshare/app

## Procedure

### URL from download page and `buildLabel.sh`

On the download page for macOS, I get this link:

https://www.barco.com/services/website/en/TdeFiles/Download?FileNumber=R3306192&TdeType=3&MajorVersion=04&MinorVersion=21&PatchVersion=00&BuildVersion=016&ShowDownloadPage=False

Put this through `buildLabel.sh`:

```shell
➜  Downloads /Users/st/Documents/GitHub/Installomator/utils/buildLabel.sh "https://www.barco.com/services/website/en/TdeFiles/Download?FileNumber=R3306192&TdeType=3&MajorVersion=04&MinorVersion=21&PatchVersion=00&BuildVersion=016&ShowDownloadPage=False"          
Changing directory to /Users/st/Downloads/2022-05-27-14-09-06
Working dir: /Users/st/Downloads/2022-05-27-14-09-06
Downloading https://www.barco.com/services/website/en/TdeFiles/Download?FileNumber=R3306192&TdeType=3&MajorVersion=04&MinorVersion=21&PatchVersion=00&BuildVersion=016&ShowDownloadPage=False
Download?FileNumber=R3306192&TdeType=3&MajorVersion=04&MinorVersion=21&PatchVersion=00&BuildVersion=016&ShowDownloadPage=False
Redirecting to (maybe this can help us with version):
HTTP/2 302 
date: Fri, 27 May 2022 12:09:06 GMT
content-type: text/html; charset=utf-8
content-length: 357
cache-control: no-cache, no-store
pragma: no-cache
expires: -1
location: https://barcoprdwebsitefs.azureedge.net/barcoprdfs/Data/secure/downloads/tde/Active/SoftwareFiles/ApplicationSoftware/R3306192_37_ApplicationSw.zip?gW259MFgNA_bUGWLmHh7DajjQ-JNrC-6luyllGsuV85VnMXvP5lsVmw2QZAzUgXvwfibZr1GZsrfbgxasKDsUKdA7KDD
strict-transport-security: max-age=31536000
referrer-policy: same-origin
x-content-type-options: nosniff
x-frame-options: sameorigin
x-xss-protection: 1; mode=block
expect-ct: max-age=86400, enforce
content-security-policy: default-src https: data: blob: mediastream: wss://*.hotjar.com wss://*.intercom.io 'unsafe-eval' 'unsafe-inline'
set-cookie: user_country=dk; path=/; secure; SameSite=Lax
request-context: appId=cid-v1:06c0dfc8-5207-439e-9678-680612707bc8
access-control-expose-headers: Request-Context
x-ua-compatible: IE=edge,chrome=1

  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100   357  100   357    0     0   1406      0 --:--:-- --:--:-- --:--:--  1463
100  108M  100  108M    0     0  14.0M      0  0:00:07  0:00:07 --:--:-- 13.4M
archiveTempName: Download?FileNumber=R3306192&TdeType=3&MajorVersion=04&MinorVersion=21&PatchVersion=00&BuildVersion=016&ShowDownloadPage=False
archivePath: https://barcoprdwebsitefs.azureedge.net/barcoprdfs/Data/secure/downloads/tde/Active/SoftwareFiles/ApplicationSoftware/R3306192_37_ApplicationSw.zip?k-HYIthh5GNyXMQ1pKhD2HbhKAY60ZJXfgLMMTWQzrhlmYeyaOfOXvzxYvh1gnTLw5-UWg98a7SFdrQ677c6eruMmsWw
Calculated archiveName: R3306192_37_ApplicationSw.zip
name: R3306192_37_ApplicationSw
archiveExt: zip
Compressed file found
Disk image found: /Users/st/Downloads/2022-05-27-14-09-06/ClickShare_Setup.dmg
archiveExt: dmgInZip
DMG investigation.
Mounting /Users/st/Downloads/2022-05-27-14-09-06/ClickShare_Setup.dmg
Mounted: /Volumes/ClickShare Client
App found: /Volumes/ClickShare Client/ClickShare.app
Application investigation.
Team ID found for app: P6CDJZR997
"disk6" ejected.
identifier: clickshare

**********

Labels should be named in small caps, numbers 0-9, “-”, and “_”. No other characters allowed.

appNewVersion is often difficult to find. Can sometimes be found in the filename, sometimes as part of the download redirects, but also on a web page. See redirect and archivePath above if link contains information about this. That is a good place to start

clickshare)
    name="ClickShare"
    type="appInDmgInZip"
    downloadURL="https://www.barco.com/services/website/en/TdeFiles/Download?FileNumber=R3306192&TdeType=3&MajorVersion=04&MinorVersion=21&PatchVersion=00&BuildVersion=016&ShowDownloadPage=False"
    appNewVersion=""
    expectedTeamID="P6CDJZR997"
    ;;

Above should be saved in a file with exact same name as label, and given extension “.sh”.
Put this file in folder “fragments/labels”.
```

So the `downloadURL` and `appNewVersion` cannot be used from here, so we have to isolate them better.

### Download link isolation

Let's try to isolate that URL from the above page. I would say that “FileNumber” is an important part of the URL. Possibly we have the same FileNumber for every download, but it could also be a version.

I try:

```html
➜  curl -fs https://www.barco.com/en/clickshare/app | grep FileNumber
                            <a href="/services/website/en/TdeFiles/Download?FileNumber=R3306183&amp;TdeType=3&amp;MajorVersion=04&amp;MinorVersion=21&amp;PatchVersion=00&amp;BuildVersion=016&amp;ShowDownloadPage=False" class="btn btn-primary btn--icon btn--arrow" data-downloadtype="Application Software" data-businesstype="technical" data-bind="click: downloadApp">
                            <a href="/services/website/en/TdeFiles/Download?FileNumber=R3306192&amp;TdeType=3&amp;MajorVersion=04&amp;MinorVersion=21&amp;PatchVersion=00&amp;BuildVersion=016&amp;ShowDownloadPage=False" class="btn btn-primary btn--icon btn--arrow" data-downloadtype="Application Software" data-businesstype="technical" data-bind="click: downloadApp">
                            If your download didn't complete please <a href='/services/website/en/TdeFiles/Download?FileNumber=R3306183&TdeType=3&MajorVersion=04&MinorVersion=21&PatchVersion=00&BuildVersion=016&ShowDownloadPage=False' data-downloadtype='Application Software' data-businesstype='technical' data-bind='click: downloadApp'>try again</a>.
                            If your download didn't complete please <a href='/services/website/en/TdeFiles/Download?FileNumber=R3306192&TdeType=3&MajorVersion=04&MinorVersion=21&PatchVersion=00&BuildVersion=016&ShowDownloadPage=False' data-downloadtype='Application Software' data-businesstype='technical' data-bind='click: downloadApp'>try again</a>.
```

We see that URLs does not contain a hostname, which means we should repeat “https://www.barco.com” in front of the URL we get.

### Alternative 1

Maybe we can be certain the value for FileNumber is the number for the Mac software, and then this is the easiest isolation:

```html
➜  curl -fs https://www.barco.com/en/clickshare/app | grep "FileNumber=R3306192"
                            <a href="/services/website/en/TdeFiles/Download?FileNumber=R3306192&amp;TdeType=3&amp;MajorVersion=04&amp;MinorVersion=21&amp;PatchVersion=00&amp;BuildVersion=016&amp;ShowDownloadPage=False" class="btn btn-primary btn--icon btn--arrow" data-downloadtype="Application Software" data-businesstype="technical" data-bind="click: downloadApp">
                            If your download didn't complete please <a href='/services/website/en/TdeFiles/Download?FileNumber=R3306192&TdeType=3&MajorVersion=04&MinorVersion=21&PatchVersion=00&BuildVersion=016&ShowDownloadPage=False' data-downloadtype='Application Software' data-businesstype='technical' data-bind='click: downloadApp'>try again</a>.
```

And we can just return the first line with `head -1`.

```shell
➜  curl -fs https://www.barco.com/en/clickshare/app | grep "FileNumber=R3306192" | head -1
                            <a href="/services/website/en/TdeFiles/Download?FileNumber=R3306192&amp;TdeType=3&amp;MajorVersion=04&amp;MinorVersion=21&amp;PatchVersion=00&amp;BuildVersion=016&amp;ShowDownloadPage=False" class="btn btn-primary btn--icon btn--arrow" data-downloadtype="Application Software" data-businesstype="technical" data-bind="click: downloadApp">
```

With a result like that, I think it would be easiest to convert quotation marks to new lines with `tr '"' "\n"`, and use `grep` again to isolate the “FileNumber”:

```shell
➜  curl -fs https://www.barco.com/en/clickshare/app | grep "FileNumber=R3306192" | head -1 | tr '"' "\n" | grep "FileNumber"
/services/website/en/TdeFiles/Download?FileNumber=R3306192&amp;TdeType=3&amp;MajorVersion=04&amp;MinorVersion=21&amp;PatchVersion=00&amp;BuildVersion=016&amp;ShowDownloadPage=False
```

So now we have the URL:

```shell
downloadURL="https://www.barco.com$( curl -fs https://www.barco.com/en/clickshare/app | grep "FileNumber=R3306192" | head -1 | tr '"' "\n" | grep "FileNumber" )"
```

### Alternative 2

If the FileNumber cannot be trusted, we have to start finding the macOS section on the page, and dump some lines after that (I begin with 10):

```html
➜  ~ curl -fs https://www.barco.com/en/clickshare/app | grep -A10 macOS           
                    <h1 class="c-cs-app-download__title c-cs-app-download-text-align-left--md">Download the ClickShare<br/>macOS application</h1>
                    <div class="c-cs-app-download__btn-container c-cs-app-download-text-align-left--md">
                            <a href="/services/website/en/TdeFiles/Download?FileNumber=R3306192&amp;TdeType=3&amp;MajorVersion=04&amp;MinorVersion=21&amp;PatchVersion=00&amp;BuildVersion=016&amp;ShowDownloadPage=False" class="btn btn-primary btn--icon btn--arrow" data-downloadtype="Application Software" data-businesstype="technical" data-bind="click: downloadApp">
                                Download now!
                            </a>
                    </div>
                    <div class="c-cs-app-download__info c-cs-app-download-text-align-left--md">
                        Do you also want to enjoy wireless conferencing via the ClickShare App? Install the MSI-file and ask your IT administrator for additional right if needed. - <a href="https://www.barco.com/api/sitecore/tdefiles/software?filenumber=r3306194" >More info</a>
                    </div>
                </div>
            </div>
--
                <div class="c-cs-app-download__os-option__text__title">For macOS</div>
                <div class="c-cs-app-download__os-option__text__sub-title small">Requires macOS 10.12 or higher</div>
            </div>
        </div>
    </div>

                    <div class="col-md-4 col-xl-3">
        <div class="c-cs-app-download__os-option" data-bind="click: function() { changeOS('MOBILE') }, css :{'c-cs-app-download__os-option--active' : selectedOS() == 'MOBILE'}">
            <i class="c-cs-app-download__os-option__icon fa fa-mobile"></i>
            <div class="c-cs-app-download__os-option__text">
                <div class="c-cs-app-download__os-option__text__title">For Mobile</div>
                <div class="c-cs-app-download__os-option__text__sub-title small">Available in App Store or Google Play</div>
```

We actually get the URL before line 10 from the first "macOS", so what about this:

```html
➜  curl -fs https://www.barco.com/en/clickshare/app | grep -A6 "macOS" | grep "FileNumber"
                            <a href="/services/website/en/TdeFiles/Download?FileNumber=R3306192&amp;TdeType=3&amp;MajorVersion=04&amp;MinorVersion=21&amp;PatchVersion=00&amp;BuildVersion=016&amp;ShowDownloadPage=False" class="btn btn-primary btn--icon btn--arrow" data-downloadtype="Application Software" data-businesstype="technical" data-bind="click: downloadApp">
```

I will then convert quotation marks to new lines using `tr '"' "\n"` and `grep` for FileNumber again:

```shell
➜  curl -fs https://www.barco.com/en/clickshare/app | grep -A6 "macOS" | grep "FileNumber" | tr '"' "\n" | grep "FileNumber"
/services/website/en/TdeFiles/Download?FileNumber=R3306192&amp;TdeType=3&amp;MajorVersion=04&amp;MinorVersion=21&amp;PatchVersion=00&amp;BuildVersion=016&amp;ShowDownloadPage=False
```

So now we have the URL:

```shell
downloadURL="https://www.barco.com$( curl -fs "https://www.barco.com/en/clickshare/app" | grep -A6 -i "macos" | grep -i "FileNumber" | tr '"' "\n" | grep -i "FileNumber" )"
```

### Isolation of version

Could the `MajorVersion`, `MinorVersion`, `PatchVersion` and `BuildVersion` be part of the version?

How does the `/Applications/ClickShare.app/Contents/Info.plist` file look in the app?:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>BuildMachineOSBuild</key>
	<string>20D64</string>
	<key>CFBundleDevelopmentRegion</key>
	<string>en</string>
	<key>CFBundleExecutable</key>
	<string>ClickShare</string>
	<key>CFBundleIconFile</key>
	<string>icon.icns</string>
	<key>CFBundleIdentifier</key>
	<string>com.barco.clickshare.updater</string>
	<key>CFBundleInfoDictionaryVersion</key>
	<string>6.0</string>
	<key>CFBundleName</key>
	<string>ClickShare</string>
	<key>CFBundlePackageType</key>
	<string>APPL</string>
	<key>CFBundleShortVersionString</key>
	<string>4.21.0-b16</string>
	<key>CFBundleSupportedPlatforms</key>
	<array>
		<string>MacOSX</string>
	</array>
	<key>CFBundleVersion</key>
	<string>1</string>
	<key>DTCompiler</key>
	<string>com.apple.compilers.llvm.clang.1_0</string>
	<key>DTPlatformBuild</key>
	<string>12D4e</string>
	<key>DTPlatformName</key>
	<string>macosx</string>
	<key>DTPlatformVersion</key>
	<string>11.1</string>
	<key>DTSDKBuild</key>
	<string>20C63</string>
	<key>DTSDKName</key>
	<string>macosx11.1</string>
	<key>DTXcode</key>
	<string>1240</string>
	<key>DTXcodeBuild</key>
	<string>12D4e</string>
	<key>LSBackgroundOnly</key>
	<string>1</string>
	<key>LSMinimumSystemVersion</key>
	<string>10.12</string>
	<key>NSHumanReadableCopyright</key>
	<string>Copyright © 2019 Barco. All rights reserved.</string>
	<key>NSMainStoryboardFile</key>
	<string>Main</string>
	<key>NSPrincipalClass</key>
	<string>NSApplication</string>
</dict>
</plist>
```

Especially `CFBundleShortVersionString`:

```xml
	<key>CFBundleShortVersionString</key>
	<string>4.21.0-b16</string>
```

From the above Version-parameters in the URL, I can see a pattern here. How can we isolate those numbers?

Let's start by isolating the Version-parameters from the URL with `sed`:

```shell
➜  echo "https://www.barco.com/services/website/en/TdeFiles/Download?FileNumber=R3306192&amp;TdeType=3&amp;MajorVersion=04&amp;MinorVersion=21&amp;PatchVersion=00&amp;BuildVersion=016&amp;ShowDownloadPage=False" | sed -E 's/.*(MajorVersion.*BuildVersion=[0-9]*).*/\1/'
MajorVersion=04&amp;MinorVersion=21&amp;PatchVersion=00&amp;BuildVersion=016
```

`sed` is rather advanced in this case, as I want to use regex to isolate the part, so `-E` is necessary. `sed` can replace something found with some other thing (like `'s/search/replace/'`), or can only return what it has found, and with regex it will isolate parts when using parentheses (like `-E 's/search(text[0-9]*)some-other-thing/\1/'`). 

So the part `.*(MajorVersion.*BuildVersion=[0-9]*).*` will for `.*` match anything, and then we want to identify the stuff in the parentheses, including numbers with `[0-9]*`. The identified part in the parentheses will be numbered, and we only want to return the firs occourance with `\1`.

Here we want to remove the `&amp` occurrences, which we can do with `sed` as well:

```shell
➜  echo "https://www.barco.com/services/website/en/TdeFiles/Download?FileNumber=R3306192&amp;TdeType=3&amp;MajorVersion=04&amp;MinorVersion=21&amp;PatchVersion=00&amp;BuildVersion=016&amp;ShowDownloadPage=False" | sed -E 's/.*(MajorVersion.*BuildVersion=[0-9]*).*/\1/' | sed 's/&amp//g'
MajorVersion=04;MinorVersion=21;PatchVersion=00;BuildVersion=016
```

This time I use `g` in the end of the `sed` part, in order to make the search global, and continue making search and replace even though it already found something. That we we get all `&amp` removed.

The result is now a shell line we can evaluate. Let's use the `eval` command to set these variables:

```shell
➜  eval "$( echo "https://www.barco.com/services/website/en/TdeFiles/Download?FileNumber=R3306192&amp;TdeType=3&amp;MajorVersion=04&amp;MinorVersion=21&amp;PatchVersion=00&amp;BuildVersion=016&amp;ShowDownloadPage=False" | sed -E 's/.*(MajorVersion.*BuildVersion=[0-9]*).*/\1/' | sed 's/&amp//g' )"
```

But we have to convert the numbers to real numbers and not have preceding 0s in the values in order to get a full match with “4.21.0-b16”. 

This can probably be done in other ways, but I choose to add 1 and subtract 1 from each of these variables to make sure only a short number is left. And then we have to echo it out:

```shell
➜  eval "$( echo "https://www.barco.com/services/website/en/TdeFiles/Download?FileNumber=R3306192&amp;TdeType=3&amp;MajorVersion=04&amp;MinorVersion=21&amp;PatchVersion=00&amp;BuildVersion=016&amp;ShowDownloadPage=False" | sed -E 's/.*(MajorVersion.*BuildVersion=[0-9]*).*/\1/' | sed 's/&amp//g' )" ; ((MajorVersion++)) ; ((MajorVersion--)); ((MinorVersion++)) ; ((MinorVersion--)); ((PatchVersion++)) ; ((PatchVersion--)); ((BuildVersion++)) ; ((BuildVersion--)); echo "${MajorVersion}.${MinorVersion}.${PatchVersion}-b${BuildVersion}"
4.21.0-b16
```

Now we have the version:

```shell
appNewVersion="$(eval "$( echo $downloadURL | sed -E 's/.*(MajorVersion.*BuildVersion=[0-9]*).*/\1/' | sed 's/&amp//g' )" ; ((MajorVersion++)) ; ((MajorVersion--)); ((MinorVersion++)) ; ((MinorVersion--)); ((PatchVersion++)) ; ((PatchVersion--)); ((BuildVersion++)) ; ((BuildVersion--)); echo "${MajorVersion}.${MinorVersion}.${PatchVersion}-b${BuildVersion}")"
```

### Final label

Combining the first output from `buildLabel.sh` with our isolation of download link and version, we can make this:

```shell
clickshare)
    name="ClickShare"
    type="appInDmgInZip"
    downloadURL="https://www.barco.com$( curl -fs "https://www.barco.com/en/clickshare/app" | grep -A6 -i "macos" | grep -i "FileNumber" | tr '"' "\n" | grep -i "FileNumber" )"
    appNewVersion="$(eval "$( echo $downloadURL | sed -E 's/.*(MajorVersion.*BuildVersion=[0-9]*).*/\1/' | sed 's/&amp//g' )" ; ((MajorVersion++)) ; ((MajorVersion--)); ((MinorVersion++)) ; ((MinorVersion--)); ((PatchVersion++)) ; ((PatchVersion--)); ((BuildVersion++)) ; ((BuildVersion--)); echo "${MajorVersion}.${MinorVersion}.${PatchVersion}-b${BuildVersion}")"
    expectedTeamID="P6CDJZR997"
    ;;
```
