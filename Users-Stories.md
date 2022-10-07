## Users
* ### Sign-up
   * New users can create an account with their email through the site's join-now form.
   * New users on the homepage/landing page:
     * Can click on the `Log-in` link found on the navigation bar:
       * Users will be redirected to `/login`, the login and join-now form page.
   * New users on `/login` can click the join now tab to access the join now form:
     * Users must enter their unique email and a password to successfully create an account.
     * Upon successful competition of the join-now form, users will be automatically logged-in and redirected to `/homepage`, the main homepage.
       * The new user will have access to all of the website's functionalities. 
     * Users will be informed of the validation errors when invalid data is entered on the join-now form. 
       * Users can edit the form input with valid data until clear of all validation errors.

* ### Log in
  * Registered users can log into their accounts through the site's login form. 
   * Registered users on the homepage/landing page: 
     * Can click on `Login` link found on the navigation bar and will be redirected to `/login`, the login and join-now form page.
   * Registered users on the login form page:
     * Upon successfully completing the login form, users will be granted complete access to all the website's functionalities. 
     * Users will be informed of the validation errors when invalid data is entered on the login form.
       * Users can edit the form input with valid data until clear of all validation errors.

## Demo Users
 * Users may access all of the website's functionalities by using the `demo user` button.
  * Users on the homepage/landing page:
    * Can click on the `Log-in` link found on the navigation bar:
      * Users will be redirected to `/login`, the login and join-now form page. 
      * Users can click the `demo user` button to be automatically logged in and redirected to the `/homepage`:
        * Users will have complete access to all the website's functionalities.
   * The `demo user` button can be found on both the sign-up and log-in forms. 

## Recipes 
* ### View recipes
 * Registered, unregistered, and demo users can view all of the website's recipes.
  * Recipes on homepage:
    * All users can click any `recipe card` links on the homepage and will be redirected to that specific recipe card's detail page, `/all-recipes/:id`.
    * All users can use the navigation bar's `recipes` link to be redirected to `/all-recipes, an all recipes page. 
    * Logged-in and demo users can click the `my recipes` link on the navigation bar to be redirected to `/my-recipes`:
      * User can view all their created recipes. 
      * The `my recipes` link is only visible to logged-in and demo users.
 
* ### Add new recipes
  * Logged-in and demo users can create and add as many recipes as they desire to the website.
  * On the homepage, logged-in and demo users can click the `my recipes` link to be redirected to the `/my-recipes` page, where users can 
find and click the `add recipe` link: 
   * On the `add recipe` link: 
     * Users can enter their recipe's name, description, image, and other contiguous required data (serving size, total time). 
     * Validation errors will arise when a user enters invalid data on the add recipe form.
       * Users can edit their input data until validation errors no longer arise.  
   * A successful submission will redirect the user to `/all-recipes/:id` - the new recipe's page:
       * On the new recipe page, the user can fill out the ingredients and directions forms for their recipe. 
    
* ### Edit your recipes
  * Logged-in and demo users can edit and update their recipes.
    * Users can click on the `edit` button found on their created recipes.
       * The `edit` button is only visible on recipes created by the user. 

* ### Delete your recipes
  * Logged-in and demo users can delete their recipes.
    * Users can click on the `delete` button found on their created recipes to delete the entire recipe from the whole website. 
       * The `delete` button is only visible on recipes created by the user. 
       * The `delete` button deletes the entire recipe. 

## Reviews 
* ### View recipe's reviews
 * All users can view all the reviews for every recipe. 

* ### Add recipe reviews
 * Logged-in and demo users can add reviews to recipes.
  * On every `/all-recipes/:id` -recipe card page:
   * A review section is found at the bottom of the recipe card page.
   * When a user adds a review: 
     * Users are required to rate the recipe from 1 - 5 stars.
     * Users will have the option to add a review comment to their review rating. 
     * A validation error will only appear if the user does not rate the recipe. 
     * Users will not receive a validation error if the review comment is not completed. 
     * If the input data is valid, Users can successfully click the `submit` button to see their review posted on the recipe page. 

* ### Edit your reviews
 * Logged-in and demo users can edit and update their reviews.  
  * The `edit` button will only be visible on reviews made by the user: 
   * Users can click on the `edit` button on their posted review to update and edit the review's rating and description.
   * Users will notice validation errors if the updated input data is invalid.   
  * When editing a review, users can click the `cancel` button to exit from the edit form. 

* ### Delete your reviews
 * Logged-in and demo users can delete their reviews from only recipes they have reviewed.  
  * The `delete` button will only be visible on reviews made by the user: 
   * Users can click on the `delete` button to directly delete their review from the recipe page and website.

## Search Bar
* All users (demo, registered and unregistered) can use the search bar to find specific recipes. 
* On the homepage, users can click the `magnifying glass icon` to open the search bar function. 
* Users can type on the search bar to find recipes by their name.
* When information is typed on the search bar, Users will see a drop-down menu of the corresponding search input.  
* Users can click the `x` button to complete delete and clear the search bar inputs.


## Likes
* Logged-in users can like and unlike recipes. 
* All Users can view the number of likes a recipe receives.
* The number of likes can be seen beneath the recipe's name.