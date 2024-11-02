# Deployment Documentation – FoodieFinds

## 1) Requirements for Deploying FoodieFinds Code
To successfully deploy the FoodieFinds application, we need the following:

- **Server Environment**: A reliable server or cloud hosting service. VPS services like DigitalOcean or Render, as well as cloud platforms like AWS or Google Cloud, are suitable options. We will be using Render to deploy our application.
- **Node.js and npm**: The backend of the FoodieFinds application relies on Node.js, so having Node.js and npm installed is essential.
- **Database**: MongoDB Atlas serves as the cloud database for storing restaurant data, user preferences, and other related information.
- **File Storage and Image Optimization**: Cloudinary is used to store and serve optimized images of restaurant interiors and dishes. This ensures fast loading times and better user experience.
- **Email Service**: Google SMTP is used to manage email notifications. This requires setting up Google’s SMTP server credentials for automated emails like confirmations and updates.
- **Environment Variables**: Sensitive information such as API keys, database URIs, and email credentials are stored in environment variables to protect them from public access.
- **Version Control**: GitHub is used for version control to manage, update, and deploy code from a central repository.

## 2) Steps a Developer Must Take to Deploy FoodieFinds to Production
To deploy FoodieFinds in a production environment, we should:

1. **Set Up the Server Environment**: Choose a cloud hosting provider or VPS, configure the environment, and make sure required dependencies (like Node.js and npm) are available.
2. **Database Configuration**: Set up a MongoDB Atlas account and configure the database cluster. Obtain the connection URI and whitelist the server’s IP to allow access to the database.
3. **File Storage Configuration**: Register for Cloudinary, create a cloud for storing images, and get the necessary API credentials.
4. **Set Up Email Service**: Configure Google SMTP for email notifications by setting up SMTP credentials in the Google account.
5. **Environment Variable Configuration**: In the production environment, create environment variables for all sensitive credentials and URIs, including the MongoDB URI, Cloudinary keys, SMTP details, and any secret keys.
6. **Clone and Install Dependencies**: Clone the GitHub repository for FoodieFinds on the server and install all dependencies using npm.
7. **Process Management**: Use a process manager like PM2 to handle the application’s lifecycle, ensuring that it stays running and can automatically restart in case of failure.
8. **Set Up Reverse Proxy (Optional)**: If using a VPS, set up Nginx as a reverse proxy to handle incoming HTTP requests, ensuring that traffic is properly routed to the application.
9. **Testing**: Run tests to verify functionality, including API endpoints and email notifications. Test the deployment from a browser and tools like ThunderClient to confirm successful deployment.
10. **Enable Security Measures**: Ensure SSL certification for HTTPS, secure firewall configurations, and maintain regular updates on server and application dependencies.

## Steps for Deploying FoodieFinds on Render Hosting Platform
Render is a cloud hosting service that simplifies deployment for web applications, making it ideal for our web app FoodieFinds. Render provides free hosting for basic web apps. Here’s how to deploy on Render:

1. **Create a Render Account**: Sign up for an account on Render.com.
2. **Connect GitHub Repository**: Link your GitHub account to Render to allow access to the FoodieFinds repository.
3. **Create a New Web Service**: Select “New Web Service” on the Render dashboard and choose the project repository.
4. **Configure Environment Variables**: Under “Environment,” input all required environment variables, including the MongoDB URI, Cloudinary API keys, and SMTP credentials. This keeps sensitive information secure and accessible to the application.
5. **Select Build and Start Commands**: Specify the build command (`npm install`) and the start command (`npm start` or `node src/index.js`) based on the project setup.
6. **Set Up Custom Domain (Optional)**: Configure a custom domain through Render if desired, and set up SSL to enable HTTPS for secure data transmission.
7. **Monitor the Deployment**: Once deployed, Render provides a live dashboard to monitor your application’s logs, uptime, and error reports.
8. **Testing and Verification**: Open the deployed URL to verify that the FoodieFinds application is live and functional. Test endpoints and API functionality as a final step.

These steps provide a seamless deployment experience, taking advantage of Render’s built-in tools for scalability, environment management, and monitoring.
