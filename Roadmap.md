
base off 
https://github.com/lelandtran/EmissaryWST/wiki/13)-TODO 
## Bugs / Issues
* Socket.io is setup on server/bin/www, thus existing test for it wouldn't work, try to move it to app.js

## Different time zones
Deal with timezone consistency in frontend and backend when making appointments, check-ins, and extending company subscriptions. No offset is taken into account right now, everything is done as UTC time.

## Authentication
Nothing is authenticated right now for all the api calls. Anyone can easily destroy the database and tear the site down within hours if they try hard enough.

## Form Builder
Integrate with backend, elements can be created from frontend, but not yet saved to database (might wanna consider about 
sanitizing it too to prevent XSS attack)

## Error Messages
Improve error messages displayed to user on frontend, ex: notify user A that the appointment no longer exist when trying to edit it, in the case when user B deleted the appointment before user A clicked save.