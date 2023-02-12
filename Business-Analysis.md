# Business Requirements Specification (BRS)
A Business Requirements Specification document that outlines the business needs and objectives for a specific project or system. It typically includes information on the stakeholders, the business processes, that will be affected by the project, the specific requirements for the system, and any constraints or assumptions that are being made. The BRS serves as a guide for the development team and helps to ensure that the final product meets the needs of the business.
# Reading Notes
## SWEBOKwiki Business or Mission Analysis
## 29148-2018 6.2 Business or mission analysis process
## 29148-2018 8.2.2 BRS example outline
## 29148-2018 9.3 Business requirements specification (BRS) content
## The Business Analysis Process: 8 Steps to Being an Effective Business Analyst
## "Software Requirements" Weiger's book Ch. 4 The business analyst
## "Software Requirements" Weiger's book Ch. 5 Establishing the business requirements
# My Business Analysis

# ------------------------------------------------------------------------------------------------------------------------------
# Business and Mission Analysis
## Introduction
### System-of-interest (SOL)
From the stakeholders, you must understand 
* Needs
* Expectations
* Requirements
Who are the …
Business decision-makers
Users
Acquirers
Customers
What is the primary purpose of the solution?
Mission Analysis (MA)
Examine the context / use case of the system.
What is the problem space?
What is the ‘mission’ ?
Purpose and definition
Mission Analysis Cont.
The purpose is to understand
Mission or market
Problem or opportunity
Analyze the solution space
Find the needed (or desired) operational actions
Not the hardware/software functions
Beginning the MA
Figure out …
Business Vision
Strategic Goals/Objectives
Products of MA
Business/Mission needs 
MA may include
Mathematical Analysis
Modeling
Simulation
Visualization
Other forms of analytical tools
Any combination of the aforementioned (whatever best fits the stakeholder’s needs)
Principles and Concepts
Mission Analysis, Concept of Operations (ConOps), and Operational Concept (OpsCon)
Purpose of having alot of acronyms …
Define how a system is intended to operate
Define the major operations the system will perform
Determine the operational scenarios intended to be performed
What aspects they take into account based on scenarios
Strategic 
Operational
Tactical
Document
User-oriented
Describes the system characteristics from the user’s viewpoint
Communicate all … (Characteristics)
Quantitative
Qualitative 
To the …
Acquirer
User
Any Organizational elements
ConOps
Organizational Level
Prepared by enterprise management
ConOps informs OpsCon (Yes.)
Drafted by business management
Mission Analysis activity
Refined by Stakeholders
Stakeholders Needs and Requirements Activity
Document
Basis for the organizaiton to direct the overall characteristics of future of future business and systems
Mission Analysis as Part of Enterprise Strategy Development
Process and Approach
Activities of the Process
Review and understand the enterprise mission, vision, and ConOps.
Identify and define any gaps and opportunities related to future evolution of the strategy
Examine the current state to identify any problems or opportunities related to the objective achievement, including any deficiencies of the existing system.
Analyze the context of the actual political, economic, social, technological, environmental, and legal (PESTAL) factors, while studying sensitive factors such as cost and effectiveness, security and safety improvement, performance improvement or lack of existing systems, market opportunities, regulation changes, users' dissatisfaction, etc. External, internal, and SWOT analysis should be included as well. For the technological considerations, an appropriate architecture framwork representation, such as the U.S. Department of Defense Architecture Framework (DoDAF) operations view (DoD 2010), the Zachman Framework (Rows 1 and 2) (Zachman 2008), and The Open Group Architecture Framework (TOGAF) Architecture Development Method (ADM) (The Open Group 2010) Phases A and B should be included within the concept definition when performing mission analysis and stakeholders needs and requirements.
Define the mission, business, and/or operational problem or opportunity, as well as its context, and any key parameters, without focusing on a solution.
Examine and evaluate the solution space:
Identify …
Stakeholders
High level operational modes or states
Potential use cases
Cadidate solutions
Simple operational changes
System developments or modifications




