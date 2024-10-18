<html>
<body>
<!--StartFragment--><h2>Iteration Plan: Week 09</h2><h3>Team-04</h3><p><strong>Wiki Link:</strong> <a rel="noopener" target="_new" href="https://github.com/Ramakotireddy9505/GDP-Team04-foodiefinds/wiki/Iteration-Plan:-Week-9"><span>Iteration</span><span> Plan</span><span> - Week</span><span> 7</span></a></p><h3>Incomplete Tasks from Previous Iteration</h3><p>The implementation of the user home page has been completed; however, the navigation functionality to other screens within the application remains unfinished. Currently, users are unable to transition from the home page to other sections of the app due to incomplete routing logic. To ensure smooth navigation, we need to properly integrate routing so that users can click on links or buttons on the home page to access their profile pages, settings, and other parts of the application. Once the routing is implemented, users will enjoy a seamless experience when moving between different sections of the app.</p><h3>Tasks Moved to Current Iteration Plan</h3><p>The incomplete navigation functionality from the user home page will be carried over to this current plan.</p><hr><h3>Task Assignments</h3>
Student | Task | Verification
-- | -- | --
Jahnavi | Design the Admin Registration Layout (Front-End) | Review UI design and form validation functionality
Akhila | Design the Admin Login Layout (Front-End) | Test layout and client-side validation
Spandana | Implement Admin Registration Logic (Back-End) | Test API for successful registration and password hashing
Malaya | Implement Admin Login Logic (Back-End) | Test API for successful login and session management
Ramakoti | Set up Routing and API Integration | Ensure proper navigation between screens and API functionality works

