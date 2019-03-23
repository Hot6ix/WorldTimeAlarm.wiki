## 1. How to make an alarm?
- Click + button, set time and click save... Done!
- (Optional) You can also set different timezone, start/end date, day repeat, ringtone, vibration, snooze, label and color tag

## 2. What happens if set different timezone?
- Start/end date and time of the time picker are date and time of selected timezone.
- App will show estimated time.

## 3. How to set start/end date?
- You can set only start or end date or both.
- You can long click start/end date to remove.
### Only set start date
- Start date is the day the alarm fires.
- If you set only start date without setting end date and day repeat, alarm will be fired only once on start date.(Reserved alarm)
- If you set start date and day repeat without setting end date, alarm will be fired every repeat days from the start date.

### Only set end date
- End date is the last day the alarm fires.
- **Must set day repeat at least one.**
- **If the end date is less than a week from today, must set valid time and day repeat.**
- If you set end date and day repeat without setting start date, alarm will be fired every repeat days until the end date.

### Set start and end date
- **Start date must not be earlier than today.**
- **End date must not be earlier than start date.**
- **Must set day repeat at least one.**
- **If start to end date is less than a week, must set valid time and day repeat.**
- Alarm will be fired every repeat days from the start date to the end date.(Range alarm)

## 4. Remove an alarm
- You can swipe an alarm item to the right or left to remove in list.

## 5. Time Conversion
- Click clock icon in tab, you can see base date, time and timezone.
- You can change base date, time and timezone, but when you restart app, they will be reset.
- You can set default timezone in setting and it will not be reset even if restarted.
- You can click earth icon to add a timezone.
- After add a timezone, app calculates time difference between base and added timezone and then shows converted date and time
- You can swipe an timezone item to the right or left to remove in list.

## 6. Apply time difference to repeat day(s)
- Setting alarm with different time zone will change actual alarm time but not repeat day(s) by default.
- Enabling this option in setting tab will reschedule all activated alarms and apply time difference to repeat day(s).

  
#### Example 1 (time difference doesn't affect repeat day(s))  

|Option | Value |
|---|---|
|System time zone | London (GMT) | 
|Alarm time zone | Los Angeles (GMT-7) |
|Alarm time | 6:00 PM |
|Alarm repeat day(s) | Wednesday |  

#### Alarm will be fired on 1:00 AM every Wednesday.

#### Example 2 (time difference affects repeat day(s))  

|Option | Value |
|---|---|
|System time zone | London (GMT) | 
|Alarm time zone | Los Angeles (GMT-7) |
|Alarm time | 6:00 PM |
|Alarm repeat day(s) | Wednesday |  

#### Alarm will be fired on 1:00 AM every Thursday.

