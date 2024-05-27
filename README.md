# `magasin-sport`
A small sport-store full-stack project. The backend is an Express/Mongoose API exposing `/articles`, backed by a local MongoDB database named `magasin_sport`. The frontend side is a Create React App project, and the folder also keeps load-test files plus generated stats/report images.  
The slightly odd bit is that frontend and backend live in the same package, but the backend is started manually with `node backend.js` while the React app uses the usual `npm start`. It is very practical-coursework : CRUD API, seed/init script, frontend, then some performance testing sprinkled on top.  
Run MongoDB first, then :
```bash
npm install
node init-db.js
node backend.js
```
In another terminal :
```bash
npm start
```
The backend listens on port `3001`. The load-test files (`load-test.yaml`, report JSON/CSV/PNG) are there if you want to look at the performance side of the exercise.
