# User

| UserList | |
| --- | --- |
| Stores the list of users similar in category / tags | Event |
| Is used for event signup, cancel, accept and decline lists  | Organizer |
| Is used for managing events and for administration purposes | Admin |
| | Entrant |

| User | |
| --- | --- |
| Stores private basic information like username, password and role | Entrant |
| Has list of Device IDs for fast login | Organizer |
| Provides common functionality to multiple roles (Entrant, Organizer, Admin) | Admin |
| | UserList |

# User Types

| Entrant |  |
| --- | --- |
| Stores private entrant information and allows to change profile details | Event |
| Receive notifications regarding lottery outcomes | QRCode |
| Interacts with events for signup, cancel, accept and decline actions | EventList |
| Scans QR Codes to signup for events | Picture |
| Allows uploading and removing of pictures | User |

| Organizer |  |
| --- | --- |
| Stores private organizer information and allows private modification | Event |
| Sends notifications about lottery outcomes to entrants | QRCode |
| Views event data like signup, cancel, accept and decline lists | EventList |
| Allows to create, hash and share QR Codes for an event | Entrant |
| Can upload/remove event poster | EntrantList |
| Allows creating facilities | Facility |
| Allows creating and updating events | FacilityList |
| Can see a map view of registered participants | Picture |
|  | User |

| Admin |  |
| --- | --- |
| Can remove events, profiles and images | UserList |
| Can remove QR Code data | EntrantList |
| Browses and manages system content (Events, Profiles, Images) | OrganizerList |
| Handles app policy violations | Facility |
|  | FacilityList |
|  | Event |
|  | EventList |
|  | QRCode |
|  | Picture |
|  | PictureList |
|  | User |

# Functions

| QRCode |  |
| --- | --- |
| Generates QR Codes linked to an event | Event |
| Provides a QR Code scanner | Entrant |
| Matches scanned QR Codes with an event | Organizer |
|  | Admin |

| Event |  |
| --- | --- |
| Manages and stores event details | Entrant |
| Manages event states represented in tags | Organizer |
| Connect entrants based on the state tag of the event | Admin |
| Links an event to a QR Code | QRCode | 
| Has the EntrantList signup details |  |

| EventList |  |
| --- | --- |
| Stores the list of events with specific tag-relation to the user | Event |
| Allows editing/reviewing event details based on the role of the user | Entrant |
|  | Organizer |
|  | User |

| Facility |  |
| --- | --- |
| Stores data about the facility created by an organizer | Event |
|  | FacilityList |
|  | Organizer |
|  | Admin |

| FacilityList |  |
| --- | --- |
| Stores the list of facilities created by each organizer | Facility |
| Allows browsing/editing of facilities by organizers | Organizer |
| Allows browsing/deleting of facilities by admins | Admin |

| Picture |  |
| --- | --- |
| Stores the image file for profile pictures and event posters | Entrant |
| Generates profile picture if not uploaded by user | Organizer |
| Allows users to edit pictures depending on their role | Admin |
|  | Event |

| PictureList |  |
| --- | --- |
| Stores all images used in profiles and events | Admin |
| Allows admin to browse/delete images | Picture |

| EventLottery |  |
| --- | --- |
| Randomly chooses event entrants from the waitlist | Event |
| Changes entrant tags | Entrant |
| Changes event status | Organizer |
| Manages logic for event/entrant interaction | Notification |

| Notification |  |
| --- | --- |
| Manages the ability for organizer to send notifications to entrants | Entrant |
| Manages entrant notifications | Organizer |
| Updates EntrantList after event lottery | Event |
|  | EntrantList |
|  | EventLottery |

| MapView |  |
| --- | --- |
| Collects geolocations of entrants from a certain event | Entrant |
|  | Organizer |
|  | Event |

# Fragments

| EntrantFragment |  |
| --- | --- |
| Display entrant profile information | Entrant |
| Allowing entrant to interact and signup for events | EventList |
| Allows entrant to upload/remove a profile picture | Notification |
| Receive notifications | Picture |
| Display list of events for which the entrant has signed up for |  |

| OrganizerFragment |  |
| --- | --- |
| Display event information created by organizer | Organizer |
| Allows organizer to create and manage events | EventList |
| Allows organizer to upload/remove event posters | QRCode |
| Manage waiting list and send notifications to entrants | Facility |
| Allows generating and scanning of QR Codes |  |

| AdminFragment |  |
| --- | --- |
| Allow admin to browse and remove events, profiles and images | Admin |
| Handle policy violations and manage content | UserList |
| Allow facility removal | EventList |
|  | FacilityList |
|  | PictureList |

| Profile Fragment |  |
| --- | --- |
| Display and manage user profile | User |
| Allow profile field updates | Picture |
| Allow uploading/removing profile pictures | Entrant |
|  | Organizer |

| EventDetailsFragment |  |
| --- | --- |
| Display detailed information about an event | Event |
| Show status (Open, Closed, Lottery Complete) | EventList |
| Allow scanning of QR Codes by users to join an event | QRCode |
| Allow organizer to modify details of events |  |

| MapViewFragment |  |
| --- | --- |
| Uses entrant geolocations from an event to provide a mapview to organizers | MapView |
|  | Organizer |