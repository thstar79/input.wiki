* npx sequelize model:generate --name User --attributes firstName:string,lastName:string,userName:string,email:string,password:string

* npx sequelize model:generate --name Game --attributes title:string,description:text,genre:string,releaseDate:dateOnly

* npx sequelize model:generate --name Story --attributes title:string,content:text,topicType:string,userId:integer,gameId:integer

###  userId => references: {model:Users}
### gameId => references: {model:Games}

* npx sequelize model:generate --name Comment --attributes comment:text,storyId:integer

### storyId => references: {model:Stories}

* npx sequelize model:generate --name StoryCoin --attributes count:integer,storyId:integer,userId:integer

### storyId => references: {model:Stories}
### userId => references: {model:Users}

* npx sequelize model:generate --name CommentCoin --attributes count:integer,userId:integer,commentId:integer

### userId => references: {model:Users}
### commentId => references: {model:Comments}

* npx sequelize model:generate --name Follow --attributes followee:integer,follower:integer

### followee, follower => references: {model:Users}

