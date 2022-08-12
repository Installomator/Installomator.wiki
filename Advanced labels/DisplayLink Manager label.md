# DisplayLink Manager

If you need an M1 Mac to support external USB-C monitors or docks, we need this software:

https://www.synaptics.com/products/displaylink-graphics/downloads/macos

On this page the latest version number is shown next to the link to download the software (but that actually takes us to a different page to approve terms and conditions, and then we get a link to download).

## Download link

If I hoover over the download link, I can see the text “filetype=exe”. I also notice a number, and maybe that could be related to the release, so I wouldn’t `grep` for that (with case insensitive `-i`). I write in Terminal:
```shell
curl -fs https://www.synaptics.com/products/displaylink-graphics/downloads/macos | grep -i "filetype=exe"
```

```
        <a href="/node/4616?filetype=exe" class="download-link">Download</a><br>
        <a href="/node/4366?filetype=exe" class="download-link">Download</a><br>
        <a href="/node/4146?filetype=exe" class="download-link">Download</a><br>
        <a href="/node/4111?filetype=exe" class="download-link">Download</a><br>
        <a href="/node/4041?filetype=exe" class="download-link">Download</a><br>
        <a href="/node/3846?filetype=exe" class="download-link">Download</a><br>
        <a href="/node/3816?filetype=exe" class="download-link">Download</a><br>
        <a href="/node/3821?filetype=exe" class="download-link">Download</a><br>
        <a href="/node/3456?filetype=exe" class="download-link">Download</a><br>
        <a href="/node/3741?filetype=exe" class="download-link">Download</a><br>
        <a href="/node/3256?filetype=exe" class="download-link">Download</a><br>
        <a href="/node/3246?filetype=exe" class="download-link">Download</a><br>
        <a href="/node/2626?filetype=exe" class="download-link">Download</a><br>
        <a href="/node/2561?filetype=exe" class="download-link">Download</a><br>
        <a href="/node/2451?filetype=exe" class="download-link">Download</a><br>
        <a href="/node/2206?filetype=exe" class="download-link">Download</a><br>
        <a href="/node/2161?filetype=exe" class="download-link">Download</a><br>
        <a href="/node/2151?filetype=exe" class="download-link">Download</a><br>
        <a href="/node/2956?filetype=exe" class="download-link">Download</a><br>
        <a href="/node/2456?filetype=exe" class="download-link">Download</a><br>
        <a href="/node/2326?filetype=exe" class="download-link">Download</a><br>
        <a href="/node/2276?filetype=exe" class="download-link">Download</a><br>
        <a href="/node/2211?filetype=exe" class="download-link">Download</a><br>
```

I get all the releases in the output, so I only want the top result (with `grep -m 1` we only get the first result):

```shell
curl -fs https://www.synaptics.com/products/displaylink-graphics/downloads/macos | grep -m 1 -i "filetype=exe"
```

```
        <a href="/node/4616?filetype=exe" class="download-link">Download</a><br>
```

Then I have to isolate the URL path part, and that is the second part after the `"`:

```shell
curl -fs https://www.synaptics.com/products/displaylink-graphics/downloads/macos | grep -m 1 -i "filetype=exe" | cut -d '"' -f2
```

```
/node/4616?filetype=exe
```

Back on the homepage when I click the link, it was redirected to another URL, so how can we check that? What download do we get from clicking this link?

We write in Terminal:
```shell
curl -fsIL "https://www.synaptics.com/node/4616?filetype=exe"
```

