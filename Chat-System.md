# Welcome to the integration guide for our chat system. 

This document will walk you through the steps to integrate the chat system into your application for connected users with the help of stimulus and stimulus reflex.

# Steps:-

1. Here we need to first create the chatroom model which is creating chatroom between both connected user when user accept the connection.

> `rails generate migration CreateChatrooms user1:references{to_table: :users} user2:references{to_table: :users}`
    
   * This will execute the migration and create the chatrooms table with the user1 and user2 columns as foreign keys referencing the users table. 
   * ### Here we need to define association in the **user and chatroom** model
   
   **User:-**
 > `has_many :user1_chatrooms, class_name: 'Chatroom', foreign_key: 'user1_id', dependent: :destroy`

 > `has_many :user2_chatrooms, class_name: 'Chatroom', foreign_key: 'user2_id', dependent: :destroy`

   **Chatroom:-**
 > `belongs_to :user1, class_name: 'User'`

 > `belongs_to :user2, class_name: 'User'`
    
 # Explaination:-

 * :user1_chatrooms: This is the name of the association. It represents a collection of Chatroom records associated with the current model. 
                     The :user1_chatrooms name suggests that this association is related to the first user in some context.

 * class_name: 'Chatroom': This option specifies the name of the target model. In this case, it tells Rails that the association should link 
                to the Chatroom model.

 * foreign_key: 'user1_id': This option specifies the foreign key used in the associated Chatroom records to link them to the current model. 
                It means that in the Chatroom model, there should be a user1_id column that holds the foreign key pointing to instances of the 
                current model.

 * :user1: This is the name of the association. It represents a single associated record in the context of the Chatroom model. The :user1 name 
           suggests that a Chatroom instance is associated with one user, and this user is referred to as "user1."

 * class_name: 'User': This option specifies the name of the target model. It tells Rails that the :user1 association should link to the User 
               model. In other words, a Chatroom record will be associated with a single User record through the :user1 association.
 
 2. Now we need to create message model where we are storing our messages which is associated with chatroom and particular user.
   
 > `rails generate model Message message:text user:references chatroom:references`

   * This will execute the migration and create the messages table with themessage column as foreign keys referencing the users and chatroom table.
    
   * ### Here we need to define association in the **message** model
    
 > `belongs_to :user`

 > `belongs_to :chatroom`

 3. Now go to the **connection_controller.rb**. Go to the **update method** here after if condition where we check if **connection.status == accepted**. 
    we need to add this line.

 > `Chatroom.create(user1: @connection.requested, user2: @connection.received)`  
 
 4. Now we need to setup the stimulus reflex settings.

    
 
    