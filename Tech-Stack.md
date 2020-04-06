The following is an overview of the Tech Stack for this application: 
1. **Vue front end**
 * Design- Vuetify and Bootstrap were the two main component frameworks used to design the front end of CONNECTeD.
 * Vue Router- To handle transitions between pages Vue Router was used, which is the official router for Vue.js. In CONNECTeD, the routes were defined in the **index.js** file. Here is an example: <br />
```
{
    path: "/search",
    name: "search",
    component: () =>
      import(/* webpackChunkName: "search" */ "../views/Search.vue")
}
```
This defines the route to the **Search page**  i.e. if this url is visited on the browser then the **Search.vue** file should be rendered on this page where the user can search for projects.<br />
 * Vuex- It's a state management pattern that serves as a centralized store in an application. CONNECTeD uses Vuex to store logged in user data. Here is an example on how to access a Vuex state in a component and call a Vuex defined action.<br />
`form.append("userid", this.$store.state.user.id);`<br />
This is in the **PostProjects.vue** file. The statement assigns the **id** of the user (fetched from the store) to **userid**, and appends it to the form.<br />
```
logOut(){
      this.$store.dispatch('loggedOut')
    }
```
This is in the **NavBar.vue** file. It calls the **loggedOut** action from the store to log the user out by clearing the logged in information of the user, and setting the **utorid** cookie to null.<br />

2. **Express Backend**
 *  create different controllers to organize routes (profile, redirects, projects)
 *       Name each controller Class and its purpose
 *   Sequelize is our database manager that allows us to update and search our database (We have an in-depth sequelize page we can link to)
