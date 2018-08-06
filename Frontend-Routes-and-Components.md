Routes and Components
# Frontend Routes
Components Structure:
* `Root` 
  * `App`
    * `NavBar`
    * (Page Loaded Here)
    * `FooterBar`

Routes for the frontend
* `/`
    * Splash Page
* `/login`
    * `SessionForm`
* `/signup`
    * `SessionForm`
* `/member/:username`
    * `UserPage`
        * `UserFeed`
* `/id/:project_name`
    * `ProjectNavBar`
    * `ProjectPage`
        * `CommentForm`
        * `CommentsFeed`
* `/howto/:search+term`
    * `SearchBar`
    * `ProjectIndex`

    
