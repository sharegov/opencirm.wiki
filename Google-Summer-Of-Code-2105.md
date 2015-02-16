## Note To Students

OpenCiRM is a working system supporting the Miami-Dade County 311 call center (link to something explaining what 311 centers do). It is unique in that it was created by a local government on a very small budget, yet it blends very practical, down-to-earth needs with an innovative research oriented components.   

The types of projects that would be valuable to the project can be classified cover the following interests that you might have:

1. Semantic web
1. Logic programming  
1. Process workflows
1. Formal modeling
1. UI design&development
1. Web programming (REST+JavaScript)

## OWL Workflow Engine

**Background**: A workflow is a step by step process to accomplish a complex task. In practice, it involves combining manual tasks with tasks accomplished by software services, some decision making, checking that certain constraints are satisfied etc. Normally a workflow is created using a BPM (Business Process Management) enterprise tool, or it's hand coded ad hoc as part of your application. Nearly all practical business applications can be expressed in terms of workflows. Another way to look at a workflow is as the solution to the problem of reaching a specific goal state. The specific solution would depend on the state of the world somehow and it has to be computed based on that state. But the computation can be expressed using logical rules that are often more compact, clearly state and easier to modify.Given a set of logical rules with a stated end goal, the problem is to dynamically create a workflow that can be enacted just like a conventional BPM workflow.

**Expected results**: Working prototype of a workflow generator that translates a set of SWRL rules (http://en.wikipedia.org/wiki/Semantic_Web_Rule_Language) into a workflow representation and enacts that workflow. The prototype should be usable for simple administrative tasks.

## Modeling case types the right way 

**Background**: Local government services are things like picking up dead animals from the street, filling potholes and picking up bulky trash. These are currently modeled in the system to match legacy data from a previous system, rather than re-thinking the problem from the ground up. Many entities have lots of commonality which is not properly expressed in the OWL model. The domain ontology, expressing CiRM is in fact quite broad in scope because it naturally covers various aspects of citizens' lives and it needs to be redone better so as to make semantically richer.

**Expected results**: The more common service types from different areas remodeled using proper upper ontology concepts, including integrity constraints for checking logical consistency of operational data. 

## OWL-RDMS, Versioning of "Mapped" business objects and support richer JSON pattern-based queries

**Background**: The system has a ORM component that maps between OWL models and a relational database (Oracle and Postgres are supported). One can manually create a mapping between OWL entities and RDBMS tables which leads to a rigid schema, but results in DB efficiencies. If an OWL entity is not explicitly mapped to relational tables, it is stored in a generic way (a vertical schema). The vertical schema supports versioning so that every time an entity is changed, the old version is preserved. The horizontal schema on the other hand doesn't support that yet. Part of this project is about adding support for versioning to the horizontal schema.

The other part is about enhancing the query engine. The system supports JSON-based queries, sort of like the MongoDB or MQL (now Google Knowledge Graph), but they are very limited in terms of operator support etc. The task will be to extend support for more complex queries as time permits.

**Expected results**: Complete the OWL-RDMS engine to support full versioning of relationalized/mapped business objects with a junit test suite. Possibly improve the query engine by adding support for additional operators.

## Lightweight Mobile Interface


* Administrative Component
* OWL Reasoning Optimization
* Move to Web Components
* ServiceBot integration
* Make it cloud-based
* Time server improvements? 