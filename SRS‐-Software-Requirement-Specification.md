#
# **Software Requirements Specification for Room Rental Service Application**

Prepared by

- Md. Amanullah Shah; ID: 2121737642
- Md Mehedi Hasan Shishir; ID: 2121491642
- Md. Ahsanur Rafi; ID: 2121942642
- Sayeb Rayat; ID: 2012733042


**North South University
 Software Engineering (CSE327)
 24th August, 2023**

#
# **Chapter 1**

## **Introduction**

In a world where the desire to travel is resurfacing after the challenges of a pandemic, people are eager to explore new places. To escape the difficulties they've faced and embrace fresh experiences, individuals are venturing to different destinations. However, hotels and resorts are struggling to keep up with the high demand for rooms, leaving many travelers in search of more affordable options. Additionally, some people have spare rooms that they're interested in renting out to earn extra income. To meet these changing needs, we've created 'Obokash'—a service that connects hosts with guests looking for short-term places to stay.

### **1.1 Purpose**

The purpose of this project is to develop an online platform that enables hosts and guests to find and rent rooms for short-term stays. The project will solve the problem of limited and expensive accommodation options for travelers, and provide an opportunity for hosts to earn income from their unused rooms. The project will benefit the users by offering them a convenient, affordable, and enjoyable way of finding and renting rooms, and the stakeholders by generating revenue from commissions and advertisements.

### **1.2 Intended Audience**

1. Development Team:
2. Project Managers:
3. Quality Assurance Team:
4. Designers:
5. Stakeholders and Investors

### **1.3 Intended Use**

1. Development Team:

- Software developers, designers, and testers who will be responsible for building the web app.

- The SRS provides detailed technical requirements, functional specifications, and design considerations to guide the development process.

2. Project Managers:

- Individuals overseeing the development project, ensuring that it stays on track and aligns with business goals.

- The SRS outlines the project scope, objectives, and constraints, assisting project managers in making informed decisions.

3. Quality Assurance Team:

- QA engineers who will be responsible for testing the web app's functionality and ensuring its quality.

- The SRS provides a clear understanding of expected behavior and features, aiding in the creation of test cases.

4. Designers:

- User interface (UI) and user experience (UX) designers who will create the visual and interactive aspects of the app.

- The SRS provides insights into user requirements and interactions, guiding the design process.

5. Stakeholders and Investors:

- Individuals or groups with a vested interest in the success of the "Obokash" web app.

- The SRS offers a comprehensive overview of the app's purpose, features, and benefits.

### **1.4 Product Scope**

Basically this web application provides user a best budget accommodation for any location throughout the whole country. A person want to find a accommodation which is cheap and near of his office or hospital or any tourist spot. Our system provides the best fitted room with the highest privacy of the consumer.

1. Log in: Users can securely log into their accounts using their registered credentials.

2. Log out: Users can log out of their accounts to ensure data security.

3. Review: Users can leave reviews and ratings for accommodations they have experienced.

4. Searching: Users can search for available accommodations based on various criteria like location, price, and amenities.

5. Payment: Users can make secure online payments for booking accommodations.

6. Membership: Users can opt for membership plans to access special features and discounts.

7. List your property: Property owners can create listings for their accommodations, providing details and images.

8. Reserve a room: Users can request to reserve a room in the selected accommodation.

9. Remove:

- From user: Users can remove their account from the system.

- From admin: Admins can remove inappropriate content or accounts.

10. Recommendation:\*\* The system provides recommendations for accommodations based on user preferences and history.

Objective of our web application is to:

1. People can find rooms anywhere they wants.
2. People can reserve room according to their preferences.

Goals:

1. Our goal is to ensure that, everyone can get a budget friendly accommodation..
2. User can see and book their rooms as per their needs..
3. User can check rooms by filtering many items.
4. User can select prefered location to get his job done easily.
5. User can schedule his booking in advance.

### **1.5 Risk Definition**

1. Data Security and Privacy Risk: The risk of data breaches or privacy violations can lead to legal issues and loss of trust.
2. User Experience Risk: Complex navigation or usability issues can result in a poor user experience and lower adoption rates.
3. Technical Infrastructure Risk: Downtime, slow performance, or scalability issues in the technical infrastructure can impact booking capabilities.
4. Payment Processing Risk: Technical glitches, payment failures, or disputes during online payment processing can result in lost revenue and dissatisfaction.
5. Property Listing Accuracy Risk: Inaccurate or misleading property information provided by owners may lead to user dissatisfaction and disputes.

