# Create associated Google Calendar

1. Using the Google account `USER_ID` in your `.env` file, login to create a [New Calendar](https://calendar.google.com/calendar/r/settings/createcalendar).
2. Name the calendar [Level#] <Name>. e.g. [L8] Bumblebee.
3. Click **Create**. Click on **Configure** to see details of the calendar.
4. Make the calendar public.
5. Share the calendar with the service account `SERVICE_ACCT_ID` specified in your `.env` file.
5. Take note of the Calendar ID: e.g. abcdefghij12345678@group.calendar.google.com.

# Add Calendar to Butler-Bot config.
1. Append the new Calendar ID so butler knows which calendar to update.
```bash
#<path-to-butler-bot>/.env

CALENDAR_ID={
    ...
    ,"bb": "abcdefghij12345678@group.calendar.google.com"
}
```
2. Update butler to show new options in the telegram bot
```js
//<path-to-butler-bot>/config/settings.js

const ROOM_CONFIG = {
    roomsOpenForBooking: { // '/book' option in telegram
        'bb': { 'command': '/book_bb', 'text': '[L8] Bumblebee' },
    },
    roomsListing: { // '/any' option in telegram
        'bb': { name: 'Bumblebee [Level 8] (6 pax)', id: 'bb' }
    }
}
```
3. Restart the bot. 
