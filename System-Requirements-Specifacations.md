# Introduction
## 1.1 Purpose
The purpose of the software is to provide users with interactive assembly instructions through the use of a conversational AI platform utilizing Dialogflow ES and Google Nest Hub.
## 1.2 Scope
The software product(s) to be produced by name are:
Conversational AI platform using Dialogflow ES
Google Nest Hub device
The software product(s) will provide assembly instructions to users and display the corresponding images for each assembly step. The application of the software being specified is to provide a more interactive and engaging experience for users who need to assemble a product. The relevant benefits, objectives, and goals include increasing user satisfaction, reducing assembly errors, and providing clear and concise instructions to users. The statements in this section are consistent with similar statements in higher-level specifications (e.g., the system requirements specification).
## 1.3 Product Overview
### 1.3.1 Product Perspective
The system is a custom conversation using Dialogflow ES and Google Nest Hub to provide in-depth instructions for the assembly of a product. It is an element of a larger system that includes Cloudinary and an express server. The interfaces between the system and the larger system are as follows:
System interfaces: The system interacts with Dialogflow ES to provide natural language processing and with Google Nest Hub to display the instructions.
User interfaces: The system uses a conversational interface with users.
Hardware interfaces: The system runs on Google Nest Hub.
Software interfaces: The system uses Dialogflow ES and express server.
Communications interfaces: The system uses the internet to communicate with Cloudinary and the express server.
Memory: The system uses cloud storage for images and user data.
Operations: The system provides assembly instructions to users.
Site adaptation requirements: The system requires internet access.
### 1.3.2 Product functions
### 1.3.3 User characteristics
The intended groups of users of the product are those who need to assemble a product. They may have varying levels of education, experience, and technical expertise. They may also have physical or mental disabilities that may influence usability. The conversational AI platform should be designed to provide clear and concise instructions that are easy to understand, regardless of the user's background.
### 1.3.4 Limitations
* Regulatory policies: The conversational AI platform should comply with any relevant regulations regarding privacy and data protection.
* Hardware limitations: The platform should be compatible with Google Nest Hub's signal timing requirements.
* Interfaces with other applications: The platform should be able to interface with the cloud server hosted by Cloudinary and the express server used to handle requests from Google Nest Hub.
* Parallel operation: The platform should be able to handle multiple requests from different users simultaneously.
* Audit functions: The platform should be able to log user interactions for auditing purposes.
* Control functions: The platform should be able to accurately respond to user requests and provide clear and concise instructions.
* Higher-order language requirements: The platform should support multiple languages to accommodate users who speak languages other than English.
* Signal handshake protocols: The platform should support signal handshake protocols such as XON-XOFF and ACK-NACK.
* Quality requirements: The platform should be reliable and accurate in providing assembly instructions.
* Criticality of the application: The platform should provide accurate instructions to avoid any potential hazards that may arise during the assembly process.
* Safety and security considerations: The platform should be designed to ensure the safety and security of user data and interactions.
* Physical/mental considerations: The platform should be designed to accommodate users with physical or mental disabilities.
## 1.4 Definitions
*  Cloudinary: Cloudinary is a cloud-based media management platform that provides developers with an end-to-end solution for managing, optimizing, and delivering images and videos. It allows users to upload, store, manipulate, optimize, and deliver media assets in real time, with features such as dynamic image and video manipulation, AI-based image analysis, and automatic optimization for different devices and formats.
*  Dialogflow ES: Dialogflow ES (Enterprise Edition) is a natural language processing (NLP) platform developed by Google that allows developers to create conversational interfaces, such as chatbots and voice assistants. It uses machine learning algorithms to understand user input and generate responses and provides tools for designing conversation flows, integrating with other systems, and analyzing user interactions.
*  Expressjs: Expressjs is a popular open-source framework for building web applications in Node.js. It provides a set of flexible and modular tools for creating web servers and APIs, handling HTTP requests and responses, and routing and middleware management. Expressjs is known for its simplicity and scalability and is widely used in production environments for building web applications of various sizes and complexity.
*  Google Nest Hub: Google Nest Hub is a smart display device developed by Google that integrates with various smart home devices and services, and allows users to control and monitor them through a touchscreen interface and voice commands. It features a 7-inch display, Google Assistant integration, and support for video calling, media playback, and smart home automation. It can also display information such as weather, news, and calendar events, and can be personalized with various clock faces and backgrounds.
<br>References:
*  Dialogflow ES - https://cloud.google.com/dialogflow/docs
*  Expressjs - https://expressjs.com/en/resources/glossary.html
*  Google Actions -  https://developers.google.com/assistant/docs
*  Software Requirements, Third Edition Karl Wiegers and Joy Beatty - Personal Copy
*  Cloudinary - https://cloudinary.com/documentation
<p>Compliance:<br>
List of documents containing requirements which are included by that citation<br>
Guidance:<br>
List of documents containing information, but no requirements</p>
References:
Dialogflow ES -[ https://cloud.google.com/dialogflow/docs](https://cloud.google.com/dialogflow/docs)
Expressjs -[ https://expressjs.com/en/5x/api.html](https://expressjs.com/en/5x/api.html)
Google Actions -[ https://developers.google.com/assistant/conversational](https://developers.google.com/assistant/conversational)
Software Requirements, Third Edition Karl Wiegers and Joy Beatty - Personal Copy
Cloudinary -[ https://cloudinary.com/documentation/node_integration](https://cloudinary.com/documentation/node_integration)
<br>Guidance:
<br>Dialogflow ES documentation:[ https://cloud.google.com/dialogflow/docs](https://cloud.google.com/dialogflow/docs)
<br>Expressjs API documentation:[ https://expressjs.com/en/5x/api.html](https://expressjs.com/en/5x/api.html)
<br>Google Actions documentation:[ https://developers.google.com/assistant/conversational](https://developers.google.com/assistant/conversational)
<br>Software Requirements, Third Edition Karl Wiegers and Joy Beatty - Personal Copy
<br>Cloudinary Node.js integration documentation:[ https://cloudinary.com/documentation/node_integration](https://cloudinary.com/documentation/node_integration)
# 3. Requirements
![1](https://user-images.githubusercontent.com/72578289/222938081-9a322639-77df-47a7-9dfb-4e585f6432ed.PNG)
![2](https://user-images.githubusercontent.com/72578289/222938082-567d2a07-ccdf-4274-af03-b7358ad3e506.PNG)
![3](https://user-images.githubusercontent.com/72578289/222938083-459a2cdb-fe7c-4f64-83c4-fb8192aa9122.PNG)
![4](https://user-images.githubusercontent.com/72578289/222938084-881e68d5-8a17-41c2-8bff-e56666e1fc05.PNG)
1. The software system should allow users to initiate the conversation by saying "Hey Google, start assembly instructions".
2. The software system should be able to retrieve the current assembly step and provide the user with verbal instructions on what to do.
3. The software system should be able to display the appropriate image for each assembly step on the Google Nest Hub.
4. The software system should allow the user to proceed to the next assembly step by saying "Next".
5. The software system should update the current assembly step and provide the next set of verbal instructions and display the next image for the assembly step.
6. The software system should store the current assembly step and user interactions on an express server.
7. The software system should be built using Dialogflow ES, Google Nest Hub, Expressjs, and Cloudinary.
8. The software system should be able to handle requests from the Google Nest Hub and store data on user interactions and assembly progress on the express server.
9. The software system should be designed to use Dialogflow ES and Google Nest Hub for providing interactive and engaging assembly instructions to the users.
### How to enable testers to test that the software system satisfies those requirements.
1. The software system should be tested to ensure that it can initiate the conversation by saying "Hey Google, start assembly instructions".
2. The software system should be tested to ensure that it can retrieve the current assembly step and provide the user with verbal instructions on what to do.
3. The software system should be tested to ensure that it can display the appropriate image for each assembly step on the Google Nest Hub.
4. The software system should be tested to ensure that it can allow the user to proceed to the next assembly step by saying "Next".
5. The software system should be tested to ensure that it can update the current assembly step and provide the next set of verbal instructions and display the next image for the assembly step.
6. The software system should be tested to ensure that it can store the current assembly step and user interactions on an express server.
7. The software system should be tested to ensure that it can handle requests from the Google Nest Hub and store data on user interactions and assembly progress on the express server.
8. The software system should be tested to ensure that it provides accurate and reliable instructions for each assembly step and that it can handle user requests and store data without errors.
### Input and Output along with relevant functionality
<br>Input:
* User's voice commands ("Hey Google, start assembly instructions", specifying assembly process, saying "Next" to proceed to the next step)
<br>Output:
* Verbal instructions for each assembly step
* Display of the corresponding image/diagram for each assembly step on the Google Nest Hub
* Progress updates on the current assembly step
* Stored data on user interactions and assembly progress
<br>Functions:
* Understanding and processing user requests for assembly instructions
* Retrieving and displaying the appropriate image/diagram for each assembly step
* Updating and storing data on the user's progress in the assembly process
* Providing accurate and reliable instructions for each assembly step
* Handling user requests and providing clear and concise instructions to users
## 3.1 Functions
Define the fundamental actions that have to take place in the software in accepting and processing the inputs and in processing and generating the outputs, including:
1. Validity checks on the inputs: The software will perform validity checks on user input to ensure that the correct assembly process is selected, and that the user's requests are properly interpreted.
2. Exact sequence of operations: The software will follow a pre-defined sequence of operations to guide the user through the assembly process, ensuring that each step is completed correctly before proceeding to the next.
3. Responses to abnormal situations, including:
Overflow: The software will handle overflow situations by providing the user with clear and concise instructions on what to do next, and giving the user the option to start the process over from the beginning.
Communication facilities: The software will maintain communication with the user throughout the assembly process to ensure that they are properly guided and can ask for assistance if needed.
Error handling and recovery: The software will handle errors by providing the user with clear and concise instructions on how to resolve the issue, and will recover from errors by allowing the user to start the process over from the beginning.
4. Effect of parameters: The software will take into account user-specific parameters, such as language preference and assembly experience, to provide a customized experience.
5. Relationship of outputs to inputs: The software will ensure that the outputs are related to the inputs, by providing verbal instructions and diagrams that correspond to the specific assembly process selected by the user.
Input/output sequences: The system will take input from the user in the form of voice commands, and respond with verbal instructions and images on the Google Nest Hub display.
Formulas for input-to-output conversion: The system will utilize Dialogflow ES natural language processing to understand user requests and respond with appropriate assembly instructions. The express server will handle requests from Google Nest Hub and store data on user interactions and assembly progress. Cloudinary will be used to store the images for the assembly process.
### Input/output Sequences:
<br>Input:
* User's voice commands requesting assembly instructions
<br>Output:
* Verbal instructions for assembly steps
* Display of corresponding assembly images on the Google Nest Hub
<br>Formulas for Input-to-Output Conversion:
* Dialogflow ES natural language processing to understand user requests
* Express server to handle requests and store data
* Cloudinary to store images for the assembly process
## 3.2 Performance requirements
Specify both the static and the dynamic numerical requirements placed on the software or on human interaction with the software as a whole.
Static numerical requirements may include the following:
<br>a. The number of terminals to be supported: 1 (Google Nest Hub)
<br>b. The number of simultaneous users to be supported: 1
<br>c. Amount and type of information to be handled: Assembly diagrams and verbal instructions for each step of the assembly process.
### Static requirements:
* The system should be able to handle multiple assembly processes simultaneously.
* The system should be able to store data on the progress of each user interaction with the platform.
* The system should have a minimum uptime of 99%.
* The system should be able to respond to user requests within 2 seconds.
### Dynamic requirements:
* The system should be able to adapt to user input and provide accurate instructions accordingly.
* The system should be able to display the appropriate image or diagram for each step of the assembly process.
* The system should be able to handle interruptions and resume the assembly process from where it left off.
* The system should be able to handle a high volume of user requests without slowing down or crashing.
## 3.3 Usability Requirements:
To ensure the conversational AI platform provides a high-quality user experience, the following usability requirements must be met:
<br>Effectiveness: The platform should be able to accurately understand user requests and provide clear and concise assembly instructions without errors.
<br>Efficiency: The platform should be able to provide assembly instructions quickly and without unnecessary delays, allowing users to complete the assembly process efficiently.
<br>Satisfaction: The platform should be engaging and user-friendly, providing a positive user experience that increases user satisfaction with the assembly process.
## 3.4 Interface requirements
<br>a) Name of item:
* Conversational AI platform
* Express server
<br>b) Description of purpose:
* Conversational AI platform: Understand and respond to user requests for assembly instructions, display the appropriate images for each assembly step
* Express server: Handle requests from Google Nest Hub, store data on user interactions and assembly progress
<br>c) Source of input or destination of output:
* Conversational AI platform: Input from user requests, output to Google Nest Hub
* Express server: Input from Google Nest Hub, output to cloud server hosted by Cloudinary and to the Conversational AI platform
<br>d) Valid range, accuracy, and/or tolerance: N/A
<br>e) Units of measure: N/A
<br>f) Timing:
* Conversational AI platform: Real-time, as user requests are made
* Express server: Real-time, as user requests are made
<br>g) Relationships to other inputs/outputs:
* Conversational AI platform: Relies on images stored on a cloud server hosted by Cloudinary
* Express server: Outputs data to the cloud server hosted by Cloudinary and to the Conversational AI platform
<br>h) Screen formats/organization: N/A
<br>i) Window formats/organization: N/A
<br>j) Data formats:
* Conversational AI platform: Natural language text input, image output
* Express server: JSON data input/output
<br>k) Command formats:
* Conversational AI platform: Natural language commands
* Express server: HTTP requests
<br>l) End messages: N/A
## 3.5 Logical database requirements:
<br>a) Types of information used by various functions:
* The types of information used by various functions include assembly steps, user interactions, and images of the product being assembled.
<br>b) Frequency of use:
* The frequency of use varies depending on user requests, but the assembly steps and images will be accessed frequently during the assembly process, while user interactions will be recorded continuously.
<br>c) Accessing capabilities:
* The accessing capabilities required are the ability to retrieve assembly steps and images from the cloud server hosted by Cloudinary and store user interactions on the express server.
<br>d) Data entities and their relationships:
The data entities required include assembly steps, user interactions, and images. The relationships between these entities include that assembly steps and images are linked by the specific step in the assembly process, while user interactions are linked to the current step in the assembly process.
<br>e) Integrity constraints:
* Integrity constraints are required to ensure the accuracy of the data, including ensuring that assembly steps and images are correctly linked, and that user interactions are stored accurately and associated with the correct step.
<br>f) Data retention requirements:
* The data retention requirements include storing user interactions for a certain period to enable users to go back and review their progress, and retaining images for as long as they are needed to provide assembly instructions.
## 3.6 Design constraints
Technology constraints: The system design will be constrained by the processing power and storage capacity of the Google Nest Hub and Cloudinary, respectively.
<br>Regulatory requirements: There are no specific regulatory requirements that need to be considered for this system design.
<br>Project limitations: The system design will need to operate within the limitations of the available technology and resources, including the capabilities of Dialogflow ES, Google Nest Hub, and Cloudinary. The design must also adhere to the established business model and operational policies and rules.
## 3.7 Software system attributes
<br>a) Reliability: This attribute refers to the ability of the system to perform its intended functions accurately and consistently over a specified period. It is important to ensure that the conversational AI platform and express server can handle user requests and provide accurate instructions for each assembly step without any errors.
<br>b) Availability: This attribute refers to the ability of the system to be available and operational whenever it is needed. The business operates in a 24/7 mode, and users may need to access the conversational AI platform at any time. It is important to ensure that the system has a defined availability level that guarantees users' access to the system at any time. Checkpoint, recovery, and restart should be established to guarantee a defined availability level for the entire system.
<br>c) Security
<br>Cryptographic Techniques:
<br>The conversational AI platform will use industry-standard encryption techniques to protect data in transit and at rest.
<br>Log and History Data:
<br>The express server will keep logs of user requests and interactions, including timestamps and assembly progress.
<br>Communication Restrictions:
<br>The conversational AI platform will restrict communication between the user and the cloud server to prevent unauthorized access.
<br>Data Integrity:
<br>The conversational AI platform will check data integrity for critical variables to prevent errors and ensure accurate assembly instructions.
<br>Data Privacy:
<br>The business will ensure data privacy by following industry-standard best practices for data protection and handling. User data will be kept confidential and not shared with any third parties without explicit user consent.
<br>d) Maintainability
### Section 1: Modularity
The conversational AI platform should be modular to facilitate maintenance and updates.
The platform should be divided into separate modules, each handling a specific aspect of the assembly process.
### Section 2: Documentation
The developers should maintain clear and concise documentation of the conversational AI platform.
The documentation should include instructions on how to update and maintain the platform.
### Section 3: Interfaces
The platform should have clearly defined interfaces for communication between the Dialogflow ES, Google Nest Hub, express server, and Cloudinary.
The interfaces should be well-documented and adhered to in order to maintain system stability.
### Section 4: Complexity Limitation
The platform should avoid unnecessary complexity in its design.
The developers should aim to simplify the platform's architecture and codebase to minimize maintenance requirements.
### Section 5: Testing
The developers should perform thorough testing of the platform to ensure that it functions as expected.
The testing should include both functional and non-functional testing to identify any issues with maintainability.
<br>Portability
* Percentage of elements with host-dependent code: N/A
* Percentage of code that is host-dependent: N/A
* Use of a proven portable language: Dialogflow ES uses a proven portable language.
* Use of a particular compiler or language subset: N/A
* Use of a particular operating system: Dialogflow ES is designed to integrate conversational interfaces into mobile apps, web applications, devices, and bots, which means that it is not designed for use with a particular operating system. Similarly, Express.js is a Node.js framework used for building web applications that are not dependent on any particular operating system.
## 3.8 Supporting information
# 4. Verification
## 4.1 Verification approach:
The verification approach for the conversational AI platform will be based on functional testing, which involves testing the system against a set of predefined requirements to ensure that it meets the desired functionality. The system will also undergo performance testing to ensure that it can handle a large number of users and requests without slowing down.
## 4.2 Verification methods:
1. Unit testing: This will involve testing individual components of the platform to ensure that they function correctly.
2. Integration testing: This will involve testing the integration between different components of the platform to ensure that they work together correctly.
3. System testing: This will involve testing the system as a whole to ensure that it meets the requirements and functions correctly.
4. Acceptance testing: This will involve testing the platform with real users to ensure that it meets their needs and expectations.
5. Performance testing: This will involve testing the system's performance under various loads and conditions to ensure that it can handle a large number of users and requests.
## 4.3 Verification criteria:
1. The following verification criteria will be used to determine whether the conversational AI platform meets the desired level of quality:
2. The platform must accurately understand and respond to user requests for assembly instructions.
3. The platform must display the appropriate images for each assembly step.
4. The express server must handle requests from Google Nest Hub and store data on user interactions and assembly progress without errors.
5. The platform must provide clear and concise instructions to users.
6. The platform must be intuitive and easy to use for users.
7. The platform must be able to handle a large number of users and requests without slowing down.
# 5. Appendices
## 5.1 Assumptions and Dependencies
Assumptions:
* The availability and compatibility of Dialogflow ES, Google Nest Hub, Cloudinary, and Expressjs.
* The availability and stability of internet connectivity.
* Users have the necessary knowledge and equipment to operate Google Nest Hub.
* The accuracy and completeness of the assembly instructions provided by the business.
* Users will follow the assembly instructions provided by the system in the correct order.
* The images for the assembly process will be stored on the cloud server in an organized and accessible manner.
* The express server will handle requests from Google Nest Hub without errors.
* The conversational AI platform will accurately understand and respond to user requests for assembly instructions.
Dependencies:
* The availability of a cloud-based media management platform to store the images for the assembly process.
* The availability of an express server to handle user requests and store data.
* The availability of developers to build and maintain the conversational AI platform.
* The availability of cloud hosting providers to store the images and data.
## 5.2 Acronyms and Abbreviations
ES - Essentials
API - Application Programming Interface
IoT - Internet of Things
HTTP - Hypertext Transfer Protocol