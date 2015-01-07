# Welcome to the Text After Death  Wiki!

## Table of Contents
  * [Architecture](#architecture)
    * [Models] (#models)
      * [Message](#message-model)
      * [User](#user-model)
        * [Receiver](#receiver-model)
        * [Sender](#sender-model)
      * [Session](#session-model)
    * [Controllers](#controllers)
      * [Messages](#messages-controller)
      * [Users](#users-controller)
      * [Sessions](#sessions-controller)
    * [Views] (#views)
      * [Static](#static-views)
        * [Home](#home-view)
        * [Login](#login-view)
        * [Signup](#signup-view)
      * [Messages](#messages-view)
      * [Users](#users-view)
      * [Sessions](#sessions-view)
      * [Layout](#layout-view)
        * [Layout Partials](#layout-partials)
      * [Shared Partials](#shared-partials)
    * [Relationships] (#relationships)
      * [User](#user-relationships)
        * [Receiver](#receiver-relationships)
    * [Routes] (#routes)

---

### Architecture

#### Models

##### Message Model

* message_id
* public_key
* content
* date (to send)
* receivers
* user_id

##### User Model

* user_id
* name
* email
* password

###### Receiver Model

Subclass of `User`

* phone_number
* messages through sender
* senders

###### Sender Model

Subclass of `User`

* public_key
* messages

#####

#### Controllers

##### Messages Controller

##### Users Controller

##### Sessions Controller

#### Views

##### Static Views

###### Home
###### Login
###### Signup

##### Messages View

##### Users View

##### Layout View

* `application.html.erb`

###### Layout Partials

* `_footer.html.erb`
* `_header.html.erb`
* `_messages_scheduled.html.erb`
* `_messages_sent.html.erb`
* `_messages_received.html.erb`
* `_shim.html.erb` (for IE)

##### Sessions View

* `new.html.erb` (log in)

##### Shared Partials

* `_error_messages.html.erb`
* `_user_info.html.erb`

#### Relationships

##### User Relationships

##### Receiver Relationships

has_many messages through senders

###### Sender Relationships

#### Routes

* `root 'static_pages#home'`
* `get 'signup'  => 'users#new'`
* `get 'login'   => 'sessions#new'`
* `post 'login'   => 'sessions#create'`
* `delete 'logout'  => 'sessions#destroy'`

* `resources :messages`
* `resources :users`

[Back to top ^](#)
