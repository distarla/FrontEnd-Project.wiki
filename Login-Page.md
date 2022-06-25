
# Login page
This page allows users with predefined credentials to log into the application.
With a credential pair consisting of a username and a password, the application verifies if it is a known user and, in that case, it allows access to the app.
The users have different permission levels of access. Level 1 gives access to all of the application's functionalities and Level 2 doesn't allow to update data.

## Composition
This Login page presents two components: The company Logo and the login Form.
The Login Form is composed by two 'RequiredInput' components, which consist in one text input and one password input, one Submit button and one div for the login error message. 

## Development Specs
The Logo was an SVG file in which was used the @svgr/cli tool on the command line to transform the SVG into a React component.
Throughout the application the useState hook was used to allow the DOM access to the React state of the component.
For the navigation within the application different views BrowserRouter is used and Routes are defined in the 'Content' component.
To facilitate the use of the logged user data through the application, a Data Context was created using the useContext hook and the logged user data is updated each time there is a successful login.
To manage the access levels 'Access' and 'AccessComponent' components are used and in the last one, the useEffect hook is used to determine if the component is shown if the logged user changes.
The login form has a validation system in place in which both of the inputs are required and must comply with the rules set by a Regex pattern. Each of the inputs have an error message that displays in case that pattern isn´t complied. When both the inputs have valid content, the form is valid enabling the submit button.
For the input validation, a local Javascript file was created with mock user's credentials. The passwords were hashed, for security purposes using the js-sha256 library.
On each submit, the form's data is compared against that file and, if a match exists, that user is set as the current user with his own level of access.
If the login is successful, it navigates programmatically to page 'Home', using the useNavigate hook. If not, an error message is displayed in the div on the bottom of the form.

## Design Notes
Favicons were generated automatically with a favicon tool and added to the application
The application design is based in current company design line.
