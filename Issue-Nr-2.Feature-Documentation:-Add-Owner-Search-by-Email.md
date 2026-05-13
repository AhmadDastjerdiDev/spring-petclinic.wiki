## Problem
The current owner search feature in the application has a limitation, it only lets users find owners by their last name.
In the real world, it's usually easier to tell who someone is by their email address, because it's often one-of-a-kind. But in this case, it was hard to figure out who was who, especially when a lot of people had the same last name.

<img width="1237" height="584" alt="0" src="https://github.com/user-attachments/assets/93af2be6-09b2-436d-8601-be1f67afd84d" />
 
## Root Cause
The way searching worked in the part of the system that managed owners was completely focused on the last name of the owner.

Inside the owner search controller:

findPaginatedForOwnersLastName(page, lastName);

Only surname-based lookup logic was implemented.

What's more, the search form's user interface didn't have a field where you could enter your email address.


## Requirements
The system should allow users to search owners using their email address in addition to the existing last-name search functionality.
The solution should:
* 	preserve the existing last-name search behavior
* 	minimize architectural changes
* 	reuse the existing pagination flow
* 	integrate naturally into the current UI

## Entry Point
The feature was put in place by building on the existing search process for finding owners.
### Main entry point:
OwnerController.processFindForm()

This method already handled owner lookup and pagination.

## Design of the Fix
The existing search flow was evolved with minimal modifications.

Search Strategy

* 	If the email field is filled:
> 	search owners by email
* 	Otherwise:
> 	fallback to the original last-name search

This preserved backward compatibility while extending the functionality.

## Source Code Changes
### Backend:

Controller

### Modified:

OwnerController.java

### Changes:

* 	added email extraction logic
* 	added conditional search behavior
* 	reused existing pagination handling

## Repository:

### Modified:
OwnerRepository.java
### Added query method:
Page<Owner> findByEmailContainingIgnoreCase(String email, Pageable pageable);

## Frontend:
### Modified:
findOwners.html
### Changes:
* 	added email input field
* 	added email label
* 	improved form layout structure

## Internationalization
### Modified:
messages.properties
### Added:
email=Email

This made sure that labels in the user interface were shown correctly in the local language.

<img width="790" height="194" alt="2" src="https://github.com/user-attachments/assets/54370a52-0df8-4413-a231-544391d4206c" />
<img width="750" height="860" alt="3" src="https://github.com/user-attachments/assets/3c5cd535-7486-4bdb-81d6-d9a07a485d0b" />
<img width="687" height="373" alt="4" src="https://github.com/user-attachments/assets/90917d1b-3308-45dc-81b1-6b14bfedf9ad" />
<img width="861" height="771" alt="1" src="https://github.com/user-attachments/assets/104f05e4-5294-4aa6-b642-c0dc7bb7e404" />

    
## Minimal Architectural Impact

The implementation intentionally avoided major structural changes.

## The feature:

* 	reused the existing controller flow
* 	reused existing pagination behavior
* 	introduced only a small repository extension
* 	kept the UI consistent with the current application design
This helped cut down on maintenance costs and also lowered the risk of things going wrong again.

## UX Impact
The new feature improves usability by allowing users to locate owners more efficiently.
### Benefits:
* 	faster lookup for unique users
* 	improved search precision
* 	better scalability for larger owner datasets
 
<img width="1163" height="624" alt="10" src="https://github.com/user-attachments/assets/2415d163-4808-4ca9-8f1c-415f1ba04323" />

## Summary
This feature is an extension of the owner search function, and it now allows users to look up information using email addresses, in addition to the traditional method of searching by surname, which is still available.
The implementation follows a minimal-change evolution strategy and integrates cleanly into the existing architecture.