```
HTTP/2 301
server: nginx
date: Tue, 21 Jun 2022 21:15:51 GMT
content-type: text/html; charset=UTF-8
content-length: 32043
location: https://www.synaptics.com/products/displaylink-graphics/downloads/macos-connectivity-1.7?filetype=exe
x-drupal-route-normalizer: 1
x-ua-compatible: IE=edge
content-language: en
x-content-type-options: nosniff
x-frame-options: SAMEORIGIN
permissions-policy: interest-cohort=()
expires: Sun, 19 Nov 1978 05:00:00 GMT
x-generator: Drupal 9 (https://www.drupal.org)
x-drupal-cache: HIT
x-request-id: v-2ce1763a-f1a7-11ec-b882-1baabfda5bdd
x-ah-environment: prod
cache-control: max-age=900, public
age: 66
via: varnish
x-cache: HIT
x-cache-hits: 8

HTTP/2 200
server: nginx
date: Tue, 21 Jun 2022 21:15:52 GMT
content-type: text/html; charset=UTF-8
cache-control: must-revalidate, no-cache, private
x-drupal-dynamic-cache: UNCACHEABLE
link: <https://www.synaptics.com/products/displaylink-graphics/downloads/macos-connectivity-1.7>; rel="canonical"
link: <https://www.synaptics.com/products/displaylink-graphics/downloads/macos-connectivity-1.7>; rel="alternate"; hreflang="en"
x-ua-compatible: IE=edge
content-language: en
x-content-type-options: nosniff
x-frame-options: SAMEORIGIN
permissions-policy: interest-cohort=()
expires: Sun, 19 Nov 1978 05:00:00 GMT
x-generator: Drupal 9 (https://www.drupal.org)
vary: Accept-Encoding
x-request-id: v-546cdc94-f1a7-11ec-88de-6372ddaa64f7
x-ah-environment: prod
age: 0
via: varnish
x-cache: MISS
accept-ranges: bytes
```

Redirects are typically a location-header. Some server has capital L in Location, other write location, so we isolate that line:

```shell
curl -fsIL "https://www.synaptics.com/node/4616?filetype=exe" | grep -i "^location"
```

```
location: https://www.synaptics.com/products/displaylink-graphics/downloads/macos-connectivity-1.7?filetype=exe
```

Here I need the URL isolated after the white-space (usually I would do that with `cut -w -f2` for isolating the 2. part after the whitespace, but this server return a carriage return in the end of the URL, and we cannot use that, so instead I use `grep`):

```shell
curl -fsIL "https://www.synaptics.com/node/4616?filetype=exe" | grep -i "^location" | grep -o "https.*exe"
```

```
https://www.synaptics.com/products/displaylink-graphics/downloads/macos-connectivity-1.7?filetype=exe
```

### 1. nested URL

Until now we can put these two investigations together and get one line:

```shell
curl -fsIL "https://www.synaptics.com$(curl -fs https://www.synaptics.com/products/displaylink-graphics/downloads/macos | grep -m 1 -i "filetype=exe" | cut -d '"' -f2)" | grep -i "^location" | grep -o "https.*exe"
```

It works:

