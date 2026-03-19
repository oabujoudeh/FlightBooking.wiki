# Week 2 — Meeting Notes (Online)                                                
                                                                                   
  ## Attendance                                                                    
  Omar, Edith, Ashley, Joe                                                         
                                                                                   
  ## Overview                                                                      
                                                                                   
  We held our week 2 meeting online. The main topics were getting the routing      
  and authentication flow in place, the flight search API, and sorting out how
  we were dividing work going forward after some overlap issues early in the week. 
                                                                                   
  ## Work Division                                                                 
                                                                                   
  Early in the week two people had accidentally been working on the same template  
  file at the same time. We discussed this in the meeting and agreed to split
  roles more clearly going forward — one person on frontend templates, one on      
  server-side routing and sessions, and two working on the database and APIs.      
  Once that was agreed the rest of the week moved more smoothly.                   
                                                                                   
  ## Technical Work                                                                
                  
  We talked through what had been built and what still needed doing:               
   
  - Routing and session management was now in place in Routing.kt, covering home,  
    login, logout and profile routes with auth protection and catch-all redirects
  - The login page, profile page and base layout template had been built out, with 
    the navbar dynamically switching between Login and Profile based on session    
  state                                                                            
  - The flight search API was implemented, querying flights by departure airport,  
    arrival airport and travel date                                                
  - Test records had been added to the database to verify the search was working
  - The booking page had been polished and a framework started for the search      
    flights page                                                                   
                                                                                   
  ## Database Linking Issue                                                        
                                                                                   
  We discussed the problem of getting the database connected to the code. It hadn't
  been straightforward and needed a group debugging session to resolve. We agreed
  that going forward any integration issues like this should be raised early so we 
  can debug together rather than one person getting stuck alone.                   
                                                                                   
  ## Improved Team Workflow                                                          
                  
  We agreed to start using GitHub issues to track tasks so everyone knows what is  
  being worked on and by who. A Git cheatsheet was also added to the documentation
  for team members less familiar with Git.
