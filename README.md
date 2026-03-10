What’s included:

a backend API to ingest command logs

a dashboard that shows:

logs

alerts

date/time

user

host

command run

sample alert rules for suspicious commands like curl | bash, sudo, rm -rf /, and /etc/shadow access

sample seed data so the dashboard has content right away

a sample agent script to post events

How to run:

npm install

npm run install:all

npm run seed

npm run dev

Then open:

dashboard: http://localhost:5173

API: http://localhost:4000
