Schema for PostgreSQL using Sequelize ORM

## `Users`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`username` | string | unique, not null
`hashedPassword` | binary string | not null
`email` | string | not null, unique
`totalXp` | integer | not null, default=0

    * Sequelize `belongsToMany` `Quests` association

## `Categories`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`tag` | string | unique, not null
`description` | text | nullable

    * Sequelize `belongsToMany` `Quests` association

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

    * Sequelize `belongsToMany` `Quests` association
    * Sequelize `belongsToMany` `Users` association
    * Sequelize `belongsToMany` `SubQuests` association

## `SubQuests`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`name` | string | not null
`description` | text | not null

    * Sequelize `belongsToMany` `Quests` association
