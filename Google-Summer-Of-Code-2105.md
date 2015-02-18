## Note To Students

CiRM stands for _Citizen Relationship Management_. It is a bit like a CRM system, except it's not about sales or product support, but about a government offering services to its citizens. OpenCiRM is a working software system supporting the Miami-Dade County 311 call center (see http://en.wikipedia.org/wiki/3-1-1). It is unique in that it was created by a local government on a very small budget, yet it blends very practical, down-to-earth needs with an innovative research oriented components. The best document describing the system is the research paper published at the Models 2013 conference:

https://github.com/sharegov/opencirm/raw/dev/docs/publications/cirmmde.pdf

You will enjoy contributing to this project if you like:

1. E-Government
1. Promote the open source model in government
1. Formal modeling and model-driven software
1. Logic programming   
1. Process workflows
1. Web programming (Java REST services + JavaScript)

Familiarity with the Ontology Web Language (http://en.wikipedia.org/wiki/Web_Ontology_Language) is a nice background to have, but not essential. Knowing how to code in Java and/or JavaScript however is a must.

## OWL Workflow Engine

**Background**: A workflow is a step by step process to accomplish a complex task. In practice, it involves combining manual tasks with tasks accomplished by software services, some decision making, checking that certain constraints are satisfied etc. Normally a workflow is created using a BPM (Business Process Management) enterprise tool, or it's hand coded ad hoc as part of your application. Nearly all practical business applications can be expressed in terms of workflows. Another way to look at a workflow is as the solution to the problem of reaching a specific goal state. The specific solution would depend on the state of the world somehow and it has to be computed based on that state. But the computation can be expressed using logical rules that are often more compact, clearly stated and easier to modify.Given a set of logical rules with a stated end goal, the problem is to dynamically create a workflow that can be enacted just like a conventional BPM workflow.

**Expected results**: Working prototype of a workflow generator that translates a set of SWRL rules (http://en.wikipedia.org/wiki/Semantic_Web_Rule_Language) into a workflow representation and enacts that workflow. The prototype should be usable for simple administrative tasks.

## Modeling case types the right way 

**Background**: Local government services are things like picking up dead animals from the street, filling potholes and picking up bulky trash. These are currently modeled in the system to match legacy data from a previous system, rather than re-thinking the problem from the ground up. Many entities have lots of commonality which is not properly expressed in the OWL model. The domain ontology, expressing CiRM is in fact quite broad in scope because it naturally covers various aspects of citizens' lives and it needs to be redone better so as to make semantically richer.

**Expected results**: The more common service types from different areas remodeled using proper upper ontology concepts, including integrity constraints for checking logical consistency of operational data. 

## OWL-RDMS, Versioning of "Mapped" business objects and support richer JSON pattern-based queries

**Background**: The system has a ORM component that maps between OWL models and a relational database (Oracle and Postgres are supported). One can manually create a mapping between OWL entities and RDBMS tables which leads to a rigid schema, but results in DB efficiencies. If an OWL entity is not explicitly mapped to relational tables, it is stored in a generic way (a vertical schema). The vertical schema supports versioning so that every time an entity is changed, the old version is preserved. The horizontal schema on the other hand doesn't support that yet. Part of this project is about adding support for versioning to the horizontal schema.

The other part is about enhancing the query engine. The system supports JSON-based queries, sort of like the MongoDB or MQL (now Google Knowledge Graph), but they are very limited in terms of operator support etc. The task will be to extend support for more complex queries as time permits.

**Expected results**: Complete the OWL-RDMS engine to support full versioning of relationalized/mapped business objects with a junit test suite. Possibly improve the query engine by adding support for additional operators.

## Lightweight Mobile Interface

**Background**: Currently the system is a comprehensive call center support system unsuitable for use by untrained people. Therefore it cannot be exposed in its current form as a self-service app for people to use instead of calling 311. Making a version that is user friendly, works on mobile devices is an important piece in this project's roadmap. There are example of such applications that you may have heard of and that allow people to, for example, take a picture of a pothole on the street and send it to a local government. However, those applications are very rudimentary, usually just sending an email to a dedicated address with the information collected by the user and then a clerk has to re-enter into whatever back-end systems. We would like something fully integrated, live with back-end system so that the user receives immediate feedback as to if a service is available at a particular location, what information they need to provide for an expedient delivery etc.


**Expected results**: A working app integrated with the OpenCiRM backend as simply another channel to requesting governmental services. The application should be integrated with existing backend workflows, but with limited permissions and capabilities targeting regular constituents.

## OWL Reasoning Optimization

**Background**: One of the key components in the systems is the OWL reasoner. Unlike first-order logic, description logic (which is what OWL is based on) is a decidable formalism so every query is guaranteed to terminate. However the current implementations, even using the best algorithms available, performs rather poorly when ontologies get in the order of hundreds of thousands of axioms, like OpenCiRM's ontology. OpenCiRM does a combination of things to alleviate the performance issues, including caching and some ad hoc queries. But ultimately what we need is a more general reasoner that sacrifices completeness and may not be capable of dealing with corner cases of the formalism, yet works more efficiently for more simple queries. Any ideas about improving OWL reasoning performance would be welcome! 

**Expected results**: faster reasoning capabilities while maintaining the same volume and complexity of axioms. This is an open problem, so any improvement would be great. 

## Move to Web Components

**Background**: The OpenCiRM UI is HTML5 based and it makes use fairly standard JS libraries like jQuery and its plugins, knockoutjs. However, the latest iteration of web technological progress introduces Web Components which solve some of the typical issues that lead to complexity in writing applications for a browser. It's a direction we want to move in and a prototype of the user interface using these newer technologies will be a welcome refresh of the UI.  

**Expected results**: A set of CiRM UI components to improve maintainability of the codebase and that can be combined to build contextualized versions of the user-interface.

## ServiceBot Integration

**Background**: ServiceBot is expert-system style project that is used as an economic development online assistance tool. It allows somebody to go online, answer a few questions about the business they want to open and get back a comprehensive list of the steps they need to undertake to obtain the right licenses before they can open the business. The way it works is by pre-defining _dialog scenarios_ or _scripts_ that the bot can follow to interact with a user. This is very similar to what a call taker in a call center does: they ask the caller a sequence of questions, collect information and make decisions based on the answer. So having this type of technology available to OpenCiRM would make it possible for call takers to handle more complex cases, thus preventing delays, errors and the like.

**Expected results**: Integrate the ServiceBot (https://github.com/sharegov/servicebot) backend with OpenCiRM and make it possible to define service cases as bot scenarios so a call taker has a direct script to follow already available. 