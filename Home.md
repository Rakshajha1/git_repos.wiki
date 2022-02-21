 **Weekly Coding Challenge : 02/21/22**
 
1. What is a master-detail relationship in Salesforce?

> A master-detail relationship in Salesforce defines a mandatory one-to-many relationship between a parent object and a child object. If a parent record gets deleted, ALL of its child records get deleted as well. A custom object can have up to two master-detail relationship fields, meaning it can have up to two parents in a master-detail relationship.
> The "master" in a master-detail relationship can be a standard object or a custom object, while the "detail" can only be a custom object.
 
2. What are governor limits in Salesforce? Explain with examples.

> In order for multiple orgs to access the same resources in the cloud, Salesforce enforces limits to restrict the amount of resources each org can use. This prevents one org from monopolizing all of Salesforce's resources which would impact performance on other orgs.
> Examples:
> - Cannot execute more than 150 DML statements per transaction.
> - A SOQL query can only return a maximum of 2000 records.
> - Executing apex code will time out after 10 seconds for synchronous code, or 60 seconds for asynchronous code.

3. What is a junction object in Salesforce?

> A junction object is a custom object that has two master-detail relationship fields. It is used to define a many-to-many relationship between two parent objects.
> Example: We have two custom objects called "Athlete__c" and "Team__c", representing athletes and sports teams respectively. We create a third custom object called "Contract__c" with two master-detail relationship fields referencing "Athlete__r" and "Team__r". "Contract__c" is a junction object because it defines the many-to-many relationship between "Athlete__c" and "Team__c". (An athlete can sign a contract with multiple teams, and a team consists of multiple athletes.