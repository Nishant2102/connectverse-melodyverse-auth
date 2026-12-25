# Login and signup

I built this as a full-stack assignment. MelodyVerse is the React client and Connectverse is the Express API. The API stores users in MongoDB, hashes passwords with bcrypt and returns a JWT on login.

## Start the API

```bash
git clone https://github.com/Nishant2102/connectverse-melodyverse-auth.git
cd connectverse-melodyverse-auth/server
npm install
cp .env.example .env
```

Set `JWT_SECRET` in the local `.env` file and check `MONGO_URI`. Start MongoDB, then run `npm start`. Leave the API on port 5000 because the client calls that port directly.

## Start the client

From the repo root in another terminal, run `cd client && npm install && npm start`. Open http://localhost:3000, create a test account, sign in, then log out and try opening the home page again.

The client saves the token in localStorage. The forgot-password link is a placeholder. Use test accounts only.

This project is for educational use.
