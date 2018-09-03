# Heroku Link
`https://limitless-ridge-38175.herokuapp.com`

# 3.1 Sample app setup

Q: Confirm that Bitbucket renders the Markdown for the README in Listing 3.3 as HTML.

`A:`

![](https://raw.githubusercontent.com/guiRibas/aps-ruby/chapter3/sample_app/app/assets/images/readme-sample-app.png)

Q: By visiting the root route on the production server, verify that the deployment to Heroku succeeded.

`A:`

![](https://raw.githubusercontent.com/guiRibas/aps-ruby/chapter3/sample_app/app/assets/images/heroku-success.png)

# 3.2.1 Generated static pages

Q: Generate a controller called Foo with actions bar and baz.

`A: I run this command in command line: rails generate controller Foo bar baz`

    class FooController < ApplicationController
      def bar
      end

      def baz
      end
    end

Q: By applying the techniques described in Box 3.1, destroy the Foo controller and its associated actions.

`A: I run this command in command line: rails destroy controller Foo bar bar`

    Running via Spring preloader in process 11775
      remove  app/controllers/foo_controller.rb
      route  get 'foo/bar'
    get 'foo/baz'

# 3.4.2 Adding page titles (Green)

Q: You may have noticed some repetition in the Static Pages controller test (Listing 3.24). In particular, the base title, “Ruby on Rails Tutorial Sample App”, is the same for every title test. Using the special function setup, which is automatically run before every test, verify that the tests in Listing 3.30 are still green. (Listing 3.30 uses an instance variable, seen briefly in Section 2.2.2 and covered further in Section 4.4.5, combined with string interpolation, which is covered further in Section 4.2.2.).

`A: Archive -> test/controllers/static_pages_controller_test.rb`

![](https://raw.githubusercontent.com/guiRibas/aps-ruby/chapter3/sample_app/app/assets/images/static-pages-test.png)

# 3.4.3 Layouts and embedded Ruby (Refactor)

Q: Make a Contact page for the sample app.16 Following the model in Listing 3.15, first write a test for the existence of a page at the URL /static_pages/contact by testing for the title “Contact | Ruby on Rails Tutorial Sample App”. Get your test to pass by following the same steps as when making the About page in Section 3.3.3, including filling the Contact page with the content from Listing 3.40.

`A: Archive -> app/views/static_pages/contact.html.erb`

    <% provide(:title, "Contact") %>
    <h1>Contact</h1>
    <p>
      Contact the Ruby on Rails Tutorial about the sample app at the
      <a href="http://www.railstutorial.org/contact">contact page</a>.
    </p>

`A: Archive -> test/controllers/static_pages_controller_test.rb`

    [...]
    test "should get contact" do
      get static_pages_contact_url
      assert_response :success
      assert_select "title", "Contact | #{@base_title}"
    end
    [...]

`A: Archive -> app/controllers/static_pages_controller.rb`

    [...]
    def contact
    end
    [...]

`A: Archive -> config/routes.rb`

    Rails.application.routes.draw do
      get 'static_pages/home'
      get 'static_pages/help'
      get 'static_pages/about'
      get 'static_pages/contact'
      root 'application#hello'
    end

# 3.4.4 Setting the root route

Q: Adding the root route in Listing 3.41 leads to the creation of a Rails helper called root_url (in analogy with helpers like static_pages_home_url). By filling in the code marked FILL_IN in Listing 3.42, write a test for the root route.

`A: Archive -> test/controllers/static_pages_controller_test.rb`

    test "should get root" do
      get root_url
      assert_response :success
    end

Q: Due to the code in Listing 3.41, the test in the previous exercise is already green. In such a case, it’s harder to be confident that we’re actually testing what we think we’re testing, so modify the code in Listing 3.41 by commenting out the root route to get to red (Listing 3.43). (We’ll talk more about Ruby comments in Section 4.2.1.) Then uncomment it (thereby restoring the original Listing 3.41) and verify that you get back to green.

`A: Archive -> config/routes.rb`

    Rails.application.routes.draw do
    # root 'static_pages#home'
      get  'static_pages/home'
      get  'static_pages/help'
      get  'static_pages/about'
    end

`Then I run the tests and I get this result: 5 runs, 8 assertions, 0 failures, 1 errors, 0 skips`

`After that, I remove the hash`

    [...]
    root 'static_pages#home'
    [...]

`And I run again the tests with this result: 5 runs, 9 assertions, 0 failures, 0 errors, 0 skips`



