**Users**
|column name|data type|details|
|-----------|---------|-------|
|id         | integer | not null, primary key|
|username   | string  | not null, indexed, unique|
|email      | string  | not null, indexed, unique|
|password_digest| string| not null|
|session_token|string|not null, indexed, unique|
|created_at|datetime|not null|
|updated_at|datetime| not null|

---

**Videos**
|column name|data type|details|
|-----------|---------|-------|
|id         | integer | not null, primary key|
|title      | string  | not null, indexed, unique|
|author_id  | integer | not null, indexed, unique, foreign key|
|created_at|datetime|not null|
|updated_at|datetime| not null|

---

**Comments**
|column name|data type|details|
|-----------|---------|-------|
|id         | integer | not null, primary key|
|video_id   | integer | not null, indexed, unique, foreign key|
|user_id    | integer | not null, indexed, unique, foreign key|
|body       | string  | not null |
|created_at|datetime|not null|
|updated_at|datetime| not null|

---

**Likes**
|column name|data type|details|
|-----------|---------|-------|
|id         | integer | not null, primary key|
|is_like    | boolean | not null|
|video_id   | integer | not null, indexed, unique, foreign key|
|user_id    | integer | not null, indexed, unique, foreign key|
|created_at|datetime|not null|
|updated_at|datetime| not null|