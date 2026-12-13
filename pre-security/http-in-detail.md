# HTTP in Detail

**Path:** Pre Security (SEC0)
**Status:** Completed
**Date completed:** Dec 12, 2026

## 1. Objective
Understand how HTTP works in depth — how requests and responses are structured, and how the GET, POST, PUT, and DELETE methods each work by making them myself.

## 2. Tools used
- TryHackMe in-browser lab environment
- HTTP request emulator (THM Browser)

## 3. Commands / steps taken
- Made each request type myself in the emulator and read the raw request/response:
  - **GET** `http://tryhackme.com/room` → `GET /room HTTP/1.1`, response `HTTP/1.1 200 Ok` (nginx), flag `THM{YOU'RE_IN_THE_ROOM}`.
  - **GET with URI parameter** `http://tryhackme.com/blog?id=1` → set id=1 via the parameters menu; flag `THM{YOU_FOUND_THE_BLOG}`.
  - **DELETE** `http://tryhackme.com/user/1` → user deleted, flag `THM{USER_IS_DELETED}`.
  - **PUT with body parameter** `http://tryhackme.com/user/2`, username=admin → Content-Type application/x-www-form-urlencoded, body `username=admin`; flag `THM{USER_HAS_UPDATED}`.
  - **POST with body parameters** `http://tryhackme.com/login`, username=thm, password=letmein → logged in, flag `THM{HTTP_REQUEST_MASTER}`.

## 4. Key takeaway
I learned in depth how HTTP and its request methods work. Every exchange is a request (method + path + headers + optional body) and a response (status code like 200 Ok, headers like Server and Content-Type, then the HTML body). GET retrieves data and carries parameters in the URL itself (`?id=1`), visible to anyone. POST sends data in the request body — that's how logins work, credentials in the body instead of the URL. PUT updates an existing resource (changed user 2's username to admin), and DELETE removes one. Seeing the raw requests showed exactly what's exposed: headers reveal the browser (User-Agent) and server software (nginx version), and parameters can be changed by hand — which is why trusting user-supplied parameters is dangerous.

## Screenshots
![Tasks](images/http-01-tasks.png)
![GET /room](images/http-02-get-room.png)
![GET /blog?id=1](images/http-03-get-blog.png)
![DELETE /user/1](images/http-04-delete.png)
![PUT /user/2](images/http-05-put.png)
![POST /login](images/http-06-post.png)
