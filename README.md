cd glen
npm install


CREATE DATABASE buryatia_tourism;

copy .env.example .env

npm run migrate
npm run seed

npm run dev