<hr><h3>Detailed Task Plans and Verification Steps</h3><ol><li><p><strong>Admin Registration Layout (Front-End) - Jahnavi Chava</strong></p><ul><li><strong>Objective:</strong> Create a user-friendly form for admin registration.</li><li><strong>UI Design Elements:</strong><ul><li>Input fields for Admin Name, Email, Password, and Confirm Password.</li></ul></li><li><strong>Validation Requirements:</strong><ul><li>Implement client-side validation to ensure all fields are required, validate email format, and ensure password and confirm password match.</li></ul></li><li><strong>Styling:</strong><ul><li>Ensure the form is responsive and visually aligned with the application’s theme using CSS or a UI framework like Bootstrap.</li></ul></li><li><strong>Test Cases:</strong><ul><li>Check for correct error messages when fields are left empty.</li><li>Validate the format of email inputs.</li><li>Ensure passwords match and meet specified criteria.</li></ul></li></ul></li><li><p><strong>Admin Login Layout (Front-End) - Akhila Mylavarapu</strong></p><ul><li><strong>Objective:</strong> Build a secure and user-friendly login form for admin users.</li><li><strong>UI Design Elements:</strong><ul><li>Input fields for Email and Password, along with a Login Button, and optional features such as Remember Me and Forgot Password links.</li></ul></li><li><strong>Validation Requirements:</strong><ul><li>Implement client-side validation to ensure fields are filled and validate email format.</li></ul></li><li><strong>Styling:</strong><ul><li>Ensure consistency with the registration page and mobile-friendly layout.</li></ul></li><li><strong>Test Cases:</strong><ul><li>Verify that login fails with incorrect credentials and displays appropriate error messages.</li><li>Test the functionality of the Remember Me feature and password visibility toggle.</li></ul></li></ul></li><li><p><strong>Admin Registration Back-End - Spandana Pandi</strong></p><ul><li><strong>Objective:</strong> Implement server-side logic for secure admin registration.</li><li><strong>Data Handling Steps:</strong><ul><li>Establish a database schema for storing admin details.</li><li>Hash passwords securely using bcrypt before storing.</li></ul></li><li><strong>Validation Steps:</strong><ul><li>Check for duplicate admin accounts by validating existing emails during registration.</li><li>Validate password strength requirements.</li></ul></li><li><strong>API Logic:</strong><ul><li>Create API endpoints to process registration data.</li><li>Return clear error messages for duplicate accounts or invalid input.</li></ul></li><li><strong>Test Cases:</strong><ul><li>Test API responses for successful and failed registration attempts.</li><li>Check error handling for duplicate email registrations.</li></ul></li></ul></li><li><p><strong>Admin Login Back-End - Malaya Sugandhini Seerapu</strong></p><ul><li><strong>Objective:</strong> Implement logic for authenticating admin users.</li><li><strong>Authentication Process:</strong><ul><li>Set up the server to verify credentials against the database.</li><li>Compare the submitted password with the stored hashed password.</li></ul></li><li><strong>Error Handling:</strong><ul><li>Provide user feedback for invalid login attempts.</li><li>Implement account lockout after multiple failed attempts.</li></ul></li><li><strong>Test Cases:</strong><ul><li>Test login attempts with both valid and invalid credentials.</li><li>Verify appropriate feedback for incorrect credentials and successful login.</li></ul></li></ul></li><li><p><strong>Routing and Integration - Ramakoti Reddy Ragipindi</strong></p><ul><li><strong>Objective:</strong> Connect front-end components to the back-end for user interaction.</li><li><strong>Routing Steps:</strong><ul><li>Set up routing for admin registration and login pages, including post-login redirects to the admin dashboard.</li></ul></li><li><strong>API Integration Steps:</strong><ul><li>Connect front-end forms to back-end APIs for data submission.</li><li>Handle success and error messages appropriately in the UI.</li></ul></li><li><strong>Test Cases:</strong><ul><li>Verify that navigation works correctly after successful registration or login.</li><li>Ensure error messages from the back-end are displayed to the user in the front-end.</li></ul></li></ul></li></ol><!--EndFragment-->
</body>
</html>Iteration Plan: Week 07
Team-04
Wiki Link: [Iteration Plan - Week 7](https://github.com/Ramakotireddy9505/GDP-Team04-foodiefinds/wiki/Iteration-Plan:-Week-7)

Incomplete Tasks from Previous Iteration
The implementation of the user home page has been completed; however, the navigation functionality to other screens within the application remains unfinished. Currently, users are unable to transition from the home page to other sections of the app due to incomplete routing logic. To ensure smooth navigation, we need to properly integrate routing so that users can click on links or buttons on the home page to access their profile pages, settings, and other parts of the application. Once the routing is implemented, users will enjoy a seamless experience when moving between different sections of the app.

Tasks Moved to Current Iteration Plan
The incomplete navigation functionality from the user home page will be carried over to this current plan.

Task Assignments
Student	Task	Verification
Jahnavi	Design the Admin Registration Layout (Front-End)	Review UI design and form validation functionality
Akhila	Design the Admin Login Layout (Front-End)	Test layout and client-side validation
Spandana	Implement Admin Registration Logic (Back-End)	Test API for successful registration and password hashing
Malaya	Implement Admin Login Logic (Back-End)	Test API for successful login and session management
Ramakoti	Set up Routing and API Integration	Ensure proper navigation between screens and API functionality works
Detailed Task Plans and Verification Steps
Admin Registration Layout (Front-End) - Jahnavi Chava

Objective: Create a user-friendly form for admin registration.
UI Design Elements:
Input fields for Admin Name, Email, Password, and Confirm Password.
Validation Requirements:
Implement client-side validation to ensure all fields are required, validate email format, and ensure password and confirm password match.
Styling:
Ensure the form is responsive and visually aligned with the application’s theme using CSS or a UI framework like Bootstrap.
Test Cases:
Check for correct error messages when fields are left empty.
Validate the format of email inputs.
Ensure passwords match and meet specified criteria.
Admin Login Layout (Front-End) - Akhila Mylavarapu

Objective: Build a secure and user-friendly login form for admin users.
UI Design Elements:
Input fields for Email and Password, along with a Login Button, and optional features such as Remember Me and Forgot Password links.
Validation Requirements:
Implement client-side validation to ensure fields are filled and validate email format.
Styling:
Ensure consistency with the registration page and mobile-friendly layout.
Test Cases:
Verify that login fails with incorrect credentials and displays appropriate error messages.
Test the functionality of the Remember Me feature and password visibility toggle.
Admin Registration Back-End - Spandana Pandi

Objective: Implement server-side logic for secure admin registration.
Data Handling Steps:
Establish a database schema for storing admin details.
Hash passwords securely using bcrypt before storing.
Validation Steps:
Check for duplicate admin accounts by validating existing emails during registration.
Validate password strength requirements.
API Logic:
Create API endpoints to process registration data.
Return clear error messages for duplicate accounts or invalid input.
Test Cases:
Test API responses for successful and failed registration attempts.
Check error handling for duplicate email registrations.
Admin Login Back-End - Malaya Sugandhini Seerapu

Objective: Implement logic for authenticating admin users.
Authentication Process:
Set up the server to verify credentials against the database.
Compare the submitted password with the stored hashed password.
Error Handling:
Provide user feedback for invalid login attempts.
Implement account lockout after multiple failed attempts.
Test Cases:
Test login attempts with both valid and invalid credentials.
Verify appropriate feedback for incorrect credentials and successful login.
Routing and Integration - Ramakoti Reddy Ragipindi

Objective: Connect front-end components to the back-end for user interaction.
Routing Steps:
Set up routing for admin registration and login pages, including post-login redirects to the admin dashboard.
API Integration Steps:
Connect front-end forms to back-end APIs for data submission.
Handle success and error messages appropriately in the UI.
Test Cases:
Verify that navigation works correctly after successful registration or login.
Ensure error messages from the back-end are displayed to the user in the front-end.