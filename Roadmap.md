
base off 
https://github.com/lelandtran/EmissaryWST/wiki/13)-TODO 

* Socket.io is setup on server/bin/www, thus existing test for it wouldn't work, try to move it to app.js

## Different time zones
Deal with timezone consistency in frontend and backend when making appointments, check-ins, and extending company subscriptions. No offset is taken into account right now, everything is done as UTC time.

## Authentication
Nothing is authenticated right now for all the api calls. Anyone can easily destroy the database and tear the site down within hours if they try hard enough.

## Form Builder
Integrate with backend, elements can be created from frontend, but not yet saved to database (might wanna consider about 
sanitizing it too to prevent XSS attack)

## Error Code
Define an error code documentation for frontend to deal of the different kind of errors that can happen from the backend errors in order to improve the different error messages to show to the users.

Example: [MongoDB error codes](https://github.com/mongodb/mongo/blob/v2.4/docs/errors.md)

Simply pass the defined error code through the api call as well back to the frontend.
So, returned response would be alone the line of something like this

res.statusCode(400).json({code: 1, error:"Can Not Save"});

where as code = 1 might meant that duplicate key already exist.

alternatively, make changes to the error messages on server side and make them meaningful enough
such that client side can just show it directly to the user