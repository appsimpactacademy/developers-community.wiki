# Welcome to the integration guide for our chat system. 

This document will walk you through the steps to integrate the chat system into your application for connected users with the help of stimulus and stimulus reflex.

# Steps:-

1. Here we need to first create the chatroom model which is creating chatroom between both connected user when user accept the connection.

 > `rails generate model chatroom user1:references user2:references`
   
   * And after running this modify the migration file and change this lines.
   
   ```
     t.references :user1, null: false, foreign_key: { to_table: :users }
     t.references :user2, null: false, foreign_key: { to_table: :users }
   ```
    
   * Now run **rails db:migrate** this will execute the migration and create the chatrooms table with the user1 and user2 columns as foreign keys referencing the users table. 
   ### Here we need to define association in the **user and chatroom** model
   
   **User:-**
   ```
     has_many :user1_chatrooms, class_name: 'Chatroom', foreign_key: 'user1_id', dependent: :destroy
     has_many :user2_chatrooms, class_name: 'Chatroom', foreign_key: 'user2_id', dependent: :destroy
   ```

   **Chatroom:-**
   ```
     belongs_to :user1, class_name: 'User'
     belongs_to :user2, class_name: 'User'
   ```
    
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
    
   ### Here we need to define association in the **message** model

   **message**
    
   ```
     belongs_to :user
     belongs_to :chatroom
   ```

   **user**

 > `has_many :messages`

   **chatroom**

 > `has_many :messages, dependent: :destroy` 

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
     
     ```
       StimulusReflex.configure do |config|
         config.on_failed_sanity_checks = :warn
       end
     ```

   * After setup all this things run rails assets:precompile it will compile all js files and changes. After that run rails s and open the 
     browser. open developer console. you can see this error on the console. For solving this follow the next step.

   > `Uncaught TypeError: Failed to resolve module specifier "stimulus_reflex". Relative references must start with either "/", "./", or      "../".`

   * Now map stimulus reflex to the importmap.rb file. run this command it will add all the require files.
     
   >  `bin/importmap pin stimulus_reflex@3.5.0-pre8`

   * Go to the app/channels/application_cable/connection.rb and past this code.
     
      ```
         identified_by :current_user
         def connect
           self.current_user = find_verified_user`
         end

         protected

         def find_verified_user
           if (current_user = env["warden"].user)
             current_user
           else
             reject_unauthorized_connection
           end
         end
     ```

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

  * Here after running this command run the rails server. and open the browser. here go to developer console you can see their is an error message like this.
   
    `http://localhost:3000/assets/chat_channel net::ERR_ABORTED 404 (Not Found)`

  * For solving this error go to the javascript/channels/index.js file and update this code.

    `import 'channels/chat_channel';`

  6. Create the message controller with index action where we shows the all the connected users in the list for the particular user.

  * Run this command it will generate message controller with index action.
 
  > `rails g controller messages index`
     
  * Now add the link in header after **My Network** for navigating to the message index page. Go to views/shared/_header.html.erb. And past this code after **My Network** link. And also change the routes.

   ```
     <li class="nav-item"> 
       <%= link_to 'Messages', messages_path, class: 'nav-link text-white' %> 
     </li>

     get '/messages', to: 'messages#index'
   ```

  * Now we are showing the list of connected users here so add this code to the index action in the controller.
   
    ```
       @received_connections = Connection.includes(:received).where(connected_user_id: current_user.id, status: 'accepted')
       @requested_connections = Connection.includes(:requested).where(user_id: current_user.id, status: 'accepted')
     ```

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
```


  * Go to the assets/stylesheets/ and create chat.scss here we add all css which we used for our chat pages design.

   ```
    /* *******************************
    message-area
    ******************************** */

  .message-area {
    height: 100vh;
    overflow: hidden;
    padding: 30px 0;
    background: #f5f5f5;
   }

   .chat-area {
     position: relative;
     width: 100%;
     background-color: #fff;
     border-radius: 0.3rem;
     height: 90vh;
     overflow: hidden;
     min-height: calc(100% - 1rem);
   }

.chatlist {
  outline: 0;
  height: 100%;
  overflow: hidden;
  width: 300px;
  float: left;
  padding: 15px;
}

.chat-area .modal-content {
  border: none;
  border-radius: 0;
  outline: 0;
  height: 100%;
}

.chat-area .modal-dialog-scrollable {
  height: 100% !important;
}

.chatbox {
  width: auto;
  overflow: hidden;
  height: 100%;
  border-left: 1px solid #ccc;
}

.chatbox .modal-dialog,
.chatlist .modal-dialog {
  max-width: 100%;
  margin: 0;
}

