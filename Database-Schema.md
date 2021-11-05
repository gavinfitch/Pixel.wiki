Table users {
  id int [pk, increment] // auto-increment
  username varchar(50) [not null, unique]
  first_name varchar(100) [not null]
  last_name varchar(100) [not null]
  email varchar [not null, unique]
  photo_URL text
  hashed_password varchar [not null]
  created_at timestamp
  updated_at timestamp
}