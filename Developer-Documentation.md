# FoodieFinds Project Documentation

## Overview

FoodieFinds is a comprehensive restaurant discovery and dining recommendation platform designed to help users find the best dining experiences based on their preferences, location, and dining needs. The app aims to provide a seamless, user-friendly experience for discovering restaurants, browsing reviews, and booking tables. By integrating with restaurant APIs, FoodieFinds offers users real-time data on availability, menus, and offers, while also providing personalized recommendations.

For more in-depth technical information, please refer to the project wiki: [Foodie Finds Wiki Link](#)


---

## Tools and Services

### Frontend Development
- **HTML**: Used to structure the web pages and define the content layout.
- **CSS**: Styles the frontend for a responsive and visually appealing design.
- **JavaScript**: Adds interactivity, allowing users to filter restaurants and view reviews.

### Backend Development
- **Node.js**: Provides a server-side environment for efficient data handling.
- **Express.js**: A framework that simplifies API development, routing, and middleware use.

### Database
- **MongoDB Atlas**: A cloud-based NoSQL database to store restaurant and user data.

### Email Services
- **Google SMTP**: Used to send notifications to users via email.

### File Storage
- **Cloudinary**: Manages image uploads for restaurant images and optimizes them for faster loading.

### Testing & Development Tools
- **Mocha**: For writing and running unit tests.
- **ThunderClient**: For testing APIs directly within VS Code.
- **GitHub**: For code collaboration and version control.
- **VS Code**: The preferred code editor due to its powerful extensions and debugging features.

---

## Development Environment Setup

### Prerequisites
1. **Node.js and npm**: Install from the [Node.js website](https://nodejs.org/).
2. **MongoDB Atlas**: Create an account on [MongoDB Atlas](https://www.mongodb.com/cloud/atlas).
3. **Git**: Download and set up from the [Git website](https://git-scm.com/).

### Steps

1. **Clone the Repository**: Clone the FoodieFinds repository to your local environment.
    ```bash
    git clone https://github.com/Ramakotireddy9505/GDP-Team04-foodiefinds
    cd FoodieFinds
    ```

2. **Install Dependencies**: Install all required dependencies with npm.
    ```bash
    npm install
    ```

3. **Set Up Environment Variables**: Add sensitive information to a `.env` file in the project root. Include variables like MongoDB URI, email credentials, and Cloudinary details:
    ```plaintext
    MONGODB_URI=mongodb-uri
    SMTP_USER=smtp-user
    SMTP_PASS=smtp-password
    CLOUDINARY_CLOUD_NAME=cloudinary-cloud-name
    CLOUDINARY_API_KEY=cloudinary-api-key
    CLOUDINARY_API_SECRET=cloudinary-api-secret
    ```

    - **Notes**:
        - `MONGODB_URI`: MongoDB Atlas connection string.
        - `SMTP_USER` and `SMTP_PASS`: Google SMTP credentials.
        - `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET`: Available from your Cloudinary account.

### How to Set Up Cloudinary API
To configure Cloudinary for image uploads:
1. Create an account on [Cloudinary](https://cloudinary.com/).
2. Go to the Dashboard to view your account details.
3. Copy the Cloud Name, API Key, and API Secret from the Dashboard.
4. Add these to your `.env` file using the format above.

---

## Running FoodieFinds Locally

1. **Start the Development Server**:
    - Run the backend server:
    ```bash
    npm start
    ```
    - By default, it will be accessible at `http://localhost:4000`.

2. **API Testing**:
    - Use ThunderClient in VS Code to test API functionality by sending requests to endpoints like:
        - `/restaurants`: Fetch all restaurant data.
        - `/user-preferences`: Retrieve personalized recommendations.

3. **Run Unit Tests**:
    - Run the unit tests with Mocha:
    ```bash
    npm test
    ```

4. **Access the Application**:
    - Open your web browser and navigate to `http://localhost:4000` to interact with the FoodieFinds web app.

---

## Project Structure Overview

- **/src**: Backend code.
    - **/controllers**: Business logic for managing requests.
    - **/routes**: API endpoints for Express.
    - **/models**: Mongoose schemas for MongoDB collections.
    - **/utils**: Utility functions and helper files.
- **/public**: Frontend assets like HTML, CSS, and JavaScript.
    - **/admin**: Admin static files.
- **/tests**: Contains Mocha test cases for unit testing.

---

## Additional Notes for New Developers

1. **Database Configuration**:
    - MongoDB Atlas requires IP whitelisting to connect from different networks. Ensure you authorize your IP in the MongoDB Atlas dashboard.

2. **Image Management**:
    - Cloudinary allows you to organize image folders for better management. Use Cloudinary transformations for optimized image loading.

3. **SMTP Configuration**:
    - Be mindful of Google SMTP’s rate limits to avoid account restrictions. If two-factor authentication is enabled, you may need to create an app-specific password.

---

## Troubleshooting Tips

1. **Server Not Starting**:
    - Double-check the MongoDB URI and ensure your IP is whitelisted.
    - Verify that all necessary environment variables are present in the `.env` file.

2. **Email Sending Issues**:
    - Confirm SMTP credentials. If using two-factor authentication, generate an app password.

3. **Image Upload Failures**:
    - Ensure your Cloudinary credentials are correctly set up.