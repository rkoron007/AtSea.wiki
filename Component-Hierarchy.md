# React Component Hierarchy with Wireframes

## **App**
* `Root`
  * `App`
    * `Header`
    * `MainPage` 
    * `Footer`

## **Header**
Components:
* `HeaderContainer`
* `Splash Container`
  * `SessionButtonsContainer`
      * `SessionButtons`
      * State: `session`
  * `ItemSearchContainer`
    * Route: `/search`
    * State: none (will be made with separate ajax request)

## **MainPage:**
* Route: `/`
Components:
* `ItemIndexContainer`
  * State: `items, users`
  * `ItemIndex`
    * `ItemIndexItems`
    * State: `user[:id], items[:id]`
![Main Page](https://i.imgur.com/ZLGRCEV.png)


## **Shopping Cart Show**
Components:
* `ShoppingCartContainer`
  * Route: `/cart`
  * State:`cartItems`
  * `ShoppingCartIndex`
    * `ShoppingCartItem`
![Shopping Cart Show](https://i.imgur.com/q0rxQn7.png)


## **Session Form Modal**
Components:
  * `SignInContainer`
  * `SignOutContainer`
    * `SessionForm`
      * Routes: `/login` or `/signup`
      * State: `errors.login`


![Session Modal](https://i.imgur.com/HaldfBr.png)


## **User Show Page**
Components:
* `User Show Container`
  * `UserShow`
    *  Route `/users/:userId`
    *  State `user[:id], items[:id]`
  * `ItemIndexContainer`
    * `ItemIndex`
      * `ItemIndexItems`
![User Profile](https://i.imgur.com/8EMboRA.png)

## **Item Index:**
Components:
* `ItemIndexContainer`
  * Route: `/items`
  * State: `items, users`
  * `ItemIndex`
    * `ItemIndexItems`
    * State: `user[:id], items[:id]`
![Listing Index](https://i.imgur.com/SuJzpvY.png)

## **Item Show:**
Components:
* `ItemShowContainer`
  * `ItemShow`
  * State: `user[:id], items[:id], items`
  * Route: `/items/:itemId`
* `CommentsContainer`
  * `CommentsIndex`
    * `CommentsItems`
      * `CommentsForm`
      * State: `comments[:id], items[:id]`
 
![Listing Show](https://i.imgur.com/hJHy6Kv.png)


Below the Item There are Comments
![Listing Show 2](https://i.imgur.com/TQk615Y.png)


Below the Comments There is a Form for Creating more Comments
![Comment Form](https://i.imgur.com/0SJdkIM.png)


## **Item Create/Edit:**
Components:
* `ItemFormContainer`
   * Routes: `/items/new` or `/items/:itemId/edit`
   * State: `errors.itemForm`

![Create New Listing](https://i.imgur.com/oWM97F7.png)


Update a Listing looks similar but with pre-filled text fields.
![Edit Item](https://i.imgur.com/pACUq7u.png)

