## Version 1.6.0
### Fully support of summer time
- In previous version, app supported summer time partially. Didn't provide exact date and time when user creates alarm with time zone that uses summer time. Also when user creates alarm with time zone that uses summer time and it schedules on summer time transition date, App changes time you set. It made users confused. 
\
\
**- Provides exact date and time when alarm is set time zone that uses summer time. ([More](https://github.com/Hot6ix/WorldTimeAlarm/wiki/Patch-Note#show-more-details-of-next-date-and-time-of-alarm-in-alarm-creationmodification-view))**
\
**- Doesn't change the time anymore.**
\
**- 'Apply time difference to repeat day(s)' has been removed from the setting. It always applies to all alarms.**
\
\
**`* Please notice that date and time can be changed by time zone uses summer time in alarm or device's time zone uses summer time.`**

### Extension of saving setting in Time Conversion tab
- Instead of saving time zone only, app provides a way to remember time zone, time and date now.
\
\
**1. 'Default time zone' has been removed from the setting.**
\
**2. 'Remember last settings' has added to the setting.**

### Improved User Interface
- To provide better user experience, UI has been changed consistently. Also User can't select color tag anymore. It won't be displayed in list and alarm alert view.

### Show more details of next date and time of alarm in alarm creation/modification view
- App provides more details to prevent confusion. It reflects summer time.
\
\
Information provides is the list below.
\
**1. Device's time zone**
\
**2. Time difference between time zone user set and device's time zone**
\
**3. Next date and time**

### Provides better date picker
- Instead of using date picker dialog for start/end date, app is using date picker view. Just select tab and click date. If you want to remove, select the tab you want and select again. After you've made decision, click 'Apply'.

### Etc
- Support dark mode
- Bigger text size for the items below
    1. Time picker
    2. Repeats and next date in alarm list
    3. Time zone, time difference and date in time conversion list
- Improved label editing
- Support localized time format
- Removed icons of no ringtone, no vibration and no snooze
- Improved date format in alarm list and time conversion list
## Patch note below version 1.6.0
- Click [here](https://github.com/Hot6ix/WorldTimeAlarm/wiki/Patch-Note-below-1.6.0) to see the patch note below version 1.6.0.
