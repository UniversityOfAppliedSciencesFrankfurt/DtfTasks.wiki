# 1.	Overview 
The Durable Task Framework is an open source project originally started by Microsoft. It enables you to write orchestrations in pure C# using the .Net framework. By using of this framework, you can implement many kinds of integration projects without of need to use any Enterprise Service Bus product.
Here are the key features of the durable task framework: 
•	Definition of code orchestrations in simple C# code
•	Automatic persistence and check-pointing of program state
•	Versioning of orchestrations and activities
•	Async timers, orchestration composition, user aided checkpointing
The framework itself is very light weight and only requires an Azure Service Bus namespace and optionally an Azure Storage account. Running instances of the orchestration and worker nodes are completely hosted by the user. The framework uses a scheduler on top of Azure Service Bus (hosted in Cloud or OnPrem) and it is completely transparent to developer. Developers are not ever required to have any Service Bus know-how. 

# 1.1	Scope of the project
Now a days we have connected clients and continuous services that are powering rich and connected experiences for users. Uses of different social platforms with the implementation of the durable task framework. In this project focused on Drop box there are several social platform here just login the drop box via token then upload file. In the Durable Task Framework Integrated project, after getting the access token using that token login the social platform and upload files to the drop box.
# 2.	Service bus Durable Task Framework
The Service Bus Durable Task Framework allows users to write C# code and encapsulate it within ‘durable’ .Net Tasks. These durable tasks can then be composed with other durable tasks to build complex task orchestrations.
## 2.1	Core Concepts
There are a few fundamental concepts in the framework.
## 2.1.1	Task Hub
The Task Hub is a logical container for Service Bus entities within a namespace. These entities are used by the Task Hub Worker to pass messages reliably between the code orchestrations and the activities that they are orchestrating.  

