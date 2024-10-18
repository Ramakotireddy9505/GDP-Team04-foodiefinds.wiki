
## 1. Introduction
This document outlines the test plan for the **FoodieFinds** application, developed using Node.Js and MongoDB. The goals of this plan are to ensure that the application meets the specified functional requirements, including System Registration and Authentication, Restaurant Exploration and Management, and Admin Review Management.  
Constraints for this plan include limited time for non-functional testing, such as performance testing, and a focus on core functionality over extended features.

## 2. References
- **FoodieFinds**  
  This app aims to enhance the client's workflow by providing a centralized platform for restaurant discovery and reservation management. By streamlining the process of finding and booking dining options, FoodieFinds will improve user satisfaction and operational efficiency.  
  Link to Functional Requirements: [Functional Requirements List (Iteration 2)](https://github.com/Ramakotireddy9505/GDP-Team04-foodiefinds/wiki/Functional-Requirements-List-(Iteration-2))

## 3. Features to be Tested:
The functional requirements can be grouped into related features for testing:

### 1. System Registration and Authentication
- The system **SHALL** validate user-provided personal information during registration, including name, email, and password.
- The system **SHALL** authenticate users during the login process.

### 2. Restaurant Exploration and Management
- The system **SHALL** allow users to navigate through the app to discover restaurants.
- The system **SHALL** enable users to search for restaurants based on ratings and preferred cuisines.
- The system **SHALL** facilitate admin input for adding restaurants and reviews.

### 3. Integration with Restaurant Data Sources
- The system **SHALL** communicate with restaurant APIs for data retrieval.
- The system **SHALL** retrieve up-to-date information on restaurant availability and menus.

### 4. Personalized Restaurant Search
- The system **SHALL** provide access to the restaurant search feature.
- The system **SHALL** allow users to enter search keywords and select filters.

### 5. Admin Review Management
- The system **SHALL** provide access to the restaurant management interface for admins.
- The system **SHALL** include admin-contributed reviews in the restaurant profiles.

### 6. Sorting of Restaurant Reviews
- The system **SHALL** provide access to the reviews section of a restaurant and allow users to select sorting criteria for reviews.

### 7. Restaurant Reservation Management
- The system **SHALL** offer a reservation section for users to book reservations at restaurants.
- The system **SHALL** allow users to select restaurant, date, time, and party size for the reservation.

### 8. Favorites Management
- The system **SHALL** provide users with the ability to mark restaurants or recipes as favorites.
- The system **SHALL** allow users to view a list of their favorite restaurants or recipes.
- The system **SHALL** enable users to remove restaurants from their favorites list.

## Feature Description

| **Feature Description**                | **List of Functional Requirements**                                                    |
|----------------------------------------|---------------------------------------------------------------------------------------|
| **System Registration and Authentication** | FR 1.1: Validate user information during registration (name, email, password). FR 1.2: Authenticate users during login. |
| **Restaurant Exploration and Management**   | FR 2.1: Navigate the app to discover restaurants. FR 2.2: Search restaurants by ratings and cuisines. FR 2.3: Admin input for adding restaurants and reviews. |
| **Integration with Restaurant Data Sources** | FR 3.1: Communicate with restaurant APIs for data retrieval. FR 3.2: Retrieve current restaurant availability and menu details. |
| **Personalized Restaurant Search**      | FR 4.1: Provide restaurant search access. FR 4.2: Allow users to enter keywords and filters for searching. |
| **Admin Review Management**             | FR 5.1: Provide admin access to restaurant management interface. FR 5.2: Include admin-contributed reviews in restaurant profiles. |
| **Sorting of Restaurant Reviews**       | FR 6: Allow users to access and sort restaurant reviews.                              |
| **Restaurant Reservation Management**   | FR 7.1: Offer a reservation section for booking restaurants. FR 7.2: Let users select restaurant, date, time, and party size for reservations. |
| **Favorites Management**                | FR 8.1: Allow users to mark restaurants or recipes as favorites. FR 8.2: Let users view a list of their favorite restaurants or recipes. FR 8.3: Enable users to remove restaurants from their favorites list. |

## 4. Features Not to be Tested:
1. **Cross-Platform Compatibility Testing**  
   Reason: May not be required if the application is initially intended for a single platform.
2. **Integration with External Systems**  
   Reason: If there are no third-party integrations, these tests may not be necessary.
3. **Performance Testing for Large Scale Users**  
   Reason: If the application is in the early stages and not expected to have many concurrent users, performance testing may not be critical.

## 5. Approach

### Tools
- Mocha/Jest for Unit testing and Integration testing.
- MongoDB for database validation.

### Methods
- **Unit Testing**: Mocha/Jest will be used to test individual components like controllers, services, and repositories.
- **Integration Testing**: Verifying interactions between application layers, particularly between service and database (MongoDB).
- **UI Testing**: Using Mocha to validate user interactions like Reservation management, adding Reviews, and Adding Restaurants.

## Test Cases

### 1. System Registration and Authentication
- **How it will be tested**:
  - Test registration with valid and invalid personal information (e.g., name, email format, password complexity).
  - Test successful and failed login attempts.
  - Test that the authentication process securely handles credentials.
- **Test Cases**:
  - General cases: Register with correct personal information, login with valid credentials.
  - Error cases: Attempt to register with invalid details, login with incorrect credentials.
  - Edge cases: Test registration and login with edge-case email addresses or password formats.
- **Pass/Fail Criteria**: Registration should only succeed with valid information. Authentication should securely log in valid users and deny access to invalid credentials.

### 2. Restaurant Exploration and Management
- **How it will be tested**:
  - Test the navigation system and ensure it allows smooth exploration of restaurants.
  - Validate search functionality by filtering restaurants using ratings and cuisine preferences.
  - Test admin functionality for adding restaurants and reviews.
- **Test Cases**:
  - General cases: Navigate through different restaurant categories, use search filters.
  - Error cases: Test system response when search criteria are missing or invalid.
  - Edge cases: Test with large numbers of restaurants and reviews in the database.
- **Pass/Fail Criteria**: Users should be able to navigate and find restaurants smoothly, and admins should be able to add or manage content effectively.

### 3. Integration with Restaurant Data Sources
- **How it will be tested**:
  - Test API integration to ensure data retrieval works seamlessly.
  - Validate that the system retrieves the latest restaurant availability and menu information.
- **Test Cases**:
  - General cases: Ensure real-time data is correctly displayed from APIs.
  - Error cases: Test system behavior when APIs are down or return errors.
  - Edge cases: Test API performance when retrieving large datasets.
- **Pass/Fail Criteria**: The system must retrieve and display up-to-date information accurately and without delays.

### 4. Personalized Restaurant Search
- **How it will be tested**:
  - Test the functionality of the search and filter options.
  - Validate results accuracy based on user-provided search criteria.
- **Test Cases**:
  - General cases: Perform searches using different keywords and filters.
  - Error cases: Test system response when no results match the search criteria.
  - Edge cases: Test search performance with large amounts of data.
- **Pass/Fail Criteria**: The system must return accurate search results based on user inputs.

### 5. Admin Review Management
- **How it will be tested**:
  - Test admin access to the review management interface.
  - Validate the display of admin-contributed reviews on restaurant profiles.
- **Test Cases**:
  - General cases: Admins should be able to add and manage reviews.
  - Error cases: Test how the system handles failed review submissions or missing information.
  - Edge cases: Test with large numbers of reviews to ensure performance stability.
- **Pass/Fail Criteria**: Admins must have full access to review management, and reviews should be displayed correctly.

### 6. Sorting of Restaurant Reviews
- **How it will be tested**:
  - Test sorting functionality for reviews based on different criteria (e.g., most recent, highest-rated).
- **Test Cases**:
  - General cases: Verify that sorting options work correctly.
  - Error cases: Test system behavior when invalid sorting criteria are selected.
  - Edge cases: Test sorting with a large number of reviews.
- **Pass/Fail Criteria**: Sorting must function properly and return reviews in the correct order.

### 7. Restaurant Reservation Management
- **How it will be tested**:
  - Test reservation functionality, including date, time, restaurant selection, and party size.
- **Test Cases**:
  - General cases: Make successful reservations with valid inputs.
  - Error cases: Test system behavior when reservation details are incorrect or missing.
  - Edge cases: Test making reservations during peak times or with conflicting reservations.
- **Pass/Fail Criteria**: The reservation system must function smoothly, allowing users to book with accurate inputs.

### 8. Favorites Management
- **How it will be tested**:
  - Test functionality for adding and removing restaurants or recipes from favorites.
  - Validate that users can view their favorite list and manage it accordingly.
- **Test Cases**:
  - General cases: Add and remove favorites successfully.
  - Error cases: Test system behavior when trying to add duplicates or manage favorites with invalid actions.
  - Edge cases: Test performance with large numbers of favorite items.
- **Pass/Fail Criteria**: Users should be able to manage their favorites seamlessly.

# System Registration and Authentication

| Requirement | Test Case Description                                         | Test Type   | Person Responsible | Completed          |
|-------------|---------------------------------------------------------------|-------------|--------------------|--------------------|
| FR 1.1      | Validate user-provided personal information during registration| Unit        | Malaya Sugandhini   | November 10, 2024  |
| FR 1.2      | Authenticate users during the login process                   | Unit        | Rama Koti           | November 12, 2024  |

# Restaurant Exploration and Management

| Requirement | Test Case Description                                         | Test Type   | Person Responsible | Completed          |
|-------------|---------------------------------------------------------------|-------------|--------------------|--------------------|
| FR 2.1      | Allow users to navigate through the app to discover restaurants| UI          | Jahnavi             | November 15, 2024  |
| FR 2.2      | Enable users to search for restaurants based on ratings and preferred cuisines | UI | Akhila | November 18, 2024  |
| FR 2.3      | Facilitate admin input for adding restaurants and reviews      | Integration | Spandana            | November 25, 2024  |

# Integration with Restaurant Data Sources

| Requirement | Test Case Description                                         | Test Type   | Person Responsible | Completed          |
|-------------|---------------------------------------------------------------|-------------|--------------------|--------------------|
| FR 3.1      | Communicate with restaurant APIs for data retrieval            | Integration | Malaya Sugandhini   | October 30, 2024   |
| FR 3.2      | Retrieve up-to-date information on restaurant availability and menus | Integration | Rama Koti | November 3, 2024   |

# Personalized Restaurant Search

| Requirement | Test Case Description                                         | Test Type   | Person Responsible | Completed          |
|-------------|---------------------------------------------------------------|-------------|--------------------|--------------------|
| FR 4.1      | Provide access to the restaurant search feature               | UI          | Jahnavi             | November 1, 2024   |
| FR 4.2      | Allow users to enter search keywords and select filters       | UI          | Akhila              | November 20, 2024  |

# Admin Review Management

| Requirement | Test Case Description                                         | Test Type   | Person Responsible | Completed          |
|-------------|---------------------------------------------------------------|-------------|--------------------|--------------------|
| FR 5.1      | Provide access to the restaurant management interface for admins | UI        | Spandana            | November 7, 2024   |
| FR 5.2      | Include admin-contributed reviews in the restaurant profiles   | Integration | Malaya Sugandhini   | November 6, 2024   |

# Sorting of Restaurant Reviews

| Requirement | Test Case Description                                         | Test Type   | Person Responsible | Completed          |
|-------------|---------------------------------------------------------------|-------------|--------------------|--------------------|
| FR 6.1      | Provide access to the reviews section of a restaurant          | UI          | Rama Koti           | November 2, 2024   |
| FR 6.2      | Allow users to select sorting criteria for reviews            | UI          | Jahnavi             | November 8, 2024   |

# Restaurant Reservation Management

| Requirement | Test Case Description                                         | Test Type   | Person Responsible | Completed          |
|-------------|---------------------------------------------------------------|-------------|--------------------|--------------------|
| FR 7.1      | Offer a reservation section for users to book reservations at restaurants | UI | Akhila | November 4, 2024   |
| FR 7.2      | Allow users to select restaurant, date, time, and party size for the reservation | Integration | Spandana | November 5, 2024   |

# Favorites Management

| Requirement | Test Case Description                                         | Test Type   | Person Responsible | Completed          |
|-------------|---------------------------------------------------------------|-------------|--------------------|--------------------|
| FR 8.1      | Provide users with the ability to mark restaurants or recipes as favorites | UI | Malaya Sugandhini | November 10, 2024  |
| FR 8.2      | Allow users to view a list of their favorite restaurants or recipes | UI | Rama Koti | November 12, 2024  |
| FR 8.3      | Enable users to remove restaurants from their favorites list   | Integration | Jahnavi             | November 3, 2024   |



