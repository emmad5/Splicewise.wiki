## `users`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`username  `      | string    | not null, indexed, unique
`email  `      | string    | not null, unique
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique


* index on username, unique: true		
* index on session_token, unique: true			
* has_many friendships, friends(through friendships), created_bills, payments, comments			
			
## `friendships`
		
column name|	data type|	details	
|---|---|---|
`id`|	integer|	not null, primary key	
`user1_id`	|integer|	not null, indexed, foreign key	
`user2_id`|	integer|	not null, indexed, foreign key	
`created_at`|	datetime|	not null	
`updated_at`|	datetime| not null	
			
* user1_id references Users			
* user2_id references Users
* User 2 adds friend, User 1 accepts friendship			
			
## `bills`
			
column name|	data type|	details	
|---|---|---|
`id`	|integer|	not null, primary key	
`title`|	string|	not null	
`category`|	string	| default, "general"
`creator_id`| integer| not null	
`balance`	|decimel |		
`settled`|	boolean|	not null, default false	
`created_at`|	datetime|	not null	
`updated_at`|	datetime|	not null

* creator_id references users
* has_one creator
* has_many payments, comments

## `payments`
			
column name|	data type|	details	
|---|---|---|
`id`|	integer|	not null, primary key	
`user_id`|	integer|	not null, indexed, foreign key	
`bill_id`|	integer|	not null, indexed, foreign key
`amount`| decimel | not null		
`done`| boolean | default false
`created_at`|	datetime|	not null	
`updated_at`|	datetime|	not null

* bill_id references bills
* belongs_to bill
				
## `comments`
		
column name|	data type|	details
|---|---|---|	
`id`|	integer|	not null, primary key	
`author_id`|	integer|	not null, indexed, foreign key	
`bill_id`|	integer|	not null, indexed, foreign key	
`body`|	text	| not null	
`created_at`|	datetime|	not null	
`updated_at`|	datetime|	not null	

* author_id references users			
* bill_id references bills
* belongs_to bill
* belongs_to author	
