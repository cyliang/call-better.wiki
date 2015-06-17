# 靠杯特 Call Better

A new idea for social applications.

## Description

Call-better is inspired by many social applications such as *Facebook*, and is combined with the spirit of a series of Facebook pages named with prefix "靠北". It provides people some built-in features to express their feeling, just without the creation of extra social pages like those in Facebook. It simply has some usual features that can be seen in other social applications, and the followings are the special features with call-better.

1. Users can make normal posts or hating posts.
2. Each post comes along with a friend list.
3. A normal post can only be seen by users in its friend list.
4. A hating post is guaranteed to be seen by those users in its friend list.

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