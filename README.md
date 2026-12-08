Huawei themes for Android (com.huawei.android.thememanager), contains a zipslip file traversal vulnerability in its handling of icons.

A huawei theme file is a zip v2.0 archive using the .hwt extension.

Inside it are a couple .xml, and multiple zip archives. (For more info check out list.txt and file.txt).

The icons file is a zip v2.0 and is vulnerable to arbitrary file overwrite via path traversal characters embedded into a filename within it.

The icons archive gets unpacked by the media_rw (1023) user.


Due to the scope of access of the 1023 user, there is very little impact that I can find other than writing files to an apps /storage/emulated/0/Android/data folder as access is normally restricted on versions after Android 11.

Additionally there are folders under /data/ that can be written to that would require a reset to empty so there is potential for a pathetically slow DOS by filling storage with non removeable files.


Please let me know if you find any additional impact of this bug.