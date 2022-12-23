Change the application id with a new one in app/build.gradle and rebuild a new apk with the new application id.

Config the sndcpy shell file with new application id such as SNDCPY_APK and adb commands.
Check:
1. adb uninstall new_applicaiton_id
2. adb shell am start new_applicaiton_id/old_application_id.MainActivity

BTW, config the right path of VLC.exe.