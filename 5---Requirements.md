## Functional Requirements

### Registration and Login

* As a user, I want to register by choosing my own credentials, so that I can use the application.

* As a user, I want to login to the application, so that I can access my personal space.

* As a user, I want to logout from the application, so that I can be sure someone else using the same computer cannot access my private space.

* As a user, I want to be able to set my password if I forget it, so that I can keep accessing my personal space.

### User

* As a user, I want to access my profile, so that I can change my username, email address and profile picture.

* As a user, I want to follow the desired users on the platform, so that I can see their posts on my personal space.

* As a user, I want to unfollow the desired users on the platform, so that I will not see their posts on my personal space.

* As a user, I want to filter out the posts of a specific user, so that I can see the posts of desired user in a grouped way.

### Posts

* As a user, I want to write a post, so that I can share an information with other users about the topic I want.

* As a user, I want to edit any post that I have shared in the past, so that I can correct the content of my post.

* As a user, I want to delete any post that I have shared in the past, so that I can remove a content that I don't want to be present.

* As a user, I want to add external web urls to my posts, so that my posts can direct users of the platform to the related content.

* As a user, I want to edit external web urls of my posts, so that I can change the url if I made a mistake or I found a more appropriate web page.

* As a user, I want to add some tags for my posts, so that my posts can be filtered out by specifiying the tags on it.

* As a user, I want to edit tags of my posts, so that my posts can be filtered out by specifiying the desired tags on it.

* As a user, I want to save a specific post, so that I can take a look at it later.

* As a user, I want to unsave a specific post, so that I can keep my saved posts space neat.

* As a user, I want to see the preview of the shared urls on the platform, so that I can see if the link will direct me to a web page that is worth visiting.

* As a user, I want to give my comments to the desired posts, so that others can see my opinion about the topic.

### Space and Homepage

* As a user, I want to see the posts of the users that I follow, so that I will not be distracted by the posts that I am not interested in.

* As a user, I want to see the posts recently shared by all users, so that I will be able to catch up with the popular topics.

* As a user, I want to filter out the posts of a specific user, so that I will be able to see the desired user's posts in a grouped way.

* As a user, I want to reach my saved posts, so that I don't forget something important for me.

* As a user, I want to filter out the posts with respect to a desired tag, so that I will be able to see the posts about similar topics together.

* As a user, I want to search for the posts including a desired keyword, so that I will be able to filter out the posts having a specific keyword.

* As a user, I want to see other's comments on the shared posts, so that I can read what others think about the topic.

* As a user, I want to like / unlike a post, so that I can encourage other users about sharing valuable content and enable users of the platform to be aware of valuable sharings.


## Non-functional Requirements

* Passwords shall be kept encrypted in the database, so that anyone cannot reach users' passwords even if a data leak occurs.

* The application shall be dockerized, so that it can be deployed and run on any platform easily.

* The application shall be deployed to cloud and assigned a public IP, so that it can be reachable over internet.

* Error logs shall be tracked in the system, so that the developer can investigate any problem that occurs in the system.

* Daily register, login, post counts shall be reachable, so that the succeess of the the app can be tracked.