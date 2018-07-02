![LocateMD](https://github.com/yujiatay/LocateMD/blob/master/assets/logos/logo_raster_300x59.png)

_A booking app for your healthcare appointments_

Proposed level of achievement: **Apollo 11**

## Features Preview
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


## For Milestone II, we have implemented the following...

### Mobile
- Find nearby clinics
    - Frontend UI: 
        - Users are presented with the nearest clinics to them on an elegant Map view. They can choose to either manually search for their preferred clinics or take a pick from our selection.
        - Manual searches are conveniently achieved through the use of the search bar hovering on top of the map.
        - Users can browse through nearby clinics by simply swiping left and right. Only the most relevant details about the clinics are displayed such as the location, estimated waiting time and travel time.
    - Backend Logic:
        - When the app is first loaded, requests are fired to the backend server to retrieve a list of nearest clinics to the user. This is then translated into the markers that you see on the map.
        - Searches are implemented locally with the help of regex.
    
- Book appointments 
    - Frontend UI:
        - The booking screen contains more detailed information about the selected clinic such as its address, opening hours, phone number that are crucial knowledge to the user. 
        - Furthermore, the user is able to view all available timeslots and pick one that suits his/her schedule the most. The timeslots are split into two types: **real-time queue** and **advance booking**. 
            1. Real-time queue is for situations where the user wants to see the doctor immediately and upon confirmation, he/she will receive a queue ticket.
            2. Advance booking is for less-urgent situations where the user has the privilege to plan ahead and choose a comfortable timing for him/herself.
    - Backend Logic:
        - Booking slots are generated based on a clinic's opening hours, and only the available slots are shown to the user.
        - Estimated queueing time is updated in real-time as users queue for clinics
        - Confirmation is given to users when the database has registered the appointments successfully
        - Backend processing is done to ensure the accuracy of appointment timings and resolve any clashes

- View past/existing appointments
    - Frontend UI:
        - The appointments screen is designed to be intuitive so that users can easily see all the important details straight away. These include the clinic they booked at and date and time of their appointment.
        - We also provide a cancellation option for emergencies. 
    - Backend Logic:
        - The app retrieves a list of appointments from the database through the backend and parses it to be displayed as cards on the screen.

### Webapp
- View appointments
    - Frontend UI:
        - Clinics are able to view all their existing bookings displayed in a table and understand more about their demand and peak hours.
    - Backend Logic:
        - Through the use of sockets, seamless connectivity is achieved, meaning that when patients book through the mobile app, the clinic receives updates almost instantly regarding new appointments.

### User management system and Database
- User authentication for both mobile and web apps are currently done using Firebase.
- Currently, we store user, clinic and appointment data in our database and expose APIs that require authentication to access privileged information.


## User Experience/Interface & Testing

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

### Testing
Our prototype was only up in the week leading up to this Milestone submission and we were hence unable to do any extensive testing. To get a rough gauge of our UI/UX design, we let colleagues at our workplace play around with the interface of the app and listened to their suggestions and comments.
Comments on our UI include:
- Features and capabilities of our interface were unclear
    - Did not know that cards could be swiped
    - Did not know what elements were pressable
- Booking screen confusing at times
    - When no booking slots are available, it is confusing to have real-time queue shown as a 'slot'

Comments on our functionality:
- Limited usability as people do not visit clinics that often

We will be addressing these comments towards Milestone III, looking at how to make the features of our minimal UI clearer, as well as to explore additional functionalities to extend the use case of our app while maintaining an elegant interface.

## We intend to complete the following by Milestone III...

### Mobile
- Push notifications / SMS notifs
    - Notifications to remind users of appointments and when it is their turn in the queue

- Predict travel times to desired clinics
    - Currently travel times given are dummy data, we intend to integrate public routing APIs to provide proper estimates to help users plan their visits

- Improve UI/UX
    - Intuitiveness and ease of use was key to the UI for our app and we will continue to review our features for it. One example is to extend the booking interface beyond same-day slots, which was left out in this milestone as we are still considering the best design for it.
    
### Webapp
- Onboarding form for new clinics to key in details
    - The dummy clinic data used for this milestone was manually keyed into our database. A form will be provided on clinic sign up to request for clinic information such as their address and their opening hours
- Integrate with other calendars (e.g. Google Calendar)
    - Advanced users may have their preferred calendar that is used to keep track of all their general appointments. The option to export clinic appointments made through our app will make it easier for such users.