.msg-search {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.chat-area .form-control {
  display: block;
  width: 80%;
  padding: 0.375rem 0.75rem;
  font-size: 14px;
  font-weight: 400;
  line-height: 1.5;
  color: #222;
  background-color: #fff;
  background-clip: padding-box;
  border: 1px solid #ccc;
  -webkit-appearance: none;
  -moz-appearance: none;
  appearance: none;
  border-radius: 0.25rem;
  transition: border-color .15s ease-in-out, box-shadow .15s ease-in-out;
}

.chat-area .form-control:focus {
  outline: 0;
  box-shadow: inherit;
}

a.add img {
  height: 36px;
}

.chat-area .nav-tabs {
  border-bottom: 1px solid #dee2e6;
  align-items: center;
  justify-content: space-between;
  flex-wrap: inherit;
}

.chat-area .nav-tabs .nav-item {
  width: 100%;
}

.chat-area .nav-tabs .nav-link {
  width: 100%;
  color: #180660;
  font-size: 14px;
  font-weight: 500;
  line-height: 1.5;
  text-transform: capitalize;
  margin-top: 5px;
  margin-bottom: -1px;
  background: 0 0;
  border: 1px solid transparent;
  border-top-left-radius: 0.25rem;
  border-top-right-radius: 0.25rem;
}
.attachment {
  position: absolute;
  left: 74%;
}

.chat-area .nav-tabs .nav-item.show .nav-link,
.chat-area .nav-tabs .nav-link.active {
  color: #222;
  background-color: #fff;
  border-color: transparent transparent #000;
}

.chat-area .nav-tabs .nav-link:focus,
.chat-area .nav-tabs .nav-link:hover {
  border-color: transparent transparent #000;
  isolation: isolate;
}

.chat-list h3 {
  color: #222;
  font-size: 16px;
  font-weight: 500;
  line-height: 1.5;
  text-transform: capitalize;
  margin-bottom: 0;
}

.chat-list p {
  color: #343434;
  font-size: 14px;
  font-weight: 400;
  line-height: 1.5;
  text-transform: capitalize;
  margin-bottom: 0;
}

.chat-list a.d-flex {
  margin-bottom: 15px;
  position: relative;
  text-decoration: none;
}

.chat-list .active {
  display: block;
  content: '';
  clear: both;
  position: absolute;
  bottom: 3px;
  left: 34px;
  height: 12px;
  width: 12px;
  background: #00DB75;
  border-radius: 50%;
  border: 2px solid #fff;
}
.chat-img {
  width: 200px;
  height: 200px;
  margin-bottom: 3%;
}

.msg-head h3 {
  color: #222;
  font-size: 18px;
  font-weight: 600;
  line-height: 1.5;
  margin-bottom: 0;
}
.custom-file {
  position: absolute;
  right: 5px;
  top: 26%;
  z-index: 999;
}

.msg-head p {
  color: #343434;
  font-size: 14px;
  font-weight: 400;
  line-height: 1.5;
  text-transform: capitalize;
  margin-bottom: 0;
}

.msg-head {
  padding: 15px;
  border-bottom: 1px solid #ccc;
}

.moreoption {
  display: flex;
  align-items: center;
  justify-content: end;
}

.moreoption .navbar {
  padding: 0;
}

.moreoption li .nav-link {
  color: #222;
  font-size: 16px;
}

.moreoption .dropdown-toggle::after {
  display: none;
}

.moreoption .dropdown-menu[data-bs-popper] {
  top: 100%;
  left: auto;
  right: 0;
  margin-top: 0.125rem;
}

.msg-body ul {
  overflow: hidden;
}

.msg-body {
  padding-right: 15px;
}

.msg-body ul li {
  list-style: none;
  margin: 15px 0;
}

.msg-body ul li.sender {
  display: block;
  width: 100%;
  position: relative;
}


.msg-body ul li.sender p {
  color: #000;
  font-size: 14px;
  line-height: 1.5;
  font-weight: 400;
  padding: 15px;
  background: #f5f5f5;
  display: inline-block;
  border-bottom-left-radius: 10px;
  border-top-right-radius: 10px;
  border-bottom-right-radius: 10px;
  margin-bottom: 0;
}

.msg-body ul li.sender p b {
  display: block;
  color: #180660;
  font-size: 14px;
  line-height: 1.5;
  font-weight: 500;
}

.msg-body ul li.repaly {
  display: block;
  width: 100%;
  text-align: right;
  position: relative;
}

/*.msg-body ul li.repaly:before {
  display: block;
  clear: both;
  content: '';
  position: absolute;
  bottom: 15px;
  right: -7px;
  width: 0;
  height: 0;
  border-style: solid;
  border-width: 0 12px 15px 12px;
  border-color: transparent transparent #4b7bec transparent;
  -webkit-transform: rotate(37deg);
  -ms-transform: rotate(37deg);
  transform: rotate(37deg);
}*/

.msg-body ul li.repaly p {
  color: #fff;
  font-size: 14px;
  line-height: 1.5;
  font-weight: 400;
  padding: 15px;
  background: #4b7bec;
  display: inline-block;
  border-top-left-radius: 10px;
  border-top-right-radius: 10px;
  border-bottom-left-radius: 10px;
  margin-bottom: 0;
}

.msg-body ul li.repaly p b {
  display: block;
  color: #061061;
  font-size: 14px;
  line-height: 1.5;
  font-weight: 500;
}

.msg-body ul li.repaly:after {
  display: block;
  content: '';
  clear: both;
}

.time {
  display: block;
  color: #000;
  font-size: 12px;
  line-height: 1.5;
  font-weight: 400;
}

li.repaly .time {
  margin-right: 20px;
}

.divider {
  position: relative;
  z-index: 1;
  text-align: center;
}

.msg-body h6 {
  text-align: center;
  font-weight: normal;
  font-size: 14px;
  line-height: 1.5;
  color: #222;
  background: #fff;
  display: inline-block;
  padding: 0 5px;
  margin-bottom: 0;
}

.divider:after {
  display: block;
  content: '';
  clear: both;
  position: absolute;
  top: 12px;
  left: 0;
  border-top: 1px solid #EBEBEB;
  width: 100%;
  height: 100%;
  z-index: -1;
}

.send-box {
  padding: 15px;
  border-top: 1px solid #ccc;
}

.send-box form {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 15px;
}

.send-box .form-control {
  display: block;
  width: 85%;
  padding: 0.375rem 0.75rem;
  font-size: 14px;
  font-weight: 400;
  line-height: 1.5;
  color: #222;
  background-color: #fff;
  background-clip: padding-box;
  border: 1px solid #ccc;
  -webkit-appearance: none;
  -moz-appearance: none;
  appearance: none;
  border-radius: 0.25rem;
  transition: border-color .15s ease-in-out, box-shadow .15s ease-in-out;
}

.send-box button {
  border: none;
  background: #3867d6;
  padding: 0.375rem 5px;
  color: #fff;
  border-radius: 0.25rem;
  font-size: 14px;
  font-weight: 400;
  width: 24%;
  margin-left: 1%;
}

.send-box button i {
  margin-right: 5px;
}

.send-btns .button-wrapper {
  position: relative;
  width: 125px;
  height: auto;
  text-align: left;
  margin: 0 auto;
  display: block;
  background: #F6F7FA;
  border-radius: 3px;
  padding: 5px 15px;
  float: left;
  margin-right: 5px;
  margin-bottom: 5px;
  overflow: hidden;
}

.send-btns .button-wrapper span.label {
  position: relative;
  z-index: 1;
  display: -webkit-box;
  display: -ms-flexbox;
  display: flex;
  -webkit-box-align: center;
  -ms-flex-align: center;
  align-items: center;
  width: 100%;
  cursor: pointer;
  color: #343945;
  font-weight: 400;
  text-transform: capitalize;
  font-size: 13px;
}

#upload {
  display: inline-block;
  position: absolute;
  z-index: 1;
  width: 100%;
  height: 100%;
  top: 0;
  left: 0;
  opacity: 0;
  cursor: pointer;
}

