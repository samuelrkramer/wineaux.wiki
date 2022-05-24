# DB Schema
![Screen Shot 2022-05-24 at 7 51 26 PM](https://user-images.githubusercontent.com/97040789/170150221-e4542474-7071-44fa-b506-1ade3a9ac137.png)


DB Schema made at https://dbdiagram.io/d/628c0481f040f104c180acf5

## Code
For use at dbdiagram.io:
```
Table user {
  id int [pk, increment]
  username varchar
  email varchar
  hashedPassword varchar
  firstName varchar
  lastName varchar
  profileImageUrl varchar
  bio text
  birthdate date
  location varchar
  business boolean
  created_at timestamp
}

Table wine {
  id int [pk, increment]
  name varchar
  year int
  varietiesId int
  description text
  color varchar
  sweetness int
  userId int
  imageUrl varchar
}

Table varieties {
  id int [pk, increment]
  name varchar
}

Table checkins {
  id int [pk, increment]
  userId int
  wineId int
  text text
  rating int
}

Ref: "user"."id" < "checkins"."userId"

Ref: "wine"."id" < "checkins"."wineId"

Ref: "varieties"."id" < "wine"."varietiesId"

Ref: "user"."id" < "wine"."userId"
```