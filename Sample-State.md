```
{
  entities: {
    projects: {
      91:{
        id: 91,
        title: 'some title',
        author: 'user_name',
        author_id: 1,
        featured: false,
        views: 4,
      }
    },
    project_steps: {
      91:{
        project_id: 91,
        body: 'step 1: find appropriate materials. 'step 2: gain world dominance...'
      }

    },
    comments: {
      124: {
        id: 124,
        project_id: 91,
        author_id: 85,
        body: 'Wow, this looks great!',
        upvotes: 10,
        parent_id: null,
        date_created: 01/01/2010
      },
      125: {
        id: 125,
        project_id: 91,
        author_id: 105,
        body: 'i think it could have looked better...',
        upvotes: -10,
        parent_id: 124,
        date_created: 01/01/2010
      }
    },
    users: {
      1: {
        id: 1,
        username: 'idy',
        projects: [1,5,91],
        img_url: 'www.google.com/puppy/pict1'
      }    
    },
    ui: {
      image_loading: false;
      pdf_download_option: true;
    }
  }
}
```
