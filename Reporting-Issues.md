# Reporting issues

Report issues in the [Telegram group](https://t.me/a14stuffs), in the XDA thread, or open an issue on [GitHub](https://github.com/clangsdorff/android_device_samsung_a14/issues). Write the build date, what happened and how to reproduce it, and attach logs.

Enable USB debugging in Developer options, reproduce the issue, then run:
```
adb logcat -b all -v threadtime -d > logcat.txt
adb bugreport bugreport.zip
```
