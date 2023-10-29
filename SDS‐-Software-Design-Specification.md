#
# **Software Design Specification**

# **For Room Rental Service Application**

### Prepared by

- **Md. Amanullah Shah; ID: 2121737642**
- **Md Mehedi Hasan Shishir; ID: 2121491642**

**North South University;**
**Software Engineering (CSE327);**
**25th September, 2023**




#
# **Use Case Diagram**

##
![Use case diagram drawio](https://github.com/amanullahshah32/Obokash_RoomRental/assets/141955408/d441c250-3b7b-4796-85f5-65a20161ecac)


##


#
# **Expanded Use Case**

### ****Title: Property Listing/Room Adding****

**Actor:** Property Owner

**Scenario:** Property owners add accommodations for rent.

**Scope:** Property owners interact with the platform to create property listings.

**Level:** Property owners use the system to list properties; administrators oversee listing approvals.

**Extensions:**

* **Property Details:** Prompt for complete property information (type, location, price, amenities).

* **Media Upload:** Enable image/video uploads with error handling.

* **Payment Setup:** Set up payment methods for listing fees/commissions, provide error resolution.

* **Listing Review:** Administrative review process for policy compliance and content appropriateness.

**Exceptions:**

Required page not found

No database connection

**Preconditions:**

Property owner has an account.

Property owner is logged in.

Property details and media are prepared.

**Postconditions:**

Property listing added and visible.

Property owner receives confirmation.

**Stakeholders:**

* **Property Owners:** List and manage properties.

* **Accommodation Seekers:** Search for accommodations.

* **Platform Administrators:** Review and moderate listings.

* **Payment Service Providers:** Process fees/commissions.

### ****Title: Personalized Accommodation Recommendations****

**Actor:** Accommodation Seeker

**Scenario:** The system provides tailored accommodation suggestions based on user preferences, history, and location.

**Scope:** Delivering customized accommodation recommendations to users.

**Level:** Accommodation seekers interact with the recommendation system; algorithms analyze data for suggestions.

**Extensions:**

* **User Profile:** Encourage users to complete profiles with preferences like location, budget, amenities.

* **Location-Based Recommendations:** Suggest accommodations based on user's or input location.

* **Filtering and Sorting:** Allow users to refine recommendations using filters and sorting; offer guidance for ease of use.

**Exceptions:**

Required page not found

No database connection

**Preconditions:**

User has a registered platform account.

User is logged in.

User has provided preferences or built a profile.

**Postconditions:**

User receives personalized accommodation recommendations.

User can view recommended accommodations and make bookings.

User interactions are recorded for system enhancements.

**Stakeholders:**

* **Accommodation Seeker:** Benefits from personalized recommendations.

* **Platform Administrators:** Monitor algorithms and user feedback.

* **Data Analysts:** Improve recommendation accuracy.

* **Accommodation Owners:** Their properties are recommended to users.

### ****Title: Extended use case for searching****

**Actor:** Accommodation Seeker

**Scenario:**

User provides important location in the search bar

User provides date of arrival and number of days he wants to stay

User clicks on the "search" button

The system displays a list of available rooms with specifications, pictures, and and rent per day

**Pre-condition:**

Users have access to the internet.

User has a device with a web browser.

User has a valid email address

User is logged in.

**Post-condition:**

User receives room search results.

Users can view room specifications, pictures, and rent per day.

User can book a room

**Exceptions:**

If the user enters an invalid date or number of days, the system displays an error message.

If there are no available rooms in the desired location, the system displays a message indicating unavailability.

### ****Title: Extended use case for review****

**Actor:** Accommodation Seeker

**Scenario:**

User logs in to their account using their credentials.

User navigates to the review section of the platform.

Users select the option to share their room rental experience.

The system prompts the user to provide details about their experience, such as location, duration of stay, and overall satisfaction.

User writes their review, including any positive or negative aspects of their experience.

User includes their personal details at the end of the review, such as name and contact information (optional).

User uses submit button to post his review

**Pre-condition:**

User has access to the internet.

User has a device with a web browser.

User has a valid email address.

User is logged in.

User has a valid account in Obokash room rental service.

**Post-condition:**

User's review is published on the platform.

Other users can read and benefit from the review.

Registered users can comment on the review.

**Exceptions:**

If the user's account is not verified, the system prompts the user to verify their account before posting a review.

If the user's review exceeds word limits, the system displays an error message and does not publish the review.

#
# **Sequence Diagram**

##

![sequence diagram_aman drawio](https://github.com/amanullahshah32/Obokash_RoomRental/assets/141955408/b5f9548c-1dd2-4507-9de0-08210b091b8a)
![Shishir sequence diagram drawio (1)](https://github.com/amanullahshah32/Obokash_RoomRental/assets/141955408/e345da69-370a-47fd-a4c3-7457176c3a48)


#
# **Class Diagram**

##
![class diagram_final drawio](https://github.com/amanullahshah32/Obokash_RoomRental/assets/141955408/f4d1cec2-6b31-4dd9-a0c7-b2159aa99218)

![models](https://github.com/amanullahshah32/Obokash_RoomRental/assets/141955408/12312d3b-1c42-405d-993d-027aa550e3f9)
