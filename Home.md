# 靠杯特 Call Better

A new idea for social applications.

## Description

Call-better is inspired by many social applications such as *Facebook*, and is combined with the spirit of a series of Facebook pages named with prefix "靠北". It provides people some built-in features to express their feeling, just without the creation of extra social pages like those in Facebook. It simply has some usual features that can be seen in other social applications, and the followings are the special features with call-better.

1. Users can make posts along with two friend lists, a visible list and a must-see list.
2. Friends in the visible list can see the post on their own wall.
3. Friends in the must-see list are guaranteed to see the post.
The above let users ensure that those they speak ill of will see what they complain about.

## Features

### On development

- Friendship: User can make friends with other users.
- Chat: User can chat with its friends.
- Post: User can make posts.
- Hating posts: User can make hating posts.
- Wall: A place for each user to view posts that are allowed or intent by other users to see.

## Usage and API

Call-better server communicates clients by **RESTful API**, **socket**, and **Websocket**. Please refer the usage here.

## Implementation

### Server

The **RESTful server** is constructed on the PHP framework [CodeIgniter](http://www.codeigniter.com/), an MVC website framework, along with its library [CodeIgniter Rest Server](https://github.com/chriskacerguis/codeigniter-restserver).
- [Database design](database-model)
- Model
- Controller

The **socket and Websocket server**, for chat server, is constructed on the Python framework [Tornado](http://www.tornadoweb.org/).

Please refer the details here.

### Client

- Android app: Please refer here.
- Web page: Not in the developing schedule.