# General Requirement Statement Notes

## Product and Process Requirements
A product requirement is a constraint or need on the **software (product)** itself. 

A process requirement is constraint on the **project or development** of software

Notes from:_(SWEBOK 1.2)_
## Functional and Nonfunctional Requirements
A functional requirement describes what the system's features or what is the system capable to do for the user.

A non-functional requirement is a constraint on the quantitative quality of a feature of a system or the system as a whole.

Notes from:_(SWEBOK 1.3)_
## Requirements Construct
* A practice that helps with requirement validation with stakeholders and that requirements are accurate to what the stakeholders need.

* **"A requirement is a statement that expresses a need and its associated constraints and conditions"** (cant think of a better way of saying this). Making agreements for keywords, terms, and overall vocabulary in which it consistantly signals a requirement. These can be "Requirements are mandatory binding provisions and use 'shall'". 

* A well-formed requirement must meet certain criteria, including being measurable, bounded by constraints, and verifiable. Additionally, addressing a stakeholder concern and system performance by a specific stakeholder or capability of the system. The different types of requirements are  stakeholder requirements, system requirements, and system element requirements. Requirement attributes are conditions, assumptions, and constraints. 

* **"A requirement is a statement that expresses a need and its associated constraints and conditions"** (cant think of a better way of saying this). Making agreements for keywords, terms, and overall vocabulary in which it consistantly signals a requirement. These can be "Requirements are mandatory binding provisions and use 'shall'". 

* **"Conditions are measurable qualitative or quantitative attributes**" that **"further qualify a requirement and provide attributes that permit a requirement to be formulated and stated in a manner that can be validated and verified"**.

* **"Constraints restrict the design solution or implementation of the systems engineering process"** and **"may apply across all requirements, be specified in a relationship to a specific requirement or set of requirements, or be identified as stand-alone requirements"**.

* Use cases, condition-action tables, user stories from agile and other agile formulations and methods, and scenario forms are different ways of capturing req.

Notes from: _29148-2018 5.2.4_
## Characteristics of individual requirements

Each stakeholder, system, and system element requirement must have the following characteristics:

* Necessary: "The requirement defines an **essential** capability, characteristic, constraint, and/or quality factor." It "is **currently applicable** and not obsolete", and "requirements with **planned** expiration dates or applicability dates are **clearly identified**".

* Appropriate: "The specific intent and level of detail of the requirement are **appropriate** to the level of the **entity to which it refers**", "avoiding unnecessary constraints on architecture or design and allowing implementation independence as much as possible". "Detailed information is documented and communicated in other forms of documentation such as the requirements attributes, and design solutions should not be included in the requirements to avoid potential oversight or elimination of potential solutions".

* Unambiguous: The requirement is stated in such a way that it can only be **interpreted in one way**, is **stated simply**, and is **easy to understand**.

* Complete: The requirement **sufficiently describes** the necessary capability, characteristic, constraint, or quality factor **without needing additional information to understand it**.

* Singular: "The requirement states a **single** capability, characteristic, constraint, or quality factor," although **it can have multiple conditions** under which it is to be met.

* Feasible: "The requirement can be realized within system constraints" such as cost, schedule, and technical with acceptable risk.

* Verifiable: "The requirement is **structured and worded** so that its **realization can be proven and verified to the customer's satisfaction** at the level where the requirement exists", and "**verifiability is enhanced when the requirement is measurable**".

* Correct: "The requirement is an **accurate representation** of the entity need from which it was transformed".

* Conforming: "The individual items **conform to an approved standard template and style** for writing requirements when applicable".

Notes from: _29148-2018 5.2.5_
## Requirements language criteria

it is important to follow certain considerations to produce "well-formed requirements that embody the [desired] characteristics".

"Requirements should focus on 'what' is needed and not 'how' it should be done." Design decisions should be avoided in the requirements phase, but can be recognized and defined at higher levels of the system as requirements are allocated and decomposed through the system.

Vague and general terms should be avoided in requirements, as they can be difficult or impossible to verify and may have multiple interpretations. These terms include:

* superlatives (e.g. 'best', 'most')

* subjective language (e.g. 'user-friendly', 'easy to use', 'cost-effective')

* vague pronouns (e.g. 'it', 'this', 'that')

* ambiguous terms (e.g. 'almost always', 'significant', 'minimal') and logical statements (e.g. 'or', 'and/or'), keep in mind that when you see 'or, 'and', 'and/or', it could mean that there are multiple req. or perhaps conditions.

* open-ended, non-verifiable terms (e.g. 'provide support', 'but not limited to', 'as a minimum')

* comparative phrases (e.g. 'better than', 'higher quality')

* loopholes (e.g. 'if possible', 'as appropriate', 'as applicable')

* terms that imply totality (e.g. 'all', 'always', 'never', 'every'), keep note that it is hard to verify such requirements