MA Artifacts
recommendations for revisions to the enterprise ConOps;
preliminary operational concept document or inputs;
mission analysis and definition reports (perhaps with recommendations for revisions of the mission)
a set of business needs
preliminary life-cycle concepts 
preliminary operational concept
preliminary deployment concept
preliminary support concept 
preliminary retirement concept
system analysis artifacts 
use case diagrams
context diagrams
sequence/activity diagrams
functional flow block diagrams
trade study results (alternatives analysis)
market study/analysis reports
a set of business (or mission) requirements (often captured in a business requirement specification)
Methods and Modeling Techniques
use case analysis
operational analysis
functional analysis
technical documentation review
trade studies
modeling
simulation
prototyping
workshops, interviews, and questionnaires
market competitive assessments
benchmarking
organizational analysis techniques 	
strengths 
Weaknesses
Opportunities
threats (SWOT analysis) 
product portfolios
Practical Considerations
Pitfall
Wrong level of system addressed
Operational modes or scenarios missing
Proven Practices
Models of operational scenarios
Models of the context
# (6.2)  Business or Mission Analysis Process
Purpose
Define business / mission -> problem / opportunity
Some combination of the aforementioned
Characterize the solution space
Determine potential solution class(es)
Take advantage of an opportunity
As a result of the successful implementation of the Business or Mission Analysis process: 
The problem or opportunity space is defined. 
The solution space is characterized. 
Preliminary operational concepts and other concepts in the life cycle stages are defined. 
Candidate alternative solution classes are identified and analyzed. 
The preferred candidate alternative solution class(es) are selected. 
Any enabling systems or services needed for business or mission analysis are available. 
Traceability of business or mission problems and opportunities and the preferred alternative solution classes is established.
Activities and Tasks
General
“The project shall implement the following activities and tasks in accordance with applicable organization policies and procedures with respect to the Business or Mission Analysis process.”
Prepare for Business or Mission Analysis
Define the problem or opportunity space
Characterize the solution space
Evaluate alternative solution classes
Manage the Business or Mission Analysis
# (8.2.2) Business Requirement Specifacation (BRS) example Outline
Proper Organization 
Introduction# 
Business Purpose
Business Scope
Business Overview
Definitions
Major Stakeholders
References
Business management requirements
Business environment
Mission, goals, and objectives
Business model
Information environment
Business operational requirements
Business …
Processes
Operational …
Policies and rules
Constraints
Modes
Quality
Structure
Preliminary operational concept of proposed system
Preliminary 
Operational concepts
Operational scenarios 
Other preliminary life-cycle concepts
Preliminary …
Acquisition concept
Deployment concept
Support concept
Retirement concept
Project Constraints
Appendix
Acronyms and abbreviations
# (9.3) Business Requirements Specifacation (BRS) content
BRS overview
“The project shall produce the following information item content in accordance with the project’s policies with respect to the business requirements specification. Organization of the content such as the order and section structure may be selected in accordance with the project’s information management policies.”
Business Purpose
“Describe at the organization level the reason and background for which the organization is pursuing new business or changing the current business in order to fit a new management environment. In this context it should describe how the proposed system will contribute to meeting business objectives.”
Business Scope
Define the business domain by …
Identifying the business domain by name
Defining the range of business activities included in the business domain concerned. 
Scope can be defined in terms of divisions in …
organization and external entities that relate directly to the business activities
functions to be performed by the business activities
It is helpful to show environmental entities that are outside of the scope
Describing the scope of the system being developed or changed. 	
includes assumptions on which business activities are supported by the system
Business Overview
“Describe major internal divisions and external entities of the business domain concerned and how they are interrelated. A diagrammatic description is recommended.”
Major Stakeholders
“List the major stakeholders or the classes of stakeholders and describe how they will influence the organization and business, or can be related to the development and operation of the system.”
Business Environment
Define the …
external and internal environmental factors that should be taken into consideration
New or existing business
Eliciting the stakeholder requirements for the system to be developed or changed. 
The environmental factors should include … 
Possible influences to the business
The system from external conditions like market trends, laws and regulations, social responsibilities and technology base.
Mission, goals and objectives
“Describe the business results to be obtained through or by the proposed system. ”
Business Model
Describe methods by which the business mission is expected to be achieved. 
The description should be concentrated on … 
Methods supported by the system to be developed 
or  …
Changed with the items such as …
Product 
Services
Geographies and locales
Distribution channels
Business alliance and partnership
Finance and revenue model.
Information Environment
Project Portfolio
“when multiple system projects are running or planned to pursue the same business goal, the priority, relative positioning and possible constraints come from the portfolio management strategy.”
Long term system plan
“ when common system infrastructure or architecture has been decided or planned, it should be described as constraints on possible design decisions.”
Database configuration
“an organization level database configuration plan and possible constraints on availability and accessibility of organization global data should be specified.”
Business Processes	
Provide description of the procedures of business activities and possible system interfaces within the processes. 
The purpose … 
Represent how and in which context the system supports the business activities
In general, business processes make an ordered structure with decomposition and classification. Each business process should be uniquely named and numbered in the structure.
Business Operational policies and rules
Describe logical propositions applied in conducting the business processes. 
The propositions may be conditions to start, branch and terminate the sequence of the business activities in  … 	
The business processes criteria for judgment in the business processes 
Formula to evaluate a quantity, which will likely be addressed in functional requirements in the SyRS and SRS. 
The policies and rules shall be uniquely named and numbered, and shall be referenced in the description of the business processes.
Business Operational constraints
Describe conditions to be imposed in conducting the business process.
Example	
The process shall be finished within a day after the triggering event occurs
Every occurrence of the process shall be monitored and recorded
Business Operational Modes
Describe methods to conduct the business operation in an unsteady state, for example, a state when business operations might be extremely busy due to some intensive occurrence of events.
Example
a state when business operations might be extremely busy due to some intensive occurrence of events
Business Operational quality
Define the level of quality required for the business operation.
Example
a business process may address required urgency with higher priority than the reliability of the business process.
Business Structure
Identify and describe the structures in the business relevant to the system, such as organizational structure (divisions and departments), role and responsibility structures, geographic structures and resource sharing structures.
High-Level Operational Concept
When describing a system in a high-level manner, indicate operational features without specifying design details. Include the following …
Operational policies and Constraints
Description of the proposed system
Modes of system operation
User classes and other involved personnel
Support environment
High-Level operational scenarios
“Describe examples of how users/operators/maintainers will interact with the system in important contexts of use.”
High-Level scenarios
“ an activity or a series of activities of business processes supported by the system. The scenarios should be uniquely named and numbered and should be referenced in the description of the business processes in Information environment”
Other High-Level life-cycle concepts
“Describe how the system of interest is to be acquired, deployed, supported and retired.”
Project Constraints
“Describe constraints to performing the project within cost and schedule”.
# The Business Analysis Process: 8 Steps to Being and Effective Business Analyst
Step 1: Get Oriented
Important Note …
“ensure you are not only moving quickly but also able to be an effective and confident contributor on the project.”
Key responsibilities
“Clarifying your role as the business analyst so that you are sure to create deliverables that meet stakeholder needs.”
“Determining the primary stakeholders to engage in defining the project’s business objectives and scope, as well as any subject matter experts, to be consulted early in the project.”
“Understanding the project history so that you don’t inadvertently repeat work that’s already been done or rehash previously made decisions.”
“Understanding the existing systems and business processes so you have a reasonably clear picture of the current state that needs to change.”
Step 2: Discover the Primary Business Objectives
Important Note …
“Uncovering and getting agreement on the business needs early in a project and before scope is defined is the quickest path forward to a successful project.”
Key responsibilities
“Discovering expectations from your primary stakeholders – essentially discovering the “why” behind the project. (Our BA Essentials Master Class covers 7 different business analysis techniques that can be used as part of this discovery.)”
“Reconciling conflicting expectations so that the business community begins the project with a shared understanding of the business objectives and are not unique to one person’s perspective.”
“Ensuring the business objectives are clear and actionable to provide the project team with momentum and context while defining scope and, later on, the detailed requirements.”
Step 3: Define Scope
Important Note …
“Scope makes the business needs tangible in such a way that multiple project team participants can envision their contribution”
Key responsibilities
“Defining a solution approach to determine the nature and extent of technology and business process changes to be made as part of implementing the solution to the primary business objectives.”
“Drafting a scope statement and reviewing it with your key business and technology stakeholders until they are prepared to sign-off or buy-in to the document.”
“Confirming the business case to ensure that it still makes sense for your organization to invest in the project.”
Step 4: Formulate Your Business Analysis Plan
Important Note …
“Brings clarity to the business analysis process that will be used to successfully define the detailed requirements for this project.”
Key responsibilities
“Choosing the most appropriate types of business analysis deliverables, given the project scope, project methodology, and other key aspects of the project context.”
“Defining the specific list of business analysis deliverables that will completely cover the scope of the project and identifying the stakeholders who will be part of the creation and validation of each deliverable.”
“Identifying the timelines for completing the business analysis deliverables.”
Step 5: Define the Detailed Requirements
Important Note …
“Without clear, concise, and actionable detailed requirements, implementation teams often flounder”
Key responsibilities
“Eliciting the information necessary to understand what the business community wants from a specific feature or process change.”
“Analyzing the information you’ve discovered and using it to create a first draft of one or more business analysis deliverables containing the detailed requirements for the project.”
“Reviewing and validating each deliverable with appropriate business and technology stakeholders and asking questions to fill in any gaps.”
Step 6: Support the Technical Implementation
Important Note …
“ A significant part of the solution involves a technical implementation team building, customizing, and/or deploying software which help the implementation team fulfill the intended benefits of the project.”
Key responsibilities
“Reviewing the solution design to ensure it fulfills all of the requirements and looking for opportunities to meet additional business needs without increasing the technical scope of the project.”
“Updating and/or repackaging requirements documentation to make it useful for the technology design and implementation process.”
“Engaging with quality assurance professionals to ensure they understand the business context for the technical requirements. This responsibility may include reviewing test plans and/or test cases to ensure they represent a clear understanding of the functional requirements.”
“Making yourself available to answer questions and help resolve any issues that surface during the technical design, technical implementation, or testing phases of the project.”
“Managing requirements changes to ensure that everyone is working from up-to-date documentation and that appropriate stakeholders are involved in all decisions about change.”
“When appropriate, leading user acceptance testing efforts completed by the business community to ensure that the software implementation meets the needs of business end users.”
Step 7: Help the Business Implement the Solution
Important Note …
“Your business users don’t use it as intended and go back to business-as-usual, your project won’t have delivered on the original objectives.”
Key responsibilities
“Analyzing and developing interim and future state business process documentation that articulates exactly what changes need to be made to the business process.”
“Training end users to ensure they understand all process and procedural changes or collaborating with training staff so they can create appropriate training materials and deliver the training.”
“Collaborating with business users to update other organizational assets impacted by the business process and technology changes.”
Step 8: Assess Value Created by the Solution
Important questions …
“Why are we making all these changes and what value do they deliver for the organization?”
“Are we still on track? ”
“Is the solution we’re delivering actually delivering the value we originally anticipated?”
NOTHING creates more motivation than a track history of successful projects
Stop to asses the value that has been created
Key responsibilities …
“Evaluating the actual progress made against the business objectives for the project to show the extent to which the original objectives have been fulfilled.”
“Communicating the results to the project sponsor, and if appropriate, to the project team and all members of the organization.”
“Suggesting follow-up projects and initiatives to fully realize the intended business objectives of the project or to solve new problems that are discovered while evaluating the impact of this project.”
# Research / Information Literacy
Research
“Identifying and collecting credible, reliable information from many sources.”
Aspects
Collect
Important questions
What resources are needed to find the solution?
What kind of sources would be most effective?
Based on source found …
How has this source influenced my hypothesis
Where did their information come from?
Identify
Important questions
When is more information needed?
Where can I find different kinds of information?
Based on the sources found …
What is their credibility?
What are the facts / opinions presented?
Action Steps
Improve yo researching skillz … yo
Explore library resources with an expert (librarian I guess?)
Learn more about …
Academic databases
Existing or new ones that you have not used
Get help from the writing center
Learn about different methods of ..
Finding information
Collecting information
ALWAYS get information from more than one source
At least for the sake of verifying any findings
# “Software Requirements” Weiger's book Ch. 4 The business analyst
The Business Analyst’s Role
Primary Resposibility
“primary responsibility to elicit, analyze, document, and validate the needs of the project stakeholders.”
TRAP
“Don’t assume that any talented developer or knowledgeable user can automatically be an effective business analyst without training, resource materials, and coaching.”
The Business Analyst’s Task
Define Business Requirements
Help define the requirements
Could suggest a a template for a vision and scope document
Plan the Requirements approach
Develop plans too …
Elicit
Analyze
Document
Validate
Manage Requirements
Focus on the aforementioned for the length of the project
Identify project stakeholders and user classes
Select appropriate representatives for each user class
Elicit participation
Negotiate their responsibilities
Elicit Requirements
users articulate the system capabilities they need to meet their business objectives by using a variety of information-gathering techniques.
Analyze Requirements
. Use requirements models to recognize patterns, identify gaps in the requirements, reveal conflicting requirements, and confirm that all requirements specified are within scope
Document Requirements
documenting requirements in a well-organized and well-written manner that clearly describes the solution that will address the customer’s problem
Communicate Requirements
communicate the requirements effectively and efficiently to all parties
Lead Requirements Validation
Ensure that requirement statements possess the desired characteristics that a solution based on the requirements will satisfy stakeholder needs.
Facilitate requirements prioritization
The analyst brokers collaboration and negotiation among the various stakeholders and the developers to ensure that they make sensible priority decisions in alignment with achieving business objectives.
Manage Requirements
Help create, review, and execute the project’s requirements management plan. After establishing a requirements baseline for a given product release or development iteration, the BA’s focus shifts to tracking the status of those requirements, verifying their satisfaction in the product, and managing changes to the requirements baseline. 
Essential Analyst Skills
Listening Skills
Interviewing and Questioning Skills
Thinking on Your Feet
Analytical Skills
Systems thinking skills
Learning Skills
Facilitation skills
Leadership Skills
Observational Skills
Communication Skills
Organizational Skills
Modeling Skills
Interpersonal Skills
Creativity
Practicing what you teach …
“I had fallen into the oh-so-common trap of a user attempting to specify a solution as a requirement”
“ stepped back a bit and immediately grasped the underlying issue”
“there are multiple ways you could solve the problem, some of which might be better than the first one that popped into your head”
Essential Analyst Knowledge
Requires a breadth of knowledge
Get out there! (Experience)
Understand teh contemporary requirements engineering practices and how to apply them in the life-cycle
Have a rich tool kit of techniques available
It is important to know the …
Business
Industry
Organization
Minimize the miscommunication with users
The Making of a Business Analyst
The Former User
Speak the user’s language (literally and figuratively)
Know the existing system well
Understand business processes
Users who become BAs
Learn about technical side of software development
Important to properly represent information
The Former developer or tester
Sign of someone who should be a BA
Enjoys collaborating with customers
Understands the needs that drive software development
Developers should train and receive mentorship in soft skills to be the best BA
Have good knowledge of the business domain
The Former (or concurrent) project manager
Must understand
Organization domain
Business domain
Important Skills
Communication
Listening
Negotiation
Facilitation
Organization
Writing
The subject matter expert
Find people (if possible) who use the product regularly
Often better to have a BA from the dev team
They have a better sight of the to-be system 
The rookie
Good entry for IT 
Already trained with the many skills useful to a BA
Get novices because they do not have bias?
Get mentoring 
Learn faster
Build good habits
Avoid common pitfalls
The Well-rounded BA
Knowledge
Skills 
Experience
The Analyst Role on Agile Projects
Overall
Teams benefit from having people who understand and have the skills of a BA
Suggestions for a BA to apply their skills on an agile project
“Define a lightweight, flexible requirements process and adapt it as the project warrants. “
“Ensure that requirements documentation is at the right level: not too little and not too much. (Many BAs tend to document everything in specifications to the nth degree. Some purists suggest agile projects should have little or no requirements documentation. Neither extreme is ideal.) “
“Help determine the best approach to document the backlog, including whether story cards or more formal tools are most appropriate. “
“Apply facilitation and leadership skills to ensure that stakeholders are talking to one another frequently about requirements needs, questions, and concerns.”
“Help validate that customer needs are accurately represented in the product backlog, and facilitate backlog prioritization.”
“Work with customers when they change their minds about requirements and priorities, and help record those changes. Work with the rest of the team to determine the impact of changes on iteration contents and release plans.”
Creating a Collaborative Team
Software projects can breed strained relationships between
Analysts
Developers
Users
Managers
Marketers
Everyone on the team (basically)
However, we need to remember everyone has the same objective
BA responsibility
Forging collaborative relationships among the user representatives and other project stakeholders
BA must steer the conversation towards a requirements agreement that leads to a win-win in the following ways …
Customers are delighted with the product.
The developing organization is happy with the business outcomes. 
All team members are proud of the good work they did on a challenging and rewarding project.
Next Steps
Complete a self-assesment of BA skills
Compare your skills to what has been discussed prior
Select two areas you’d like to improve in, then …
Read
Practice
Find a mentor
Take a class
Improvise
Adapt 
Overcome …
# “Software Requirements” Weigers book Ch. 5 Establishing the business requirements
Defining Business Requirements
(Because we definitely haven’t beaten this horse to death yet)
Identifying desired business benefits
Product vision and project scope
Make sure the vision solves the problem
Conflicting business requirements
Example scenario of business interests based on the party
The Kiosk Developers 
The Retailer
The Customer
Vision and Scope Document
Template Tactics
“Templates provide a consistent way to organize information from one project to the next. They help me remember information that I might overlook if I started with a blank piece of paper”
Business Requirements
Background
“Summarize the rationale and context for the new product or for changes to be made to an existing one. Describe the history or situation that led to the decision to build this product.”
Business Opportunity
Describe
Business problem being solved
Process being improved
Enviornment the system is being used
List any
Technologies
Processes
Resources
Use the aforementioned to provide a complete customer solution
Business Objectives
Financial
Examples
Capture a market share of X% within Y months
Increase market share in country W from X% to Y% within Z months
Reach a sales volume of X units or revenue of $Y within Z months
Achieve X% return on investment within Y months
Achieve positive cash flow on this product within Y months
Save $X per year currently spent on a high-maintenance legacy system
Reduce monthly support costs from $X to $Y within Z months
Increase gross margin on existing business from X% to Y% within 1 year.
Non-Financial
Examples
Achieve a customer satisfaction measure of at least X within Y months of release
Increase transaction-processing productivity by X% and reduce data error rate to no more than Y%
Develop an extensible platform for a family of related products
Develop specific core technology competencies
Be rated as the top product for reliability in published product reviews by a specified date
Comply with specific federal and state regulations
Receive no more than X service calls per unit and Y warranty calls per unit within Z months after shipping
Reduce turnaround time to X hours on Y% of support calls
Generally business exist to solve a problem or exploit an opportunity
Analyst Question v.s. Executive Response Example
What motivates your interest in a chemical tracking system?
Managing chemical inventories manuyally costs too much and is inefficient
How much would you like to reduce your chemical expenses?
By 25% within one year
What is keeping you from cutting by 25% today? What is causing the high cost and inefficiency?
We buy unnecessary chemicals because we don’t know what we have in inventory. We discard too much unused material that has expired.
Anything else I should know?
Placing orders is complicated; it takes users a long time. The government reports we create are manually generated, which takes far too much time.
Success Metrics
Define what stakeholders can use to measure success in the project.
Identify the things that have the most influence on that success
Within control and not
IMPORTANT
Choose your success matrics wisely
Only measure what is important to your business
NOT always what is easy to measure
Vision Statement
Keyword Template
For 		[target customer]
Who 		[statement of need or opportunity]
The 		[product name]
Is		[product category]
That		[major capabilities, key benefit]
Unlike		[primary competitor, current solution]
Out Product 	[Statement of primary differentiation]
Scope Representation Techniques
Context Diagram
 scope description establishes the boundary and connections between the system you’re developing and everything else in the universe.
