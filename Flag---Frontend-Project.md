# 1. Data

## 1.1. Users’ Data

The company mock users’ data is stored in a local Javascript file. All the users’ passwords were hashed using React's @js-sha256 library and stored as the resulting hash code, for security purposes. For testing purposes, the real passwords are commented on the same file. The data also indicates each user’s permission level.
To share the logged user’s data between components, a React context was created and this data was provided to all the application.

## 1.2.	Events’ Data

To allow for the events’ data to be shared with multiple components, a Context and a Provider for the fetch of the data from the MockAPI was created. The fetch runs when the provider is first rendered which is done using the useEffect hook and uses the API endpoint for the GET HTTP request https://62c2f855ff594c65676aea91.mockapi.io/api/v1/Events. Then, it converts the receive JSON data in a state javascript array, using the useState hook, and shares these data along the app.
While loading, a Loader component is shown, before the rendering of the components when the fetch is done. 
For purposes of organization and reusability, formulas for the other HTTP requests were created (PUT/POST and DELETE), which use the same MockAPI endpoint adding, in the PUT and DELETE cases an :id parameter  to identify the event in question. These formulas are then exported to be used when necessary.

## 1.3. Clients’ Data

A sub-dependent resource was created in MockAPI to manage the Clients’ data. This data is then fetched in the components that need to access the clients’s data (EventCalendar, ClientsDetails, FormChangeClient) by determining the wanted event Id and fetch the data using the https://62c2f855ff594c65676aea91.mockapi.io/api/v1/Events/:id/Clients/
Endpoint.
On the EventCalendar component, the fetch runs each time the value of the useState hook variable eventId changes, and on the other components it runs when the components first render, displaying a Loader component while it’s loading, which is done with a useEffect hook.
As for the other HTTP requests, as in the events’ data case, formulas were created (PUT/POST and DELETE), which use the same MockAPI endpoint adding, in the PUT and DELETE cases an :id parameter  to identify the client in question. These formulas are then exported to be used when necessary.

## 1.4. Date Formulas
Date conversion formulas using @moment library were created and exported for organization and reusability porpuses.

# 2. Navigation

This Application uses BrowserRouter from @react-router-dom on the App component to guaranty the navigation of the content.
The content component is constituted by @react-router-dom Routes which contains the six Route created for this application:
-	One route to the LoginPage component – the default route
-	One route to the Home component
-	One route to the ClientsDetails component
-	One route to the FormChangeClient component
-	One route to the FormAddClient component
-	One route to the NotFound component – route for the invalid URL’s

All of the Routes, except the LoginPage and the NotFound page Routes, are only accessible if the user was successfully logged in. This is verified by accessing the logged user’s data on the created context, using the useContext hook. If the user is not logged in, the root will redirect him to the login page using Navigate from @react-router-dom.
The routes to ClientsDetails, FormChangeClient and FormAddClient have parameters that are passed between the components.

# 3. Login page

This page allows users with predefined credentials to log into the application. With a credential pair consisting of a username and a password, the application verifies if it is a known user and, in that case, it allows access to the app. The users have different permission levels of access. Level 1 gives access to all of the application's functionalities and Level 2 doesn't allow to update data.
This Login page presents two components: The company Logo and the LoginForm. The Login Form is composed by two RequiredInput components, which consist in one text input and one password input, one Submit button and one div for the login error message.
The SvgLogo was an SVG file in which was used the @svgr/cli tool on the command line to transform the SVG into a React component.
The LoginForm has a validation system in place in which both of the inputs are required and must comply with the rules set by a Regex pattern, except if the input type is date and, in that case, a validation formula is set to be complied. Each of the inputs have an error message that displays in case that pattern isn´t complied. When both the inputs have valid content, the form is valid enabling the submit button. For the input validation, on each submit, the form's data is compared against the user’s data on the local file and, if a match exists, that user is set as the current user with his own level of access and as having logged in. Then, with the successful login, it navigates programmatically to page 'Home', using the useNavigate hook. If the login fails, an error message is displayed in the div on the bottom of the form.

# 4. Home

The Home component is the application per se.
It presents a header with a SvgLogo component and an AlertWelcome component.
Then, it has the EventCalendar component on the body.

## 4.1.	AlertWelcome 

The AlertWelcome component is set to open a success alert if there is a user logged in.
This verification is done by accessing the logged user’s data using the useContext hook and setting the state of visibility of the alert with the useState hook, to allow the DOM to access the React state of the component. Then, with the useEffect hook, the application monitors when there’s an alteration in the logged user which will trigger the alert to show.

## 4.2. EventCalendar

The EventCalendar component is the meeting point for all the components who manage the events’ data and where their functionalities are defined.
It imports the fetched event’s data using a useContext hook and through the manipulation of this data it sets the majority of the methods and values of the calendar and all the associated modals and then passes them to each component as props.
Since all the dates displayed in the modals are in a common pt-PT format (dd/mm/aaaa), the date conversion formulas were imported and this part will be ignored in further documentation.
It is composed by the components: MyCalendar, ModalEvent, ModalDelEvent, ModalChangeEvent, ModalAddEvent, and ModalAddDateEvent.
All the modals show state are initially set to not visible using useState hooks. All the modals show state, except for ModalEvent, in case they’re visible, are set to change to false when the events’ data changes, with an useEffect hook.

