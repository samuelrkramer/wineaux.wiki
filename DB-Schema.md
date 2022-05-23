# DB Schema
![image](https://user-images.githubusercontent.com/93889655/169920979-187154db-ae12-443c-bbb1-02b1d705f256.png)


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