**Users**

| Column Name | Data Type | Details |
| --- | --- | --- |
| id | integer | not null, primary key |
| email	 | string | not null, indexed, unique |
| img_url | string | not null |
| password_digest| string | not null |
| session_token | string | not null, indexed, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |

**Items**


| Column Name | Data Type | Details |
| --- | --- | --- |
| id | integer | not null, primary key |
| creator_id | integer | not null, foriegn key |
| img_url | string | not null |
| description | string | not null |
| title | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* creator_id references users

**Comments/Reviews**

| Column Name | Data Type | Details |
| --- | --- | --- |
| id | integer | not null, primary key |
| author_id | integer | not null, foriegn key |
| item_id | integer | not null |
| rating | integer | not null |
| title | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* author_id references users
* item_id references Items
* index on [:author_id, :listing_id], unique: true


**Shopping Cart**

| Column Name | Data Type | Details |
| --- | --- | --- |
| id | integer | not null, primary key |
| author_id | integer | not null, foriegn key |
| item_ids | integer | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* author_id references users
* item_ids references Items