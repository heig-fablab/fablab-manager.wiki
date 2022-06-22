# RBAC (Role-Based Access Control)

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
* devices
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


### Files

| roles  | show | store | update | delete |
|--------|------|-------|--------|--------|
| admin  | x    | x     | x      | x      |
| client | x    | x     | x      | x      |
| worker | x    |       |        |        |

### Jobs

#### API methods
| roles    | index | show | store | update | delete |
|----------|-------|------|-------|--------|--------|
| admin    | x     | x    | x     | x      | x      |
| client   |       | x    | x     |        |        |
| worker   |       |      |       |        |        |

#### Other methods
| roles    | assign a worker | get all user's job | get all client's job | get all worker's job |
|----------|-----------------|--------------------|----------------------|----------------------|
| admin    | x               | x                  | x                    | x                    |
| client   |                 |                    |                      |                      |
| worker   |                 |                    |                      |                      |

| roles    | assign a worker | update status | update rating | update notifications |
|----------|-----------------|---------------|---------------|----------------------|
| admin    | x               | x             | x             | x                    |
| client   |                 |               | x             | x                    |
| worker   | x               | x             |               | x                    |

### Messages

| roles    | index | show | store |
|----------|-------|------|-------|
| admin    | x     | x    | x     |
| client   |       | x    | x     |
| worker   |       | x    | x     |

### Users

| roles    | index | show | store | update | delete | logout |
|----------|-------|------|-------|--------|--------|--------|
| admin    | x     | x    | x     | x      | x      | x      |
| client   |       | x    |       |        |        | x      |
| worker   |       | x    |       |        |        | x      |

### Admin routes

#### Devices

| roles  | index | show | store | update | delete |
|--------|-------|------|-------|--------|--------|
| admin  | x     | x    | x     | x      | x      |
| client |       |      |       |        |        |
| worker |       |      |       |        |        |

#### File Types

| roles    | index | show | store | update | delete |
|----------|-------|------|-------|--------|--------|
| admin    | x     | x    | x     | x      | x      |
| client   |       |      |       |        |        |
| worker   |       |      |       |        |        |

#### Job Categories

| roles    | index | show | store | update | delete |
|----------|-------|------|-------|--------|--------|
| admin    | x     | x    | x     | x      | x      |
| client   |       |      |       |        |        |
| worker   |       |      |       |        |        |