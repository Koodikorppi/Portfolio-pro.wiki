
- User has 1 portfolio website
- Portfolio website has multiple sections, links to sections also in navigation
- Section has 1 heading and 1 layout component (grid/image gallery/video gallery/side-scroller)
- Layout component has multiple items (images,  text, columns, rows)

RDS Postgresql database is split into 4 tables:

users table has all of the verified users.
![image](https://user-images.githubusercontent.com/74126066/206320321-ff9f9484-9edb-4114-a52e-4141dceffa83.png)

pending_users table has all of the unverified users.
![image](https://user-images.githubusercontent.com/74126066/206320466-5e981fc5-c309-4313-ad71-52a772d161f6.png)

sections table has all of the user created portfolio sections.
![image](https://user-images.githubusercontent.com/74126066/206320532-aecf9bee-d217-4219-ae1c-1ecce4637a4d.png)

components table has all of the components that users have created in their sections.
![image](https://user-images.githubusercontent.com/74126066/206320648-71da17e1-80f0-48b3-acc8-6baa7209798b.png)


Best practices on storing large dataobjects in database:
https://www.youtube.com/watch?v=OxNxheQkFTc

AWS Amplify tutorial:
https://amplify-sns.workshop.aws/en/00_prerequisites.html

Create postgresql database
https://aws.amazon.com/getting-started/hands-on/create-connect-postgresql-db/

- Different DB for media items and other stuff
RDS Postgres

![databasediagram2](https://user-images.githubusercontent.com/47073323/206758595-c0dbaf79-85ef-4f15-8e2e-6ac96f6d1fc5.PNG)