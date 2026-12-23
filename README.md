# raksha-setu
🛡️ Raksha Setu – Women and Teenage Safety Application

<p align="center">
  <strong>Your Safety, Our Priority.</strong>
</p><p align="center">
  A smart, technology-driven safety application designed to enhance the security of women and teenagers through emergency assistance, real-time location tracking, trusted contact notifications, and intelligent safety features.
</p>---

📌 1. About the Project

Raksha Setu is a personal safety application designed to provide immediate assistance to women and teenagers during emergency situations.

The application aims to create a reliable digital safety ecosystem that connects users with their trusted contacts through emergency alerts, GPS-based location tracking, audio recording, SMS notifications, and other safety-oriented functionalities.

The primary objective is to reduce the time required to seek help during dangerous situations by providing accessible and technology-driven emergency assistance.

Raksha Setu acts as a digital safety companion, helping users stay connected with their trusted contacts and respond effectively to unexpected situations.

🚨 2. Problem Statement

Women and teenagers may encounter unsafe situations such as harassment, stalking, threats, physical danger, or other emergencies.

During such situations, accessing immediate assistance can be difficult because:

- Victims may not have sufficient time to make a phone call.
- Sharing their exact location manually can be difficult.
- Trusted contacts may not be aware of the emergency.
- Collecting evidence during an incident can be challenging.
- Users may hesitate to interact with an application openly in threatening situations.

There is a need for an integrated safety application that provides quick emergency activation, location sharing, discreet assistance, and communication with trusted contacts.

🎯 3. Project Objectives

1. To provide a quick and accessible SOS emergency mechanism.
2. To enable real-time GPS location tracking.
3. To notify trusted contacts during emergency situations.
4. To facilitate audio recording for potential evidence collection.
5. To provide discreet access to emergency features through Disguise Mode.
6. To improve communication between users and their trusted contacts.
7. To develop a user-friendly and reliable personal safety platform.

⭐ 4. Key Features

1. SOS Emergency Alert

- Provides a quick emergency activation mechanism.
- Initiates the configured emergency response workflow.
- Notifies registered trusted contacts.
- Helps users request assistance during critical situations.

2. Real-Time GPS Location Tracking

- Retrieves the user's geographical location.
- Shares location information with trusted contacts.
- Supports continuous location updates during an active emergency.
- Helps trusted contacts identify the user's approximate whereabouts.

3. SMS Emergency Notifications

- Sends emergency notifications to registered trusted contacts.
- Includes relevant emergency information and location details when available.
- Provides an additional communication channel alongside internet-based notifications.

4. Audio Recording

- Allows audio recording during emergency situations.
- Helps preserve potentially useful incident evidence.
- Supports secure storage of recordings through the configured storage system.
- Requires appropriate microphone permissions.

5. Disguise Mode

- Provides a discreet interface for accessing safety functionality.
- Helps users avoid drawing unnecessary attention to their emergency actions.
- Supports discreet activation of the configured emergency workflow.

⚙️ 5. Technology Stack

The following technologies represent the planned development architecture.

Component| Technology
Frontend| React Native
Backend| Node.js
Backend Framework| Express.js
Database| PostgreSQL
API Communication| REST API
Location Services| React Native Geolocation
Mapping| Google Maps API
SMS Notifications| Android SMS API / SMS Gateway
Push Notifications| Firebase Cloud Messaging (FCM)
Audio Recording| React Native Audio Recording Library
Cloud Storage| Cloud Storage Service
Development Environment| Visual Studio Code
Mobile Development| Android Studio
API Testing| Postman
Version Control| Git
Code Hosting| GitHub

🏗️ 6. System Architecture

Raksha Setu follows a client-server architecture in which the mobile application communicates with the backend through REST APIs.

Basic System Flow:

       USER
         |
         v
  React Native App
         |
         v
      REST API
         |
         v
  Node.js + Express
         |
    +----+-----+
    |          |
    v          v
 PostgreSQL  Emergency
  Database   Processing
    |          |
    +-----+----+
          |
          v
   External Services
          |
    +-----+------+
    |      |     |
    v      v     v
   GPS    SMS   FCM
          |
          v
   Trusted Contacts

Working Methodology