.send-btns .attach .form-control {
  display: inline-block;
  width: 120px;
  height: auto;
  padding: 5px 8px;
  font-size: 13px;
  font-weight: 400;
  line-height: 1.5;
  color: #343945;
  background-color: #F6F7FA;
  background-clip: padding-box;
  border: 1px solid #F6F7FA;
  border-radius: 3px;
  margin-bottom: 5px;
}

.send-btns .button-wrapper span.label img {
  margin-right: 5px;
}

.button-wrapper {
  position: relative;
  width: 100px;
  height: 100px;
  text-align: center;
  margin: 0 auto;
}

button:focus {
  outline: 0;
}

.add-apoint {
  display: inline-block;
  margin-left: 5px;
}

.add-apoint a {
  text-decoration: none;
  background: #F6F7FA;
  border-radius: 8px;
  padding: 8px 8px;
  font-size: 13px;
  font-weight: 400;
  line-height: 1.2;
  color: #343945;
}

.add-apoint a svg {
  margin-right: 5px;
}

.chat-icon {
  display: none;
}

.closess i {
  display: none;
}

@media (max-width: 767px) {
  .chat-icon {
    display: block;
    margin-right: 5px;
  }
  .chatlist {
    width: 100%;
  }
  .chatbox {
    width: 100%;
    position: absolute;
    left: 1000px;
    right: 0;
    background: #fff;
    transition: all 0.5s ease;
    border-left: none;
  }
  .showbox {
    left: 0 !important;
    transition: all 0.5s ease;
  }
  .msg-head h3 {
    font-size: 14px;
  }
  .msg-head p {
    font-size: 12px;
  }
  .msg-head .flex-shrink-0 img {
    height: 30px;
  }
  .send-box button {
    width: 28%;
  }
  .send-box .form-control {
    width: 70%;
  }
  .chat-list h3 {
    font-size: 14px;
  }
  .chat-list p {
    font-size: 12px;
  }
  .msg-body ul li.sender p {
    font-size: 13px;
    padding: 8px;
    border-bottom-left-radius: 6px;
    border-top-right-radius: 6px;
    border-bottom-right-radius: 6px;
  }
  .msg-body ul li.repaly p {
    font-size: 13px;
    padding: 8px;
    border-top-left-radius: 6px;
    border-top-right-radius: 6px;
    border-bottom-left-radius: 6px;
  }
}

