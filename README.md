Basic architecture for v1 -

Built a Job application registering system with Sqlalchemy as the ORM and MongoDB as the ODM

Steps -

1. Register username and mail id

2. Input the company name, role, application id and register

3. Further search for the application id and input the company notes and register

4. After successful registration, The site can display a table with the input of the application id

Features -

SqlAlchemy uses PostgreSQL for storing structured data (company name, role, app id)

MongoDB uses Mongoose to store company notes

Status -

the version has a basic UI reflecting to the usecase, The v2 is aimed to solve a real - world problem with an industry level UI