#
# **Chapter 2**

## **Overall Description**

Obokash - Room Rental Service is a new web-based platform that connects individuals seeking budget-friendly accommodations with property owners. Our goal is to simplify the room rental process, offering a diverse range of options for users' convenience and privacy. Whether for work or leisure, Obokash aims to provide hassle-free access to the perfect room, revolutionizing the accommodation search and booking experience.

### **2.1 User Classes and Characteristics**

Obokash - Room Rental Service is designed to cater to a diverse range of users, ensuring a user-friendly experience that addresses their specific needs and situations.

1. Accommodation Seekers: These users are individuals in search of suitable accommodations. They could include:

- Travelers looking for short-term stays.
- Locals seeking temporary housing for various reasons.
- Students searching for dormitories or shared housing.

**Characteristics:** They may have preferences based on location, budget, and amenities. They require an easy-to-navigate platform to find and book their ideal room.

1. Property Owners: These users are individuals or businesses looking to rent out their accommodations.

**Characteristics** : They need a straightforward process for listing their properties, adding details and images, and managing bookings.

1. Business Travelers: These users are professionals who frequently travel for work and require accommodations near their business destinations.

**Characteristics:** They prioritize convenience, safety, and reliable booking services to meet their business needs.

1. Tourists: These users are travelers exploring new destinations and seeking comfortable, cost-effective accommodations.

**Characteristics:** They value location and recommendations for a memorable travel experience.

### **2.2 User Needs**

Obokash - Room Rental Service caters to diverse users, providing an easy way to find accommodations. Accommodation seekers look for secure bookings with detailed listings. Property owners need effortless listing, booking management, and secure payments. Business travelers seek convenient bookings, tourists value location-based suggestions, and healthcare workers need proximity to work with flexible booking. Property managers require efficient tools, and responsive customer support addresses user queries and issues. Our platform aims to meet these needs, enhancing the accommodation-seeking experience for all.

### **2.3 Operating Environment**

Operating environment for the Obokash Room Rental service is as listed below:

- Operating system: Any kind of OS which supports browsing.
- Database: SQLite, MySQL.
- Platform: Python, Django Framework.

### **2.4 Constraints**

- We have to develop the application in Python language.
- The developed system must work in the client's operating environment, which is Windows.
- We have to finish the project within 2 months.

### **2.5 Assumptions**

- Users can read and write English.
- Users have devices that support internet service.
- Users have internet connection .
- Users are familiar with web browsing and can interact with website

#
# **Chapter 3**

## **Requirements**

### **3.1 Functional Requirements**

1. As a property owner, **I want to list my available rooms** for rent so that potential tenants can find and rent suitable accommodations.

**Confirmation** :

- Property owners can view a list of pending room listing requests, including details about the rooms and potential tenants.
- Property owners can prioritize room listing requests based on factors such as the rental terms, tenant profiles, and urgency of occupancy.
- Property owners can confirm room listing requests considering various factors and their availability.
- Property owners can send comprehensive room details, rental agreements, and any necessary instructions to tenants as a confirmation message.
- Property owners can set preferences for the type of tenants they are willing to accommodate, such as long-term renters, students, or professionals.
- Property owners can communicate any additional services or amenities included with the room rental, such as utilities, parking, or furnished options.
- Property owners can specify their preferred mode of communication with tenants, whether it's through the platform's messaging system, email, or phone calls.
- Property owners can customize the format of the confirmation message to include branding or specific terms and conditions.

1. As a traveler, I want to receive personalized recommendations for tourist attractions and their optimal visiting sessions, along with the option to find nearby accommodations, so that I can make the most of my trip and have a seamless travel experience. The recommendation system will analyze user preferences, historical travel data, and current trends to suggest popular tourist attractions.

**Confirmation:**

- Travelers will receive personalized recommendations for tourist attractions and sessions based on their interests and the data collected.
- The recommendation system will offer a seamless integration with the room rental service, allowing users to explore accommodations in proximity to their chosen tourist spots.
- Users can review and select accommodations based on their preferences and needs, enhancing their overall travel experience.

1. As a user I want to search for rooms so that I can get a room to stay in the desired location

**confirmation:**

- user have to put the location where he is looking for rooms
- user have to provide all his information
- user have to provide the date when he want to come in and number of days he want to stay.
- user can view room specifications
- user can view pictures of the room
- user can view the rent per day

