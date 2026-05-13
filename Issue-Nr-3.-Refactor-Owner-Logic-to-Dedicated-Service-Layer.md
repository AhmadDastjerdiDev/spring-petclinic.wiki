
## Problem
The OwnerController solely had to deal with repository access, pagination logic, owner retrieval and persistence operations.
The controller was becoming tightly bound to the data access logic as more functionality was added like email support and email-based searching. With the addition of features like email support and email-based searching, the controller became increasingly coupled to data access logic making it more difficult to maintain and extend.
 
<img width="1408" height="768" alt="Gemini_Generated_Image_b0x7elb0x7elb0x7" src="https://github.com/user-attachments/assets/d87871ff-4721-4f53-9ce0-21dc3847a31a" />
				          
## Root Cause
The initial version of the system was an amalgamation of things that could be done within the controller, from web communication, to business logic, to data storage.
Examples included:
* 	direct repository access
* 	pagination handling
* 	owner retrieval
* 	save operations
This was a decrease in separation of concerns, and an increase in the complexity of the controllers.
## Solution
To abstract repository interactions, and to centralize owner-related operations, a new OwnerService layer was added.
The controller now delegates any operation that requires the owner to the service layer, rather than directly to the repository.
## Main Changes
### Service Layer
Improved OwnerService class to handle the following:
* 	owner retrieval
* 	owner persistence
* 	pagination handling
* 	owner search operations
## Refactored Operations
Transferred the next logic from the controller to the service layer:
* 	findById
* 	save
Last Name search – list of search results will be displayed in a page-by-page format.
* 	paginated search by email
* 	pagination model preparation
## Controller Simplification
The controller now puts the primary emphasis on:
* 	request handling
* 	validation flow
* 	view navigation
Rather than business or persistence logic.
## Architectural Improvement
### Before
OwnerController → OwnerRepository
### After
OwnerController → OwnerService → OwnerRepository
### Example Refactor
### Before
this.owners.findById(ownerId);
this.owners.save(owner);
### After
ownerService.findOwnerById(ownerId);

ownerService.saveOwner(owner);

## Impact
This update makes the code easier to understand and work with, while also keeping things separate and organized. It does that without making too much changes or breaking anything that was already working.

The new setup also prepares the Owner module for further enhancements including validating information, ensuring that emails are not duplicated, and additional business rules.
   
