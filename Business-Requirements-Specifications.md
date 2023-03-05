# 1. Introduction
## 1.1 Business purpose
The purpose of the business is to create a custom conversation using Dialogflow ES and Google Nest Hub to provide in-depth instructions for the assembly of a product.
## 1.2 Business scope
The business will use Dialogflow ES and Google Nest Hub to provide instructions to the user on the steps required to assemble a product. The images for the assembly will be stored on a cloud server hosted by Cloudinary, while an express server will handle requests from Google Nest Hub and store the current assembly step and user interactions.
## 1.3 Business overview
The business will utilize the power of conversational AI to provide a more interactive and engaging experience for users who need to assemble a product.
## 1.4 Definitions
* Dialogflow ES: A natural language processing platform that enables developers to design and integrate conversational interfaces into mobile apps, web applications, devices, and bots.
* Google Nest Hub: A smart display device created by Google that can be used for a variety of purposes, including playing music, watching videos, and managing smart home devices.
* Expressjs: A Node.js framework used for building web applications.
* Cloudinary: A cloud-based image and video management solution.
* Assembly: A process of putting together various parts to create a finished product.
## 1.5 Major stakeholders
The major stakeholders in this business are the users who need to assemble the product, the developers who built the conversational AI platform, and the cloud hosting providers who will store the images and data.
# 2. References
* Dialogflow ES - https://cloud.google.com/dialogflow/docs
* Google Actions - https://developers.google.com/assistant/conversational
* Cloudinary - https://cloudinary.com/documentation/node_integration
* Expressjs - https://expressjs.com/en/5x/api.html
* Software Requirements, Third Edition Karl Wiegers and Joy Beatty - Personal Copy
# 3. Business management requirements
## 3.1 Business environment
The business will need to operate in a technology-driven environment with a focus on conversational AI and cloud computing.
## 3.2 Mission, goals, and objectives
The mission of the business is to provide users with a more interactive and engaging experience for assembling products. The goals of the business include increasing user satisfaction and reducing assembly errors. The objectives of the business include creating a conversational AI platform that is intuitive and easy to use and providing clear and concise instructions to users.
## 3.3 Business model
The business will use a subscription-based model, where users will pay a monthly fee to access the conversational AI platform.
## 3.4 Information environment 
The business will require access to a cloud-based media management platform to store the images for the assembly process, and an express server to handle user requests and store data.
# 4. Business operational requirements
## 4.1 Business processes
The business will need to develop a conversational AI platform that can accurately understand and respond to user requests for assembly instructions, and display the appropriate images for each assembly step. The express server will need to be able to handle requests from Google Nest Hub and store data on user interactions and assembly progress.
## 4.2 Business operational policies and rules
The business will need to establish policies and rules for storing user data and interactions, as well as guidelines for handling user requests and providing assembly instructions.
## 4.3 Business operational constraints
The business will be constrained by the limitations of the technology used, including the processing power of Google Nest Hub and the storage capacity of Cloudinary.
## 4.4 Business operational modes
The business will operate in a 24/7 mode, as users may need to access the conversational AI platform at any time.
## 4.5 Business operational quality
The business will need to ensure that the conversational AI platform provides accurate and reliable instructions for each assembly step, and that the express server can handle user requests and store data without errors.
## 4.6 Business structure
The business will require a team of developers to build and maintain the conversational AI platform, as well as a cloud hosting provider to store the images and data.
# 5. Preliminary operational concept of the proposed system
## 5.1 Preliminary operational concept 
* The proposed system will utilize Dialogflow ES and Google Nest Hub to provide users with interactive assembly instructions. 
* The express server will handle user requests and store data.
## 5.2 Preliminary operational scenarios
* The user initiates the conversation by saying "Hey Google, start assembly instructions".
* The system greets the user and asks which assembly process they want to perform.
* The user specifies the assembly process they want to perform.
* The system retrieves the current step of the assembly process and provides the user with verbal instructions on what to do.
* The system sends a request to the cloud server to retrieve the diagram corresponding to the current step and displays it on the Nest Hub.
* The user performs the action and says "Next" to proceed to the next step.
* The system updates the current step and provides the user with the next set of instructions and diagrams, and the process repeats until completion.
# 6. Other preliminary life-cycle concepts
## 6.1 Preliminary acquisition concept
The components required for the system will be acquired from reputable vendors that meet the necessary quality and compatibility requirements. The system components will be selected based on the required functionality and compatibility with Dialogflow ES and the Google Nest Hub.
## 6.2 Preliminary deployment concept
The system will be deployed on the Google Nest Hub, which will be connected to the internet to allow communication with the express server and cloud server. The server will be deployed on a cloud platform to ensure scalability, reliability, and availability.
## 6.3 Preliminary support concept
The system will be supported by a team of technical experts who will provide technical support and maintenance services to ensure the system is running optimally. The technical support team will be available 24/7 to address any technical issues that may arise.
## 6.4 Preliminary retirement concept
The system will be retired when it is no longer needed or when newer technology becomes available that offers better functionality and efficiency. The retirement process will involve decommissioning the system components and securely disposing of any sensitive data that was collected.
# 7. Project Constraints
* Budget constraints for acquiring and deploying the system components.
* Time constraints for the development, testing, and deployment of the system.
* Compatibility constraints with Dialogflow ES and the Google Nest Hub.
* Availability and reliability constraints for the cloud server hosting the images.
# 8. Appendix
## 8.1 Acronyms and abbreviations
* ES: Essentials
* URL: Uniform Resource Locator
# 9. Information item Content
## 9.2 General Content
### 9.2.1 Identification
Title: Viva: a Custom Conversation System for Providing Assembly Instructions
Author: Christopher Tscheschlog
Version: 1.0
Date: March 4, 2023
### 9.2.2 Front Matter
* Table of Contents
  * Introduction
    * 1.1 Business purpose
    * 1.2 Business scope
    * 1.3 Business overview
    * 1.4 Definitions
    * 1.5 Major stakeholders
  * References
  * Business management requirements
    * 3.1 Business environment
    * 3.2 Mission, goals, and objectives
    * 3.3 Business model
    * 3.4 Information environment 
  * Business operational requirements
    * 4.1 Business processes
    * 4.2 Business operational policies and rules
    * 4.3 Business operational constraints
    * 4.4 Business operational modes
    * 4.5 Business operational quality
    * 4.6 Business structure
  * Preliminary operational concept of the proposed system
    * 5.1 Preliminary operational concept 
    * 5.2 Preliminary operational scenarios
  * Other preliminary life-cycle concepts
    * 6.1 Preliminary acquisition concept
    * 6.2 Preliminary deployment concept
    * 6.3 Preliminary support concept
    * 6.4 Preliminary retirement concept
  * Project Constraints
  * Appendix
    * 8.1 Acronyms and abbreviations
  * Information item Content
    * 9.2 General Content
      * 9.2.1 Identification
      * 9.2.3 Definitions
      * 9.2.4 References
      * 9.2.5 Acronyms and Abbreviations