The context diagram visually illustrates this boundary. It identifies external entities outside the system that interface to it in some way, as well as data, control, and material flows between the terminators and the system.
Entities (terminators)


Ecosystem Map
shows all of the systems related to the system of interest that interact with one another and the nature of those interactions 
 represents scope by showing all the systems that interconnect and that therefore might need to be modified to accommodate your new system
 differ from context diagrams in that they show other systems that have a relationship with the system you’re working on, including those without direct interfaces
Note 	
When you reach the point that your project does not affect any additional data, you’ve identified the scope boundary of systems that participate in the solution
Feature Tree
a visual depiction of the product’s features organized in logical groups, hierarchically subdividing each feature into further levels of detail
When planning a release or an iteration, you can define its scope by selecting a specific set of features and subfeatures to be implemented
Alternatively, you can create a feature roadmap table that lists the subfeatures planned for each release
Event List
Identifies external events that could trigger behavior in the system.
Example
Chemical Tracking System
Chemist places a chemical request
Chemical container bar code is scanned
Time to generate OSHA compliance report arrives
Vendor issues new chemical catalog
New proprietary chemical is accessioned into the system
Vendor indicates chemical is backordered Chemist asks to generate his chemical exposure report
Updated material safety datasheet is received from EPA 
New vendor is added to preferred vendor list
Chemical container is received from vendor
You can check the event list against the context diagram and ecosystem map for correctness and completeness, as follows:
 Consider whether each external entity on the context diagram is the source of any events: “Do any actions by Chemists trigger behavior in the Chemical Tracking System?”
 Consider whether any systems in the ecosystem map lead to events for your system. 
