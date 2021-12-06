## Users Table

| Column Name | Data Type | Details |
|-------------|-----------|---------|
|id | integer | not null, primary key|
|username | string | not null, unique |
|email | string | not null, unique |
| hashedPassword | string | not null| 

## Albums Table

| Column Name | Data Type | Details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| songId | integer | not null, foreign key |
| userId | integer | not null, foreign key | 
| title | string | not null |
| imageUrl | string | not null |
| genre | string | not null |

## Songs Table

| Column Name | Data Type | Details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| songId | integer | not null, foreign key |
| userId | integer | not null, foreign key |
| title | string | not null |
| songUrl | string | not null |
| imageUrl | string | not null |

## Comments Table
| Column Name | Data Type | Details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| songId | integer | not null, foreign key |
| userId | integer | not null, foreign key |
| comment | string | not null |

![Database Schema](https://github.com/Jeddbasden/VibeCloud/blob/main/frontend/db-diagram.png.png)