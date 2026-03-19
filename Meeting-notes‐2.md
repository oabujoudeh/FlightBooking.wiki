# Week 3 (Online, Monday) 
                                                                                   
## Attendance
  Omar, Edith, Ashley, Joe, Yuzheng

  ## Overview

  We met on Monday to plan the week and agree on who was picking up what.
  By this point the core routing, login and database were in place, so the
  focus for the week was going to be building out the actual booking flow
  end to end and getting real data into the system.

  ## What We Agreed to Work On

  **Booking flow**
  We discussed how the flight selection on the results page should work —
  we agreed to replace the existing select links with radio buttons wrapped
  in a single form so both outbound and return flights could be submitted
  together. We also discussed adding adults and children counts as parameters
  through the booking flow so passenger detail forms could be shown on the
  confirm booking page.

  **Seat selection**
  We talked through how seats should be generated and displayed and agreed
  to start with the direct flight case first before tackling connecting
  flights. There was also a known issue with arrival times being wrong for
  flights crossing timezones that needed fixing. A stub for the my bookings
  page was also planned as something to get scaffolded this week.

  **Login, registration and password reset**
  We agreed to finish off the login page, wire up the register page to the
  APIs, and implement the full email password reset flow using Mailtrap. We
  talked through what the reset flow should look like and generate a one-time
  code, email it to the user, then let them set a new password on a separate
  page.

  **UI and connecting flights**
  We discussed improving the main page UI and agreed it should also support
  searching for connecting flights. Login and register page styling also
  needed attention. We also needed real flight data in the database and
  agreed to add flights for the Winter 25/26 season, ordered by departure
  time.                                                                                                                   
   
  ## Issues Raised                                                                                                        
                  
  - Password hashing had a bug that needed fixing                                                                         
  - FlightDAO was getting complex and would need simplifying alongside the
    seat selection work                                                                                                   
  - Merge conflicts had been an issue the previous week so we agreed to
    communicate in the group chat before pushing to shared branches and doing code reviews.                                                    
                                                                                                                          