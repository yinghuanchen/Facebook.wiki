Components are organized as follow: 
* `Root` 
   * `App`
       * `NavSideBar`
       * (main components go here) 
       * `Footer` 

The following frontend routes, defined in `App`, will render the components between `NavSideBar` and `Footer`  
 * `/`
    * Splash 
        * Login Form (Session Form)
        * Sign up Form (Session Form) 
* `/newsfeed` 
     * Post Form 
     * Post Index 
         * Comment Index
         * Comment Form
* `users/:userId`
     * User's Profile Form  
     * Post Form 
     * Post Index 
         * Comment Index
         * Comment Form 
* `users/:userId/users` 
     * User's Index (showing User's friends) 
* `posts/:postId` 
     * Post Show
* `posts/:postId/edit` 
     * Post Update 