### 4.2.1. MyCalendar

This component was created using the @fullcalendar react library associated with the @bootstrap5Plugin for design purposes and the @momentPlugin for date formats purposes.
Although it is partially responsive, the calendar isn’t responsive when redimensioning vertically nor are its buttons fully manageable visually. Also, after rendering, it’s characteristics can’t be changed so, an event listener was added to control the window size using media queries. That way it was possible to set different characteristic for the calendar to render in different window sizes, making the component more visually attractive on different devices. The characteristics changed were the buttons’ text the dayHeaderFormat and the showNonCurrentDates.
The calendar is set to have three different views (Day Grid Month, List Month and List Year) for which all functionalities are set to work on, expect one (‘click on a given day to add event’) which only works on Day Grid Month). A custom button to add an event was created. For logical reasons, events are set to all day by default.
The list of events shown are the fetched events’ data which are received as a prop from EventCalendar.
The calendar has three methods set, which are triggered:
* When an event is clicked: Receives the function from props and calls it with the data from the event clicked. 
On the EventCalendar component, with a predefined state variable ‘eventShown’, when the event is clicked, is sets the new state of that variable to an object containing the data from that event.  It also looks for the corresponding event in the events’ data array, sets a predefined useState variable to that event’s Id value and fetches the clients’ data for that event from the API, using that events’ Id.
The eventShown state change, triggers a useEffect hook that changes the state of visibility of the ModalEvent, opening it (see 4.2.2).
* When a day is clicked: Receives the function from props and calls it with the data from the day clicked
On the EventCalendar component, with a predefined state variable ‘dateModal’, when the day is clicked, is sets the new state of that variable to a string containing that day’s date. The ‘dateModal’ state change, triggers a useEffect hook that changes the state of visibility of the ModalAddEvent, opening it (see 4.2.5).
* When the Add Event Button is clicked: Receives the function from props and calls it. 
On the EventCalendar component, the function changes the state of visibility of the ModalAddDateEvent, opening it (see 4.2.6).

### 4.2.2. ModalEvent

This component is a modal that displays the data of a given event previously clicked (see 4.2.1). The data displayed is received from EventCalendar’s variable ‘eventShown’ from props.
It gives the user four options, chosen by clicking on buttons with advisory colors:
* Close the modal, which receives a function from props that changes the state of visibility of the modal to false
* Change the Event, which receives a function from props that changes the state of visibility of the modal to false and the one of the ModalChangeEvent to true, opening it (see 4.2.3).
* Delete the Event, which receives a function from props that changes the state of visibility of the modal to false and the one of the ModalDelEvent to true, opening it (see 4.2.4).
* View Clients’s Details, which receives a function from props that redirects the user to the ClientsDetails component route using the @react-router-dom useNavigate hook, and sending the previously defined eventId value of the event in question through route parameters and finally opening the Clients’ Details page for that event (see 5.1).

The change and delete event buttons are each contained in an AccessComponent component with level 1 and this group is inside an Access component. Those components are used to manage the user’s access level and to make sure that the before mentioned buttons are only visible to level 1. For that effect, in the 'AccessComponent', a useEffect hook is used to determine if the component is shown when the logged user changes, by accessing his level with a useContext hook.

### 4.2.3. ModalChangeEvent

The ModalChangeEvent component receives the data of the event chosen to be changed from EventCalendar’s variable ‘eventShown’ through props, and displays it in a form with two inputs: one type date and one type text that can be changed to introduce the new event’s data.
On the bottom, a danger alert is displayed, warning the user that altering the data will result in losing the previous data, with a note informing the clients’ data will remain linked to the event.
Then there are two buttons that, on click, give the user two options:
* Close the modal, which receives a function from props that changes the state of visibility of the modal to false
* Change the Event, which receives a function from props and calls it with the data from the form submit event, changing the data of the event to the new data.
On the EventCalendar component, this function searches the previous data (‘eventShown’ variable) in the events’ data array, getting back that event’s id.
Then, with the imported formula, it makes a PUT request to the API, changing that event’s data to the data received from the form’s submit event.
After that, it changes the same data on the events’ data array, which triggers the modal to close.

### 4.2.4. ModalDelEvent

The ModalDelEvent component is a modal that displays a danger card, warning the user that the action taken will result in the loss of the data, including the clients’ data.
The user has then two options, by clicking on buttons with advisory colors:
	Close the modal, which receives a function from props that changes the state of visibility of the modal to false
	Confirm the Delete, which receives a function from props deleting the data of the event, along with the clients’ data for that event.
