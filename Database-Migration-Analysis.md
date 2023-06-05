# Database Migration Analysis

## Context
Prior to using Supabase, we were developing the Rhapsodies app using Firebase’s Firestore and Authentication. After running into annoyances while developing, the team coherently made a call to migrate to an alternative more fitting to the project. The chosen solution ended up being Supabase. This wiki further explains how we got to this resolution by analyzing our options. 

## Why Look into Migrating?
Our reasoning for wanting to migrate had mostly to do with, in our opinion, the database-structure not matching our application’s. Our application is extremely structured, with no room for data-inconsistency.  Firebase’s Firestore uses NoSQL, enforcing the normality of inconsistent data and not enforcing the need for relationships. We saw this as too messy for our uptight application enforcements. We also ran into the problem while developing when adding/removing an attribute, having to do so for every document in a collection or having to clear the collection fully. This made the agile work process we uphold more bothersome and inefficient than it needed to be.
  
For these reasons, we thought it would be worth analyzing whether SQL or NoSQL would better support our project.

## NoSQL vs SQL
## Why Supabase?
Because it’s a comparable solution to Firebase. They’re both open source, have a good free-tier option and offer similar services like authentication.

## Acknowledged Considerations using Supabase
Before fully deciding, we realized some fair considerations, worth evaluating before moving further. After acknowledging these, we decided to move further with them in mind. 

1.	Migrating takes time and resources, which could be considered potentially wasteful or our limited time, as this is quite a short project. Not only is there the task of migrating, new skills to understand Supabase need to be learned. 
2.	Supabase isn’t as large of a platform as Firebase, the community is smaller, meaning there is less support available. This could be an inconvenience, because there might be less solutions already shared online for certain problems.
3.	With SQL, relationship tables are needed (best-practice) between tables that are related, meaning extra tables, whereas collections (NoSQL) don’t have relationship-collections ‘cluttering up’ the database. 


## Final Mentions
Because of the advantage in SQL regarding relationships we did migrate, despite that there were also benefits to not migrating (as discussed). We’ve been very happy with this decision so far and have been meeting our application’s needs with Supabase and due to SQL, all its rules it may enforce to uphold consistency and security. 

More information about Supabase can be found in the set-up guide for this project.


