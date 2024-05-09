
**Data Management for FoodieFinds**

**User Collection:**

| Field       | Data Type  | Description                                       |
|-------------|------------|---------------------------------------------------|
| User ID     | INTEGER    | Unique identifier for each user.                  |
| Name        | VARCHAR(100) | User's full name.                               |
| Email       | VARCHAR(100) | User's email address.                           |
| Password    | VARCHAR(255) | Encrypted password for user authentication.      |
| Role        | VARCHAR(100) | User role (admin or regular user).               |
| Preferences | TEXT       | User's restaurant preferences (e.g., favorite cuisines). |

**Restaurant Collection:**
| Field               | Data Type    | Description                                               |
|---------------------|--------------|-----------------------------------------------------------|
| Restaurant ID       | INTEGER      | Unique identifier for each restaurant.                    |
| Name                | VARCHAR(100) | Name of the restaurant.                                   |
| Location            | VARCHAR(255) | Location of the restaurant (address, city, state, zip code). |
| Cuisine             | VARCHAR(100) | Type of cuisine served at the restaurant.                 |
| Price Range         | VARCHAR(50)  | Price range category (e.g., $, $$, $$$).                  |
| Average Rating      | DECIMAL      | Overall rating of the restaurant.                         |
| Open Hours          | VARCHAR(255) | Operating hours of the restaurant.                        |
| Menu Items          | TEXT         | List of menu items offered by the restaurant.             |
| Table Availability  | TEXT         | Real-time availability of tables.                         |
| Photos              | TEXT         | URLs to restaurant photos.                                |


**Reservation Collection:**

| Field            | Data Type    | Description                                                       |
|------------------|--------------|-------------------------------------------------------------------|
| Reservation ID   | INTEGER      | Unique identifier for each reservation.                           |
| User ID          | INTEGER      | User ID of the reserving user (Foreign Key to Users).             |
| Restaurant ID    | INTEGER      | Restaurant ID for the reservation (Foreign Key to Restaurants).    |
| Date             | DATE         | Date of the reservation.                                          |
| Time             | TIME         | Time of the reservation.                                          |
| Party Size       | INTEGER      | Number of people in the reservation.                              |


**Review Collection:**
| Field         | Data Type    | Description                                                             |
|---------------|--------------|-------------------------------------------------------------------------|
| Review ID     | INTEGER      | Unique identifier for each review.                                      |
| User ID       | INTEGER      | User ID of the reviewer (Foreign Key to Users).                         |
| Restaurant ID | INTEGER      | Restaurant ID being reviewed (Foreign Key to Restaurants).               |
| Rating        | DECIMAL      | Rating given by the user (out of 5 stars).                              |
| Review Text   | TEXT         | Review text provided by the user.                                       |
| Date          | DATETIME     | Date when the review was submitted.                                     |

**Relationship between tables:**

**User Table:**
One-to-Many Relationship with Reviews Table: One user can write many reviews.
One-to-Many Relationship with Reservations Table: One user can make multiple reservations.

**Restaurant Table:**
One-to-Many Relationship with Reviews Table: One restaurant can have many reviews.
One-to-Many Relationship with Reservations Table: One restaurant can have multiple reservations.

**Review Table:**
Many-to-One Relationship with Users Table: Many reviews are written by one user.
Many-to-One Relationship with Restaurants Table: Many reviews are for one restaurant.

**Reservation Table:**
Many-to-One Relationship with Users Table: Many reservations are made by one user.
Many-to-One Relationship with Restaurants Table: Many reservations are for one restaurant.

**Initial Plans to Secure Data:**

**Access Restriction:** Implement role-based access control (RBAC) to restrict access to certain features or data based on user roles (admin or regular user). Ensure that only admins have access to functionalities related to restaurant and review management. Regular users should only have access to features such as restaurant discovery and reservation. 

**Encryption:** Utilize hashing algorithms (e.g., bcrypt) to securely encrypt and store user passwords in the database. Ensure that sensitive data fields (e.g., passwords, email addresses) are encrypted before storage. Use SSL/TLS encryption to secure data transmission between the client application and the server. Mapping of Functional 

**Requirements to Data Storage:**

**System Registration and Authentication:** User registration and authentication data are stored in the Users table, including name, email, and password fields. Role-based access control ensures that only authenticated users with appropriate roles can access personalized features.

**Restaurant Exploration and Management:** Restaurant data is stored in the Restaurants table, including details such as name, location, cuisine, ratings, and menu items. Admins can add new restaurants and reviews through the admin interface, which updates the Restaurants and Reviews tables accordingly. 


**Integration with Restaurant Data Sources:** Real-time updates on restaurant availability and menus are fetched from external restaurant APIs and stored in the Restaurants table. Personalized Restaurant Search: User preferences stored in the Users table are utilized for personalized restaurant recommendations and search criteria. Search algorithms match user criteria with restaurant data stored in the Restaurants table to display relevant search results.

**Admin Review Management:** Admin-contributed reviews are securely stored in the Reviews table, linked to the respective restaurant and user IDs.

**Sorting of Restaurant Reviews:** Reviews associated with each restaurant are stored in the Reviews table and can be sorted based on user-selected criteria.

**Restaurant Reservation Management:** Reservation details, including restaurant, date, time, and party size, are stored in the Reservations table. Available restaurants and reservation options are fetched from the Reservations table to facilitate the booking process.

