
# System Architecture 

The system architecture of our project is shown in Figures 1.1 and 1.2. The static diagram provides an abstract view of the structural components of the application and relations between them, while the dynamic view demonstrates the logic stream of specific actions related to posts of both general user and admin. Both are structured with three layers, which will be described in detail later. 

 

## Static System Architecture 

The system architecture for our system is broken into three distinct layers: Interface, Application Logic, and database layer. This Static System Architecture demonstrates the high-level process of an event that is triggered by a user. 

### Interface Layer 

The Interface layer is the entry point for our users to interact with the system. This layer contains the different possible interfaces that a user could be on while on the website. Depending on the specific interface that the user is interacting with it will cause a different call to the deeper layers resulting in unique responses for each interface. Each interface is distinct from the other interfaces as they each serve a unique purpose. However, their logic can be abstracted and be grouped into four distinct logic operations in the Application Logic layer. Each interface provides a unique service according to their name and all perform similar logic calls to unique sections in the database which is what allows each interface to provide a unique service. 

 

### Application Logic Layer 

The Application logic layer handles all the events caused in the interface layer and process request to and from the database layer. This layer is separated into two sections: customer section and the admin section.  

 

The customer section describes the logic that any regular user is able to invoke. The customer can be on any interface but only invoke the “Searches” and “Get web content” components. For every interface a regular user invokes the “Get web content” component. This is the most general logic that any user goes through to view and interact with each interface. The “Searches” component will handle any query that the regular user has such as looking for a specific post on the website or a specific event on the calendar interface. 

 

The admin section of the Application Logic layer must go through “Authentication” component first. By authenticating the admin is then allowed to access the ability to modify data to the service. This modification is handled through the “Upload/edit/delete content” component which modifies the respective section in the database depending on the event the admin creates in the interface layer. 

 

The application layer functions apply the Open Closed principle of SOLID as the functions are closed to modification. However, any new component in the interface layer can utilize the functions in the application layer allowing for extension. This will allow in new features in the interface layer to utilize previous functions without code replication. 

 

### Database Layer 

The Database Layer represents the data that the service holds and returns back to the users. The major role of this layer is to provide Authentication to the admin users and store data for regular users to view.  

 

The data is stored into the Firebase service more specifically known as FireStore which stores and provides data in real-time. In addition to storing data Firebase offers authentication of users which stores login credentials to separate regular users from admin users. 


## Dynamic System Architecture 

In our website, there are two types of users, general user and administrator. General users can only read the data from the database, while admin can both read and write data.

When a general user opens our website, he/she clicks on the “Post” on the left side of the navigation bar. The interface requests the post section page. To show the page, the application will request all the post data from the database, and the database will return all the data. The application then displays the data fields within a page and delivers the page to the current interface. If the user wants to see more details about one post, he/she clicks the post either by cover image or the title, then the interface will request a complete specific post page from the application, the application locales the related data and display it on the page and return the page on the interface. 

 

On the contrary, if the user is admin, he/she will first enter admin credentials in the admin login page. The interface will send the input to the application logic and the application will verify the data with the database. As admin credential being verified in the database, the user credential will be stored in the application logic for future admin access, and the application will load the admin portal page to the current interface. As an admin, he/she then presses the “create post” button on the portal. The interface will ask the application to create a post, where new data will be sent to the database. When the post editing is done, the success code is returned from the database all the way back to admin to notify the completeness of the posting process. 

