## user

| column name | data type | data type |
| ------ | ------ | ------ |
| id | integer | not null, pk
| firstName | string | not null, varchar(30)
| lastName | string | not null, varchar(30)
| email | string | not null, unique 
| hashedPassword | string | not null, unique 
| createdAt | timestamp | not null
| updatedAt | timestamp | not null 


## reservations

| column name | data type | data type |
| ------ | ------ | ------ |
| id | integer | not null, pk
| user_id | integer | not null, fk 
| startDate | integer | not null 
| endDate | integer | not null


- user_id ref the user table 

## stays 

| column name | data type | data type |
| ------ | ------ | ------ |
| id | integer | not null, pk
| host_id | boolean | not null
| availability | boolean | not null, false
| address | string | not null
| city | string | not null
| state | string | not null
| country | string | not null
| price | integer | not null 
| createdAt | timestamp | not null
| updatedAt | timestamp | not null 


## reviews 

| column name | data type | data type |
| ------ | ------ | ------ |
| id | integer | not null, pk
| stays_id | integer | not null, fk 

- stays_id ref the stays table 


## images 

| column name | data type | data type |
| ------ | ------ | ------ |
| id | integer | not null, pk
| stays_id | integer | not null, fk 

- stays_id ref the stays table 