For each event, consider whether you have corresponding external entities in the context diagram or systems in the ecosystem map: “If a chemical container can be received from a vendor, does Vendor appear in the context diagram and/or ecosystem map?”
Keeping the Scope in Focus
You can modify the scope for a future iteration or for an entire project if it’s done consciously, by the right people, for the right business reasons, and with understanding and acceptance of the tradeoffs.
Including new requirements often involves making a decision to defer or cancel other planned requirements, unless you’re willing to extend the project’s duration.
Using business objectives to make scoping decisions
The business objectives are the most important factor to consider when making scope decisions
Glitzy features that appeal to only a few technology-hungry customers and don’t contribute to the primary business objective shouldn’t have high priority.
When an executive requests a new feature that he thought of over the weekend, you can use quantitative analysis to help determine if adding it is the right business decision.
Assessing the impact of scope changes
When the project’s scope increases, the project manager usually will have to renegotiate the planned budget, resources, schedule, and/or staff
A common consequence of scope change is that completed activities must be reworked in response to the changes
Vision and scope on agile Projects
The number of iterations might remain the same, but the scope addressed in remaining iterations changes according to the relative priorities of existing and newly defined user stories.
 The same strategy can be used on any project that follows a timeboxed development process
 Many agile projects conduct an upfront planning iteration (iteration zero) to define the overarching product vision and other business requirements for the project. 
