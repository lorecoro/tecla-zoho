tecla-zoho
==========

tecla-zoho is a small Express application used by Tecla to create events in
Zoho Calendar. It exposes an authenticated HTTP endpoint, maps Tecla
personnel to Zoho calendars through a local configuration file, and creates
one calendar event for each matched attendee.

How it works
------------

1. A caller sends a POST request to /zoho/calendar/create with HTTP Basic
   authentication and event details in JSON.
2. index.js validates the Basic authentication credentials from
   BASIC_AUTH_USERNAME and BASIC_AUTH_PASSWORD.
3. api.js validates that the request contains a non-empty personnel array.
   It reads the mapping of attendee email addresses to Zoho calendar IDs from
   config/zoho_calendars.json.
   If no attendees in the request, it adds a default one.
4. api.js reads the Zoho access and refresh tokens from
   config/zoho_tokens.json. It checks whether the access token is valid and
   refreshes it through zohoauth.js when necessary.
5. The app creates the event in the Zoho calendar belonging to each attendee.
   It converts the supplied start and end timestamps to Zoho's date format,
   sets the Europe/Rome timezone, and derives a Google Maps URL from location.
6. The endpoint returns 201 when all events are created, 401 for invalid
   authentication, or 500 when the request or a Zoho operation fails.

Zoho authorization
------------------

The app uses the Zoho OAuth 2.0 authorization-code flow:

- GET /zoho_request generates the Zoho consent URL.
- Zoho redirects to /zoho_return with an authorization code.
- /zoho_return exchanges the code for access and refresh tokens and stores
  them in config/zoho_tokens.json.
- Later requests validate the access token and, if expired, use the refresh
  token to obtain a new access token.

API request
-----------

POST /zoho/calendar/create

Required fields:
- summary: event title
- location: event location
- description: event description
- start: ISO 8601 start timestamp
- end: ISO 8601 end timestamp
- attendees: array of objects containing an email address

curl-example.sh contains a complete request example.

Setup
-----

1. Copy config/zoho_calendars.json.example to
   config/zoho_calendars.json and replace the example email/calendar UID pairs.
2. Copy config/zoho_tokens.json.example to config/zoho_tokens.json.
3. Copy .env.example to .env and enter the actual Basic authentication,
   Zoho OAuth, redirect URI, scope, and port values.
4. Install dependencies and start the server:

   npm install
   node index.js

The server listens on PORT, or port 3003 if PORT is not set.
