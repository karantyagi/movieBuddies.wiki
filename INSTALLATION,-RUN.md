# __`Installation`__

## `Movie Buddies App`
1. Clone `https://github.com/karantyagi/cs5200_fall2018_HKS`
2. Go to the cloned repository and run `npm install`
3. Run `ng serve`

## `Server`
1. Clone `https://github.com/karantyagi/movie-buddies-node-server`
2. Go to the cloned repository and run `npm install`
3. Connect to mongodb sever running locally. (`mongodb://127.0.0.1:27017`)
3. Run `node server.js`

## `Database`

### Create `admin`
In mongo shell,
1. Run `use movie-buddies`
2. `db.createCollection('User')`
3. `db.User.insert({username:'admin',password:'admin',role:'Admin'})`
