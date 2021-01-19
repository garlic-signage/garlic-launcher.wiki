# USB-Functions

Sometimes you not want to control or maintenance your Digital Signage Media Player remote.
There is also the opportunity to do this locally with a USB-Stick or external harddisk.
The USB storage must be formatted with FAT32 file format.

Currently, are the following functionalities possible via USB
* device configuration
* assign local content and a SMIL-index file
* install a player updates

## Device Configuration

You can configure the WiFi-Settings, the global volume and the Content-Url with a config.xml.

You had to place a file named config.xml in the root-directory of a USB stick and insert it into you Android device.

### Create config.xml manually
The config.xml should look like this:
```
<configuration>
	<userPref>
		<prop name="net.wifi.enabled" value="true"/>
		<prop name="net.wifi.ssid" value="YOUR_SSID"/>
		<prop name="net.wifi.authentication" value="OPEN|WEP|WPAPSK|WPA2PSK"/>
		<prop name="net.wifi.password" value="YOUR_PASSWORDD"/>
		<prop name="content.serverUrl" value="YOUR_PATH_OR_URI_TO_SMIL_INDEX"/>
	</userPref>
</configuration>
```

### Online at SmilControl
The SmilControl-CMS provides a tool which creates the config.xml for you on
https://admin.smil-control.com/index.php?site=smil_player_usb

## Assign Local Content and a SMIL-Index File

It is possible to load content via USB storage.
Place the SMIL-Index file as index.smil in the root directory and the content relatively to the index-file.
You can use sub-directories to organize your media files.

When you insert the USB drive no files were copied into the player. They will be played from the inserted storage directly.

## Install Player Updates

Download the latest garlic-player version from [here](https://garlic-player.com).

Copy the file to root directory of your USB storage and name it garlic-player.apk.

After installation the player will reboot. Remove the USB storage while booting. Otherwise it will install again. 




