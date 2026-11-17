# ROM settings

Settings > System > ROM settings. The screen is translated into Turkish.

## Allow screenshots in secure apps
Ignores `FLAG_SECURE`, so screenshots, screen recording and casting work in every app, including banking apps and private browser tabs. DRM protected video stays black. Off by default (`frameworks_base` 0016).

## Sound pack
Switches the default ringtone, notification, alarm and system sounds between the LineageOS and Samsung sets.

## Optimize apps now
Compiles apps with their usage profiles right away instead of waiting for the idle maintenance window, which only runs while the phone is charging and idle. Progress is shown in a notification, the run can be cancelled from there, and the result shows how many apps were compiled (`frameworks_base` 0017 and 0018).

Useful after a clean install or after installing many apps.
