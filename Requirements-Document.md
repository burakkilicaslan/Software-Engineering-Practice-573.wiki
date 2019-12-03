## 1. Introduction

Bsharing is a website and provides a platform which people can share their experiences, hobbies, knowledges or moments.

## 2. Business Requirements 

Target of this project is that gathering people who have different interests and knowledges  thanks to this platform, they will be able to share these experiences and knowledges. Besides people who have same interests can be chance of communicate each other.

## 3. User/Functional Requirements

### 3.1. Register&Login

* 3.1.1. When anybody want to register system, he/she shall enter name, surname, e-mail, username and password.
* 3.1.2. System shall check username whether another user has or not.
* 3.1.3. System shall validate that e-mail is  send an e-mail to user because of validation.
* 3.1.4. Users shall be able to login with their username and password. 
* 3.1.5. System shall check typing username and password with database. 
* 3.1.6. If result is okey, users shall be allowed to access system. If result is nok, error message is provided.
* 3.1.7. In case of forgetting username or password, users shall be able to reset their password. 

**Login Page Mockup**

![Login](https://user-images.githubusercontent.com/40141924/66716645-b82a2780-edd8-11e9-97c4-ad6863c7007c.png)

### 3.2. Content Management

* 3.2.1. All users shall be able to create new communities
* 3.2.2. Users who create new community shall describe "community name", "community description" and "community semantic tag" which is retrieved from wikidata. 
* 3.2.3. System shall create primitive post_types for every creating communities. 
* 3.2.4. Primitive post_type shall contains "post_type title", "post_type description" and "post_type semantig tag".
* 3.2.5. All users shall be able to join any community without any restriction. 
* 3.2.6. All users shall be able to create new post type under joining community with primitive post_type. 
* 3.2.7. All users shall be able to create new post types by adding additional custom labels to primitive post_types. 
* 3.2.8. Additional custom labels data types shall be "text", "URL", "audio", "e-mail", "number", "date/time", "video", "geo-location" and "image".
* 3.2.9. All users shall be able to define whether additional custom label is required or not. 
* 3.2.10. All users shall be able to add post to any post_type under communities. 
* 3.2.11. Communities shall be able to edited on by their builders 
* 3.2.12. Post_Types shall be able to edited on by their builders 
* 3.2.13. Posts shall be able to edited on by their builders 
* 3.2.14. Communities shall be able to deleted on by their builders 
* 3.2.15. Post_Types shall be able to deleted on by their builders 
* 3.2.16. Posts shall be able to deleted on by their builders 

**Create New Community Mockup**

![Create New Community](https://user-images.githubusercontent.com/40141924/66716653-d728b980-edd8-11e9-8890-dbfdc3e7f33e.png)

**Create New Data Type Mockup**

![Create New Data Type](https://user-images.githubusercontent.com/40141924/66716662-f9bad280-edd8-11e9-9bd0-8522def97a8b.png)


**Create New Post Mockup**

![New Post](https://user-images.githubusercontent.com/40141924/66716670-12c38380-edd9-11e9-9865-07470dba8a3f.png)


**Homepage Mockup**

![Homepage](https://user-images.githubusercontent.com/40141924/66716620-7a2d0380-edd8-11e9-90e2-fac23b5c8ba8.png)








