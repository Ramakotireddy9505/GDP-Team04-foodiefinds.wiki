# Iteration Plan - Week 9

## Team-04

**Wiki Link:** [Iteration Plan - Week 9](https://github.com/Ramakotireddy9505/GDP-Team04-foodiefinds/wiki/Iteration-Plan:-Week-9)

---

### Incomplete Tasks from Previous Iteration

The implementation of the user home page has been completed; however, the navigation functionality to other screens within the application remains unfinished. Currently, users are unable to transition from the home page to other sections of the app due to incomplete routing logic. To ensure smooth navigation, we need to properly integrate routing so that users can click on links or buttons on the home page to access their profile pages, settings, and other parts of the application. Once the routing is implemented, users will enjoy a seamless experience when moving between different sections of the app.

---

### Tasks Moved to Current Iteration Plan

The incomplete navigation functionality from the user home page will be carried over to this current plan.

---

### Task Assignments

| **Student**       | **Task**                                 | **Verification**                                      |
|--------------------|------------------------------------------|------------------------------------------------------|
| Jahnavi           | Design the Admin Registration Layout (Front-End) | Review UI design and form validation functionality   |
| Akhila            | Design the Admin Login Layout (Front-End) | Test layout and client-side validation              |
| Spandana          | Implement Admin Registration Logic (Back-End) | Test API for successful registration and password hashing |
| Malaya            | Implement Admin Login Logic (Back-End)   | Test API for successful login and session management |
| Ramakotireddy     | Set up Routing and API Integration        | Ensure proper navigation between screens and API functionality works |

---

### Detailed Task Plans and Verification Steps

#### **Admin Registration Layout (Front-End) - Jahnavi Chava**

**Objective:** Create a user-friendly form for admin registration.

**UI Design Elements:**
- Input fields for Admin Name, Email, Password, and Confirm Password.

**Validation Requirements:**
- Implement client-side validation to ensure all fields are required.
- Validate email format.
- Ensure password and confirm password match.

**Styling:**
- Ensure the form is responsive and visually aligned with the application’s theme using CSS or a UI framework like Bootstrap.

**Test Cases:**
- Check for correct error messages when fields are left empty.
- Validate the format of email inputs.
- Ensure passwords match and meet specified criteria.

---

#### **Admin Login Layout (Front-End) - Akhila Mylavarapu**

**Objective:** Build a secure and user-friendly login form for admin users.

**UI Design Elements:**
- Input fields for Email and Password, along with a Login Button, and optional features such as Remember Me and Forgot Password links.

**Validation Requirements:**
- Implement client-side validation to ensure fields are filled and validate email format.

**Styling:**
- Ensure consistency with the registration page and mobile-friendly layout.

**Test Cases:**
- Verify that login fails with incorrect credentials and displays appropriate error messages.
- Test the functionality of the Remember Me feature and password visibility toggle.

---

#### **Admin Registration Back-End - Spandana Pandi**

**Objective:** Implement server-side logic for secure admin registration.

**Data Handling Steps:**
- Establish a database schema for storing admin details.
- Hash passwords securely using bcrypt before storing.

**Validation Steps:**
- Check for duplicate admin accounts by validating existing emails during registration.
- Validate password strength requirements.

**API Logic:**
- Create API endpoints to process registration data.
- Return clear error messages for duplicate accounts or invalid input.

**Test Cases:**
- Test API responses for successful and failed registration attempts.
- Check error handling for duplicate email registrations.

---

#### **Admin Login Back-End - Malaya Sugandhini Seerapu**

**Objective:** Implement logic for authenticating admin users.

**Authentication Process:**
- Set up the server to verify credentials against the database.
- Compare the submitted password with the stored hashed password.

**Error Handling:**
- Provide user feedback for invalid login attempts.
- Implement account lockout after multiple failed attempts.

**Test Cases:**
- Test login attempts with both valid and invalid credentials.
- Verify appropriate feedback for incorrect credentials and successful login.

---

#### **Routing and Integration - Ramakoti Reddy Ragipindi**

**Objective:** Connect front-end components to the back-end for user interaction.

**Routing Steps:**
- Set up routing for admin registration and login pages, including post-login redirects to the admin dashboard.

**API Integration Steps:**
- Connect front-end forms to back-end APIs for data submission.
- Handle success and error messages appropriately in the UI.

**Test Cases:**
- Verify that navigation works correctly after successful registration or login.
- Ensure error messages from the back-end are displayed to the user in the front-end.