1. As a guest using Obokash, I want to have a simplified and secure payment process so that I can easily and confidently complete my booking transactions. Simplify the payment process for guests when making bookings on the Obokash application.

**Confirmation:**

- Streamlined Payment Options: Provide easy-to-use payment methods like cards and digital wallets, ensuring guests can choose their preferred method with minimal steps.
- Transparent Pricing: Clearly display all costs, including taxes and fees, upfront to give guests a full understanding of their expenses and avoid surprises.
- Enhanced Security Measures: Implement strong security protocols, including encryption and compliance with industry standards like PCI DSS, to protect guests' payment data and maintain their trust.
- Instant Confirmation: Send an immediate confirmation notification or email after payment to reassure guests that their booking is confirmed and provide a reference for future interactions.

1. As a traveler using the Obokash, I want to easily reserve a room that matches my preferences, ensuring a smooth and convenient booking experience.

**Confirmation:**

- As a User I should be able to search for available rooms as a traveler using my destination, departure dates, and other pertinent criteria.
- As a user I want to be able to click on a single room's listing to discover comprehensive information about it, including pictures, a thorough description, a cancellation policy, and host specifics.
- As a user I should be able to verify a room's availability for my preferred travel dates right from the listing page after I find one that I'm interested in.
- I should be able to click a "Reserve" button to start the booking process if the accommodation is available for the dates I want.
- I should receive a confirmation email from the app that includes the reservation details and the host's pertinent contact information.

1. as a user I want to share my room rental experience so that I can help people to make proper decision about taking the service.

**Confirmation:**

- User have two options, share their experience and read others experience
- User have to put their details at the end of their review
- Registered users can comment on their review

1. As an user, I want the option to subscribe to membership plans for better experiences. so that i can access to special property

**Confirmation :**

- user must apply for at least one rental order
- user can check check some additonal features
- user can get some special benefit from the company

1. As an user i want to remove my previous submission if needed .so that i can remove my previous history if nedded.

**confirmation :**

- user also can apply for next booking any time.
- user can log out and clear his all history.

**3.2 Non Functional Requirements**

Performance Requirements:

- The system must not accumulate high numbers of users without any fault.
- Response to any kind of interaction must take no longer than 3 seconds to appear on the screen.

Security Requirements:

- System will use secure database.
- Normal users can just read or write information but they can not edit or modify existing information.

Error Handling:

- OS must handle expected or non-expected errors in ways that prevent loss in information and long down time period.

Safety Requirements:

- System use must not cause any harm to human users.

#
# **Appendix A**

## **Glossary**

**SRS:** A software requirements specification (SRS) is a description of a software system to be developed. The software requirements specification lays out functional and non-functional requirements, and it may include a set of use cases that describe user interactions that the software must provide to the user for perfect interaction.

**Room Rental Service (RRS):** The web-based platform developed in this project, designed to facilitate the search, booking, and management of accommodations.

**Accommodation Seekers:** Users of the RRS platform who are looking for rooms to rent for various purposes, such as travel, temporary housing, or short-term stays.

Property Owners: Individuals or entities using the RRS platform to list and rent out their accommodations to accommodation seekers.

**Business Travelers:** Users of the RRS platform who frequently travel for work and require accommodations near their business destinations.

**Tourists:** Travelers who use the RRS platform to find accommodations while exploring new destinations.

**Property Managers:** Individuals responsible for managing multiple rental properties and using the RRS platform's tools for property management, booking administration, and communication with guests.

**Customer Support:** The support team responsible for providing assistance to users of the RRS platform, addressing queries, issues, and concerns during the accommodation search and booking process.

**Secure Booking:** A feature of the RRS platform that ensures the safe and reliable booking of accommodations, including online payment options.

**User Reviews and Ratings** : User-generated feedback and assessments of accommodations available on the RRS platform, assisting other users in making informed decisions.

**Payment Processing:** The system used by property owners to receive payments securely from accommodation seekers through the RRS platform.

**Listing:** The process through which property owners create detailed property listings on the RRS platform, including property descriptions and images.

**Location-Based Recommendations:** A feature of the RRS platform that provides users with accommodation suggestions based on their desired location.

**Flexible Booking:** Booking options that cater to the ever-changing schedules and needs of healthcare workers and other users requiring flexibility in their stays.