A vision statement describes the long-term plan for what the product will be after all iterations are complete.
Using Business Objectives to determine completion
A business analyst is intimately familiar with the business objectives and can help determine when the desired value has been delivered, implying that the work is done
The completed iterations should have led to a fully realized product vision that meets the business objectives.
The risk of working on products that cannot be clearly defined at the outset, unless you refine the business objectives partway through the project. 
Next Steps
Ask several stakeholders to write a vision statement using the keyword template
Compare the statements of each
Fix any conflicts / disagreements
Merge the statements to a functioning statement
Push to master
Create a Business Objectives model
Have the team review 
Do we have the same understanding of the projects objectives/scope?
FIX IT IF WE DO
Write down all measurable business objectives in a format that can be shared easily
Bring to the next meet and see what happens …
# Characterize the solution space
Tasks:
Define preliminary operational concepts and other concepts in life cycle stages. 
Identify candidate alternative solution classes that span the potential solution space. 
Typical lifecycle concepts
The OpsCon
 outlines operational aspects of the system solution (new or evolved) in the context of the intended operation of the organization. It provides the lower-level operations-oriented concepts that address a part of the organization's ConOps. 
The Acquisition Concept 
the way the system solution will be acquired including aspects such as stakeholder engagement, source of the solution, requirements definition, solicitation and contracting issues, design, production and verification.
The Deployment Concept 
the way the system solution will be validated, delivered and introduced into operations.
The Support Concept
the desired support infrastructure and manpower considerations for supporting the system solution after it is deployed. A support concept addresses operating support, engineering support, maintenance support, supply support and training support.
The Retirement Concept 
the way the system will be removed from operation and retired, including the disposal of any hazardous materials used in or resulting from the process.
Importance
Establishing the correct requirements to address to problem or tackle an opportunity
# Evaluate alternative solution classes
Tasks:
Assess each alternative solution class. 
Alternatives are considered based on available resources
Money, time, personnel, materials
Trade space factors
Key in assessment parameters and decision criteria
Determining viable alternatives
Define the problem based on what is important to the mission
Criteria need to be technical (Measurable)
Select the preferred alternative solution class(es).