* List of Figures
![1](https://user-images.githubusercontent.com/72578289/222938081-9a322639-77df-47a7-9dfb-4e585f6432ed.PNG)
![2](https://user-images.githubusercontent.com/72578289/222938082-567d2a07-ccdf-4274-af03-b7358ad3e506.PNG)
![3](https://user-images.githubusercontent.com/72578289/222938083-459a2cdb-fe7c-4f64-83c4-fb8192aa9122.PNG)
![4](https://user-images.githubusercontent.com/72578289/222938084-881e68d5-8a17-41c2-8bff-e56666e1fc05.PNG)
* List of Tables
  * N/A
### 9.2.3 Definitions
* Cloudinary - A cloud-based media management platform that allows businesses to store, manage, and manipulate images and videos in the cloud.
* Dialogflow ES - A natural language understanding platform that allows developers to create conversational interfaces for various platforms and devices.
* Express Server - A fast, unopinionated, minimalist web framework for Node.js that allows developers to create web applications and APIs.
* Google Nest Hub - A smart display device developed by Google that allows users to control their smart home devices, play music, watch videos, and access Google Assistant.
* URL - Uniform Resource Locator, a reference to a web resource that specifies its location on the internet.
### 9.2.4 References
* Complete list of all documents referenced
* Identify each by title, report number, date, publishing org
* Specify the sources from which the references originate
### 9.2.5 Acronyms and Abbreviations
* ES - Essentials
* API - Application Programming Interface
* IoT - Internet of Things
* HTTP - Hypertext Transfer Protocol