 **Weekly Coding Challenge : 02/21/22**
 
1. What is a master-detail relationship in Salesforce?

> A master-detail relationship in Salesforce defines a mandatory one-to-many relationship between a parent object and a child object.As an example, in a courier company, it is always that the delivery schedule is based on the delivery location. If a delivery location has been deleted, Salesforce will also delete schedules related to that location. This relationship can be established using the Master Detail function.
> Master-detail relationship has following features:
> * Parent record is required in order to save a child record.
> * Master-detail relationship field is always required on the page layout of the detail record.
> * If a parent record gets deleted, ALL of its child records get deleted as well.
> * The ownership and sharing rules of child records is controlled by the parent record. The owner field is not available on the detail record in master-detail relationship. So, queues, sharing rules and manual sharing is not possible for detail records as it requires the owner field.
> * Roll-up summary field is available..
> * A custom object can have up to two master-detail relationship fields, meaning it can have up to two parents in a master-detail relationship.
> * The "master" in a master-detail relationship can be a standard object or a custom object, while the "detail" can only be a custom object.
 
2. What are governor limits in Salesforce? Explain with examples.

>Governor Limits are usage caps enforced by Salesforce to ensure efficient processing. This prevents one org from monopolizing all of Salesforce's resources which would impact performance on other orgs.
> Examples:
> - Cannot execute more than 150 DML statements per transaction.
> - 100 SOQL Statement for synchronous and 200 SOQL statements for asynchronous processes.
> - A SOQL query can only return a maximum of 2000 records.
> - Executing apex code will time out after 10 seconds for synchronous code, or 60 seconds for asynchronous code.

3. What is a junction object in Salesforce?

> A junction object is a Salesforce object that contains many-to-many relationships between two related objects. It has two master-detail relationship fields.
> For example, CaseSolution is a junction object that stores many-to-many relations between the Case object and the Solution object. The relationship between the Case object and the Solution object is the junction relationship.
> Junctions objects has following features:
> * It has two master objects.
> * The first master-detail created on the junction object is known as the primary master
> * The second master-detail created on the junction object is known as the secondary master.
> * Whosoever is the owner of the primary master will be the owner of corresponding child records.
> * If we delete any one of the master records the corresponding child records will get deleted too.
