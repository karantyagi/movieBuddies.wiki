## `USER TO USER`
* Guest users can follow and unfolow other guest users.

### `Guest User views all the Guest users`


### `Guest User views all the Guest users that he is following`


### `Guest User follows a new Guest users`


### `Guest User unfollows a User`

---

## `USER TO DOMAIN`

### `Guest User creates a booking`

### `Guest user requests a movie`

### `Host creates an event`

---

## `DOMAIN TO DOMAIN`

### `Add requested movie to event`

### `Create booking for event`

---

## `ONE TO MANY`

### `One Guest user can request many movies`

### `One Guest user can book tickets for multiple events`

### `One Host user can create multiple events`

---

## `MANY TO MANY`

### `Event to Movie`

---

## `GENERALIZATION`

* User can be a Host or Guest.
* While registering we differentiate the user based on role by selecting a `role` during registration. 
* Only `Guest` user can see the `Movie Buff` tab on nav bar, `Movie Buff` tab is unavailable for `Host` user.