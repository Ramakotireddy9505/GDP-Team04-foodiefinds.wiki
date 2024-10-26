# Iteration Plan: Week 10 (Group-4)

## 1. Tasks from Previous Iteration Not Completed
In the previous iteration, the navigation between screens was not completed due to incomplete routing logic. This prevented users from accessing other sections of the app, such as reservation booking and review sorting. Once routing is fully implemented, users will be able to move between different parts of the app seamlessly.

## 2. Tasks Moved to the Current Plan
The user home page requires navigation to other pages, so we will move that task to this current plan. The task of completing the navigation functionality, including setting up the routing logic to allow users to move between screens, will be moved to the current plan. This is essential to enable access to features like reservation booking and review sorting.

## 3. Task Assignment

| Student   | Task                                                                  | Verification                                                                                       |
|-----------|-----------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|
| Jahnavi   | Design and implement the Reservation Booking Layout using HTML and CSS | Review the UI design for the reservation booking page and test form validation functionality.       |
| Akhila    | Create the Review Sorting Layout with HTML and CSS                    | Test the layout to ensure proper selection and display of sorting criteria (e.g., by rating, date).|
| Spandana  | Develop the backend logic for Reservation Booking using API calls     | Test API for successful reservation processing, including validating date, time, and party size.    |
| Sugandhini| Implement the backend logic for Review Sorting based on user preferences | Test API to ensure reviews are sorted correctly based on user-selected criteria.                   |
| Ramakoti  | Integrate routing and API for Reservation and Review sections, ensuring HTML components work together | Ensure seamless navigation between screens and verify API integration for real-time booking and sorting functionality. |

## 4. Plan for Demonstrating Task Completion

### 1. Frontend Design and Implementation Verification (HTML & CSS)
- **Jahnavi (Reservation Booking Layout)**
  - **Verification**: Confirm that all elements on the Reservation Booking page meet the UI design specifications, including layout, fonts, colors, and responsive design.
  - **Testing**: Test form validation for all input fields, including date, time, and party size.
  - **Demo**: Present a functional walkthrough, where a user successfully fills out the form with real-time validation feedback.
  
- **Akhila (Review Sorting Layout)**
  - **Verification**: Verify the Review Sorting page layout for correct sorting options (by rating, date, etc.) and ensure each element is properly styled and responsive.
  - **Testing**: Test the selection and display of sorting criteria for functionality.
  - **Demo**: Showcase the page's layout and sorting options by selecting different criteria and observing immediate changes.

### 2. Backend API Development and Integration Verification
- **Spandana (Reservation Booking Logic)**
  - **Verification**: Confirm backend API for Reservation Booking correctly receives, processes, and stores reservation details (date, time, party size).
  - **Testing**: Conduct multiple reservation requests to test successful booking, ensuring proper data validation and error handling.
  - **Demo**: Demonstrate a complete booking cycle from entering details to receiving a booking confirmation.

- **Sugandhini (Review Sorting Logic)**
  - **Verification**: Confirm the Review Sorting API effectively sorts reviews based on user-selected criteria (e.g., rating, date).
  - **Testing**: Conduct tests with sample data to ensure reviews are displayed correctly according to each sorting option.
  - **Demo**: Present a working demonstration showing a series of sorting options applied to reviews, confirming accurate sorting.

### 3. Routing and API Integration Verification
- **Ramakoti (Routing and API Integration for Reservation and Review Sections)**
  - **Verification**: Verify that all routes within the app work seamlessly, allowing users to navigate between the Reservation Booking and Review Sorting sections without errors.
  - **Testing**: Perform end-to-end tests for page transitions, ensuring each button or link correctly loads the corresponding screen.
  - **Demo**: Show full navigation across sections, confirming data flows correctly between the frontend and backend and real-time booking and sorting data appear as expected.
