# Installation (read carefully first)

## Preparations

You need unprovisioned Android Hardware. This means a device which has not configured a play store account.

You need a fully functional Android.
Android TV or this crippled FireOS from Amazon will not work. Both systems have no provisioning mode and are not able to set a device owner app.

For example: You could do a factory reset first, but although I assume that you know what you are doing:

**Don't do this on a productive device, tablets or smartphone, cause a factory reset will delete all your data!**

Activate the "Developer options" then enter:

`adb install "/YOUR_PATH_TO_APK/latest_android.apk"`

## Download
You can download the latest signed build from our CI [here](https://garlic-player.com/downloads/ci-builds/latest_android_launcher.apk)

## Set as Device Owner

The Device Owner Mode normally enables companies to provision their devices e.g. for their employers. This way the organization can control their device. Only one software can be set in this mode.
 
Setting garlic-launcher as Device Owner makes all the little magic things possible we need for a serious Digital Signage Media Player:
like remote maintenance, configuration, updates, reboots, setting... etc.
All this is possible even if the device is not rooted!

### On a Rooted Device

Garlic-launcher is able to detect a rooted device. In this case the app can set the Device Owner mode by itself.

### Manually via Android Debug Bridge

If the device is not rooted, you can set the Device Owner with the following adb command:

`adb shell dpm set-device-owner com.sagiadinos.garlic.launcher/.receiver.AdminReceiver`

### With the help of SmilControl CMS and QR-Code

The [SmilControl-CMS](https://admin.smil-conrol.com) can provision non-rooted devices easily via a QR-code.

You can register for free. A video tutorial which describes this process can be found on [YouTube](https://www.youtube.com/watch?v=gf832iRd5pY)

## Automatic Installation of a Digital Signage Media Player
 
Garlic-Launcher will start to download the latest [Garlic-Player](https://github.com/sagiadinos/garlic-player) automatically after it is set as Device owner and has access to a network.

The Link to the player
https://garlic-player.com/downloads/ci-builds/latest_android_player.apk

is hard coded in the launcher,
https://github.com/sagiadinos/garlic-launcher/blob/master/src/main/java/com/sagiadinos/garlic/launcher/helper/PlayerDownloader.java#L43

This kind of download happens only one time! Namely, when the launcher is installed and no player were detected.
Automatic updates are not recommended in a productive Digital Signage environment.
Updating the player is possible via USB or CMS.
