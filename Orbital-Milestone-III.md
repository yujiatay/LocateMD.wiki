![LocateMD](https://github.com/yujiatay/LocateMD/blob/master/assets/logos/logo_raster_300x59.png)

_A booking app for your healthcare appointments_

Proposed level of achievement: **Apollo 11**

## Product showcase

### Mobile
1. Retrieves nearest clinics to user and provides search/filter capabilities
2. Provides an intuitive swiping UI for user to browse through nearby clinics
3. Quick and easy booking in just **3 taps**
<div>
    <img style="" src="https://raw.githubusercontent.com/yujiatay/LocateMD/master/docs/videos/search%20bar.gif" width="30%"/>
    <img style="" src="https://raw.githubusercontent.com/yujiatay/LocateMD/master/docs/videos/swiper.gif" width="30%"/>
    <img style="" src="https://raw.githubusercontent.com/yujiatay/LocateMD/master/docs/videos/booking.gif" width="30%"/>
</div>

_Gifs may appear fuzzy due to low screen resolution, zoom in for a clearer view._

### Webapp
1. View booked appointments and real-time queue for their clinic, **updated in real-time** 
<img style="" src="https://raw.githubusercontent.com/yujiatay/LocateMD/master/docs/videos/webapp.gif" />

## Outline of Features

#### What's New
- [Queue and Booking System](#queue-and-booking-system)
- [Push Notifications](#mobile-app)
- [Signup form](#web-app)

### Queue and Booking System
- Concerns:
    - Slotting patients into existing queues
    - Resolving real-time queue with clashing booked slots
    - Working within the  opening hours of clinics
- Solution:
    <img src="https://raw.githubusercontent.com/yujiatay/LocateMD/master/docs/images/queueflow.png"/>
    - Clinic service time
        - Each clinic is associated with an estimated service time for patients (e.g. 10min).
        - Stored as a field within database, which can be set by the clinic or potentially as a prediction.
        - Serves as the basis for all appointments to the clinic, so that patients will only need to be concerned with the appointment start time.
    - Booking
        - A booking is made with the user specifying a start time. The corresponding appointment time will be blocked out for the clinic.
        - Bookings have higher priority than the real-time queue. Patients will be guaranteed their booked timing.
        - Bookings can only be made at least 3 hours in advance. This allows clinics some buffer to slot in the real-time queue from our app.
    - Real-time queue
        - When patients queue for a clinic through the app, they take up an appointment slot that is defined by the estimated appointment start time and the service time. The next estimated appointment start time will then be placed after this slot, or after any clashing bookings.
        - To resolve potential race conditions from multiple users trying to queue for the same slot, appointment creation is wrapped as a transaction. Appointment resolution will be restarted if another appointment is resolved earlier to take the new reference.
        - A HTTP Request is exposed to allow clients to ask for updates to queue time estimates for clinics.

### Backend Database

- User management
    - Users to our service are registered and authenticated using Firebase. This provides us with sufficiently secure user management that also works with our Firebase database.

- Data security
    - Through the use of Firebase rules, we have enforced auth-based read and write permissions.
    - Validators are also used to ensure that database writes are in the right format to prevent database corruption. 

### Mobile App

- Search / Find nearby clinics 
    - Users are presented with the nearest clinics to them on an elegant Map view. They can choose to either manually search for their preferred clinics or take a pick from our selection.
    - Manual searches are conveniently achieved through the use of the search bar hovering on top of the map.
    - Users can browse through nearby clinics by simply swiping left and right. Only the most relevant details about the clinics are displayed such as the location, estimated waiting time and travel time.

- Book appointments
    - The booking screen contains more detailed information about the selected clinic such as its address, opening hours, phone number that are crucial knowledge to the user. 
    - Furthermore, the user is able to view all available timeslots and pick one that suits his/her schedule the most. The timeslots are split into two types: **real-time queue** and **advance booking**. 
    - **Real-time queueing** provides the user with a queue number and an estimated waiting time that the user can use to determine when to head down to the clinic.
    - **Advance booking** allows users to have the privilege to plan ahead and choose a comfortable timing for him/herself.  

- Push notifications
    - Users will be sent notifications once 3 hours before and another time 30min before to remind them of their upcoming appointment(s). In the event that he/she is unable to make it, they are able to cancel their appointments to free up the timeslot for others who also need it.

- View appointments
    - The appointments screen is designed to be intuitive so that users can easily see all the important details straight away. These include the clinic they booked at and date and time of their appointment.
    - We also provide a cancellation option for emergencies. 

### Web App

- Signup Form
    - Clinics are presented with an onboarding form that requires them to input their essential details such as their contact information, address, and opening hours.
    - Opening hours accepts a dynamic list, allowing clinics to set their own opening hours. This allows clinics to set their break times.

- Appointment List
    - Clinics are able to view all their existing bookings displayed in a table and understand more about their demand and peak hours.
    - The list of appointments are updated in real time as patients queue or book for appointments.

### Features not implemented

- Travel times to clinics
    - We were looking into different routing APIs including Google's Distance Matrix API. We eventually settled on OneMap's API as it is free, but our current implementation attempt is still buggy.
- Integration with other calendars
    - We found it difficult to identify all the popular calendar formats used. We believe that it will be more sensible for active users to suggest their preferred export formats, and provide this feature then.
    - This feature will also be more meaningful when we get in touch with actual clinics, as our calendar entries can include more useful information such as a checklist of any documents needed for the appointment.

## UI/UX

<table>
  <tr>
    <td colspan="2">
        <img src="https://raw.githubusercontent.com/yujiatay/LocateMD/master/docs/images/locateMDposter.png"/>
        <p>
        The key focii of our UI design was ease-of-use and intuitiveness. As promised, we found existing solutions lacking in usability and we have tried to design an app where users will not feel lost or thrown off by feature spam and clunky interfaces.
        </p>
    </td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/yujiatay/LocateMD/master/docs/images/map_view.jpg"/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
    <td>
    <p>Upon signup or login, users are presented with a single entry-point: A map showing information of clinics around them. Together with our search functionality and cards showing only essential information (how long to get to the clinic and how long is the wait for the queue), we do not bog down users with unnecessary clutter and functionality.</p>
    </td>
  </tr>
  <tr>
    <td>
    <img src="https://raw.githubusercontent.com/yujiatay/LocateMD/master/docs/images/booking_screen.jpg"/>
    </td>
    <td>
    <p>
    Additional clinic information relevant to booking is shown here for users, where it will be used. Currently, only same day bookings are shown here, as we are still considering the best design for extended bookings. Frontend clutter is once again reduced by showing only the available booking slots which users can easily switch between.
    </p>
    </td>
  </tr>
    <tr>
    <td>
    <img src="https://raw.githubusercontent.com/yujiatay/LocateMD/master/docs/images/appointments_screen.jpg"/>
    </td>
    <td>
    <p>
    All appointments will be displayed on this screen, which serves as a central location for users to track their medical schedule. 
    </p>
    </td>
  </tr>
</table>

## User Testing 

We attempted the following methods to help improve our project:
- User stories
    - We have been following the user stories we constructed since Milestone I as the guideline for many of the decisions we made. E.g. the inclusion of real-time queue instead of just an advance booking system as this allows flexibility for both the patient and the clinic. 
- Usability testing with high-fidelity artefacts i.e. working app prototype
    - Towards the end of Milestone II as well as the beginning of Milestone III, we went around asking our colleagues and friends to try using our app prototype and we received helpful feedback e.g. UI components can be clearer, questions about our functionalities, and suggestions to better suit their needs e.g. online prescription of medicine.

## Technologies used

- ReactJS / React Native for the web and mobile app
- Firebase for its Cloud Functions and Real-time Database capabilities
- OneMap API and TurfJS for geospatial functions