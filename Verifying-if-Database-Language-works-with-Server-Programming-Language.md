# Verifying if Database Language works with Server programming language

---

To verify if the selected database work with Typescript (nest js) 

We’ll be using the following tools:

- nest js
- type orm
- mysql
- postgres

---

## Mysql + Nest JS + TypeORM

```bash
nest new name_of_project
cd name_of_project
npm install --save @nestjs/typeorm typeorm mysql2
```

Next, we will have to connect our database with the server

Since, we are using Mysql, we can create an empty database 

```sql
create database test
use test
```

Now we have to connect to our database

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/88825262-a60e-4502-a15a-da4cb7c3dc2a/Untitled.png)

We edit the file `app.module.ts`

1. We import the needed libraries and add our db credentials
    1. As we are using typeorm for connecting our database and also to make it simple to create tables and others
    2. We add our db information for connecting the database
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/563d7189-b8d9-4cfc-9bf8-a9a29a3a9161/Untitled.png)
    
    We can verify that the connection is successfull
    
2. To verify that we can create tables and use `GIS` we create a ***************User*************** entity with `controller, module and service`
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/1cddc9a9-e1c7-4031-b2c3-3d32f28f9659/Untitled.png)
    
    We can create tables, and if we start our server, as we add `syncronized: true` all changes should be on the database too
    
    <aside>
    💡 TypeORM indicates that we have to set location types as String datatype
    
    </aside>
    
    <aside>
    💡 If you’re using postgres, you need to specify in the column that is a spatial colum
    
    </aside>
    
    **************[[View this link](https://typeorm.io/entities#spatial-columns)](https://typeorm.io/entities#spatial-columns)**************
    
    ---
    
    ### To consider
    
    - both Mysql and postgress support spatial data
    - it is recommended to use an ORM when we use Typescript for our backend
        - there are many options for ORM
            - but just TypeORM supports spatial data