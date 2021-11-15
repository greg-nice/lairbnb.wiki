# Database Schema

## `Users`
Column Name  | Data Type | Details
------------- | ------------- | -------------
id  | integer | not null, primary key
username  | string | not null, unique
email  | string | not null, unique
hashedPassword  | string | not null
url | string | not null
createdAt  | timestamp | not null
updatedAt  | timestamp | not null

## `Spots`
Column Name  | Data Type | Details
------------- | ------------- | -------------
id  | integer | not null, primary key
userId  | integer | not null, foreign key
address  | string | not null
city  | string | not null
state  | string | not null
country  | string | not null
lat  | decimal | not null
lng  | decimal | not null
name  | string | not null, unique
price  | decimal | not null
url  | string | not null
createdAt  | timestamp | not null
updatedAt  | timestamp | not null
* `userId` references `Users` table

## `Reviews`
Column Name  | Data Type | Details
------------- | ------------- | -------------
id  | integer | not null, primary key
userId  | integer | not null, foreign key
spotId  | integer | not null
review  | string | not null
createdAt  | timestamp | not null
updatedAt  | timestamp | not null
* `userId` references `Users` table
* `spotId` references `Spots` table
