**Users**

| Column Name | Data Type | Details |
| --- | --- | --- |
| id | integer | not null, primary key |
| username| string | not null, indexed, unique |
| first_name| string | not null |
| img_url | string | not null |
| password_digest| string | not null |
| session_token | string | not null, indexed, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |

**Store**

| Column Name | Data Type | Details |
| --- | --- | --- |
| id | integer | not null, primary key |
| shop_owner_id | integer | not null, foreign key |
| shop_name | string | not null, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* shop_ownder_id references users

**Items**


| Column Name | Data Type | Details |
| --- | --- | --- |
| id | integer | not null, primary key |
| creator_id | integer | not null, foreign key |
| shop_id | integer | not null, foreign key |
| img_url | string | not null |
| description | string | not null |
| title | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* creator_id references users
* shop_id references shops

**Comments/Reviews**

| Column Name | Data Type | Details |
| --- | --- | --- |
| id | integer | not null, primary key |
| author_id | integer | not null, foriegn key |
| item_id | integer | not null, foreign key |
| rating | integer | not null |
| body | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* author_id references users
* item_id references Items
* index on [:author_id, :item_id], unique: true


**Shopping Cart Item**

| Column Name | Data Type | Details |
| --- | --- | --- |
| id | integer | not null, primary key |
| user_id | integer | not null, foreign key |
| item_id | integer | not null, foreign key |
| quantity | integer | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* user_id references users
* item_id references Items