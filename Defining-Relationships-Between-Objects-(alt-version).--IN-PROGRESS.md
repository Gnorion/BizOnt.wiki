# Defining Relationships Between Objects (alt version). 
ONTOLOGY IDEAS AND ALTERNATIVE NOTATIONS
How would N..N be handled in json?
How does json handle relationships/associations between objects? Do we just repeat the object where ever its referenced? Or is there some equivalent of the foreign/primary key approach. If repeated how do we maintain integrity -which is the master copy?
## The Problem
Suppose you have a collection of PERSONS

Every person will have parents and grandparents. They may also have children, brothers, sisters, aunts, uncles, cousins etc.

How should we represent this in a data model?

## Some Examples

```js
define model PERSON
    NAME
    father (PERSON)
    mother (PERSON)
    children (PERSON)*
    etc etc for all the various relationships

```
The property "children" is just a list/collection/set/array of PERSONS either physically embedded as in a json structure or logically embedded by means of primary and foreign keys

## Defining Associations (Relationships) More Formally
Claims have audittrails
```js
define model CLAIM                              // Define an object called CLAIM
    ID, CLAIM_NO, AMOUNT, DATE                  // The properties of a Claim
define model AUDITTRAIL                         // Define an objects called AUDITTRAIL
    ID, SUB_NO, CLAIM_NO, DETAILS, DATE         // The properties of an AuditTrail
define association				// An association between Claim and AUDITTRAIL
	source-to-target role audittrails    	// An audit trail has a parent claim
	target-to-source role claim		// claims have a collection of audit trails
	source 	 CLAIM				// parent class
	target	 AUDITRAIL			// child class
	cardinality 1..N			// 1..N, N..1, N..N, N..1
	navigability bidirectional		// source->target, target->source, bidirectional
	join AUDITTRAIL.CLAIM_NO=CLAIM.CLAIM_NO // Primary/foreign key
                                                // It might be in a database for example
```
	
We could do it more concisely like this						
```js
define association CLAIM (theclaim) <1..N> AUDITRAIL (thetrails) join "AUDITTRAIL.CLAIM_NO=CLAIM.CLAIM_NO"
```
theclaim is the role name that lets AUDITRAIL navigate to its parent CLAIM
theTrails is the role name that lets CLAIM navigate to its collection of AUDITRAILs

QUESTION: Should we define the association as a separate object or should it be part of the object it applies to.
* If separate then we put all the info in one place
* If as part of the object then we have the information in two places (if bidirectional)
* For bidirectional, defining in one object should automatically add it to the other object
```js
define association CLAIM <1..N> AUDITRAIL (thetrails) join "AUDITTRAIL.CLAIM_NO=CLAIM.CLAIM_NO" // claim to auditrails only

define association 
	role SUBSCRIBER hasClaims CLAIM*			// a subscriber can have many claims (0..N)
	role CLAIM isOwnedBy SUBSCRIBER				// a claim is owned by one subsciber
	join CLAIM.SUB_NO = CLAIM.CLAIM_NO			// when data is relational

define association
	role 1 PERSON hasChildren 0..N PERSON			// a person can have many children
	role 1 PERSON hasParent   1..2 PERSON   		// a person can have many parents (at most 2)
	
define association 									
	role WORKSPACE 		projects 	PROJECT*  	join 	WORKSPACE.ID = PROJECT.WORKSPACEID	
	role PROJECT   		decisions 	DECISION*	join	PROJECT.ID = DECISION.PROJECTID
	role RULESET	 	rules      	RULE*		join	RULESET.ID = RULE.RULSETID		
	role RULE          	conditions 	CONDITION*	join	RULE.ID = CONDITION.RULEID			
	role RULE          	actions    	ACTION*		join	RULE.ID = ACTION.RULEID
	role CONDITION		parts		PART*		join	CONDITION.ID = PART.CONDITIONID
// inverse roles if needed
	role PROJECT 		isPartOf       WORKSPACE	
	role DECISION           isPartOf       PROJECT 		// a rule must be part of one ruleset
	role RULESET            isPartOf       DECISION

	
	role RULE          	conditions     CONDITION*	join	RULE.ID = CONDITION.RULEID			
	role RULE          	actions        ACTION*		join	RULE.ID = ACTION.RULEID
	role PROJECT 		isPartOf       atMostOne WORKSPACE	
	role DECISION           isPartOf       atMostOne PROJECT 
	
	
define association  //students and teachers have a N..N association
	role TEACHER teaches> STUDENT*,
	role STUDENT is_taught_by> TEACHER*
	
define association
	role PERSON isSiblingOf PERSON transitive , reflexive
// so if Tom isSiblingOf John and John isSiblingOf Mary then we can infer John isSiblingOf Mary	
	if Tom.siblingOf(John) and John.siblingOf(Mary) then assert(John.siblingOf(Mary))
	
define association
	role PERSON isBrotherOf PERSON not transitive
	
	every SUBSCRIBER hasa CLAIM

```