Maintain traceability of business or mission analysis. 
Requirements traceability should be established and maintained
Documentation of …
Business needs and Requirements
Alternative solution classes
Stakeholder needs and requirements
Mission needs and requirements should be captured, traced, and maintained throughout the system life cycle and beyond
Provide key [artifacts and] information items that have been selected for baselines. 
Key information and artifacts include
Preliminary life-cycle concepts:
OpsCon
Acquisition concept
Deployment concept
Support concept
Retirement concept
Trade study reports and supporting analysis
# High-level operational concept
Describe the proposed system in a high-level manner, including the following
Operational policies and constraints
Description of the proposed system
Modes of system operation
User classes and other involved personnel
Support environment
# High-level operational scenarios
Give examples of …
Who is using the system?
users/operators/maintainers
How do they interact with the system?
Scenarios should be uniquely named and numbered
# Other high-level life-cycle concepts
Describe how the system of interest is to be acquired, deployed, supported, and retired
Project constraints
Describe constraints to performing the project within cost and schedule
# MITRE Systems Engineering Guide - Concept Development
Definition
Concept development is a set of activities that are carried out early in the systems engineering life cycle to collect and prioritize operational needs and challenges, develop alternative concepts to meet the needs, and select a preferred one as the basis for subsequent system or capability development and implementation. 
Keywords
analysis, concept, definition, development, exploration, requirements, systems engineering
MITRE SE Roles and Expectations
Context
Operational Needs Assessment
Concept of Operations
Operational Requirements
High-Level Conceptual Definition
Best Practices and Lessons Learned
To meet the need, have at least two alternative concepts been developed and evaluated? 
The purpose of alternatives is to stimulate thinking to find simpler, faster, or cheaper solutions.
What technologies does each concept depend on?
Is the proposed solution right-sized economically?
Have external interface concepts, requirements, and complexities, including dependencies on other programs, been identified and addressed?
Are concepts and requirements firmly tied to operational and mission success versus individual user/organization preferences?
Operational Needs Assessment
MITRE SE Roles and Expectations
Background
Process
Determine the specific requirements of the needs assessment process that apply.
Identify specific stakeholders in this particular needs assessment process, including their responsibility, goals, and roles/relationships.
Identify and obtain support from operational or capability domain experts.
Develop a needs assessment plan and schedule, which can include scenario-driven experiments, gap analysis, trade-off studies, etc.
Identify and put in place any analytical tools necessary to define and quantify needs.
Implement and conduct needs assessment. 
Operational Needs Considerations
Enterprise and Operational Context
Complete (End-to-End) Need Defined
Conditions/Scenario
Attributes/Metrics
Growth/Extensibility
Independent of solution Approach
Lessons Learned
Beware solutions masquerading as needs. 
Get all relevant views.
One size may (or may not) fit all
State needs unambiguously
The educated consumer is the best customer.
Concept of Operations
MITRE SE Roles and Expectations
Background
Whiting School of Engineering approach
Program risks
Customer desires, requirements
Funding constraints
Market considerations
Technology considerations
Nature of the system to be developed
Sample Methodology
CONOPS Objectives
Critical CONOPS Components
Systems Engineering Applications for a CONOPS
Lessons Learned
User’s perspective
Simple and clear
User’s language
Graphics 
Operational environment.
Physical environment, safety, security, and privacy 
Voluminous descriptions
Operational Requirements
MITRE SE Roles and Expectations
Background
Process
Challenges
Documentation
Lessons Learned
Work with the end users early and often
Help users understand new technology. 
Explain technology limitations clearly and simply.
Create mutually beneficial interactions.
Organize your thinking before engaging users. 
Engage users throughout the process. 
Make user satisfaction a priority
Make delivery to the users a primary driver
Build a foundation of trust.
Summary
Requirements define problems while specifications define solutions.
 Make sure your operational requirements are product, service, and solution agnostic (i.e., they do not assume or target a certain solution). 
