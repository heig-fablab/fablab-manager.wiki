## Roles
* admin
* client
* worker
* validator (not implemented)

by definition, worker and validator can be seen as interface.

it gives a diagram like this:

![](roles-diagram.png)

Here are some precision:
* Client role is given to **everyone**
* Admin has **all rights**

### Anonymous users
Anonymous users doesn't have access to any resource except the authentification protocol.

## Routes
* files
* file types
* job categories
* jobs
* messages
* users

## Access by route and actions

### API methods
name used for classical methods:

| method | path  | name   |
|--------|-------|--------|
| GET    | /     | index  |
| GET    | /{id} | show   |
| POST   | /     | store  |
| PUT    | /     | update |
| DELETE | /{id} | delete |


### Legend
x = indicate that the role can access the route \
j / u / m = indicate that can the role access the route with certain conditions (often be part of the job related)

### Files

| roles  | show | store | update | delete |
|--------|------|-------|--------|--------|
| admin  | x    | x     | x      | x      |
| client | j    | j     | j      | j      |
| worker | j    |       |        |        |

j = To perform these actions, client / worker must be part of the job related to the file. 
* For only client actions, he must be part as client.

### Jobs

#### API methods
| roles    | index | show | store | update | delete |
|----------|-------|------|-------|--------|--------|
| admin    | x     | x    | x     | x      | x      |
| client   |       | j    | x     | j      | j      |
| worker   |       | j    |       |        |        |

j = To perform these actions, client / worker must be part of the job.
* For only client actions, he must be part as client.

#### Other methods
| roles    | get unassigned jobs | get all user's jobs | get all client's jobs | get all worker's jobs |
|----------|---------------------|---------------------|-----------------------|-----------------------|
| admin    | x                   | x                   | x                     | x                     |
| client   |                     | u                   | u                     |                       |
| worker   | x                   | u                   |                       | u                     |

u = To perform these actions, client / worker must be the same user as doing the request.

| roles    | assign a worker | update status | update rating | update notifications |
|----------|-----------------|---------------|---------------|----------------------|
| admin    | x               | x             | x             | x                    |
| client   |                 |               | j             | j u                  |
| worker   | j               | j             |               | j u                  |

j = To perform these actions, client / worker must be part of the job.
* For only client actions, he must be part as client.
* For only workers actions, he must be part as worker.

u = To perform these actions, client / worker must be the same user as doing the request.

### Messages

| roles    | index | show | store |
|----------|-------|------|-------|
| admin    | x     | x    | x     |
| client   |       | m    | j s   |
| worker   |       | m    | j s   |

m = To perform these actions, client / worker must be part of the message (as sender or receiver). \
j = To perform these actions, client / worker must be part of the job related to the message.
s = To perform these actions, client / worker must be the sender of the message.

### Users

| roles    | index | show | store | update | delete | update email notifications |
|----------|-------|------|-------|--------|--------|----------------------------|
| admin    | x     | x    | x     | x      | x      | x                          |
| client   |       | u    |       |        |        | u                          |
| worker   |       | u    |       |        |        | u                          |

u = To perform these actions, client / worker must be the same user as doing the request.

### Job Categories

| roles    | index | show | store | update | delete | image |
|----------|-------|------|-------|--------|--------|-------|
| admin    | x     | x    | x     | x      | x      | x     |
| client   | x     | x    |       |        |        | x     |
| worker   | x     | x    |       |        |        | x     |

### Admin routes
Only admin can perform action on these routes.

Routes that follow this rule:
* File Types

They all follow this array of rules:

| roles  | index | show | store | update | delete |
|--------|-------|------|-------|--------|--------|
| admin  | x     | x    | x     | x      | x      |
| client |       |      |       |        |        |
| worker |       |      |       |        |        |
