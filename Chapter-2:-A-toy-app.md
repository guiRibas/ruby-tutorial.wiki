# Heroku Link
`https://fierce-hollows-68114.herokuapp.com/`

# 2.2.1 A user tour
Q: (For readers who know CSS) Create a new user, then use your browser’s HTML inspector to determine the CSS id for the text “User was successfully created.” What happens when you refresh your browser?

`A: When I refresh my browser the CSS id does not change but the element is hidden.`

Q: What happens if you try to create a user with a name but no email address?

`A: The user was successfully created.`

Q: What happens if you try create a user with an invalid email address, like “@example.com”?

`A: The user was successfully created.`

Q: Destroy each of the users created in the previous exercises. Does Rails display a message by default when a user is destroyed?

`A: After the message displayed with pop-up (in image) I could see this message in browser: User was successfully destroyed.`

# 2.2.2 MVC in action

Q: By referring to Figure 2.11, write out the analogous steps for visiting the URL /users/1/edit.

A: 
    
    1 - The browser issues a request for the /users/1/edit URL.

    2 - Rails routes /users/1/edit to the EDIT action in the Users controller.

    3 - The before_action asks the User model to retrieve the specific user with id (User.find).

    4 - The User model pulls the user with that id (in this case 1).  

    5 - The User model returns the user to the controller.

    6 - The controller captures the user in the @user variable, which is passed to the index view.

    7 - The view uses embedded Ruby to render the page as HTML.

    8 - The controller passes the HTML back to the browser.

Q: Find the line in the scaffolding code that retrieves the user from the database in the previous exercise.

`A: @user = User.find(params[:id])`

Q: What is the name of the view file for the user edit page?

`A: The name of the view is edit.html.erb`

# 2.3.1 A micropost microtour

Q: (For readers who know CSS) Create a new micropost, then use your browser’s HTML inspector to determine the CSS id for the text “Micropost was successfully created.” What happens when you refresh your browser?

`A: The element with id notice is hidden.`

Q: Try to create a micropost with empty content and no user id.

`A: It's ok (Micropost was successfully created).`

Q: Try to create a micropost with over 140 characters of content (say, the first paragraph from the Wikipedia article on Ruby).

`A: It's done (Micropost was successfully created).`

Q: Destroy the microposts from the previous exercises.

`A: After my confirmation to delete, the system show this message to me (Micropost was successfully destroyed).`

# 2.3.2 Putting the micro in microposts

Q: Try to create a micropost with the same long content used in a previous exercise (Section 2.3.1.1). How has the behavior changed?

`A: The browser return to me an error (Content is too long (maximum is 140 characters)).`

Q: (For readers who know CSS) Use your browser’s HTML inspector to determine the CSS id of the error message produced by the previous exercise.

`A: The error message in in the div with id error_explanation.`

# 2.3.3 A user has_many microposts

Q: Edit the user show page to display the content of the user’s first micropost. (Use your technical sophistication (Box 1.1) to guess the syntax based on the other content in the file.) Confirm by visiting /users/1 that it worked.

`A: I change the app/views/users/show.html.erb`

`<p><strong>First Micropost:</strong><%= @user.microposts.first.content %></p>`

Q: The code in Listing 2.16 shows how to add a validation for the presence of micropost content in order to ensure that microposts can’t be blank. Verify that you get the behavior shown in Figure 2.16.

`A: When I try save the micropost without content and user, the browser show to me an error message:`
`User must exist
 Content can't be blank`

Q: Update Listing 2.17 by replacing FILL_IN with the appropriate code to validate the presence of name and email attributes in the User model (Figure 2.17).

`A: I change the FILL_IN to this:`

`class User < ApplicationRecord
  has_many :microposts
  validates :user, presence: true    # Replace FILL_IN with the right code.
  validates :email, presence: true    # Replace FILL_IN with the right code.
end`

# 2.3.4 Inheritance hierarchies

Q: By examining the contents of the Application controller file, find the line that causes ApplicationController to inherit from ActionController::Base.

`A: class ApplicationController < ActionController::Base`

Q: Is there an analogous file containing a line where ApplicationRecord inherits from ActiveRecord::Base? Hint: It would probably be a file called something like application_record.rb in the app/models directory.

`Yes, there is. (class ApplicationRecord < ActiveRecord::Base)`

# 2.3.5 Deploying the toy app

Q: Create a few users on the production app.

Q: Create a few production microposts for the first user.

Q: By trying to create a micropost with content over 140 characters, confirm that the validation from Listing 2.13 works on the production app.

`A: In production the browser return to me an error (Content is too long (maximum is 140 characters)).`