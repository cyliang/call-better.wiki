# Database Model

For the database design, we use [Ponyorm (Entity Relationship Diagram Creator)](https://editor.ponyorm.com) to draw the **ER model** and let Ponyorm help produce the **SQL** to create database schema.

## The Ponyorm Project

The project can be found at <https://editor.ponyorm.com/user/cyliang/CallBetter>.

## The ER-Model

![](http://i.imgur.com/v8tOYlD.png?1)

## The SQL (MySQL)

``` SQL
CREATE TABLE `user` (
  `id` INTEGER PRIMARY KEY AUTO_INCREMENT,
  `name` VARCHAR(255) NOT NULL,
  `birthday` DATE,
  `sex` BOOLEAN NOT NULL,
  `register_time` DATETIME NOT NULL,
  `email` VARCHAR(255) UNIQUE NOT NULL,
  `password` VARCHAR(255) NOT NULL
);

CREATE TABLE `friendlist` (
  `id` INTEGER PRIMARY KEY AUTO_INCREMENT,
  `creater` INTEGER NOT NULL,
  `name` VARCHAR(255),
  `last_modify` DATETIME NOT NULL
);

CREATE INDEX `idx_friendlist__creater` ON `friendlist` (`creater`);

ALTER TABLE `friendlist` ADD CONSTRAINT `fk_friendlist__creater` FOREIGN KEY (`creater`) REFERENCES `user` (`id`);

CREATE TABLE `friendship` (
  `id` INTEGER PRIMARY KEY AUTO_INCREMENT,
  `create_time` DATETIME NOT NULL,
  `user1` INTEGER NOT NULL,
  `user2` INTEGER NOT NULL,
  `accepted` BOOLEAN NOT NULL
);

CREATE INDEX `idx_friendship__user1` ON `friendship` (`user1`);

CREATE INDEX `idx_friendship__user2` ON `friendship` (`user2`);

ALTER TABLE `friendship` ADD CONSTRAINT `fk_friendship__user1` FOREIGN KEY (`user1`) REFERENCES `user` (`id`);

ALTER TABLE `friendship` ADD CONSTRAINT `fk_friendship__user2` FOREIGN KEY (`user2`) REFERENCES `user` (`id`);

CREATE TABLE `chatmessage` (
  `id` INTEGER PRIMARY KEY AUTO_INCREMENT,
  `time` DATETIME NOT NULL,
  `content` LONGTEXT NOT NULL,
  `speaker` INTEGER NOT NULL,
  `involver` INTEGER NOT NULL
);

CREATE INDEX `idx_chatmessage__involver` ON `chatmessage` (`involver`);

CREATE INDEX `idx_chatmessage__speaker` ON `chatmessage` (`speaker`);

ALTER TABLE `chatmessage` ADD CONSTRAINT `fk_chatmessage__involver` FOREIGN KEY (`involver`) REFERENCES `friendship` (`id`);

ALTER TABLE `chatmessage` ADD CONSTRAINT `fk_chatmessage__speaker` FOREIGN KEY (`speaker`) REFERENCES `user` (`id`);

CREATE TABLE `friendlistcontent` (
  `id` INTEGER PRIMARY KEY AUTO_INCREMENT,
  `list_id` INTEGER NOT NULL,
  `friendship` INTEGER NOT NULL
);

CREATE INDEX `idx_friendlistcontent__friendship` ON `friendlistcontent` (`friendship`);

CREATE INDEX `idx_friendlistcontent__list_id` ON `friendlistcontent` (`list_id`);

ALTER TABLE `friendlistcontent` ADD CONSTRAINT `fk_friendlistcontent__friendship` FOREIGN KEY (`friendship`) REFERENCES `friendship` (`id`);

ALTER TABLE `friendlistcontent` ADD CONSTRAINT `fk_friendlistcontent__list_id` FOREIGN KEY (`list_id`) REFERENCES `friendlist` (`id`);

CREATE TABLE `post` (
  `id` INTEGER PRIMARY KEY AUTO_INCREMENT,
  `creater` INTEGER NOT NULL,
  `visibility` INTEGER NOT NULL,
  `must_see` INTEGER NOT NULL,
  `content` LONGTEXT NOT NULL,
  `time` DATETIME NOT NULL
);

CREATE INDEX `idx_post__creater` ON `post` (`creater`);

CREATE INDEX `idx_post__must_see` ON `post` (`must_see`);

CREATE INDEX `idx_post__visibility` ON `post` (`visibility`);

ALTER TABLE `post` ADD CONSTRAINT `fk_post__creater` FOREIGN KEY (`creater`) REFERENCES `user` (`id`);

ALTER TABLE `post` ADD CONSTRAINT `fk_post__must_see` FOREIGN KEY (`must_see`) REFERENCES `friendship` (`id`);

ALTER TABLE `post` ADD CONSTRAINT `fk_post__visibility` FOREIGN KEY (`visibility`) REFERENCES `friendlist` (`id`);

CREATE TABLE `like` (
  `id` INTEGER PRIMARY KEY AUTO_INCREMENT,
  `user` INTEGER NOT NULL,
  `post` INTEGER NOT NULL,
  `time` DATETIME NOT NULL
);

CREATE INDEX `idx_like__post` ON `like` (`post`);

CREATE INDEX `idx_like__user` ON `like` (`user`);

ALTER TABLE `like` ADD CONSTRAINT `fk_like__post` FOREIGN KEY (`post`) REFERENCES `post` (`id`);

ALTER TABLE `like` ADD CONSTRAINT `fk_like__user` FOREIGN KEY (`user`) REFERENCES `user` (`id`);

CREATE TABLE `response` (
  `id` INTEGER PRIMARY KEY AUTO_INCREMENT,
  `user` INTEGER NOT NULL,
  `post` INTEGER NOT NULL,
  `time` DATETIME NOT NULL,
  `content` LONGTEXT NOT NULL
);

CREATE INDEX `idx_response__post` ON `response` (`post`);

CREATE INDEX `idx_response__user` ON `response` (`user`);

ALTER TABLE `response` ADD CONSTRAINT `fk_response__post` FOREIGN KEY (`post`) REFERENCES `post` (`id`);

ALTER TABLE `response` ADD CONSTRAINT `fk_response__user` FOREIGN KEY (`user`) REFERENCES `user` (`id`);

CREATE TABLE `session` (
  `id` INTEGER PRIMARY KEY AUTO_INCREMENT,
  `key` VARCHAR(255) UNIQUE NOT NULL,
  `create_time` DATETIME NOT NULL,
  `expire_time` DATETIME,
  `device_info` VARCHAR(255) NOT NULL,
  `data` LONGTEXT NOT NULL,
  `login_as` INTEGER
);

CREATE INDEX `idx_session__login_as` ON `session` (`login_as`);

ALTER TABLE `session` ADD CONSTRAINT `fk_session__login_as` FOREIGN KEY (`login_as`) REFERENCES `user` (`id`)
```