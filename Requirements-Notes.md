# General Requirement Statement Notes
* What is a Requirement?
  * "Anything that drives design choices."
     * Brian Lawrence
  * Requirements are a specification of what should be implemented. They are descriptions of how the system should behave, or of a system property or attribute. They may be a constraint on the development process of the system
  * A need or necessity 
## Product and Process Requirements
* Product Requirement
  * Definition
    * "Properties of a software system to be built"
  * The SRS document is where this type of requirement belong 
  * What the product should ...
    * Do
    * Look like
  * How the product should ...
    * Function
  * Who makes them?
    * Product managers
    * Engineers
    * Stakeholders
* Process Requirement
  * Definition
    * How a process should be executed
  * Outlines ...
    * Steps
    * Methods
    * Procedures
  * Who makes them?
    * Owners
    * Subject Matter Experts
## Functional and Nonfunctional Requirements
* Functional Requirement
  * Definition
    * A description of behavior that a system will exhibit under specific conditions
  * What the developers must implement to enable users to accomplish their tasks
  * Often written in the "shall" statement format
* Nonfunctional Requirement
  * Definition
    * A description of a property or characteristic that a system must exhibit or a constraint that it must respect.
  * Quality Attributes
    * They describe the product’s characteristics in various dimensions that are important either to users or to developers and maintainers, such as performance, safety, availability, and portability
## Requirements Construct
* Definition
  * "Well-formed stakeholder requirements, system requirements, and system element requirements shall be developed. This practice contributes to requirements validation with the stakeholders and helps ensure that the requirements accurately capture stakeholder needs."
  * Traits of a well-formed requirement
    * It shall be met or possessed by a system to solve a problem, achieve an objective, or address a
stakeholder concern
    * It is qualified by measurable conditions
    * It is bounded by constraints
    * It defines the performance of the system when used by a specific stakeholder or the corresponding capability of the system, but not the capability of the user, operator, or another stakeholder
    * It can be verified (e.g., the realization of the requirement in the system can be demonstrated)
  * Important stipulations regarding the usage of keywords
    * Requirements are mandatory binding provisions and use 'shall'
    * Non-requirements, such as descriptive text, use verbs such as ‘are’, ‘is’, and ‘was’. It is best to avoid using the term ‘must’, due to potential misinterpretation as a requirement
    * Statements of fact, futurity, or a declaration of purpose are non-mandatory, non-binding provisions and use 'will'. 'Will' can also be used to establish context or limitations of use
    * Preferences or goals are desired, non-mandatory, non-binding provisions, and use 'should'. They are not requirements
    * Suggestions or allowances are non-mandatory, non-binding provisions and use 'may'
    * Use positive statements and avoid negative requirements such as 'shall not'
    * Use active voice: avoid using passive voice, such as 'it is required that'
    * Avoid using terms such as 'shall be able to'
  * General Format
    * [Condition][Subject][Action][Object][Constrait of Action]
    * [Subject][Action][Constraint of Action]
  * Constraints that give rise to requirements
    * Interfaces to already existing systems (e.g., format, protocol or content) where the interface cannot
be changed;
    * physical size limitations (e.g., a controller shall fit within a limited space in an airplane wing);
    * laws of a particular country;
    * available duration or budget;
    * pre-existing technology platform;
    * maintenance constraints; or
    * user or operator capabilities and limitations
## Characteristics of individual requirements
* Each [...] shall possess the following characteristics
  * Stakeholder
  * System
  * System Element 
* Characteristics
  * **Necessary**. The requirement defines an essential capability, characteristic, constraint, and/or quality
factor. If it is not included in the set of requirements, a deficiency in capability or characteristic will
exist, which cannot be fulfilled by implementing other requirements. The requirement is currently
applicable and has not been made obsolete by the passage of time. Requirements with planned
expiration dates or applicability dates are clearly identified.
  * **Appropriate**. The specific intent and amount of detail of the requirement are appropriate to the level
of the entity to which it refers (level of abstraction appropriate to the level of entity). This includes
avoiding unnecessary constraints on the architecture or design while allowing implementation
independence to the extent possible.
Unambiguous. The requirement is stated in such a way that it can be interpreted in only one way.
The requirement is stated simply and is easy to understand.
  * **Complete**. The requirement sufficiently describes the necessary capability, characteristic, constraint, or quality factor to meet the entity's need without needing other information to understand the