On the EventCalendar component, this function searches the event’s data (‘eventShown’ variable) in the events’ data array, getting back that event’s id.
Then, if the previously fetched clients’ data exists, for each existing client it makes a DELETE request to the API. Following, with the imported formula, it makes a DELETE request of the event to the API, deleting that event’s data.
After that, it deletes the same data on the events’ data array, which triggers the modal to close.

### 4.2.5. ModalAddEvent

This component is a modal that displays the date of a given day previously clicked (see 4.2.1). The date displayed is received from EventCalendar’s variable ‘dateModal’ from props. The component has a form with an Input component for the user to add the event title to the new event’s data.
Then there are two buttons that, on click, give the user two options:
* Close the modal, which receives a function from props that changes the state of visibility of the modal to false
* Add the Event, which receives a function from props and calls it with the data from the form submit event, adding a new event with the chosen data.
On the EventCalendar component, with the imported formula, this function makes a POST request to the API, adding an event consisting in the dateModal’s date and the title received from the form’s submit event.
Then, it adds the same data to the events’ data array, which triggers the modal to close.

When the modal show state changes, a useEffet hook detects this change and sets the useState variable for the dateModal variable back to the initial state, so it can receive another date.

### 4.2.6. ModalAddDateEvent

This modal is opened when clicking the Add Event Button (see 4.2.1). It contains a form with two Input components : one type date and one type text, for the user to add the event’s data.
The user has then two options, by clicking on buttons:
* Close the modal, which receives a function from props that changes the state of visibility of the modal to false
* Add the Event, which receives a function from props and calls it with the data from the form submit event, adding a new event with the chosen data.
On the EventCalendar component, with the imported formula, this function makes a POST request to the API, adding an event consisting in the data received from the form’s submit event.
Then, it adds the same data to the events’ data array, which triggers the modal to close.

# 5. Clients Related Pages

All the three client pages receive the related eventId using the @react-router-dom useParams hook. Using the useContext hook and accessing the events’ data, these components get that specific event’s data and storage it in a useState variable as soon as the value of the eventId parameter changes, which is monitored with a useEfeect hook.
Then, all the pages first display the company logo and a card with the event data.
As mentioned before, for visualization purposes, sometimes dates were converted with the previously created formulas.

## 5.1. Clients’ Details Page

As mentioned before, this component fetches the clients’ data from the API. Then, for each client it has, it shows a card with all of that client’s details.
On the bottom, the user can choose between two buttons:
* Change the clients’ details, which will redirect him to the Change Client page (see 5.2), with the useNavigate hook and sending the eventId in the route parameters.
* Add a new client, which will redirect him to the Add Client page (see 5.2), with the same hook and sending the eventId in the route parameters.
* Go back, which will send him back one page in the navigation history using the same hook, and going back to the calendar.
if that event has no clients associated, after the ‘header’ components, a note is displayed informing there are no clients for the event. In this case, no Change Clients’ Details button is presented.
In both cases, the access and access components are used to guaranty, as previously explained, that if the user doesn’t have access to edit data, only the go back button is visible.

## 5.2. Change Clients Page

In this page, following the ‘header’ components, a danger alert is displayed, warning the user that changing or deleting the data will result in that data loss.
This component also fetches the clients’ data from the API but for each client, it displays a card with a pre-filled form showing that client’s data that allows the user to change it. On the bottom of each card, there are two buttons, with advisory colors that on click, allow the user to:
* Save changes, which will make a PUT HTTP request to the API, using the forms’ data and the event id and that client id for determining the endpoint. It then uses the useNavigate hook to go back to the calendar page.
* Delete the client, which will make a DELETE HTTP request to the API, using the event id and that client id for determining the endpoint. It then uses the useNavigate hook to go back to the calendar page.
On the bottom of the page, there’s a go back button that redirects the user to the Clients’ Details page, with the useNavigate hook.

## 5.3. Add Client Page

This page has the previously discussed ‘header’ and then it shows a card with a blank form for introducing the new client’s data. On the bottom of the form, there’s a button allowing the user to Save changes, which will make a POST HTTP request to the API, using that forms’ data and the event id for determining the endpoint. It then uses the useNavigate hook to go back to the calendar page.
On the bottom of the page, there’s a go back button that redirects the user to the Clients’ Details page, with the useNavigate hook.

# 6. NotFound

The NotFound component is displayed in case the user goes to an undefined URL.
It is composed by a danger card containing the company logo and the Error 404 text and description.

# 7. Design Notes

* The company logo is the current company logo used in designs and its use was allowed for this application testing purposes.
* Favicons and site manifest were generated automatically with a favicon tool and added to the project.
* The Roboto font was used in the project and imported from Google Fonts.
* This project uses Bootstrap and the @React-bootstrap library and aims to refactor every component to use only @React-bootstrap, which wasn´t done yet due to timing purposes.
* Most of the Layout arrangements were made using CSS’ flexbox.
* In the attempt to make this a responsive application or, at least more visible appealing when using devices with different screen sizes, adjustments were made using Media Queries on CSS as well as on Javascript files.