# `Domain Objects`

## `Movie`
* We are storing movies requested by users in our database, as and when they request a movie. The Movie DB web service is used for searching and listing movies.
* User can browse movies, search for latest movies, and can request movies
* A movie can be showed at an event.
### `Attributes`
* __title (String)__ : Movie's title
* __overview (String)__ : Movie's plot or a short summary
* __release_date (String)__ : Movie's release date
* __rating (String)__ : Average movie rating (out of 10)
* __poster_url (String)__ : link to movie's poster
* __homepage_url (String)__ : link to movie's website
* __status (String)__ : Whether movie is upcoming or released
* __user (String - a user id, ObjectId)__ : the ID of the user who has requested the movie
### `Relationships`
* Event can have one or more movies
* User can request zero or more movies

---

## `Event`
*  An event can have one or more movies being shown at a get-together among friends or random strangers who wanted to come together for watching a movie in a casual setting instead of a theater like a park etc.
* Host user and Admin user can create events.
* A movie can be showed at an event.
### `Attributes`
* __name (String)__ : Event's name
* __movies (String)__ : A comma separated list of movie names that will be shown at the event
* __date (String)__ : Average movie rating (out of 10)
* __time (String)__ : link to movie's poster
* __location (String)__ : link to movie's website
* __maxTickets (String)__ : Maximum number of tickets available for the event
* __user (String - a user id, ObjectId)__ : the ID of the user who has created the event
### `Relationships`
* 1 Event can have one or more movies
* 1 Event can have zero or more bookings
* 1 User can book tickets for zero or more events

---

## `Booking`
* A booking represents a transaction whereby a guest user books a ticket for an event
* Guest can do bookings for events.
### `Attributes`
* __user (String - a user id, ObjectId)__ : the ID of the user who has created this booking
* __eventId (String)__ : the event ID of the event for which this booking is done
* __event (Event)__ : the `event` for which the booking is done
* __tickets (String) __ : the number of tickets booked in one single booking

### `Relationships`
* 1 Event can have zero or more bookings
* 1 User can have zero or more bookings

---

## `Ticket`
* Tickets are created for events.
* Users can book 1 or many tickets for an event
### `Attributes`
* __name (String)__ : Event's name
* __movies (String)__ : A comma exasperated list of movie names that will be shown at the event
* __date (String)__ : Average movie rating (out of 10)
* __time (String)__ : link to movie's poster
* __location (String)__ : link to movie's website
* __maxTickets (String)__ : Maximum number of tickets available for the event
* __user (String - a user id, ObjectId)__ : the ID of the user who has created the event
### `Relationships`
* 1 Event can have one or more tickets
* Users can book 1 or many tickets for an event
* 1 Booking can have 1 or more tickets