[https://www.synaptics.com/products/displaylink-graphics/downloads/macos-connectivity-1.7?filetype=exe](https://www.synaptics.com/products/displaylink-graphics/downloads/macos-connectivity-1.7?filetype=exe)


### Continue download

On this page we need to investigate if the pkg is here:

```shell
curl -fs "https://www.synaptics.com/products/displaylink-graphics/downloads/macos-connectivity-1.7?filetype=exe" | grep -i ".pkg"
```

```
          <a class="no-link" href="/sites/default/files/exe_files/2022-05/DisplayLink%20Manager%20Graphics%20Connectivity1.7-EXE.pkg" download>Accept</a>
```

Then I would suggest to get the `href`-part out as that is connected to the link. The link does not begin with `https`, so I think we should use `href` instead to isolate the URL best. We could go for the 4. quotation mark on the line, but what if lines are changed on the home page? Then html would still render, but quotation mark will be wrong, so I would do this:

```shell
curl -fs "https://www.synaptics.com/products/displaylink-graphics/downloads/macos-connectivity-1.7?filetype=exe" | grep -i ".pkg" | grep -io "href=.*\.pkg"
```

```
href="/sites/default/files/exe_files/2022-05/DisplayLink%20Manager%20Graphics%20Connectivity1.7-EXE.pkg
```

Then I can get the second part after the quotation mark:

```shell
curl -fs "https://www.synaptics.com/products/displaylink-graphics/downloads/macos-connectivity-1.7?filetype=exe" | grep -i ".pkg" | grep -io "href=.*\.pkg" | cut -d '"' -f2
```

```
/sites/default/files/exe_files/2022-05/DisplayLink%20Manager%20Graphics%20Connectivity1.7-EXE.pkg
```

### 2. nested URL

Again I want a one-liner, so I replace the URL in the above line, with the previous output:

```shell
curl -fs "$(curl -fsIL "https://www.synaptics.com$(curl -fs https://www.synaptics.com/products/displaylink-graphics/downloads/macos | grep -m 1 -i "filetype=exe" | cut -d '"' -f2)" | grep -i "^location" | grep -o "https.*exe")" | grep -i ".pkg" | grep -io "href=.*\.pkg" | cut -d '"' -f2
```

That gives us this URL:
[/sites/default/files/exe_files/2022-05/DisplayLink%20Manager%20Graphics%20Connectivity1.7-EXE.pkg](/sites/default/files/exe_files/2022-05/DisplayLink%20Manager%20Graphics%20Connectivity1.7-EXE.pkg)

### Finishing download link

So we need the server domain in front of that:
[https://www.synaptics.com/sites/default/files/exe_files/2022-05/DisplayLink%20Manager%20Graphics%20Connectivity1.7-EXE.pkg](https://www.synaptics.com/sites/default/files/exe_files/2022-05/DisplayLink%20Manager%20Graphics%20Connectivity1.7-EXE.pkg)

**This is the download link!**

### `buildLabel.sh`

Let us put that through `buildLabel.sh`:

```shell
/Users/st/Documents/GitHub/Installomator/utils/buildLabel.sh https://www.synaptics.com/sites/default/files/exe_files/2022-02/DisplayLink%20Manager%20Graphics%20Connectivity1.7-EXE.pkg
```
We get this label output:
```shell
displaylinkmanagergraphicsconnectivity17exe)
    name="DisplayLink%20Manager%20Graphics%20Connectivity1.7-EXE"
    type="pkg"
    packageID="com.displaylink.displaylinkmanagerapp"
    downloadURL="https://www.synaptics.com/sites/default/files/exe_files/2022-02/DisplayLink%20Manager%20Graphics%20Connectivity1.7-EXE.pkg"
    appNewVersion=""
    expectedTeamID="73YQY62QM3"
    ;;
```

## Version

What is the latest version?

We notised the “Release:” text on the download page, let’s `grep` for that:

```shell
curl -fsL https://www.displaylink.com/downloads/macos | grep -i "Release:"
```

Again I get the release list and we only want the top result:

```shell
curl -fsL https://www.displaylink.com/downloads/macos | grep -m 1 -i "Release:"
```

To isolate the version, I could take the 2nd part counting spaces:

```shell
curl -fsL https://www.displaylink.com/downloads/macos | grep -m 1 -i "Release:" | cut -w -f2
```

I think I would make it a bit more secure if I use `sed` to isolate the version number, like for handling the possibility that line changes were different or other spaces were added on the page:

```shell
curl -fsL https://www.displaylink.com/downloads/macos | grep -m 1 -i "Release:" | sed -E 's/.*Release\: ([0-9.]*) .*/\1/'
```

```
1.7
```

Maybe we should have taken the version from the download URL:

```shell
echo "https://www.synaptics.com/sites/default/files/exe_files/2022-02/DisplayLink%20Manager%20Graphics%20Connectivity1.7-EXE.pkg" | sed -E 's/.*DisplayLink%20Manager%20Graphics%20Connectivity([0-9.]*)-.*/\1/'
```

```
1.7
```

## Label design

We got the `downloadURL` and the `appNewVersion`, so with a bit of cleaning, our label will be this:

```shell
displaylinkmanagergraphicsconnectivity)
    name="DisplayLink Manager Graphics Connectivity"
    type="pkg"
    packageID="com.displaylink.displaylinkmanagerapp"
    downloadURL="https://www.synaptics.com$(curl -fs "$(curl -fsIL "https://www.synaptics.com$(curl -fs https://www.synaptics.com/products/displaylink-graphics/downloads/macos | grep -m 1 -i "filetype=exe" | cut -d '"' -f2)" | grep -i "^location" | grep -o "https.*exe")" | grep -i ".pkg" | grep -io "href=.*\.pkg" | cut -d '"' -f2)"
    appNewVersion="$(curl -fsL https://www.displaylink.com/downloads/macos | grep -m 1 -i "Release:" | sed -E 's/.*Release\: ([0-9.]*) .*/\1/')"
    appNewVersion="$(echo "$downloadURL" | sed -E 's/.*DisplayLink%20Manager%20Graphics%20Connectivity([0-9.]*)-.*/\1/')"
    expectedTeamID="73YQY62QM3"
    ;;
```

<div style="page-break-after: always"></div>

# LoginExtension to DisplayLink

They also have a LaunchAgent installer if you want the software to automatically open when the users login.

Download link is this:

https://www.displaylink.com/downloads/macos_extension

Let's see what `buildLabel.sh` can do:

```shell
/Users/st/Documents/GitHub/Installomator/utils/buildLabel.sh https://www.displaylink.com/downloads/macos_extension
```

From that we get this label:

```shell
displaylinksoftwareuninstaller)
    name="DisplayLink Software Uninstaller"
    type="dmg"
    downloadURL="https://www.displaylink.com/downloads/macos_extension"
    appNewVersion=""
    expectedTeamID="73YQY62QM3"
    ;;
```

“Uninstaller”? I was expecting a pkg to install the LaunchAgent… We have to manually look into this dmg…

Other than that we did not get much out of the `buildLabel.sh` output, like no version or anything. The URL did redirect to this:

https://www.synaptics.com/sites/default/files/exe_files/2021-02/macOS%20App%20LoginExtension-EXE.dmg

But that's not changing anything for us.

## What’s in the DMG?

If we manually open the dmg, we have this:

```shell
% ls -l /Volumes/DisplayLinkLoginScreenExtension 
total 536
-rw-r--r--@ 1 st  staff   68576 May 24  2021 Background.png
drwxr-xr-x  3 st  staff     102 May 24  2021 DisplayLink Software Uninstaller.app
-rw-r--r--  1 st  staff  203787 May 24  2021 DisplayLinkLoginScreenExtension.pkg
```

So there actually is an uninstaller app, but we wanted the pkg.

So we get this label for the LaunchAgent installer:

```shell
displaylinkmanagerloginscreenextensions)
    name="DisplayLinkLoginScreenExtension"
    type="pkg"
    downloadURL="https://www.displaylink.com/downloads/macos_extension"
    appNewVersion=""
    expectedTeamID="73YQY62QM3"
    blockingProcesses=( NONE )
    ;;
```



# Uninstall DisplayLink Manager

We say that there was an uninstaller on the dmg we downloaded previously. Maybe that uninstaller contains a tool we can use for uninstalling.

I have investigated the App bundle, and notised this binary in the Resources folder:

```shell
"/Volumes/DisplayLinkLoginScreenExtension/DisplayLink Software Uninstaller.app/Contents/Resources/dluninstall"
```

The binary is actually a `bash` script that can remove the software either `full` or `partial`, by giving arguments.

That script be our `CLIInstaller`. From the documentation we have this:

> If the downloaded dmg is an installer that we can call using CLI, we can use these two variables for what to call.
>
> We need to define `name` for the installed app (to be version checked), as well as `installerTool` for the installer app (if named differently than `name`. Installomator will add the path to the folder/disk image with the binary, and it will be called like this:
>
> `$CLIInstaller $CLIArguments`
>
> For most installations `CLIInstaller` should contain the `installerTool` for the CLI call (if it’s the same).
>
> We can support a whole range of other software titles by implementing this.

We don't need to use `installerTool` variable, as our `name` variable is the same as the name of the uninstaller app.

So `CLIInstaller="DisplayLink Software Uninstaller.app/Contents/Resources/dluninstall"` should help us (as we include the name of the installer tool as described), and `CLIArguments=( full )` for a full removal.

So we get this label for the uninstaller:

```shell
displaylinksoftwareuninstaller)
    name="DisplayLink Software Uninstaller"
    type="dmg"
    downloadURL="https://www.displaylink.com/downloads/macos_extension"
    appNewVersion=""
    expectedTeamID="73YQY62QM3"
    CLIInstaller="DisplayLink Software Uninstaller.app/Contents/Resources/dluninstall"
    CLIArguments=( full )
    blockingProcesses=( NONE )
    ;;
```

