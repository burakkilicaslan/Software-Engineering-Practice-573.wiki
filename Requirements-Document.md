## 1. Introduction

Bsharing is a website and provides a platform which people can share their experiences, hobbies, knowledges or moments.

## 2. Business Requirements 

Target of this project is that gathering people who have different interests and knowledges  thanks to this platform, they will be able to share these experiences and knowledges. Besides people who have same interests can be chance of communicate each other.

## 3. User Requirements

Which features and how many roles there are in the system are described in use-case table.

**Use-Case Table:**
***

| Req.No | Role | Feature | Feature Description | 
|-------------|-------------|------------|------------| 
| 1.1 | Builder/ Normal User | Register&Login | Anybody shall be able to register website with validate e-mail and password. Users should login with their username and password.| 
| 1.2 | Builder |Content Management | All Users shall be able to create communities in order to share knowledges, hobbies, moments etc.|
| 1.3 | Builder/ Normal User |Join Communities and Post| Users shall be able to join any community without limited. They shall be able to share posts in communities which are defined by other users and comment on posts.|
| 1.4 | Builder/ Normal User/ Public | Homepage | Joining communities, posts and users should be placed on homepage. For public users, top topic communities, posts and builders should be placed.  |
| 1.5 | Builder/ Normal User |User Dashboard | Users shall be able to manage their informations, posts or actiManavities in the system.|


## 4. Functional Requirements

### 4.1. Register&Login

* 4.1.1. When anybody want to register system, he/she shall enter name, surname, e-mail, username and password.
* 4.1.2. System shall check username whether another user has or not.
* 4.1.3. System shall validate that e-mail is  send an e-mail to user because of validation.
* 4.1.4. Users shall be able to login with their username and password. 
* 4.1.5. System shall check typing username and password with database. 
* 4.1.6. If result is okey, users shall be allowed to access system. If result is nok, error message is provided.
* 4.1.7. In case of forgetting username or password, users shall be able to reset their password. 

**Login Page Mockup**

![Login](https://user-images.githubusercontent.com/40141924/66716645-b82a2780-edd8-11e9-97c4-ad6863c7007c.png)

### 4.2. Content Management

4.2.1. All users shall be able to create new communities
4.2.2. Users who create new community shall describe "community name", "community description" and "community semantic tag" which is retrieved from wikidata. 
4.2.3. System shall create primitive post_types for every creating communities. 
4.2.4. Primitive post_type shall contains "post_type title", "post_type description" and "post_type semantig tag".
4.2.5. All users shall be able to join any community without any restriction. 
4.2.6. All users shall be able to create new post type under joining community with primitive post_type. 
4.2.7. All users shall be able to create new post types by adding additional custom labels to primitive post_types. 
4.2.8. Additional custom labels data types shall be "text", "URL", "audio", "e-mail", "number", "date/time", "video", "geo-location" and "image".
4.2.9. All users shall be able to define whether additional custom label is required or not. 
4.2.10. All users shall be able to add post to any post_type under communities. 
4.2.11. Communities shall 


4.2.5. Builders shall be able to set rules on labels as required or not required. Besides they shall be able to set some labels as number or combo list which is described content by builders. 
4.2.6. System should validate e-mail, URI, geolocation when users fill these labels.
4.2.7. Semantic tag label should be connected with wikidata. Builders or users shall be able to type freely this area and results come from wikidata with categories as list. They shall be able to select suitable tag in this list and rename it as they want. Selected and renamed tag should keep in database and recommendation should be according to these tags.
4.2.8. Builders shall be able to edit existing communities and post types on this communities.
4.2.9. Users who have not builders role shall be able to post according to these specifications. 
4.2.10. Users shall be able to like and comment post types on joining communities. 
4.2.11. Builders shall be able to delete their own communities and user's posts or comments. 

**Create New Community Mockup**

![Create New Community](https://user-images.githubusercontent.com/40141924/66716653-d728b980-edd8-11e9-8890-dbfdc3e7f33e.png)

**Create New Data Type Mockup**

![Create New Data Type](https://user-images.githubusercontent.com/40141924/66716662-f9bad280-edd8-11e9-9bd0-8522def97a8b.png)

### 4.3. Join Communities and Post

1. Users shall be able to search and join communities.
2. Users shall be able to post in joining communities according to primitive post type or specified post types.  
3. Builders shall be able to delete posts which are shared in their community. 
4. Users shall be able to comment below posts. 

**Create New Post Mockup**

![New Post](https://user-images.githubusercontent.com/40141924/66716670-12c38380-edd9-11e9-9865-07470dba8a3f.png)

### 4.4. Homepage 

1. Homepage contains search area, communities menu and flow area which contains users shares and posts.
2. Search area should be placed on above the page with a search bar. 
3. Users shall be able to search communities, post types, comments and users by keyword. 
4. Communities menu should be placed on right side of the page. Top 5 related communities should be showed considering user activities and best matches according to joining communities. 
5. Flow area should consist of recent posts of joining communities or top posts which are defined considering comment numbers and most views. 

**Homepage Mockup**

![Homepage](https://user-images.githubusercontent.com/40141924/66716620-7a2d0380-edd8-11e9-90e2-fac23b5c8ba8.png)

### 4.5. User Dashboard 

1. User dashboard page should consist of four category. User Profile, Following Communities, Following Users, My Posts. 
3. Users shall be able to change their informations such as username, e-mail and passwords in User Profile page. Besides they shall be able to add personal informations such as university, hobbies, job etc.
4. Users shall be able to view and edit own following communities, following users and posts.








