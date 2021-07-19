# User-facing Routes

##  /login 

this page will display a login page for users to log in. 

- GET /login 
- POST /login 

##  /signup 

this page will display a signup page for non-authorized users to sign up

- GET /signup
- POST /signup 

##  /fauxstays

this page will display the ten most popular stays as well as a navbar that has the option to log in or signup. 

- GET /fauxstays/

## /fauxstays/:id

this page will display individual fauxstay and display details as well as options to book. If the authorized user the option to book will bring the user to another page, else prompt user to log in or signup 

- GET /fauxstays/:id
- POST /fauxstays/:id 

      or 

- GET /login 
- GET /signup

## /fauxreviews 

this page will display reviews for designated fauxstay. If authorized user is accessing the reviews for designated stay, then they will be able to leave a review, delete or edit their previous review 

- GET /fauxstays/:id/fauxreviews  <-- reviews for stays 
- POST /fauxstays/:id/fauxreviews/:id 
- DELETE /fauxstays/:id/fauxreviews/:id 
