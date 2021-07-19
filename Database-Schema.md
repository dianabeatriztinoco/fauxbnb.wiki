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
| guest_id | integer | not null, fk 
| host_id | integer | not null, fk 

- guest_id ref the guest table 
- host_id ref the host table 

## guest 

| column name | data type | data type |
| ------ | ------ | ------ |
| id | integer | not null, pk
| reservations_id | integer | not null, fk 
| reviews_id | integer | not null, fk 

- reviews_id ref the reviews table 

## host 

| column name | data type | data type |
| ------ | ------ | ------ |
| id | integer | not null, pk
| stays_id | integer | not null, fk 
| bookings_id | integer | not null, fk 

- stays_id ref the stays table 
- bookings_id ref the bookings table 

## bookings 

| column name | data type | data type |
| ------ | ------ | ------ |
| id | integer | not null, pk
| startDate | integer | not null 
| endDate | integer | not null
| stays_id | integer | not null, fk 

- stays_id ref the stays table 

## reservations

| column name | data type | data type |
| ------ | ------ | ------ |
| id | integer | not null, pk
| startDate | integer | not null 
| endDate | integer | not null
| stays_id | integer | not null, fk 

- stays_id ref the stays table 

## reviews 

| column name | data type | data type |
| ------ | ------ | ------ |
| id | integer | not null, pk
| stays_id | integer | not null, fk 

- stays_id ref the stays table 

## stays 

| column name | data type | data type |
| ------ | ------ | ------ |
| id | integer | not null, pk
| availability | boolean | not null, false
| address | string | not null
| city | string | not null
| state | string | not null
| country | string | not null
| price | integer | not null 
| createdAt | timestamp | not null
| updatedAt | timestamp | not null 

## images 

| column name | data type | data type |
| ------ | ------ | ------ |
| id | integer | not null, pk
| stays_id | integer | not null, fk 

- stays_id ref the stays table 