Make the solution space broad. 
Keep it simple; make it easy for a reader to understand the problem and requirements that address it [3]. 
High-Level Conceptual Definition
MITRE SE Roles and Expectations
Background
Conceptual Definition Process
Step-by-Step Considerations for completing map
Capture main objectives and necessary capabilities
Green Box
Identify stakeholders along with their respective roles and objectives
Blue Box
Descibe key properties of the concept
Orange Box
Identify the products, information, or consumables required to meet user requirements 
Aqua box
Describe major technical, operational, and organizational interfaces (e.g., to other products, systems, domains, data/information, or communities)
 Yellow box
Articulate constraints 
Gray box
Lessons Learned
Narrowing the solution space too quickly
Narrowing the solution space too slowly
Insufficient stakeholder engagement
Excluding non-materiel solutions
# Top tips for writing the perfect business requirements document
## What is a business requirements document?
* Business requirements vs. functional requirements
* Anatomy of a great BRD
  * Include the following components
    * Project Overview
    * Success factors
    * Project Scope
    * Stakeholder information
    * Business Requirements
    * Scope of the Solution
    * Project Constraints
    * Quality Control Measures
* Top 5 tips for writing the perfect BRD
  * Practice effective requirements elicitation
    * Nine primary elicitation methods
      * Brainstorming
Document Analysis
Interface Analysis
Focus Groups
Prototyping
Requirements Workshops
Interviews
Observation
Surveys
Continually gather requirements
Always document new requirements as needed
Even if you have already progressed past the initial stages of the project
Get to know your stakeholders
Tailor your elicitation to their style
Adapt your methods to the person
Always be prepared
Right answers are all you need to get the ball rolling
Offering options can get the group brainstorming and thinking through a problem more strategically
Use clear language without jargon
Prevent any confusion
Not everyone reading the document is technically minded
Whenever you need to use the ‘jargon’ make sure to define them in a dictionary section of the document
Research past projects
Great way to get a jump-start on the project
Helpful to refer to the past BRD as well
Justify certain choices based on past results
Validate the documentation
Have stakeholders and subject matter experts review the documentation
Helps avoid missing key requirements
Include visuals
BRDs tend to be text heavy
Visuals are important in presenting and clarifying 
Break up the walls of text
Popular diagram
Business Process Diagram
How the workflow process relates to your business requirements
LucidChart to build and share process visuals