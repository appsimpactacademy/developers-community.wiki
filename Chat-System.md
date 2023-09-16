# Welcome to the integration guide for our chat system. 

This document will walk you through the steps to integrate the chat system into your application for connected users with the help of stimulus and stimulus reflex.

# Steps:-

1. Here we need to first create the chatroom model which is creating chatroom between both connected user when user accept the connection.

 > `rails generate model chatroom user1:references user2:references`
   
   * And after running this modify the migration file and change this lines.

 >  `t.references :user1, null: false, foreign_key: { to_table: :users }`

 > `t.references :user2, null: false, foreign_key: { to_table: :users }`
    
   * Now run **rails db:migrate** this will execute the migration and create the chatrooms table with the user1 and user2 columns as foreign keys referencing the users table. 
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
   
   * Run this line it will add the stimulus_reflex gem to our gemfile.
      
 > `bundle add stimulus_reflex --version 3.5.0.pre8`
   
   * Now install the stimulus reflex for this you need to run this command.

 > `rake stimulus_reflex:install`
   
   * This command creates multiple files. Now go to the **app/javascript/controllers/index.js** and update this code with existing code.

    import StimulusReflex from "stimulus_reflex"; // <-- add this
    import { application } from "controllers/application"
    import { cable } from "@hotwired/turbo-rails"; // <-- add this

    // Eager load all controllers defined in the import map under controllers/**/*_controller
    import { eagerLoadControllersFrom } from "@hotwired/stimulus-loading"
    eagerLoadControllersFrom("controllers", application)

    // Lazy load controllers as they appear in the DOM (remember not to preload controllers in import map!)
    // import { lazyLoadControllersFrom } from "@hotwired/stimulus-loading"
    // lazyLoadControllersFrom("controllers", application)

    // initialize StimulusReflex w/top-level await
    const consumer = await cable.getConsumer()
    StimulusReflex.initialize(application, { consumer, debug: true });

   * Go to the **config/initializers/stimulus_reflex.rb** and past this code bottom of the file.
     
     `StimulusReflex.configure do |config|`

     `config.on_failed_sanity_checks = :warn`

     `end`

   * After setup all this things run rails assets:precompile it will compile all js files and changes. After that run rails s and open the 
     browser. open developer console. you can see this error on the console. For solving this follow the next step.

   > `Uncaught TypeError: Failed to resolve module specifier "stimulus_reflex". Relative references must start with either "/", "./", or      "../".`

   * Now map stimulus reflex to the importmap.rb file. run this command it will add all the require files.
     
   >  `bin/importmap pin stimulus_reflex@3.5.0-pre8`

   * Go to the app/channels/application_cable/connection.rb and past this code.
     
      `identified_by :current_user`

      `def connect`

      `self.current_user = find_verified_user`

      `end`

      `protected`

      `def find_verified_user`

      `if (current_user = env["warden"].user)`

      `current_user`

      `else`

      `reject_unauthorized_connection`

      `end`

      `end`

  * identified_by :current_user: This line defines an identifier for the connection. It means that each WebSocket connection will have an 
    associated current_user, which represents the user connected to the WebSocket. This identifier can be used to access and track the user 
    associated with the connection.

  * connect method: This method is called when a client establishes a WebSocket connection with the server. Its primary purpose is to set the 
    current_user for the connection by calling the find_verified_user method.

  * find_verified_user method: This method is responsible for determining the user associated with the WebSocket connection. It checks if 
    there is a user authenticated with the current session (via Devise or another authentication mechanism). Here's what it does:

       * It looks for the current_user in the env hash. The env hash typically contains information about the current request, including user 
         authentication data.

       * If a current_user is found in the env hash (i.e., the user is authenticated), it sets current_user to that user.

       * If no authenticated user is found, it calls reject_unauthorized_connection. This method is used to reject unauthorized connections, 
         preventing unauthenticated users from establishing WebSocket connections to your application.

  * In summary, this code is part of the WebSocket connection handling mechanism in your Ruby on Rails application. It ensures that WebSocket 
    connections are associated with authenticated users (if available) and rejects connections from unauthenticated users. The current_user 
    identifier is then available for use in your Action Cable channels to perform actions based on the authenticated user's identity.

  5. Now create the chat channel for brodcasting the messages. Run this command on terminal.
    
  > `rails g channel chat`
    
  *  The ChatChannel is responsible for managing WebSocket connections related to chat functionality. When a client subscribes to this 
     channel with a specific chatroom ID, it begins to receive real-time updates and messages specific to that chatroom. If the chatroom 
     doesn't exist, the subscription is rejected. This mechanism enables real-time chat functionality in your Ruby on Rails application.

  *  Now we are done with all the setup. Now we are going to create view and use the chat_controller.js and chat_reflex.rb file for 
     performing real time chat.

  6. Create the message controller with index action where we shows the all the connected users in the list for the particular user.

  * Run this command it will generate message controller with index action.
 
  > `rails g controller messages index`
     
  * Now add the link in header after **My Network** for navigating to the message index page. Go to views/shared/_header.html.erb. And past this code after **My Network** link. And also change the routes.

   `<li class="nav-item"> <%= link_to 'Messages', messages_path, class: 'nav-link text-white' %> </li>`

    get '/messages', to: 'messages#index'

  * Now we are showing the list of connected users here so add this code to the index action in the controller.
   
    `@received_connections = Connection.includes(:received).where(connected_user_id: current_user.id, status: 'accepted')`
    `@requested_connections = Connection.includes(:requested).where(user_id: current_user.id, status: 'accepted')`

  * Go to views/messages/index.html.erb file. and past this code.
  
  ```<!-- char-area -->
<div class="col-md-10  mx-auto mt-5">
  <section class="message-area" data-controller='chat'>
    <div class="container">
      <div class="row">
        <div class="col-12">
          <div class="chat-area">
            <!-- chatlist -->
            <div class="chatlist">
              <div class="modal-dialog-scrollable">
                <div class="modal-content">
                  <div class="modal-body">
                    <!-- chat-list -->
                    <div class="chat-lists">
                      <!-- chat-list -->
                      <div class="chat-list">
                        <% @requested_connections.each_with_index do |connection, index| %>
                        <%= link_to 'javascript:void(0);', data: { action: "click->chat#open_chat"}, class: 'chat-window-trigger d-flex mt-4', id: "user-#{index}" do %>
                        <div class="flex-shrink-0">
                          <img class="img-fluid" src="https://mehedihtml.com/chatbox/assets/img/user.png" alt="user img">
                        </div>
                        <div class="flex-grow-1 ms-3">
                          <h3 class="mt-2" data-user-id="<%= connection.requested.id %>"><%= connection.requested.name %></h3>

                          <span class="active-user"></span>
                        </div>
                        <% end %>  
                        <% end %>
                        <% @received_connections.each_with_index do |connection, index| %>
                        <%= link_to 'javascript:void(0);', data: { action: "click->chat#open_chat"}, class: 'chat-window-trigger d-flex mt-4', id: "user-#{index}" do %>
                        <div class="flex-shrink-0">
                          <img class="img-fluid" src="https://mehedihtml.com/chatbox/assets/img/user.png" alt="user img">
                          <span class="active"></span>
                        </div>
                        <div class="flex-grow-1 ms-3">
                          <h3 class="mt-2" data-user-id="<%= connection.received.id %>"><%= connection.received.name %></h3>
                        </div>
                        <% end %>  
                        <% end %>
                      </div>
                      <!-- chat-list -->
                    </div>
                    <!-- chat-list -->
                  </div>
                </div>
              </div>
            </div>
            <!-- chatlist -->
          </div>
          <!-- chatbox -->
        </div>
      </div>
    </div>
  </section>
</div>