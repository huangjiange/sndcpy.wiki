Change the application id with a new one in app/build.gradle and rebuild a new apk with the new application id.

        diff --git a/app/build.gradle b/app/build.gradle

        applicationId "com.rom1v.sndcpy"

        applicationId "com.rom1v.sndcpyRename"

        diff --git a/build.gradle b/build.gradle

        classpath 'com.android.tools.build:gradle:7.0.2'

        classpath 'com.android.tools.build:gradle:4.1.2'

Change the default apk name:

        defaultConfig {
                archivesBaseName = "sndcpy-${applicationId}"
        }


Config the sndcpy shell file with new application id such as SNDCPY_APK and adb commands.
Check:
1. adb uninstall new_applicaiton_id
2. adb shell am start new_applicaiton_id/old_application_id.MainActivity

BTW, config the right path of VLC.exe.