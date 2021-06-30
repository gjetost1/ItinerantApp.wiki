![Itinerant (5)](https://user-images.githubusercontent.com/73906585/123981418-e9210600-d987-11eb-86cf-109454f217c6.png)




### users
|column name    | data type          | constraints  |
| ------------- |:-------------:| -----:|
| id    | int | not null, primary key, auto increment|
|email | varchar(99) | not null, unique|
| username     | var(40)    |   not null |
| hashedPassword | varbinary   |    not null |
| bio    | string(999)    |   not null | |


### destinations
|column name| data type| constraints|
|-------|-------|------|
| id    | int | not null, primary key, auto increment|
|name| varchar(30)| not null|
|owner_id| int |not null, foreign key|
| destinationType   | var(20)    |   not null |
| city   | var(50)    |   not null |
| state  | var(20)    |   not null |
| lat    | float(15)    |   not null |
| lng    | float(15)    |   not null |
|description| text| not null|


### calendars
|column name| data type| constraints|
|-------|-------|------|
| id    | int | primary key, auto increment|
|user_id| int| not null, foreign key|
|owner_id|int| not null, foreign key|
|startTime| varchar()|not null| (YYYY-DDDThh:mm)
|endTime| varchar()|not null| (YYYY-DDDThh:mm)


