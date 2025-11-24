Travel and Tourism Management System in Java

<img width="859" height="499" alt="Screenshot 2025-11-16 142228" src="https://github.com/user-attachments/assets/91588c53-700a-43ad-9559-b9d7db530f6d" />



The Travel and Tourism Management System is a comprehensive Java-based project designed to automate and simplify the process of managing travel-related operations. This project integrates various modules such as hotel booking, destination management, customer registration, payment handling, and database connectivity through SQL. It provides a centralized system that helps both administrators and customers efficiently manage travel plans, reservations, and records in a digital and user-friendly way.

<img width="1920" height="1140" alt="Screenshot 2025-11-24 175639" src="https://github.com/user-attachments/assets/5a15213b-05d2-4f8d-8878-f8ae58b1b5a0" />


This system is developed using Java (JDK 8 and above), JDBC for database connectivity, and MySQL for backend data storage. The GUI is built using Java Swing, offering a clear, interactive, and easy-to-navigate interface. All operations such as customer data entry, package selection, booking confirmation, and payment processing are handled within the same environment.

The system mainly consists of the following key modules:
<img width="1920" height="1140" alt="Screenshot 2025-11-24 180022" src="https://github.com/user-attachments/assets/3909457e-fb0b-4ca6-be67-5f9c2f110ef2" />


1. Customer Management Module:
This module maintains detailed records of all registered users including their name, contact number, email ID, address, and travel history. Customers can create accounts, log in securely, and manage their profiles. The admin can view, update, or delete customer records whenever required.


2. Destination and Package Management:
The system contains a predefined list of destinations along with different travel packages. Each package includes information such as destination name, travel cost, duration, hotel details, and available facilities. Customers can browse destinations, compare packages, and choose the one that best fits their preferences and budget.


3. Hotel Booking System:
Integrated hotel booking functionality allows customers to select from available hotels at their chosen destination. Room details, amenities, and prices are displayed dynamically. Once the user confirms a booking, the details are stored in the database for future reference and management.


<img width="1920" height="1140" alt="Screenshot 2025-11-24 175943" src="https://github.com/user-attachments/assets/8380d1d4-d5ad-47ef-a844-184ba7d8860e" />


4. Payment and Billing System:
The payment module allows users to make secure payments for their selected travel packages and hotel bookings. The system generates digital receipts, maintains transaction logs, and stores all payment details in the database using SQL queries. It can simulate both online and offline payment options.


<img width="1920" height="1140" alt="Screenshot 2025-11-24 175915" src="https://github.com/user-attachments/assets/85fb289e-ab82-435b-bf2a-ad97623156c9" />

5. Admin Panel:
The admin section is responsible for managing the overall system. The administrator can add or remove destinations, modify package details, handle user records, and monitor bookings and payments. This ensures transparency, data accuracy, and smooth system operation.


<img width="1473" height="840" alt="Screenshot 2025-11-24 175838" src="https://github.com/user-attachments/assets/762d725c-f926-4fb0-b119-facb5d1884b4" />

6. Database Connectivity (SQL):
The backend database is implemented using MySQL, where tables are created for storing customer data, destinations, hotel records, and payment information. SQL queries are used for all CRUD operations (Create, Read, Update, Delete). The JDBC package ensures secure and efficient communication between the Java application and the MySQL server.

<img width="1920" height="1140" alt="Screenshot 2025-11-24 175728" src="https://github.com/user-attachments/assets/e7df7b63-9ec4-4ecb-8c9a-dc636c15880b" />


7. Additional Features:

User-friendly interface with clear menu-driven options.

Validation checks for data accuracy and security.

Option for users to view booking history and print receipts.

Proper use of exception handling and packages for modular programming.