1. The user registers and configures their trusted contacts.
2. The application obtains the necessary device permissions.
3. During an emergency, the user activates the SOS mechanism.
4. The application initiates the configured emergency workflow.
5. The backend processes the emergency information.
6. Location information is retrieved and shared when available.
7. Trusted contacts receive notifications through configured communication channels.
8. Audio recording and other safety features operate according to the user's permissions and emergency settings.

🔄 7. Major Application Modules

Module| Description
Authentication| User registration, login and account management
User Profile| Personal information and safety preferences
Trusted Contacts| Add, manage and update emergency contacts
SOS Management| Emergency activation and cancellation
GPS Tracking| Location retrieval and sharing
SMS Service| Emergency SMS notifications
Audio Recording| Audio capture and storage
Disguise Mode| Discreet safety interface
Notifications| Emergency updates and alerts
Trusted Contact Dashboard| Access to relevant emergency information

👥 8. Target Users

- Women who require accessible personal safety assistance.
- Teenagers who need additional safety support.
- Trusted family members and friends who receive emergency notifications.

🔐 9. Security and Privacy Considerations

User safety and data privacy are important aspects of Raksha Setu.

The application aims to incorporate:

- Secure authentication and authorization.
- Appropriate access controls for personal information.
- Permission-based access to GPS and microphone functionality.
- Secure transmission of sensitive information.
- Protection of emergency records and audio recordings.
- Controlled access to trusted contact information.
- Responsible handling and storage of location data.

🛠️ 10. Development Tools

- Visual Studio Code: Source code development.
- Android Studio: Android development and testing.
- Postman: REST API testing.
- Git: Source code version control.
- GitHub: Repository hosting and team collaboration.

🚀 11. Installation and Setup

Prerequisites

Make sure the following tools are installed:

- Node.js and npm
- Git
- Visual Studio Code
- Android Studio
- React Native development environment

Step 1: Clone the Repository

git clone https://github.com/YOUR-USERNAME/raksha-setu.git

Step 2: Navigate to the Project Directory

cd raksha-setu

Step 3: Install Frontend Dependencies

Navigate to the frontend directory:

cd frontend
npm install

Step 4: Install Backend Dependencies

Navigate to the backend directory:

cd ../backend
npm install

Step 5: Configure Environment Variables

Create the required ".env" file in the backend directory and configure the necessary database credentials, API keys, and service settings.

Never upload actual passwords, API secrets, or sensitive credentials to GitHub.

Step 6: Run the Application

Start the backend server:

npm run dev

Run the mobile application using the configured React Native development environment.

Note: These instructions describe the intended project structure. Update the commands and configuration according to the final implementation.

📅 12. Future Scope

Raksha Setu can be enhanced with additional safety-oriented functionalities, including:

- AI-powered emergency assistance.
- Geofencing and safe-zone notifications.
- Safe route recommendations.
- Integration with emergency helpline services.
- Live location sharing with trusted contacts.
- Improved emergency response automation.
- Additional language support.
- Enhanced trusted-contact monitoring and dashboards.

🌍 13. Social Impact

Raksha Setu aims to contribute towards a safer digital and physical environment for women and teenagers.

By integrating emergency communication, location tracking, and discreet safety mechanisms, the project seeks to make personal safety assistance more accessible and responsive.

Technology cannot eliminate every threat, but it can help people access support more quickly when it matters most.

👨‍💻 14. Project Team

Project Name: Raksha Setu

Domain: Women and Teenage Safety

Project Type: Mobile Application

Development Approach: Team-Based Development

Team Members:

1. [Team Member 1]
2. [Team Member 2]
3. [Team Member 3]
4. [Team Member 4]

Project Guide: [Guide Name]

Institute: [College Name]

🤝 15. Contribution

Contributions and suggestions are welcome.

Team members can contribute by:

1. Creating or updating project features.
2. Fixing bugs and improving existing functionality.
3. Improving the user interface.
4. Testing APIs and application workflows.
5. Updating project documentation.

All contributions should follow the team's Git and GitHub collaboration workflow.

📜 16. License

This project is currently developed for academic and educational purposes.

A formal open-source license can be added when the project distribution terms are decided.

---

<p align="center">
  <strong>🛡️ Raksha Setu</strong><br/>
  <em>Your Safety, Our Priority.</em>
</p><p align="center">
  Building technology for a safer tomorrow.
</p>
