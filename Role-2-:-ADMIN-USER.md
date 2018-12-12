# __`ADMIN USER - admin`__
__Username__ : admin
<br/>
__Password__  : admin
## `Description`

Admin has access to the following functionality : 

1. Login 
2. View all movies, search movies (by keyword), see movie details
3. View all events posted on the app, see event details
3. Add, Edit, Update, Delete `Event` - [CRUD a Domain object](https://github.com/karantyagi/cs5200_fall2018_HKS/wiki/ADMIN-DOMAIN-OBJECT-CRUD)
4. Add, Edit, Update, Delete `Users` - [CRUD User objects](https://github.com/karantyagi/cs5200_fall2018_HKS/wiki/ADMIN-USER-MANAGEMENT)
5. Book an event (Create, Update, Delete a `Booking`)
6. Request Movies

---

## > `Use Cases`

### `User creates domain object`
Admin creates a booking

1. Click `Login`
2. Login as admin (username : admin, password : admin)
3. Click `Events` tab in nav-bar
4. A List of all events is displayed.
5. Click on any event you are interested in.
6. Event details is displayed.
7. Click on book event.
8. Event booked message is displayed.


### `User deletes domain object`
Admin deletes a booking
1. Click `Login`
2. Login as admin (username : admin, password : admin)
3. Click `Dashboard` tab in nav-bar
4. Click on View Event Bookings button.
5. A List of all events booked is displayed.
6. Click on the delete icon next to event booking to be deleted.

### `User updates domain object`
Admin updates a booking
1. Click `Login`
2. Login as admin (username : admin, password : admin)
3. Click `Dashboard` tab in nav-bar
4. Click on View Event Bookings button.
5. A List of all events booked is displayed.
6. Click on the event to update.
7. Update ticket details on right side
8. Click on update booking.


### `User views list of domain object`
Admin views his bookings
1. Click `Login`
2. Login as admin (username : admin, password : admin)
3. Click `Dashboard` tab in nav-bar
4. Click on View Event Bookings button.
5. A List of all events booked is displayed.