## 2.1.2	Task Activities
Task Activities are pieces of code that perform specific steps of the orchestration. A Task Activity can be ‘scheduled’ from within some Task Orchestration code. This scheduling yields a plain vanilla .Net Task which can be (asynchronously) awaited on and composed with other similar Tasks to build complex orchestrations.
## 2.1.3	Task Orchestrations
Task Orchestrations schedule Task Activities and build code orchestrations around the Tasks that represent the activities. 
## 2.1.4	Task Hub Worker 
The worker is the host for Task Orchestrations and Activities. It also contains APIs to perform CRUD operations on the Task Hub itself.
## 2.1.5	Task Hub Client
The Task Hub Client provides:
•	APIs for creating and managing Task Orchestration instances
•	APIs for querying the state of Task Orchestration instances from an Azure Table
Both the Task Hub Worker and Task Hub Client are configured with connection strings connection strings for Service Bus and optionally with connection strings for a storage account. 
Service Bus is used for storing the control flow state of the execution and message passing between the task orchestration instances and task activities. However Service Bus is not meant to be a database so when a code orchestration is completed, the state is removed from Service Bus. If an Azure Table storage account was configured then this state would be available for querying for as long as it is kept there by the user. 
![](https://raw.githubusercontent.com/UniversityOfAppliedSciencesFrankfurt/DtfTasks/569e9f0299ccc1a13cede98e58191ae70bf25e1a/DtfDropbox/DTFTask/Dropbox-1.png)

 
 **For Durable Task Implementation we have**

**Task Orchestration:**
 TaskOrchestration.cs

**Task Activities:**
AuthenticationTask.cs , UploadTask.cs

**User Applications: Dropbox**
The framework provides Task Orchestration and Task Activity base classes which users can derive from to specify their orchestrations and activities. They can then use the TaskHub APIs to load these orchestrations and activities into the process and then start the worker which starts processing requests for creating new orchestration instances. 
The TaskHubClient APIs are used to create new orchestration instances, query for existing instances and then terminate those instances if required.
# 3.	Module Design
Assume that user wants to build a code orchestration that will invoke service to get an access token and by using this access token we are able to upload files on Dropbox. To implement this using the Service Bus Durable Task Framework, the user will have to write different Task Activities, One for getting the access token  , another one for uploading files to Dropbox, and one Task Orchestration that orchestrates between the Task activities. 
In this orchestration, the user is scheduling one Task activity, and then waiting for the response and then scheduling the other Task activity. The framework will ensure that the state of the execution is preserved durably. E.g., if the node hosting the task orchestration above crashed before scheduling the second Task activity, on restart it will know to schedule this activity. If the node crashed after it had scheduled the activity but before the response came back, on restart it will be smart enough to know that the activity was already scheduled and it will directly start waiting for the response of the previous Task activity.
This is how users can load these orchestration and activity classes in a worker and start processing requests to create new orchestration instances. Multiple instances of these workers can be running concurrently against the same task hub to provide load balancing as required. The framework guarantees that a particular orchestration instance code would only be executing on a single worker at one time. 
3.1 Writing Task Orchestrations
Task orchestrations basically invoke Task Activities and define how the control flows from one activity to another. The code that can be written within an orchestration is plain C# but with a few constraints. These constraints exist because of how the framework replays the orchestration code. This is described in a nutshell below.
Every time new work needs to be processed by an orchestration (e.g. a Task Activity finished or a timer fired), the framework replays the user’s TaskOrchestration code from scratch. Whenever this user code attempts to schedule a TaskActivity, the framework intercepts this call and consults the ‘execution history’ of the orchestration. If it finds that the particular TaskActivity had already been executed and yielded some result, it would replay that Activity’s result immediately and the TaskOrchestration would continue. This would continue happening until the user code has executed to a point where either it is finished or it has scheduled a new Activity. If it is the latter case then the framework would actually schedule and execute the specified Activity. After this Activity is completed its result also becomes part of the execution history and the value would be used in subsequent replays.
The Task Orchestration code is always executed in a single thread. This means that if the code was awaiting multiple tasks and one of them completed followed immediately by another one, the framework is guaranteed to run the continuations for both of these tasks serially. 

3.2 Writing Task Activities
Task Activities are the ‘leaf’ nodes of an orchestration. This is the code which actually performs a unit of operation within the orchestration. This is plain C# code with no constraints. Task Activity code is guaranteed to be called at least once. However in error cases it might be invoked multiple times so idempotence is desirable.
3.3 Orchestration Instance Management
The TaskHubClient API allows users to create new orchestration instances, query for the state of created orchestration instances and terminate these instances. The API for creating an orchestration instance will return the instance information. This information can be used in subsequent APIs to query for the state of the instance.  

3.4 Error Handling & Compensation
Any exception that is thrown in the TaskActivity code is marshalled back and thrown as a TaskFailedException in the TaskOrchestration code. Users can write the appropriate error handling and compensation code that suits their needs around this. Refer Failure scenario’s below for Error handling.
3.5 Task Hub Management
The TaskHubWorker has APIs that can be used to perform CRUD operations on the TaskHub itself. 

# 4.	Requirements
4.1 Development Requirement
-Visual Studio 2015 
-Compatible dot.net version 4.5 minimum
-Download Durable task Framework form Nuget package
4.2 Runtime Environment requirement
- Dot net 4.5 version minimum

4.3 User Requirements
 - Bandwidth between the users and infrastructure 
-  Hardware specifications (desktop, notebook, etc.)
 - Technical expertise
 - Historical successful or unsuccessful applications
 - Having some history behind what has or has not worked in the past may give you some good insight for the current application.


# 5 Scenarios
## 5.1 Post on Dropbox	
### 5.4.1 Success Scenario
### 5.4.1.1 User Case1
User Case 1	Successful authentication
Description	If the User enters the correct user name and password for Dropbox, then the user will be successfully authenticated.
 ![](https://raw.githubusercontent.com/UniversityOfAppliedSciencesFrankfurt/DtfTasks/25c0cdb7e9697507443acbf16e93caf96795612b/DtfDropbox/DTFTask/Dropbox-2.png)

After this requires authorization 
 ![](https://raw.githubusercontent.com/UniversityOfAppliedSciencesFrankfurt/DtfTasks/25c0cdb7e9697507443acbf16e93caf96795612b/DtfDropbox/DTFTask/Dropbox-3.png)

After authorization allow the login files will be uploaded.

### 5.4.1.2 User Case2
User Case 2	Successfully uploaded files in the Dropbox.
Description	After the successful authorization of the user, the given input is successfully handaled. 
![](https://raw.githubusercontent.com/UniversityOfAppliedSciencesFrankfurt/DtfTasks/25c0cdb7e9697507443acbf16e93caf96795612b/DtfDropbox/DTFTask/Dropbox-4.png)

 



### 5.4.1.3 User Case3
User Case 3	Successful reading of Dropbox
Description	After the successful authentication of the user, the uploaded files show on the recent files.
![](https://raw.githubusercontent.com/UniversityOfAppliedSciencesFrankfurt/DtfTasks/25c0cdb7e9697507443acbf16e93caf96795612b/DtfDropbox/DTFTask/Dropbox-5.png)

 




## 5.4.2 Failure Scenario
### 5.4.2.1 User Case1
User Case 1	Authentication Failure
Description	If the User enters the incorrect user name and password for Dropbox, then the user authentication and authorization will fail.
 ![](https://raw.githubusercontent.com/UniversityOfAppliedSciencesFrankfurt/DtfTasks/25c0cdb7e9697507443acbf16e93caf96795612b/DtfDropbox/DTFTask/Dropbbox-6.png)


# 6 Conclusions:
Using of different social platforms in the implementation of the Durable Task Framework. Here successfully access the social platform Drop box by the help of access token and uploaded file.
With DTF Microsoft provides an easy option for building robust distributed and scalable services with build-in state persistence and program execution check points. Some Azure products like Mobile services, API Management or TFS Online use Durable Task Framework for automating of complex workflows. Right now DTF does not offer dashboard and orchestration designer. 