requirement.
  * **Singular**. The requirement states a single capability, characteristic, constraint, or quality factor.
Feasible. The requirement can be realized within system constraints (e.g., cost, schedule, technical)
with acceptable risk.
  * **Verifiable**. The requirement is structured and worded such that its realization can be proven
(verified) to the customer’s satisfaction at the level the requirements exist. Verifiability is enhanced
when the requirement is measurable.
  * **Correct**. The requirement is an accurate representation of the entity's need from which it was
transformed.
  * **Conforming**. The individual items conform to an approved standard template and style for writing requirements, when applicable.
## Requirements language criteria
* "Need to state what is needed, **NOT** how"
* Avoid the following ambiguous terms ...
  * superlatives (such as 'best', 'most');
  * subjective language (such as 'user-friendly', 'easy to use, 'cost-effective);
  * vague pronouns (such as 'it', 'this', and 'that');
  * ambiguous terms such as adverbs and adjectives (such as 'almost always, 'significant', 'minimal') and ambiguous logical statements (such as ‘or’, ‘and/or);
  * open-ended, non-verifiable terms (such as 'provide support', 'but not limited to, 'as a minimum);
  * comparative phrases (such as 'better than, 'higher quality);
  * loopholes (such as 'if possible, 'as appropriate, 'as applicable);
  * terms that imply totality (such as ‘all’, ‘always’, ‘never’, and ‘every’);
  * incomplete references (not specifying the reference with its date and version number; not specifying just the applicable parts of the reference to restricting verification work).
## Requirements attributes
* General
  * Include descriptive attributes designed to assist in identifying relevant requirements and to help in understanding and managing the requirements. The attribute information should be associated with the requirements in the selected requirements repository
* Important Examples of requirements attributes include ...
  * **Identification**. Each requirement should be uniquely identified (i.e., number, name tag, mnemonic).
Identification can reflect linkages and relationships if needed, or they can be separate from
identification. Unique identifiers aid in requirements tracing. Once assigned, the identification is
unique - it is never changed (even if the identified requirement changes) nor is it reused (even if the
identified requirement is deleted).
Version Number (an indication of the version of the requirement). This is to make sure that the
correct version of the requirement is being implemented as well as to provide an indication of the
volatility of the requirement. A requirement that has a lot of change could indicate a problem or risk
to the project.
  * **Owner**. The person or element of the organization that maintains the requirement, who has the
right to say something about this requirement approves changes to the requirement, and reports
the status of the requirement.
  * **Stakeholder Priority**. The priority of each requirement should be identified. This may be established
through a consensus process among potential stakeholders. As appropriate, a scale such as 1-5 or
a simple scheme such as High, Medium, or Low, could be used to identify the priority of each
requirement. The priority is not intended to imply that some requirements are not necessary, but
it may indicate what requirements are candidates for the trade space when decisions regarding
alternatives are necessary. Prioritization needs to consider the stakeholders who need the
requirements. This facilitates trading off requirements and balancing the impact of changes among
stakeholders.
  * **Risk**. A risk value is assigned to each requirement based on risk factors. Requirements that are at risk
include requirements that fail to have the set of characteristics that well-formed requirements should
have. Failing to have these characteristics can result in the requirement not being implemented
(fails system verification) and entity needs not being realized (fails system validation). Risk can also
address feasibility/attainability in terms of technology, schedule, cost, politics, etc. If the technology
needed to meet the requirement is new with a low maturity the risk is higher than if using a mature
technology used in other similar projects. The risk may also be inherited from a parent's requirement.
  * **Rationale**. The rationale for establishing each requirement should be captured. The rationale
provides the reason that the requirement is needed and points to any supporting analysis, trade
the study, modeling, simulation, or other substantive objective evidence.
  * **Difficulty**. The assumed difficulty for each requirement should be noted (e.g., Easy/Nominal/
Difficult). This provides additional context in terms of requirements breadth and affordability. It
also helps with cost modeling.
  * **Type**. Requirements vary in intent and in the kinds of properties they represent. Use of a type
attribute aids in identifying relevant requirements and categorizing requirements into groups for
analysis and allocation.
* Important Examples of requirements type attributes include ...
  * **Functional/Performance**. Functional requirements describe the system or system element functions
or tasks to be performed by the system. Performance is an attribute of the function. A performance
requirement alone is an incomplete requirement. Performance is normally expressed quantitatively.
  * **Interface**. Interface requirements are the definition of how the system is required to interact
with external systems (external interface), or how system elements within the system, including
human elements, interact with each other (internal interface). External interface requirements
state characteristics required of the system, software, or service at a point or region of connection
of the system, software, or service to the world outside of the item. They include, as applicable,
characteristics such as location, geometry, and what the interface is to be able to pass in each
direction.
  * **Process Requirements**. These are stakeholder, usually acquirer or user, requirements imposed
through the contract or statement of work. Process requirements include compliance with national, state, or local laws, including environmental laws, administrative requirements, acquirer/supplier
relationship requirements, and specific work directives. Process requirements may also be imposed
on a program by corporate policy or practice. System or system element implementation process
requirements, such as mandating a particular design method, are usually captured in project
agreement documentation such as contracts, statements of work, and quality plans.
  * **Quality (Non-Functional) Requirements**. Include a number of the 'ilities' in requirements to
include, for example, transportability, survivability, flexibility, portability, reusability, reliability,
maintainability, and security. The kinds of quality requirements (e.g., "ilities") should be identified
prior to initiating the requirements activities. This should be tailored to the system(s) being
developed. As appropriate, measures for the quality requirements should be included as well.
  * **Usability/Quality-in-Use Requirements** (for user performance and satisfaction). Provide the basis for
the design and evaluation of systems to meet user needs. Usability/Quality-in-Use requirements
are developed in conjunction with and form part of, the overall requirements specification of a system.
  * **Human Factors Requirements**. State-required characteristics for the outcomes of interaction
with human users (and other stakeholders affected by use) in terms of safety, performance,
effectiveness, efficiency, reliability, maintainability, health, well-being, and satisfaction. These
include characteristics such as measures of usability, including effectiveness, efficiency, and
satisfaction; human reliability; freedom from adverse health effects.
# Sample Requirement Statement
* Requirement - [Condition][Subject][Action][Object][Constraint of Action]
  * Intent.selectStep.1.V01 [Priority: High] When speech that triggers the "Select Step" intent is received, the system shall respond to the user with the requested step text and image within 3 seconds.
## Characteristics of this individual requirement
* Necessary
  * This requirement states the capability of the system by stating it must respond within 3 seconds.
* Appropriate
  * This requirement allows much flexibility in design so long as the performance and accuracy of responses are not hindered. 
* Unambiguous
  * This requirement does not use language that can be interpreted in more than one way. 
* Complete
  * This requirement states the need, what is expected, and how it should be performed.
* Singular
  * This requirement has a single goal that the system needs to accomplish.
* Feasible
  * This requirement is possible to attain with the current system constraints.
* Verifiable
  * This requirement is testable to verify that it passes the stated requirement.
* Correct
  * This requirement is accurate in what is needed to be presented by the system.
* Conforming
  * This requirement follows the standard for writing requirements for agile methodologies.
## Requirements language criteria
* Requirements should state 'what' is needed, not 'how'
  * The requirement states what the system will do when the "Select Step" intent is received. Not how the system determines the step, intent, or how the response is generated.
* Vague and general terms shall be avoided
  * The aforementioned vague and general terms are avoided in the requirement.
## Requirements attributes
* Identification
  * The requirement was given the identification of Intent.selectStep.1.V01. This states that it is a requirement about the intents of the system, select step, it is the first one, 1, and it is version one, V01.
* Stakeholder Priority
  * The requirement has a priority of high due to it being determined that if it takes longer than three seconds it would become a large confounding variable in the research.
* Type
  * The requirement is a product requirement since it is showing 'what the system does', not 'how the system does' an action. This requirement would be nonfunctional since we are describing how well the system should perform a non-specific action.
* Version Number
  * This requirement has the version denoted on the end, V01. This indicates the version is 1.
* Owner
  * This requirement has a single stakeholder who has a final say in what is a requirement of the system, however, changes and revisions can be made at the discretion of the engineer.