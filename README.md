# Prisma and postgress (Prisma Postgres (the hosted database) ✅)

npm i @prisma/adapter-pg @prisma/client @t3-oss/env-nextjs pg
npm i --save-dev prisma @types/pg dotenv tsx

There are two different things:

1. Prisma ORM (the tool) ✅
   Your App
   │
   Prisma ORM
   │
   PostgreSQL / MySQL

2. Prisma Postgres (the hosted database) ✅
   Your App
   │
   Prisma ORM
   │
   Prisma Postgres (hosted PostgreSQL database)

"Prisma ORM itself doesn't create or host databases. It's an ORM that connects to existing databases. However, Prisma also offers a separate product called Prisma Postgres, which is a managed PostgreSQL database service."

###

npx prisma migrate dev --name init
npx prisma generate
-> npx prisma migrate dev --name init takes the models you've written in schema.prisma and creates the corresponding tables in your PostgreSQL database.
-> The main purpose of npx prisma generate is to keep your Prisma Client in sync with your schema.prisma.

With PostgreSQL:

Tables must exist before you can insert data.
Prisma migrations create those tables.

### Schema Model

One Voice can be used to create many Generations, while each Generation belongs to at most one Voice.

### db.ts

This file is the Prisma equivalent of a MongoDB connection file. It creates one Prisma Client, connects it to the PostgreSQL database using DATABASE_URL, and exports it so the rest of the application can use it.

### Why use railway

Instead of installing PostgreSQL on your own computer or managing a server, Railway gives you a hosted PostgreSQL database.
