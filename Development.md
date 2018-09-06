## Functionality (Web App)
* User registers with his email in a web app
* User creates various profiles corresponding to demographics and preferences
* User gets to see/listen/read content based on the profile he selects
* User can list his viewing history, mark and view content as favorites, in progress
* Content metadata is manually created, such demographic suitability, topics, and any other tags, e.g. I am feeling happy, sales and marketing, etc.
* The metadata has information to the audio/video/text source of the content (e.g youtube, or others).
* Whenever user needs the ‘next’ content to see, unseen content from the content list that matches the profile selected, is played.
* All events of the user done on the content (e.g. started, watched, marked as favorite etc.) are stored for various purposes of matching and later analysis.

## Technologies
* DB for web: Mongo
* User DB Table: User
* Usage DB Table: Content Usage Info
* Data DB Tables: Content, User Profiles, Segment Definitions
* REST Web Services using SpringBoot based web app
* Spring Based Authentication
* OAuth and JWT 
* UI: React.js and Flux
* CSS: Bootstrap, SASS
* Offline Processing: Java

## Design Overview
* Flexible profile and topic assignment to content items (json)
* Rich tagging of content for search
* Direct matching of content profile with distinct possible user profiles.
* User-content matching online 
* New videos uploaded from an excel spreadsheet. Insert as well as update, duplicate detection based on title.
UI
* Periodic usage events (started, seen, skipped etc.) updated flushed to backend.

### Customization, Whitelabelling
* The labels in the filters and options can be changes as per need. Change file: resources/defaultContentMetadataSchema.json
* The default profiles shown can also be changed as needed. Change file: resources/defaultUserProfile.json

### Future enhancements
* Mobile app to also use the same backend APIs.
* As seen content increases, work needed to ignore seen content will increase. This overhead at runtime could be reduced by bulk offline processing. This processing will populate upcoming content ids for popular filtering criteria a particular user uses. 
* javascript react.js + flux/redux interacting over REST code can be used by native apps (phonegap), or even desktop apps (electron). 
