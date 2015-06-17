# Database Model

For the database design, we use [Ponyorm (Entity Relationship Diagram Creator)](https://editor.ponyorm.com) to draw the **ER model** and let Ponyorm help produce the **SQL** to create database schema.

## The Ponyorm Project

The project can be found <https://editor.ponyorm.com/user/cyliang/CallBetter>.

## The ER-Model

![](http://i.imgur.com/VAXVESe.png)

## The SQL (MySQL)

``` SQL
CREATE TABLE "User" (
  "id" INTEGER PRIMARY KEY AUTOINCREMENT,
  "name" TEXT NOT NULL,
  "birthday" DATE,
  "sex" BOOLEAN NOT NULL,
  "register_time" DATETIME NOT NULL,
  "email" TEXT UNIQUE NOT NULL,
  "password" TEXT NOT NULL
);

CREATE TABLE "FriendList" (
  "id" INTEGER PRIMARY KEY AUTOINCREMENT,
  "creater" INTEGER NOT NULL REFERENCES "User" ("id")
);

CREATE INDEX "idx_friendlist__creater" ON "FriendList" ("creater");

CREATE TABLE "Friendship" (
  "id" INTEGER PRIMARY KEY AUTOINCREMENT,
  "create_time" DATETIME NOT NULL,
  "user1" INTEGER NOT NULL REFERENCES "User" ("id"),
  "user2" INTEGER NOT NULL REFERENCES "User" ("id"),
  "accepted" BOOLEAN NOT NULL
);

CREATE INDEX "idx_friendship__user1" ON "Friendship" ("user1");

CREATE INDEX "idx_friendship__user2" ON "Friendship" ("user2");

CREATE TABLE "ChatMessage" (
  "id" INTEGER PRIMARY KEY AUTOINCREMENT,
  "time" DATETIME NOT NULL,
  "content" TEXT NOT NULL,
  "speaker" INTEGER NOT NULL REFERENCES "User" ("id"),
  "involver" INTEGER NOT NULL REFERENCES "Friendship" ("id")
);

CREATE INDEX "idx_chatmessage__involver" ON "ChatMessage" ("involver");

CREATE INDEX "idx_chatmessage__speaker" ON "ChatMessage" ("speaker");

CREATE TABLE "FriendListContent" (
  "id" INTEGER PRIMARY KEY AUTOINCREMENT,
  "list_id" INTEGER NOT NULL REFERENCES "FriendList" ("id"),
  "friendship" INTEGER NOT NULL REFERENCES "Friendship" ("id")
);

CREATE INDEX "idx_friendlistcontent__friendship" ON "FriendListContent" ("friendship");

CREATE INDEX "idx_friendlistcontent__list_id" ON "FriendListContent" ("list_id");

CREATE TABLE "HatePost" (
  "id" INTEGER PRIMARY KEY AUTOINCREMENT,
  "creater" INTEGER NOT NULL REFERENCES "User" ("id"),
  "visibility" INTEGER NOT NULL REFERENCES "FriendList" ("id"),
  "content" TEXT NOT NULL,
  "time" DATETIME NOT NULL
);

CREATE INDEX "idx_hatepost__creater" ON "HatePost" ("creater");

CREATE INDEX "idx_hatepost__visibility" ON "HatePost" ("visibility");

CREATE TABLE "Post" (
  "id" INTEGER PRIMARY KEY AUTOINCREMENT,
  "creater" INTEGER NOT NULL REFERENCES "User" ("id"),
  "visibility" INTEGER NOT NULL REFERENCES "FriendList" ("id"),
  "content" TEXT NOT NULL,
  "time" DATETIME NOT NULL
);

CREATE INDEX "idx_post__creater" ON "Post" ("creater");

CREATE INDEX "idx_post__visibility" ON "Post" ("visibility");

CREATE TABLE "Like" (
  "id" INTEGER PRIMARY KEY AUTOINCREMENT,
  "user" INTEGER NOT NULL REFERENCES "User" ("id"),
  "post" INTEGER NOT NULL REFERENCES "Post" ("id"),
  "time" DATETIME NOT NULL
);

CREATE INDEX "idx_like__post" ON "Like" ("post");

CREATE INDEX "idx_like__user" ON "Like" ("user");

CREATE TABLE "Response" (
  "id" INTEGER PRIMARY KEY AUTOINCREMENT,
  "user" INTEGER NOT NULL REFERENCES "User" ("id"),
  "post" INTEGER NOT NULL REFERENCES "Post" ("id"),
  "time" DATETIME NOT NULL,
  "content" TEXT NOT NULL
);

CREATE INDEX "idx_response__post" ON "Response" ("post");

CREATE INDEX "idx_response__user" ON "Response" ("user");

CREATE TABLE "Session" (
  "id" INTEGER PRIMARY KEY AUTOINCREMENT,
  "key" TEXT UNIQUE NOT NULL,
  "create_time" DATETIME NOT NULL,
  "expire_time" DATETIME,
  "device_info" TEXT NOT NULL,
  "data" TEXT NOT NULL,
  "login_as" INTEGER REFERENCES "User" ("id")
);

CREATE INDEX "idx_session__login_as" ON "Session" ("login_as")
```