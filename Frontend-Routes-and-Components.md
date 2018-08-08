Routes and Components
# Frontend Routes
Components Structure:
* `Root` 
  * `App`
    * `NavBar`
      * `CreateProjectButton`
    * (Page Loaded Here)
    * `FooterBar`

Routes for the frontend
* `/`
    * Splash Page (Search for Projects)
* `/login`
    * `SessionForm`
* `/signup`
    * `SessionForm`
* `/id/:projectTitle`
    * `ProjectNavBar`
    * `ProjectPage`
        * `CommentForm`
        * `CommentsFeed`
* `/howto/:search+term`
    * `SearchBar`
    * `ProjectIndex`

    
