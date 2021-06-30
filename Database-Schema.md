![Itinerant (6)](https://user-images.githubusercontent.com/73906585/123981948-46b55280-d988-11eb-9382-c221f957c886.png)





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
| address|  var(20)    |   not null |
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


