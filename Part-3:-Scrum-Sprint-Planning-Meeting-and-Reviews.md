# Sprint 0: October 16 - October 20
Sandhya
- Set up android studio and firebase

Igor 
- group US's based on the category for optimal choice of work distribution to meet requirement of part 2 + create a high-level agenda form the the next scum meeting

# Sprint 1: October 21- October 27
Igor
- Create a high level plan for UML designs
- Create UML designs
- Set up all the remaining formatting inside of the Firebase based on prior UML design
- Work on connectors with database with each teammate
- Design auto-login page with all required logic

Ethan
- Finish up Design prototype based on Alex's suggestions
- Create a colour scheme/guideline to use and add to the colors.xml file in the project
- Work on frontend UI
- Work on deterministic image generation
- Work on organizer side of the UI
- Create events page, and add functionality for creating events

Sandhya
- Work on the UI for the Entrant page includes-Signup page, Waitlist page and Profile page
- Work on the UI for the "Enter as" page
- Work on the base classes User and Event

David
- Work on allowing the Entrant to upload a profile picture.
- Work on allowing the Entrant to remove a profile picture.
- Work on allowing the Entrant to receive notifications when chosen or not chosen from the waiting list.
- Work on allowing the Entrant to opt out of receiving notifications from organizers and admin.

Sridhar
- Work on organizer user stories.
- Work on other base classes and refine them
- Make some basic UI elements

Liqi
- worked on admins' user stories
- Worked on Admin's classes and related classes and methods including:
  - allow admins to remove events, profiles, images and hash QRcode data
  - allow admins to browse events, profiles, images and facilities

# Sprint 2: October 27- November 3
## Sprint Review: Last week's review
Sandhya
- Worked on the UI for the entrant page that is signed-up, waitlist & profile and the Enter-as page 
- Logic for Initial transition from Enter as page to entrant page is set up (Not completed, as we move on we have to pass user ID to the entrant page themselves) 
- Navigation through the bottom navigation is set up.
- edit profile logic is there

Ethan
- Created UI for Organizer Elements such as:
  - My Events
  - Add Event
  - Profile
  - Event Page (Organizer View)
- Created Deterministic Image Generation, takes in a String and returns a Bitmap Image.
- Changes to Figma based on TA Alex's feedback

Sridhar
- Worked on Organizer profile and Facility Profile
- Successfully integrated Firebase so I can create and upload events to the database
- Created more base classes and helper classes for EventLists to help with firebase database
- Refining base classes and MainActivity, plus other fragments.

LiqiYIn
- perfect the admin's classes:
  - to create more methods to satisfy the admins' requirements
  - add more classes to make the admin's classes more clear
- add admin's classes to the project's main code and let them work well
- add the Firebase so i can test the classes well

Igor
- Worked on class, methods, and variables planning
- Created a design for the data pipeline and relations between documents in Firestore
- Designed UML consisting with 30+ classes and 100+ methods covering ~90% of US's
- Made and Uploaded templates of sample documents to the Firestore as an example of the data structures we use

## Plan for this week

Sridhar
- Finish all of Organizer UI
- Work on Lottery System
- Start on User Stories

Sandhya
- Work on implementing the db
- populating the signed up and waitlist events for the user

David
- Finish up working on allowing the Entrant to upload a profile picture.
- Finish up working on allowing the Entrant to remove a profile picture.
- Work on US 01.04.01 - US 01.04.03

Liqi
- Works on admin's classes and related classes
- works on admin's user stories.

Igor
- Complete connections between UML classes
- Complete the auto-login functionality using device ID
- Design Notification base class
- Create connectors for notifications for User and Organizer classes with David

Ethan
- Assist in database functionality
- Design Admin UI in tandem with Liqi's backend code
- Work on QR code functionality

# Sprint 2: November 3- November 8
## Sprint Review: Last week's review
Sandhya
- Was able to make profile work with the database and validation for user profile.

## This week's plan:
Sandhya:
- work on testing and javadocs and Work on the Admin browse and delete profiles
