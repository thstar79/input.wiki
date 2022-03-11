* npx dotenv sequelize model:generate --name User --attributes firstName:string,lastName:string,userName:string,email:string,password:string

* npx dotenv sequelize model:generate --name Game --attributes title:string,description:text,genre:string,releaseDate:date

* npx dotenv sequelize model:generate --name Story --attributes title:string,info:text,topicType:string,userId:integer,gameId:integer

* npx dotenv sequelize model:generate --name Comment --attributes comment:string,storyId:integer

* npx dotenv sequelize model:generate --name StoryCoin --attributes count:integer,storyId:integer,userId:integer

* npx dotenv sequelize model:generate --name CommentCoin --attributes count:integer,userId:integer,commentId:integer

* npx dotenv sequelize model:generate --name Follow --attributes followee:integer,follower:integer
** followee, follower => references: {model:Follows}

