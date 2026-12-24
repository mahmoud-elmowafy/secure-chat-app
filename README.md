# Secure Chat App

A real-time chat application built on Express and Socket.IO, with account registration, JWT authentication and private messaging. This was a team course project.

## Features

- Registration and login with bcrypt password hashing and a JWT issued on sign-in
- Real-time messaging over Socket.IO, in a shared room and in private one-to-one threads
- Online-user list that updates as people connect and disconnect
- Chat history persisted on the server in JSON files

## Stack

Node.js, Express 5, Socket.IO, jsonwebtoken, bcrypt, plain HTML/CSS/JS on the client.

## Run it

```bash
npm install
npm start
```

The server starts on `http://localhost:3000`. Open that URL, register an account, and open a second browser window to test private messaging.

## How it works

`backend/` holds the Express app (`server.js`), the routes, controllers, middleware and the JSON-file models for users and messages. `public/` holds the pages and the client script that talks to Socket.IO.

## Limitations

Messages are stored unencrypted in JSON files on the server; there is no end-to-end encryption and no database. The project was built to practise real-time messaging and authentication, not for production use.
