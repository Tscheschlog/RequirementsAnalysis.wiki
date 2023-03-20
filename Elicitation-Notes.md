## General Techniques
[User Characteristics](https://github.com/Tscheschlog/RequirementsAnalysis/wiki/User-Characteristics)
### Interviews
* Interviews are a traditional source of requirements input for both commercial products and information systems.
  * They are easier to schedule and lead than large-group activities such as requirements workshops.
  * Agile projects make extensive use of interviews as a mechanism to get direct user involvement.
* Interviews can help BAs quickly get up to speed on a new application domain.
  * They are appropriate for eliciting business requirements from executives who do not have a lot of time to meet.
* Establishing rapport with interviewees can create a safer space for sharing thoughts, especially on sensitive topics.
  * It's also easier to get user buy-in about participating in the project or reviewing existing requirements during a one-on-one or small-group interview.
* Preparing questions and straw man models ahead of time can give users a starting point for thinking and critiquing content.
  * Draft materials will give your users a starting point to think from, and people can often critique content more easily than they can create it.
* Creative BAs can suggest ideas and alternatives during elicitation, while actively listening and practicing paraphrasing to show their understanding of the users' needs.
* To conduct effective interviews:
  * Stay in scope and keep the discussion focused on the session objective.
  * Introduce yourself, review the agenda, and address any preliminary questions or concerns attendees have.
  * Practice active listening and paraphrasing to show your understanding of the users' needs.


### Workshops
* Workshops are structured meetings with multiple stakeholders and formal roles, such as a facilitator and a scribe.
  * Stakeholders and content experts work together to define, create, refine, and reach closure on deliverables that represent user requirements.
  * Workshops are used to elicit requirements from multiple stakeholders concurrently and are helpful when quick elicitation turnaround is needed.
* Facilitation is the art of leading people through processes toward agreed-upon objectives in a manner that encourages participation, ownership, and productivity from all involved.
  * The facilitator plays a critical role in planning the workshop, selecting participants, and guiding them to a successful outcome.
  * Business analysts frequently facilitate elicitation workshops.
  * A scribe assists the facilitator by capturing the points that come up during the discussion.
* Workshops can be resource-intensive, sometimes requiring numerous participants for several days at a time.
  * They must be well-planned to avoid wasting time.
  * Minimize wasted time by coming into a workshop with drafts of materials prepared ahead of time.
  * Rarely does it make sense to start a workshop with a completely blank slate.
* Effective elicitation workshops require the following:
  * Establish and enforce ground rules.
  * Fill in all of the team roles.
  * Plan an agenda.
  * Stay in scope.
  * Trap watch.
  * Use parking lots to capture items for later consideration.
  * Timebox discussions.
  * Keep the team small but include the right stakeholders.

### Focus groups
* A focus group is a representative group of users who provide input and ideas on a product's requirements
* Focus groups are interactive and allow all users to voice their thoughts
* They are useful for exploring the attitudes, impressions, preferences, and needs of users
* They are particularly valuable for commercial products without access to end users within the company
* Conflict management is important in focus groups
* Look for nonverbal clues showing conflict or anger and try to understand the cause
* If an individual will not participate in a productive way, talk with him privately to determine whether his presence will prevent the group from moving forward
* Select focus group members carefully
* Include users who have used previous versions or products similar to the one you're implementing
* Either select a pool of users who are of the same type or select a pool representing the full spectrum of user classes
* Focus groups must be facilitated and kept on topic without influencing opinions being expressed
* Elicitation sessions with focus groups benefit from the same tips as workshops
* Participants in focus groups normally do not have decision-making authority for requirements

### Observations
* Users may have a hard time describing how they do their jobs precisely due to complex tasks or habitual execution, making observations beneficial
* Observations can validate the information from other sources, identify new topics for interviews, identify problems with the current system, and suggest improvements for business processes
* Observation sessions should be limited to two hours or less to avoid disrupting users' work activities and should be conducted for important or high-risk tasks and multiple user classes
* BAs should abstract and generalize observations to ensure captured requirements apply to the user class as a whole, not just to that individual
* Observations can be silent or interactive and should be documented for further analysis or video recorded if policies allow
* A real-life example is provided where observation helped the BA team understand the need for an online product catalog in a call-center application for customer service representatives

### Questionnaires
* Questionnaires are a useful tool to survey large groups of users to understand their needs.
  * They are inexpensive and can be administered easily across geographical boundaries.
  * Analyzed results of questionnaires can be used as input to other elicitation techniques.
  * They can be used to identify users' biggest pain points with an existing system and to survey commercial product users for feedback.
* The biggest challenge with questionnaires is preparing well-written questions.
  * Tips are available for writing questionnaires, such as:
    * Providing answer options that cover the full set of possible responses.
    * Making answer choices mutually exclusive and exhaustive.
    * Not phrasing questions in a way that implies a "correct" answer.
    * Consistently using scales throughout the questionnaire.
    * Using closed questions with two or more specific choices for statistical analysis.
    * Consulting with an expert in questionnaire design and administration.
    * Testing a questionnaire before distributing it.
    * Avoid asking too many questions, as people may not respond.

### System interface analysis
* Interface analysis is an independent elicitation technique that examines the systems to which your system connects.
  * It reveals functional requirements regarding the exchange of data and services between systems.
  * Context diagrams and ecosystem maps are useful for finding interfaces for further study.
    * If an interface that has associated requirements is not represented in these diagrams, they are incomplete.
* For each system that interfaces with yours, identify functionality in the other system that might lead to requirements for your system.
  * These requirements could describe what data to pass to the other system, what data is received from it, and rules about that data, such as validation criteria.
  * You might also discover existing functionality that you do not need to implement in your system.
    * For example, through system interface analysis, you might learn that multiple systems pass orders to an order-management system, which performs the validation, so you don't need to build this function.

### User interface analysis
* User interface (UI) analysis is an independent elicitation technique that involves studying existing systems to discover user and functional requirements.
  * Interacting with the existing system directly is preferred, but screen shots can be used if necessary.
  * User manuals for purchased packaged-software implementations often contain screen shots that will work fine as a starting point.
  * If there is no existing system, user interfaces of similar products can be looked at.
* UI analysis can help identify a complete list of screens to discover potential features when working with packaged solutions or existing systems.
  * Navigating the existing UI can help learn about the common steps users take in the system and draft use cases to review with users.
  * UI analysis can reveal pieces of data that users need to see.
  * It's a great way to get up to speed on how an existing system works, unless a lot of training is required.
* Certain functionality should not be assumed to be needed in the new system just because it's found in an existing one.
* The UI should not be assumed to look or flow a certain way in the future system just because it does in the current system.

### Document analysis
* Document analysis involves examining existing documentation for potential software requirements.
  * Useful documentation includes requirements specifications, business processes, lessons-learned collections, and user manuals for existing or similar applications.
  * Documents can describe corporate or industry standards that must be followed or regulations with which the product must comply.
  * Past documentation can reveal functionality that might need to be retained, as well as obsolete functionality when replacing an existing system.
  * For packaged-solution implementations, the vendor documentation mentions functionality that your users might need, but you might have to further explore how to implement it in the target environment.
  * Comparative reviews can point out shortcomings in other products that you could address to gain a competitive advantage.
  * Problem reports and enhancement requests collected from users by help desk and field support personnel can offer ideas for improving the system in future releases.
* Document analysis is a way to get up to speed on an existing system or a new domain.
  * Doing some research and drafting requirements beforehand reduces the elicitation meeting time needed.
  * Document analysis can reveal information people don't tell you, either because they don't think of it or because they aren't aware of it.
  * The results of document analysis can be used as input to user interviews.
* A risk with this technique is that available documents might not be up to date.
  * Requirements might have changed without the specifications being updated, or functionality might be documented that is not needed in a new system.


## Examples of Stakeholders

* Stakeholders are individuals or groups who have an interest in the software being developed. Examples of software stakeholders include:

  1. Customers: They are the ones who use the software, and they can be external or internal customers. They provide requirements, feedback, and funding.

  1. End-users: They are the individuals who will be directly interacting with the software on a regular basis. They may not have a say in the development process, but they are the ultimate judges of whether the software is usable and meets their needs.

  1. Business analysts: They are responsible for understanding the business requirements and translating them into software requirements.

  1. Project managers: They are responsible for managing the project and ensuring that it is completed on time, within budget, and to the required quality.

  1. Developers: They are responsible for designing, coding, and testing the software.

  1. Testers: They are responsible for testing the software and ensuring that it meets the requirements.

  1. Technical writers: They are responsible for documenting the software, creating user manuals, and writing help files.

  1. Sales and marketing: They are responsible for selling the software and promoting it to potential customers.

  1. Support staff: They are responsible for providing technical support to customers who are using the software.

* Each stakeholder has a unique perspective and set of requirements that must be taken into account during the software development process. Understanding the needs and expectations of each stakeholder is critical for the success of the project.

## Identifying stakeholders
* This is a crucial step in software engineering projects, as it helps to ensure that all relevant parties are involved in the process and their needs are considered. Here are some ways to go about identifying stakeholders:

  1. Stakeholder analysis: Perform a stakeholder analysis to identify all individuals and groups that are likely to be affected by the project. This can include internal stakeholders such as employees, managers, and executives, as well as external stakeholders such as customers, suppliers, regulators, and investors.

  1. Brainstorming sessions: Hold brainstorming sessions with team members and other stakeholders to identify who else might be affected by the project. This can help to uncover stakeholders that may have been overlooked during the initial analysis.

  1. Review project documentation: Review project documentation such as business requirements, use cases, and project plans to identify stakeholders who have a vested interest in the success of the project.

  1. Conduct surveys and interviews: Conduct surveys and interviews with stakeholders to gather information about their needs and expectations. This can help to identify stakeholders who may not have been identified during the initial analysis.

  1. Analyze feedback: Analyze feedback from stakeholders throughout the project to identify any new stakeholders or changes in stakeholder needs. This can help to ensure that all stakeholders are kept informed and involved throughout the project.

## Sources
* Stakeholders: People who have a stake in the software product, such as users, customers, domain experts, managers, developers, and testers.
* Existing documentation: Any documentation that describes the current system, including requirements, user manuals, design documents, and business processes.
* Observation: Direct observation of users or stakeholders performing their tasks, whether it's on-site or through video recording.
* Surveys and/or questionnaires: Feedback gathered through surveys and questionnaires can help identify requirements.
* Prototyping: Rapidly creating a prototype of a system can help elicit requirements by providing users and stakeholders with a visual representation of the software.
* Brainstorming and/or focus groups: Gathering a group of stakeholders together to brainstorm ideas can be an effective way to elicit requirements.
* Interviews: One-on-one or small group interviews can be a way to elicit detailed requirements from stakeholders.
* Scenarios and use cases: Describing scenarios or use cases can help elicit requirements by helping stakeholders think about how they will use the software in their day-to-day tasks.
* Workshops: Collaborative workshops can be a way to bring together stakeholders and team members to discuss and elicit requirements in a structured way.
* Competitor analysis: Analyzing competitors' products and features can help identify requirements that should be included in the software product.
