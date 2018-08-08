Routes and Components
# Frontend Routes
Components Structure:
* `Root` 
  * `App`
    * `NavBar`
      * `CreateProjectButton`
    * (Page Loaded)
    * `FooterBar`

Routes will render components at the (Page Loaded) section.
* `/`
    * `SplashPage` (Search for Projects)
* `/login`
    * `SessionForm`
* `/signup`
    * `SessionForm`
* `/projects/new`
  * `ProjectForm`
    * `ProjectStep`
* `/projects/:id`
    * `ProjectContainer`
        * `ProjectStepsContainer`
          * `ProjectStep`
        * `CommentForm`
* `/search/:search+term`
    * `ProjectsIndex`

## Components
* NavBar - Has search field, button for home, displays user image
* FooterBar - contains links to website information
* SplashPage - loads search prompt
* SessionForm - LogIn/SignUp form for sessions
* ProjectForm - Form for creating a project. contains textfields
* ProjectStep - Component specifically for a single step
* ProjectContainer - component to render the project's details
* ProjectStepsContainer - component rendering all project steps
* CommentForm - Form component to comment submission
* ProjectsIndex - renders searched projects 


    
