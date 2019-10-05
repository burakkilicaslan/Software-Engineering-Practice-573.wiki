## 1. Introduction

Bsharing is a website and provides a platform which people can share their experiences, hobbies, knowledges or moments.

## 2. Business Requirements 

Target of this project is gathering people in one platform and enable to them easy communication. 

Everybody have different interests and knowledges and thanks to this platform, they will be able to share these experiences. Besides people who have same interests can be chance of communicate each other. 

There is no aim of earning money yet.

## 3. User Requirements

Which features and how many roles there are in the system are described in use-case table.

**Use-Case Table:**
***

| Req.No | Role | Feature | Feature Description | 
|-------------|-------------|------------|------------| 
| 1.1 | Builder/ Normal User | Register | Anybody shall be able to register website with validate e-mail and password. | 
| 1.2 | Builder/ Normal User |Login | Users should login with their username and password. |
| 1.3 | Builder/ Normal User/ Public | Homepage | System homepage contains search area, contents menu and flow area which contains users shares and posts. Flows should be specialized to users according to interests, following communities etc. |
| 1.4 | Builder/ Normal User/ Public |Search Page | Users shall be able to search posts, communities, contents and other users. When they enter what they want to search, results should be listed according to these four categories. |
| 1.5 | Builder/ Normal User |User Dashboard | User dashboard page consist of five category. User Profile, Following Communities, Following Users, My Posts and My Events. Users shall be able to change their informations in User Profile page, They shall be able to view and edit their following communities, users, posts and events. Events page should be viewed and opened just by builders role.|
| 1.6 | Builder | Create New Community | Users who have community builder role shall be able to crate new community. |
| 1.7 | Builder | Create New Content | Builders shall be able to create new forms to the communities. They shall be able to define labels and areas in the forms and edit. Basically, image, audio, video, text, e-mail, tel, URI, Date areas should be provided. |

## 4. Functional Requirements

### 4.1. Register 

1. When anybody want to register system, he/she should enter name, surname, e-mail, username and password.
2. System should check username whether another user has or not.
3. After that, system should send an e-mail to user because of validation.
4. User should open e-mail and validate account to complete registration successfully.

### 4.2. Login 

1. Users should login with their username and password. 
2. System should check typing username and password with database. 
3. If result is okey, users are allowed to access system. If result is nok, error message is provided.
4. In case of forgetting username or password, users shall be able to use "I don't remember my username or password" link and providing enter their e-mail address.
5. System send an e-mail which contains their username and a link to reset their informations. By clicking this link, users shall be able to reset their password.

### 4.3. Homepage 

1. Homepage contains search area, contents menu and flow area which contains users shares and posts.
2. Search area should be placed above the page with a search bar. Users shall be able to search just typing and results should be listed 

Users shall be able to search posts, communities, contents and other users. When they enter what they want to search, results should be listed according to these four categories. |
 Flows should be specialized to users according to interests, following communities etc.
2. System should check typing username and password with database. 
3. If result is okey, users are allowed to access system. If result is nok, error message is provided.
4. In case of forgetting username or password, users shall be able to use "I don't remember my username or password" link and providing enter their e-mail address.
5. System send an e-mail which contains their username and a link to reset their informations. By clicking this link, users shall be able to reset their password.