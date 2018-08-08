```
{
  entities: {
    projects: {
      91:{
        id: 91,
        title: 'some title',
        author: 'user_name',
        userId: 1,
      }
    },
    steps: {
      131:{
        projectId: 91,
        stepIndex: 1,
        title: "Resource Gathering"
        body: 'First make sure you have acquired the right resources'
      }
      132:{
        projectId: 91,
        stepIndex: 2,
        title: "Put the resources together"
        body: 'This step is self explanatory'
      }
    },
    comments: {
      124: {
        id: 124,
        projectId: 91,
        userId: 85,
        body: 'Wow, this looks great!',
        parentCommentId: null,
        createdAt: 01/01/2010
      },
      125: {
        id: 125,
        projectId: 91,
        userId: 105,
        body: 'i think it could have looked better...',
        parentCommentId: 124,
        createdAt: 01/01/2010
      }
    },
    users: {
      1: {
        id: 1,
        userName: 'iluvDiy',
        imgUrl: 'some/url/to/img/storage'
      }    
    }
  },
  ui: {
    loading: false;
  },
  session: {
    currentUserId: 91
  },
  errors: {
    login: ["Username field cant be blank", "Password field cant be blank"],
    projectForm: ["Project needs a title", "Project needs at least one step"],
    session: ["No current user!"],
  }
}
```
