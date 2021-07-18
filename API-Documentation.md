    # API-Routes

This web application uses the following API routes to dynamically update the page 

## FauxStays 
 as authorized or unauthorized users can explore the stays available and access 
    - GET /api/stays/
    - GET /api/stays/:id
## FauxHost
as an authorized or unauthorized user you can access host information 
- GET /api/hosts/:id
## FauxReviews 
as an authorized or unauthorized user, you can read reviews left by others who have stayed. As an authorized user, user may leave a review, post a review and delete a review 

- GET  /api/reviews/:id  <-- id is the id for the designated stay 
- POST /api/reviews/:id
- DELTE /api/reviews/:id

## FauxBookings 
as a host, you can view all of your past/future bookings, cancel a booking and approve a booking. As a guest user you can view all of your past/future reservations, cancel a reservation. 

- GET /api/bookings/:id
- POST /api/bookings/:id
- DELETE /api/booking/:id
- 
- GET /api/reservations/:id
- POST /api/booking/:id
- DELETE /api/booking/:id