```

 * Now go to app/assets/stylesheets/application.bootstrap.scss  and import out chat.scss file. After importing run rails assets:precompile.

 * `@import 'chat';`


 7. In the message index page you can see we are using **data-controller='chat'** and **data: { action: "click->chat#open_chat"}**. Here we are using this connecting our stimulus controller and then we use stimulus reflex for performing real time chat.

 * Now run this command it will generate your stimulus controller and stimulus reflex file.
     
 * `rails generate stimulus_reflex Chat`

 * Now in the chat_controller.js file. we import our stimulus reflex file and some other files which we need.

    ```
     import StimulusReflex from 'stimulus_reflex';
     import consumer from '../channels/consumer';
    ```

  * Now update your code.

   ```
      export default class extends Controller {
        connect() {
          StimulusReflex.register(this)
          this.debounceTimer = null;
        }

        initialize() {
           // Extract the chatroom ID from the dataset of the chat container
           const chatroomId = this.element.dataset.chatroomId;

           consumer.subscriptions.create({ channel: "ChatChannel", room: `chat_${chatroomId}` }, {
             received: this._cableReceived.bind(this),
           });
        }

        open_chat(event) {
           event.preventDefault();
           const userId = event.target.getAttribute("data-user-id");

           this.stimulate("Chat#open_chat", userId);
         }
     }
 ```

 * import StimulusReflex from 'stimulus_reflex';: This line imports StimulusReflex, which is an extension for Stimulus that facilitates real-time, server-driven interactivity.

 * import consumer from '../channels/consumer';: This line imports the consumer object, which is typically used to establish WebSocket connections with Action Cable channels. The specific path to consumer may vary based on your project structure.

 * connect() { StimulusReflex.register(this) }: The connect method is called when the controller is connected to an HTML element in the DOM. It's using StimulusReflex to register this controller. This means that it will be used to handle interactions with the associated HTML element.

 ### initialize Method:

 * initialize() { ... }: The initialize method is called when the controller is initialized.

 * const chatroomId = this.element.dataset.chatroomId;: This line extracts the chatroomId from the dataset of the HTML element to which this controller is connected. It assumes that there's an HTML element with a data-chatroomId attribute containing the chatroom ID.

 * consumer.subscriptions.create(...): This section establishes a WebSocket connection to a chat channel using Action Cable. It subscribes to the chat channel associated with a specific chatroom ID

 * The room parameter is constructed as "chat_${chatroomId}", so it subscribes to a channel named after the chatroom ID.
  received: this._cableReceived.bind(this) specifies a callback function to handle messages received over the WebSocket connection.The 
  _cableReceived method is expected to process incoming data.

 * open_chat Method: open_chat(event) { ... }: This method is triggered when an event (likely a click event) occurs on an HTML element associated with this controller.

 * event.preventDefault();: It prevents the default behavior of the event, which is often to follow a link or submit a form.

 * const userId = event.target.getAttribute("data-user-id");: This line extracts a data-user-id attribute from the clicked element, which presumably contains the ID of a user.

 * this.stimulate("Chat#open_chat", userId);: It uses StimulusReflex to trigger an action on the server-side. The "Chat#open_chat" action is invoked with the userId as an argument. This action likely performs some server-side logic related to opening a chat with a specific user.

 * In summary, this JavaScript code is part of a Stimulus controller used for chat functionality in a web application. It connects to a chat channel via Action Cable, handles incoming messages, and triggers server-side actions when a user interacts with the chat interface.

 * Now go to the app/channels/chat_channel.rb and update this code.

 ```
    def subscribed
     chatroom_id = params[:room].split('_')[1]
     chatroom = Chatroom.find_by(id: chatroom_id) if chatroom_id.present?

      if chatroom
       stream_from "chat_#{chatroom.id}"
      else
        reject # This will prevent the subscription if the chatroom is not found.
      end
   end
  ```

 * Run rails assets:precompile and then open the browser and go to the messages page. Here you can see your connected user which is accept your  connection request. When you click on the that username you can see the error in the terminal.

 `Reflex Chat#open_chat failed: undefined method `open_chat' for class `ChatReflex' [http://localhost:3000/messages]`

 *  This error occurs because right now we don't have out open_chat method in our chat_reflex.rb file. So for solving this go to the chat_reflex.rb file and create open_chat method and past this code.

 ```
    delegate :current_user, to: :connection
    def open_chat(user_id)
      user2 = User.find(user_id)
      chatroom = find_chatroom(user2)
      messages = chatroom ? chatroom.messages.includes(:user).order(created_at: :asc) : []
      
      render_chat_window(chatroom, user2, messages)
    end
    
    private
    def find_chatroom(user)
       Chatroom.includes(:messages).between_users(current_user, user).first
    end

    def render_chat_window(chatroom, user, messages)
      morph "#chat-window-container", render(partial: "chat_window", locals: {
        messages: messages, chatroom: chatroom, other_user: user
      })
    end
  ```

 * delegate :current_user, to: :connection: This line uses the delegate method to delegate the current_user method call to the connection object. In this context, the connection object represents the WebSocket connection between the client and the server.

 * Essentially, it allows you to access the current_user method in your Reflex class (not shown here) by calling it on self, as if it were a
   method of your Reflex class. This delegation is often used to access the currently authenticated user within WebSocket-related code.

 * def open_chat(user_id): This method is defined to handle the opening of a chat with a specified user. It takes a user_id as an argument, indicating the ID of the user with whom the chat should be opened.

 * user2 = User.find(user_id): This line fetches the User record from the database based on the user_id provided as an argument. user2 will represent the user with whom the chat is being opened.

 * chatroom = find_chatroom(user2): This line calls the find_chatroom method (explained below) to find or create a chatroom between the currently authenticated user (current_user) and user2.

 * messages = chatroom ? chatroom.messages.includes(:user).order(created_at: :asc) : []: This line fetches the messages associated with the chatroom, if it exists. It includes the associated users and orders the messages by their creation timestamp in ascending order.

 * If there's no chatroom (i.e., chatroom is nil), an empty array is assigned to messages.

 * render_chat_window(chatroom, user2, messages): This line calls the render_chat_window method (explained below) to render the chat window with the appropriate messages and user information.

 * def find_chatroom(user): This private method is used to find an existing chatroom between the currently authenticated user (current_user) and another user (user) or create a new one if it doesn't exist.

 * The between_users scope (not shown here) is likely defined on the Chatroom model to find chatrooms involving two specific users. for defining the scop go to the chatroom model.

 ```
   scope :between_users, ->(user1, user2) {
    where('(user1_id = ? AND user2_id = ?) OR (user1_id = ? AND user2_id = ?)', user1.id, user2, user2, user1.id)
  }
 ```

 * def render_chat_window(chatroom, user, messages): This private method is responsible for rendering the chat window. It likely uses the StimulusReflex morph method to update the HTML content of a specific DOM element (likely identified by the CSS selector "#chat-window-container") with the chat window HTML template.

 * The chat window will display messages between the currently authenticated user (current_user) and user2. The messages are passed as messages, and other relevant information is included as locals.

 * In summary, this code is part of a chat application that handles the opening of chat sessions between users over WebSocket connections. It fetches or creates chatrooms, retrieves messages, and renders the chat window for display on the user's screen in response to user interactions. The current_user is used to determine the user making the request.

 * Here you can see we used **#chat-window-container** element where we render our chat_window page. So we need to update some code in the message index file. after **<!-- chatlist -->** past this code.

 `<div class="chatbox showbox" id="chat-window-container"></div>`

 * Now create _chat_window.html.erb file in the messages folder. and past this code.

 ```
    <div class="modal-dialog-scrollable chat-window" data-controller='chat' data-chatroom-id="<%= chatroom.id %>" data-other-user-id= <%= other_user.id %>>
  <div class="modal-content">
    <div class="msg-head">
      <div class="row">
        <div class="col-8">
          <div class="d-flex align-items-center">
            <span class="chat-icon"><img class="img-fluid" src="https://mehedihtml.com/chatbox/assets/img/arroleftt.svg" alt="image title"></span>
            <div class="flex-shrink-0">
              <img class="img-fluid" src="https://mehedihtml.com/chatbox/assets/img/user.png" alt="user img">
            </div>
            <div class="flex-grow-1 ms-3">
              <h3><%= other_user.name %></h3>
            </div>
          </div>
        </div>
        <div class="col-4">
          <ul class="moreoption">
            <li class="navbar nav-item dropdown">
              <a class="nav-link dropdown-toggle" href="#" role="button" data-bs-toggle="dropdown" aria-expanded="false"><i class="fa fa-ellipsis-v" aria-hidden="true"></i></a>
              <ul class="dropdown-menu">
                <li><a class="dropdown-item" href="#">Action</a></li>
                <li><a class="dropdown-item" href="#">Another action</a></li>
                <li>
                  <hr class="dropdown-divider">
                </li>
                <li><a class="dropdown-item" href="#">Something else here</a></li>
              </ul>
            </li>
          </ul>
        </div>
      </div>
    </div>

    <div class="modal-body">
      <div class="msg-body">
        <div data-reflex="click->chat#update_messages" data-other_user_id="<%= other_user.id %>">
        </div>
        <ul>
          <% messages.each do |message| %>
            <li class="message <%= message.sent_by?(current_user) ? 'sender' : 'repaly' %>"
              <% if message.message.present? %>
                <p><%= message.message %></p>
              <% end %>
            </li>
          <% end %>
        </ul>
      </div>
    </div>

    <div class="send-box">
      <%= form_with model: Message.new do |form| %>
        <div class="input-group">
          <%= form.text_area :message, class: "form-control form-control-lg", placeholder: 'Write message…' %>
        <%= button_tag type: "submit", class: "btn btn-primary",  data: { action: "click->chat#create_message", other_user_id: other_user.id } do %>
          Send
        <% end %>
      <% end %>
    </div>
  </div>
</div>
```

 * It has several data attributes used by Stimulus, such as data-controller, data-chatroom-id, and data-other-user-id, which are likely used 
 for tracking and managing the chat window's behavior and state.

 * Inside this section, there's an empty <div> with data-reflex attributes. It's likely used for updating messages via StimulusReflex when clicked. The data-other_user_id attribute appears to store the ID of the chat partner.

 * Messages are displayed based on whether they were sent by the current user or the chat partner, with different CSS classes ("sender" or "repaly") applied for styling.

 * A "Send" button is included within the form, and it has a Stimulus action (data: { action: "click->chat#create_message", other_user_id: other_user.id }) associated with it, likely used to submit the message and trigger some server-side action to send the message.

 * In summary, this HTML code represents a chat window/modal that displays messages between the current user and another user (referred to as other_user). It allows the user to view, send, and receive messages in real-time, and it likely uses Stimulus and StimulusReflex for handling user interactions and updating the chat window without needing a full page refresh.

 * Now go to the browser and refresh the page and then click on the username. Now you can see the chatroom opens in the right side of the with name of the user and below is the form for sending the messages.

 * Right now if you type anything in the text field and click on send button there is nothing happend. Because we don't have create_message method in our controller and reflex file. So go to chat_controller.js file and chat_reflex.rb file and then past this code.

 **chat_controller.js**

 ```
    create_message(event) {
    event.preventDefault();
    const otherUserId = event.target.dataset.otherUserId;
    if (this.isActionCableConnectionOpen()) {
      this.stimulate('Chat#create_message', event.target, otherUserId);
      this.stimulate('Chat#update_messages', otherUserId);
    } else {
      console.log('ActionCable connection is not open yet. Waiting...');
    }
  }

  _cableReceived() {
    // Clear any existing debounce timer
    clearTimeout(this.debounceTimer);

    // Set a new debounce timer
    this.debounceTimer = setTimeout(() => {
      const otherUserId = this.element.dataset.otherUserId;
      if (this.element) {
        this.stimulate('Chat#update_messages', otherUserId);
      } else {
        console.log("Element not found");
      }
    }, 200); // Adjust the debounce delay as needed
  }
 ```

 * _cableReceived() Method: This method is likely a callback function that is automatically called when the client receives a message or an update via the Action Cable WebSocket connection.

 * It starts by clearing any existing debounce timer to prevent rapid consecutive updates.

 * Then, it sets a new debounce timer using setTimeout(). This timer is used to delay the execution of the code inside the timer function.

 * Inside the timer function: const otherUserId = this.element.dataset.otherUserId;: It retrieves the otherUserId from the chat window element.

 * if (this.element) { ... } else { ... }: This conditional checks if the chat window element still exists in the DOM.
 
 * If it exists, it triggers a StimulusReflex action named "Chat#update_messages," which might be used to update the chat window with new messages.

 * If it doesn't exist (perhaps the chat window was closed), it logs a message to the console, indicating that the element was not found.

 * The purpose of the debounce timer is to prevent excessive updates when multiple messages are received in quick succession. It waits for a brief period (200 milliseconds in this case) to allow any potential batch of messages to arrive before updating the chat window.

  **chat_reflex.rb **

  ```
    # frozen_string_literal: true

class ChatReflex < ApplicationReflex

  delegate :current_user, to: :connection


  def open_chat(user_id)
    user2 = User.find(user_id)
    chatroom = find_chatroom(user2)
    messages = chatroom ? chatroom.messages.includes(:user).order(created_at: :asc) : []

    render_chat_window(chatroom, user2, messages)
  end

  def create_message(other_user_id)
    chatroom = find_chatroom(other_user_id)

    if chatroom
      message = create_message_in_chatroom(chatroom)
      broadcast_message(message, chatroom)
      open_chat(data['otherUserId'])
    end
  end

  def update_messages(other_user)
    user2 = User.find(other_user)
    chatroom = find_chatroom(user2)
    messages = chatroom ? chatroom.messages.includes(:user).order(created_at: :asc) : []

    render_message_update(messages, other_user)
  end

  private

  def find_chatroom(user)
    Chatroom.includes(:messages).between_users(current_user, user).first
  end

  def create_message_in_chatroom(chatroom)
    message = chatroom.messages.build
    message.message = params[:message]['message'] if params.present? && params[:message].present?
    message.user = current_user
    message.save(validate: false)
    return message
  end

  def broadcast_message(message, chatroom)
    ActionCable.server.broadcast("chat_#{chatroom.id}", message.message)
  end

  def render_chat_window(chatroom, user, messages)
    morph "#chat-window-container", render(partial: "chat_window", locals: {
      messages: messages, chatroom: chatroom, other_user: user
    })
  end

  def render_message_update(messages, other_user)
    open_chat(other_user)
    cable_ready['chat'].morph(
      selector: '[data-reflex="click->chat#update_messages"]',
      html: render(partial: 'message', locals: { messages: messages })
    )
    cable_ready.broadcast
  end
end
```

 * broadcast_message(message, chatroom): This method broadcasts the new message to the appropriate chatroom using Action Cable.

 * When this line of code is executed, it sends the message.message to all clients subscribed to the "chat_#{chatroom.id}" channel, effectively broadcasting the message to all users in that chatroom. This is how real-time chat functionality is implemented in a Ruby on Rails application using Action Cable.

 * Clients that are subscribed to the channel will receive the message and can update their chat interface to display the new message in real-time, allowing users to have a synchronous chat experience without needing to refresh the page.

 ```
    cable_ready['chat'].morph(
      selector: '[data-reflex="click->chat#update_messages"]',
      html: render(partial: 'message', locals: { messages: messages })
    )
    cable_ready.broadcast
 ```

 * This code is used to update the chat messages in real-time on the client side. When triggered, it identifies the DOM element to be updated and prepares the HTML content to replace the existing content. It then broadcasts this update to the client using Action Cable, and on the client side, StimulusReflex processes the update and applies it to the specified DOM element, resulting in a real-time update of chat messages in the user's interface.

 * html: render(partial: 'message', locals: { messages: messages }): This defines the HTML content that should replace the content of the selected DOM element. It renders a partial named 'message' and passes it a local variable called messages containing the updated chat messages. This likely generates the HTML for displaying the chat messages.

 * Here we need to create _message.html.erb file in the messages folder to update the message. And past this code 

 ```
   <% messages.each do |message| %>
    <% end %>
 ```

 * Right now when you go to the messages page there is no recent chatroom open by default. For that we need to find most recent chatroom. We 
  need to update our messages index action for getting most recent chatroom where last chat performed. For that go to controllers/messages and 
  in the index action update this code.

 ```
   def index
    @received_connections = Connection.includes(:received).where(connected_user_id: current_user.id, status: 'accepted')
    @requested_connections = Connection.includes(:requested).where(user_id: current_user.id, status: 'accepted')

    most_recent_chatroom_query = <<~SQL
      SELECT
        chatrooms.*,
        MAX(messages.created_at) AS most_recent_message_time
      FROM
        chatrooms
      LEFT JOIN messages ON chatrooms.id = messages.chatroom_id
      WHERE
        (chatrooms.user1_id = :user_id OR chatrooms.user2_id = :user_id)
      GROUP BY
        chatrooms.id
      ORDER BY
        most_recent_message_time DESC NULLS LAST
      LIMIT
        1
    SQL

    result = ActiveRecord::Base.connection.execute(
      ActiveRecord::Base.send(:sanitize_sql_array, [most_recent_chatroom_query, user_id: current_user.id])
    ).first

    if result
      @chatroom = Chatroom.find(result['id'])
      @messages = @chatroom.messages.includes(:user).order(created_at: :asc)
      @user = @chatroom.user1_id == current_user.id ? @chatroom.user2 : @chatroom.user1
    else
      @chatroom = nil
      @messages = []
      @user = nil
    end
  end
```

 * And go to the messages/index.html.erb and update this div.

 ```
    <div class="chatbox showbox" id="chat-window-container">
              <%= render partial: 'chat_window', locals: {messages: @messages, chatroom: @chatroom, other_user: @user} %>
            </div>
 ```

 * This controller action initializes instance variables to load accepted connections, prepares a SQL query to find the most recent chatroom based on the user's chat history, and assigns the chatroom, messages, and other user information to instance variables for rendering in the view. It's likely used to display the most recent chatroom and its messages when a user accesses the chat interface in your application.

 * There are some icons missing in the chat page design. For solving this go to layouts/application.html.erb and past this link.

 ```
   <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.2/css/all.min.css" integrity="sha512-z3gLpd7yknf1YoNbCzqRKc4qyor8gaKU1qmn+CShxbuBusANI9QpRohGBreCFkKxLhei6S9CQXFEbbKuqLg0DA==" crossorigin="anonymous" referrerpolicy="no-referrer" />
```

 8. Now we adding upload attachment feature in our chat system. for this we used active storage direct upload javascript event. Becuase stimulus reflex is not supported uploading files feature.

 * For this we need to change some in our **chat_controller.js** and **chat_reflex.rb**  and view files.

 * First we need to install active storage into our application. For this run this command.

   `bin/rails active_storage:install`

 * After running this run rails assets:precompile it will add all usefule tables into our schema file.

 * Now we need to pin the active storage in the importmap.rb file. Go to importmap.rb file and past the line

   `pin "@rails/activestorage", to: "activestorage"`

 * After that we need to import it into our index.js file. Go to javascript/controllers/index.js file and past this line.

   `import '@rails/activestorage';`

 * We setup all the settings which we need for active storage. Now we change some code and view fiels.

 * Now go to the message model and add has_one_attached method.

   `has_one_attached :cover_image`

 * Go to the messages/_chat_window.html.erb file and update this code.


  ```
     // After message input field past this code
     
     <div class="input-group-append">
            <div class="custom-file">
              <input type="file" class="custom-file-input" id="message_image" name="cover_image" style="display: none;">
              <label class="custom-file-label" for="message_image">
                <i class="fas fa-paperclip"></i>
              </label>
            </div>
          </div>
          <%= hidden_field_tag :cover_image_key %>

    // In the messages loop after the i element put this code.
    <div>
                <% if message.cover_image.attached? %>
                  <%= image_tag message.cover_image, class: 'chat-img' %>
                <% end %>
              </div>
```

 * Now go to the chat_controller.js file and update some code.


  ```
   connect() {
    StimulusReflex.register(this)
    this.debounceTimer = null;

    const fileInput = this.element.querySelector("#message_image");

    fileInput.addEventListener('change', this.handleFileSelection.bind(this));
  }
  
  handleFileSelection(event) {
    const file = event.target.files[0];
    const otherUserId = event.target.nextElementSibling.dataset.otherUserId;
    if (file) {
      const upload = new ActiveStorage.DirectUpload(file, '/rails/active_storage/direct_uploads');

      upload.create((error, blob) => {
        if (error) {
          // Handle error
        } else {
          // Construct the URL using the key
          const uploadedFileUrl = `/rails/active_storage/blobs/${blob.key}`;

          // Include the file object and uploadedFileUrl in the event data
          const eventData = {
            file: file,
            uploadedFileUrl: uploadedFileUrl,
          };
          document.getElementById('cover_image_key').value = uploadedFileUrl;
        }
      });
    }
  }

  create_message(event) {
    event.preventDefault();
    const otherUserId = event.target.dataset.otherUserId;
    let image_key = null;
    if(event.target.previousElementSibling.value != null){
      image_key = event.target.previousElementSibling.value.split('/')[4];
    }
    if (this.isActionCableConnectionOpen()) {
      this.stimulate('Chat#create_message', event.target, {image_key, otherUserId});
      this.stimulate('Chat#update_messages', otherUserId);
    } else {
      console.log('ActionCable connection is not open yet. Waiting...');
    }
  }
```
  
 * In the connect method we sets up an event listener for changes in the file input field.

 * handleFileSelection(event): This function is called when a file is selected in the file input field. It retrieves the selected file, initiates a direct upload using ActiveStorage.DirectUpload, and constructs the URL for the uploaded file. It then sets the value of an element with the ID 'cover_image_key' to the uploaded file URL.

 * Overall, this code helps manage file uploads and message creation within a chat application and leverages Stimulus.js and StimulusReflex to handle user interactions and updates. It appears to be part of a broader chat application where users can send messages and upload images.

 * Now we need to update some code in our chat_reflex.rb file. Because we update the create_message method bit more in the js file. Go to chat_reflex.rb file and update this code.

 ```
   def create_message(data)
    image_key = data['image_key']
    chatroom = find_chatroom(data['otherUserId'])

    if chatroom
      message = create_message_in_chatroom(chatroom, image_key)
      broadcast_message(message, chatroom)
      open_chat(data['otherUserId'])
    end
  end

  def create_message_in_chatroom(chatroom, image_key)
    blob = ActiveStorage::Blob.find_by(key: image_key)
    message = chatroom.messages.build
    message.message = params[:message]['message'] if params.present? && params[:message].present?
    message.user = current_user
    message.cover_image.attach(blob)
    message.save(validate: false)
    return message
  end

  messages = chatroom ? chatroom.messages.includes(:user, cover_image_attachment: :blob).order(created_at: :asc) : []

 ```
 * Now we done with all the setup. run rails assets:precompile and then test the upload attachment feature.

 ### Thanks for reading this page.