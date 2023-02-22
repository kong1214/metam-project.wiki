# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.


## metam

### Create Projects

* As a logged in user, I want to be able to create new projects.
  * When I'm on any page:
    * I can submit a new project.
      * So that I can manage my tasks efficiently.

### Viewing Projects

* As a logged in user, I want to be able to view my projects.
  * When I'm on any page:
    * I can view my projects, of all statuses.

* As a logged in user, I want to be able to view a specific project and its associated tasks.
  * When I'm on the `/:project_id` page:
    * I can view the content of the project, as well as the associated tasks.


### Updating Projects

* As a logged in user, I want to be able to edit my projects by clicking the project's edit button
  * When I'm on the `/:project_id` page:
    * I can click on the edit project to make permanent changes to projects I have created.

### Deleting Projects

* As a logged in user, I want to be able to delete my projects by clicking a Delete button
  * When I'm on the `/:project_id` page:
    * I can click "Delete" to permanently delete a project

### Create Tasks

* As a logged in user, I want to be able to create new tasks.
  * When I'm on the `/:project_id` page:
    * I can create a new task.

### Viewing Tasks

* As a logged in user, I want to be able to view my projects.
  * When I'm on the `/:project_id` page:
    * I can view my tasks, of all statuses.

* As a logged in user, I want to be able to view a specific task and its status, 
  * When I'm on the `/:project_id` page:
    * I can view the content of the project, as well as the associated tasks.


### Updating Tasks

* As a logged in user, I want to be able to edit my projects by clicking the task's edit button
  * When I'm on the `/:project_id` page:
    * I can click on the edit task to make permanent changes to tasks I have created.

### Deleting Tasks

* As a logged in user, I want to be able to delete my tasks by clicking a Delete button
  * When I'm on the `/:project_id` page:
    * I can click "Delete" to permanently delete a task