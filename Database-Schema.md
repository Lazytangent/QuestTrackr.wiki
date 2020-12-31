Schema for PostgreSQL using Sequelize ORM

![Schema Image](./database-schema.png)

## `Users`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`username` | string | not null, unique
`hashedPassword` | binary string | not null
`email` | string | unique
`totalXp` | integer | not null, default=0

* Sequelize `belongsToMany` `Quests` through `Users_Quests` as `UsersQuests` association

## `Categories`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`tag` | string | unique, not null
`description` | text | nullable

* Sequelize `belongsToMany` `Quests` through `Quests_Categories` as `CategoriesQuests` association

## `Quests`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`name` | string | not null
`description` | text | not null
`startDate` | datetime | not null
`deadline` | datetime | not null
`completedDate` | datetime | not null
`xpValue` | integer | not null
`solo` | boolean | not null, default=true

* Sequelize `belongsToMany` `Categories` through `Quests_Categories` as `QuestsCategories` association
* Sequelize `belongsToMany` `Users` through `Users_Quests` as `QuestsUsers` association
* Sequelize `belongsToMany` `SubQuests` through `Quests_SubQuests` as `QuestsSubQuests` association

## `SubQuests`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`name` | string | not null
`description` | text | not null

* Sequelize `belongsToMany` `Quests` through `Quests_SubQuests` as `QuestsSubQuests` association

## `Users_Quests`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`userId` | integer | not null, foreign key
`questId` | integer | not null, foreign key

* `userId` references `Users` table
* `questId` references `Quests` table
* Sequelize `belongsTo` `Users` association
* Sequelize `belongsTo` `Quests` association

## `Quests_Categories`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`questId` | integer | not null, foreign key
`categoryId` | integer | not null, foreign key

* `questId` references `Quests` table
* `categoryId` references `Categories` table
* Sequelize `belongsTo` `Quests` association
* Sequelize `belongsTo` `Categories` association

## `Quests_SubQuests`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`questId` | integer | not null, foreign key
`subQuestId` | integer | not null, foreign key

* `questId` references `Quests` table
* `subQuestId` references `SubQuests` table
* Sequelize `belongsTo` `Quests` association
* Sequelize `belongsTo` `SubQuests` association
