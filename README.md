Tourism Management System (TMS)
TMS is a web-based tourism management system built with PHP, HTML, CSS, and JavaScript. It allows users to browse tour packages, submit inquiries, and book tours. The system includes an administrative backend for managing content, handling bookings, and addressing user inquiries.

🚀 Features
User Management: The system supports user registration and login, allowing users to manage their profiles, change passwords, and view their booking history.

Tour Package Management: Users can view a list of available tour packages and see detailed information for each, including features, location, price, and a description.

Booking and Inquiries: Logged-in users can book a tour package by selecting dates and adding comments. The system also includes a separate enquiry form for general questions.

Admin Backend: A secure administration area provides control over the system.

Dashboard: View system statistics, such as the number of enquiries and registered users.

Content Management: Manage tour packages, including adding, editing, and deleting package details.

Booking and Tickets: View and manage user bookings and issue tickets.

User Support: Respond to user enquiries and manage their issue tickets.

🛠️ Prerequisites
To set up and run this project, you will need a server environment with the following:

Web Server: Apache

PHP: With PDO support for database connections.

Database: MySQL or MariaDB.

Front-end Libraries: Bootstrap and jQuery are used for styling and functionality. They are loaded via CDN in the provided code.

⚙️ Installation and Setup
Clone or Download the Project: Get the project files onto your web server.

Database Configuration: The project uses a database. You will need to create a database and import the necessary tables and data. The includes/config.php file (not provided but implied by the include statements) would contain the database connection details. You should update this file with your own credentials.

Run on the Server: Place the project files in your web server's root directory.

Admin Login: The provided instruction.odt file specifies the admin credentials:

Username: admin

Password: Test@123

📂 Project Structure
index.php: The main landing page of the website, which displays a list of tour packages.

package-list.php: A page showing all available tour packages.

package-details.php: Displays detailed information about a specific tour package and contains the booking form.

enquiry.php: A form for users to submit general inquiries.

issuetickets.php: A page where logged-in users can view their support tickets.

change-password.php: A page for logged-in users to change their password.

forgot-password.php: A page for users to recover a forgotten password.

logout.php: Handles user logout by destroying the session.

check_availability.php: A script for checking if an email is already registered.

includes/: A directory that would contain reusable components like header.php, footer.php, sidebar.php, and config.php.