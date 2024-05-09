
**Data Management for FoodieFinds**



**1.Users Collection:**

•Each document in the "users" collection represents a user.

•Fields: UserID, Name, Email, Password, Role, Preferences.

**sample document of above collection :**
```
{
  "UserID": "",
  "Name": "",
  "Email": "",
  "Password": "",
  "Role": "",
  "Preferences": ""
}
```

**2.Restaurants Collection:**

•Each document in the "restaurants" collection represents a restaurant.

•Fields: RestaurantID, Name, Location, Cuisine, PriceRange, AverageRating, OpenHours, MenuItems, TableAvailability, Photos.

Sample document in collection:
```
{
  "RestaurantID": "",
  "Name": "",
  "Location": "",
  "Cuisine": "",
  "PriceRange": "",
  "AverageRating": "",
  "OpenHours": "",
  "MenuItems": "",
  "TableAvailability": "",
  "Photos": ""
}
```

**3.Reservations Collection:**

•Each document in the "reservations" collection represents a reservation.

•Fields: ReservationID, UserID, RestaurantID, Date, Time, PartySize.

sample document of above collection:

```
{
  "ReservationID": "",
  "UserID": "",
  "RestaurantID": "",
  "Date": "",
  "Time": "",
  "PartySize": ""
}
```

**4.Reviews Collection:**

•Each document in the "reviews" collection represents a review.

•Fields: ReviewID, UserID, RestaurantID, Rating, ReviewText, Date.

sample document of above collection:

```
{
  "ReviewID": "",
  "UserID": "",
  "RestaurantID": "",
  "Rating": "",
  "ReviewText": "",
  "Date": ""
}
```

**Initial Plans to Secure Data:**

**Access Restriction:** Implement role-based access control (RBAC) to restrict access to certain features or data based on user roles (admin or regular user). Ensure that only admins have access to functionalities related to restaurant and review management. Regular users should only have access to features such as restaurant discovery and reservation. 

**Encryption:** Utilize hashing algorithms (e.g., bcrypt) to securely encrypt and store user passwords in the database. Ensure that sensitive data fields (e.g., passwords, email addresses) are encrypted before storage. Use SSL/TLS encryption to secure data transmission between the client application and the server. Mapping of Functional 

**Requirements to Data Storage:**

**System Registration and Authentication:** User registration and authentication data are stored in the Users collection, including name, email, and password fields. Role-based access control ensures that only authenticated users with appropriate roles can access personalized features.

**Restaurant Exploration and Management:** Restaurant data is stored in the Restaurants collection, including details such as name, location, cuisine, ratings, and menu items. Admins can add new restaurants and reviews through the admin interface, which updates the Restaurants and Reviews Collections accordingly. 


**Integration with Restaurant Data Sources:** Real-time updates on restaurant availability and menus are fetched from external restaurant APIs and stored in the Restaurants collection. 

**Personalized Restaurant Search:** User preferences stored in the Users collection are utilized for personalized restaurant recommendations and search criteria. Search algorithms match user criteria with restaurant data stored in the Restaurants collection to display relevant search results.

**Admin Review Management:** Admin-contributed reviews are securely stored in the Reviews collection, linked to the respective restaurant and user IDs.

**Sorting of Restaurant Reviews:** Reviews associated with each restaurant are stored in the Reviews collection and can be sorted based on user-selected criteria.

**Restaurant Reservation Management:** Reservation details, including restaurant, date, time, and party size, are stored in the Reservations collection. Available restaurants and reservation options are fetched from the Reservations collection to facilitate the booking process.

