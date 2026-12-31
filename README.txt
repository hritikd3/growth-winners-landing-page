GROWTH WINNERS SOLUTION LANDING PAGE

Put it online
Upload index.html and the assets folder together (Hostinger, cPanel, Netlify, or any host).

Settings
Open index.html in a text editor. Near the top is a block called YOUR SETTINGS.
- calendly: your event link. It is the only way to book on the page.
- callDays: the days open in Calendly, so the timer names the right day.
- whatsapp: the number that receives messages.
- offerText, offerEnds: the New Year offer line and its real last day. The offer hides itself after that date.
- metaPixelId, googleTagId, googleAdsBooked: paste your ids. Leave blank to keep tracking off.

What gets tracked once the ids are in
- Call booked on Calendly: Meta "Schedule", Google "call_booked", plus your Google Ads conversion
- Time chosen in the calendar: Meta "InitiateCheckout", Google "time_selected"
- WhatsApp button: Meta "Contact", Google "whatsapp_click"
- Video played with sound: "VideoPlay" / "video_play"
utm tags on your ad links are passed on to Calendly.

Daily timer
It shows the time left today (India time) and names the next open call day. If you change your open days in Calendly, change callDays to match.