* incomplete references( e.g reference doesn't have data or ver. #, or not specifying the applicable parts of the reference to restrict verification)

"All assumptions made regarding a requirement should be documented and validated in one of the requirement's attributes or in an accompanying document." 

Definitions should be included as declarative statements and not as requirements.

Notes from: _29148-2018 5.2.7_
## Requirements attributes
To assist in requirements analysis, requirements should have attributes associated with them in the selected requirements repository.

requirements attributes include:

* Identification: "Each requirement should be **uniquely identified**" with a number, name tag, or mnemonic. Unique identifiers aid in requirements tracing.

* Version Number: "This is to make sure that the **correct version of the requirement is being implemented**, as well as to provide an **indication of the volatility** of the requirement".

* Owner: "The person or element of the organization that maintains the requirement, who has the **right to say something about this requirement**, approves changes to the requirement, and **reports the status of the requirement**".

* Stakeholder Priority: "The priority of each requirement should be identified". "This may be established through a consensus process among potential stakeholders". "**Prioritization needs to consider the stakeholders** who need the requirements".

* Risk: "A **risk value assigned to each requirement based on risk factors**". "Risk can also **address feasibility/attainability** in terms of technology, schedule, cost, politics, etc."

* Rationale: "The reason that the **requirement is needed and points** to any supporting analysis, trade study, modeling, simulation, or other substantive **objective evidence**".

* Difficulty: The **assumed difficulty** for each requirement should be noted (e.g., Easy/Nominal/Difficult). This provides additional context in terms of requirements breadth and affordability.

* Type: The use of a **type attribute aids in identifying relevant requirements** and categorizing requirements into groups for analysis and allocation.

requirements type attribute:

* Functional/Performance requirements: these describe the "**functions or tasks to be performed by the system**". Performance is an **attribute of a function**, and there can be **more than one performance requirement associated with a single function**, functional requirement or task; and are **normally expressed quantitatively**.

* Interface requirements: these define how the system is required to interact with external systems or how system elements within the system, including human elements, interact with each other. External interface requirements state characteristics required of the system at a point or region of connection to the world outside of the item.

* Process requirements: these are stakeholder requirements imposed through the contract or statement of work, such as compliance with national, state or local laws, administrative requirements, and acquirer/supplier relationship requirements. System or system element implementation process requirements are usually captured in project agreement documentation.

* Quality (Non-Functional) requirements: these include characteristics such as transportability, survivability, flexibility, portability, reusability, reliability, maintainability, and security. **Measures for the quality requirements** should be included as well.

* Usability/Quality-in-Use requirements: these **provide the basis for the design and evaluation** of systems to meet user needs and are developed in conjunction with the overall requirements specification of a system.

* Human Factors requirements: these state required characteristics for the outcomes of **interaction with human users** (and other stakeholders affected by use) in terms of safety, performance, effectiveness, efficiency, reliability, maintainability, health, well-being, and satisfaction. Additional guidance on human factors requirements can be found in 6.3.3.4.

The 'ilities' in quality requirements should be identified prior to initiating the requirements activities and should be tailored to the system(s) being developed.

Notes from: _29148-2018 5.2.8_
# Sample Requirement Statement
Project: VR CSGO SURFING(reinventing the surfboard):

* Feature/Idea: Controller/Arm/Wrist-Guided jetpacks for the user to fly around in 3-dimensions

* Feature/Idea: Controller-Lazer-Guided grappling hooks for users to tether, pull themselves toward, or hang.

* Feature/Idea: Frictionless board or skates to simulate the frictionless ramps from CSGO surfing.

> * Constraint: the user cannot get motion sickness(this can be done with more open environments)

> * Quality constraint: the jetpacks should respond to the movements of the controller within at most 1 ms.

> * Quality constraint the grappling hook must land at the exact spot the laser is pointing 1 ms after it is activated. 

> * Constraint/need: the jetpacks and grappling hooks must be able used together at the same time.

**The Sample Functional Requirement:**

* ****The Controller-Guided Jetpacks (CGJ) shall be permitted to activate when the Controller/Lazer-Guided Grappling Hooks (CLGGH) are in use and vice-versa.****

## Characteristics of this individual requirement

Necessary: This is a very necessary req. because it pertains to the main mechanics of the game and clearly states a feature of both mechanics. Without it, the devs won't know that the two mechanics are allowed to be used at the same time. The combination of these machines allows the user to do more than having them isolated.

Appropriate: The intent and detail are relevant for the product because it specifies a sub-feature that both functions must have. There is only one clear constraint that was needed for the req. which perfectly paints the articulation of the req.

Unambiguous: it is stated with clear and definite language and follows a syntax template for functional req.

Complete: The req. has described what mechanics are affected by the req., what action must be allowed, and what the constraint allows or paints the condition.

Singular: Although at the end of the statement it mentions vice-versa, it is meant to give the idea that both mechanics can be used at the same time in either way. It would be fruitless to make a separate req. that basically states the same thing. 

Feasible: it is definitely feasible because it is only permissions of when the mechanics can be activated.

Verifiable: it can definitely be verified by using both mechanics at once and can have multiple test cases as well.

Correct: The req. accurately states what the mechanics are and what is needed to be permitted.

Conforming: The req. uses the word 'shall', it follows a functional req. syntax template, and gives abbreviations to the given functionality terms.

## Requirements language criteria
The req. does not have any ambiguous terms or languages. It does not give any totality or loopholes because it even specifies vice-versa. The req. is specific and close-ended, there is no way to misconstrue the req and the idea of it.

## Requirements attributes
### Identification:
Movement Mechanics Requirements: 4-1 (Mechanics Multi-Tasking(MMT)) 
### Stakeholder Priority:
Priority: 2
### Type:
This is a functional requirement because it is not specifying quantitative or qualitative specifications and it is not measuring the functions either. It is simply stating that both functions can interact with each other which becomes a new function entirely which could be Multitasking.