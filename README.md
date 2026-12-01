# PrintIT

Web app to buy and sell 3D-printed products. People who own a 3D printer can list it as a "print point", and anyone who needs a print can send their model to one of those printers. Built in 2023 by a team of four students at Colegio ORT (Argentina).

Live: https://printitweb.vercel.app

## Features

- Upload an STL file, preview it in 3D in the browser and get its dimensions and volume, computed client-side with Three.js.
- Estimated price based on the model's volume, print quality and quantity, using current filament prices from the Mercado Libre API.
- Only printers whose bed size fits the model are offered; printer owners can add, edit and pause their printers.
- Price negotiation between buyer and printer owner, then an order flow from payment through printing, shipping and completion, with email notifications for new orders, bids, payment, completion and cancellation.
- Payments with Mercado Pago Checkout: sellers connect their own Mercado Pago account and get paid directly.
- Sign in with Google or email and password, with password recovery by email. Files are stored in Google Cloud Storage through signed upload URLs. Installable as a PWA.

## Tech stack

- Next.js 13 (Pages Router), TypeScript, created with create-t3-app
- tRPC, Prisma (MySQL), NextAuth.js
- Mantine, Tailwind CSS
- Three.js, react-stl-viewer
- Mercado Pago SDK, Google Cloud Storage, Nodemailer
- Deployed on Vercel

## Getting started

```bash
npm install        # also runs prisma generate
npx prisma db push # create the tables in your database
npm run dev
```

Create a `.env` file with the variables validated in `src/env.mjs` (the committed `.env.example` is out of date):

- Database and auth: `DATABASE_URL`, `NEXTAUTH_SECRET`, `NEXTAUTH_URL`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `JWT_SECRET`
- Email: `MAILUSER`, `MAILPASSWORD`
- Mercado Pago: `MP_ACCESS_TOKEN`, `MP_TEST_ACCESS`, `NEXT_PUBLIC_MP_APP_ID`, `NEXT_PUBLIC_MP_TEST_PK`
- Google Cloud service account and bucket: `TYPE`, `PROJECT_ID`, `PRIVATE_KEY`, `CLIENT_EMAIL`, `CLIENT_ID`, `PROJECT_NAME`

Other scripts: `npm run build`, `npm start`, `npm run lint`.

## Team

- Bautista Garcia ([@BautyGarcia](https://github.com/BautyGarcia))
- Bautista Malumian ([@BautistaMalu](https://github.com/BautistaMalu))
- Franco Bugna ([@FrancoBugnaaa](https://github.com/FrancoBugnaaa))
- Enzo Villela Molloy
