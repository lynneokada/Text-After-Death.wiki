# Welcome to the Text After Death  Wiki!

## Table of Contents
  * [Architecture](#architecture)
    * [Models] (#models)
      * [Message](#message-model)
      * [User](#user-model)
        * [Receiver](#receiver-model)
        * [Sender](#sender-model)
    * [Controllers](#controllers)
      * [Users](#users-controller)
    * [Views] (#views)
      * [Static](#static-views)
        * [Home](#home-view)]
      * [Sessions](#sessions-view)
      * [Layout](#layout-view)
        * [Layout Partials](#layout-partials)
      * [Shared Partials](#shared-partials)
    * [Relationships] (#relationships)
      * [User](#user-relationships)
    * [Routes] (#routes)

---

### Architecture

#### Models

##### Message Model

* public_key
* content
* date (to send)
* receivers

##### User Model

* name
* email
* password

###### Receiver Model

Subclass of `User`

* messages (received)

###### Sender Model

Subclass or `User`

* public_key
* messages (sent)

#####

#### Controllers

##### Users Controller

#### Views

##### Static Views

###### Home

##### Users View

##### Layout View

* `application.html.erb`

###### Layout Partials

* `_footer.html.erb`
* `_header.html.erb`
* `_messages.html.erb`
* `_shim.html.erb` (for IE)

##### Sessions View

* `new.html.erb` (log in)

##### Shared Partials

* `_error_messages.html.erb`
* `_user_info.html.erb`

#### Relationships

##### User Relationships

#### Routes

* root 'static_pages#home'
* get 'signup'  => 'users#new'
* get 'login'   => 'sessions#new'
* post 'login'   => 'sessions#create'
* delete 'logout'  => 'sessions#destroy'

* resources :users

[Back to top ^](#)
