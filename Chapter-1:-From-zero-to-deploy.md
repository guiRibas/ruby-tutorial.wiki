# Heroku Link
`https://radiant-spire-32825.herokuapp.com/`

# 1.1.1 Prerequisites
Q: Which website hosts the Ruby gem for Ruby on Rails? Hint: When in doubt, Google it. 

`A: The website hosts the Ruby gem is https://rubygems.org/.`

Q: What is the current version number of Rails?

`A: According to the website https://rubygems.org/gems/rails/versions the current version number of Rails is 5.2.1 launched in August 07, 2018.`

Q: As of this moment, how many total times has Ruby on Rails been downloaded? 

`A: According to the website https://rubygems.org/ Ruby on Rails has been downloaded 24,879,090,197 times.`

# 1.3.2 rails server
Q: According to the default Rails page, what is the version of Ruby on your system? Confirm by running ruby -v at the command line. 

`A: `

![](https://raw.githubusercontent.com/guiRibas/aps-ruby/master/images/1-3-2-rails-server-1.png)

Q: What is the version of Rails? Confirm that it matches the version installed in Listing 1.1. 

`A: `

![](https://raw.githubusercontent.com/guiRibas/aps-ruby/master/images/1-3-2-rails-server-2.png)

# 1.3.4 Hello, world!
Q: Change the content of the hello action in Listing 1.7 to read “hola, mundo!” instead of “hello, world!”. 

`A: `

![](https://raw.githubusercontent.com/guiRibas/aps-ruby/master/images/1-3-4-Hello%2C%20world!-1.png)

Q: Show that Rails supports non-ASCII characters by including an inverted exclamation point, as in “¡Hola, mundo!” (Figure 1.16).19 To get a ¡ character on a Mac, you can use Option-1; otherwise, you can always copy-and-paste the character into your editor. 

`A: Controller`

![](https://raw.githubusercontent.com/guiRibas/aps-ruby/master/images/1-3-4-Hello%2C%20world!-2.png)

`A: Web`

![](https://raw.githubusercontent.com/guiRibas/aps-ruby/master/images/1-3-4-Hello%2C%20world!-2-web.png)

Q: By following the example of the hello action in Listing 1.7, add a second action called goodbye that renders the text “goodbye, world!”. Edit the routes file from Listing 1.9 so that the root route goes to goodbye instead of to hello (Figure 1.17). 

`A: Controller`

![](https://raw.githubusercontent.com/guiRibas/aps-ruby/master/images/1-3-4-Hello%2C%20world!-controller-3.png)

`A: Routes`

![](https://raw.githubusercontent.com/guiRibas/aps-ruby/master/images/1-3-4-Hello%2C%20world!-routes-3.png)

`A: Web`

![](https://raw.githubusercontent.com/guiRibas/aps-ruby/master/images/1-3-4-Hello%2C%20world!-web-3.png)

# 1.5.3 Heroku deployment, step two
Q: By making the same change as in Section 1.3.4.1, arrange for your production app to display “hola, mundo!”. 

`A: Controller`

![](https://raw.githubusercontent.com/guiRibas/aps-ruby/master/images/1-5-3-Heroku-deployment,-step-two-controller-1.png)

`A: Web`

![](https://raw.githubusercontent.com/guiRibas/aps-ruby/master/images/1-5-3-Heroku-deployment,-step-two-web-1.png)

Q: As in Section 1.3.4.1, arrange for the root route to display the result of the goodbye action. When deploying, confirm that you can omit master in the Git push, as in git push heroku. 

`A: Controller`

![](https://raw.githubusercontent.com/guiRibas/aps-ruby/master/images/1-5-3-Heroku-deployment,-step-two-controller-2.png)

`A: Routes`

![](https://raw.githubusercontent.com/guiRibas/aps-ruby/master/images/1-5-3-Heroku-deployment,-step-two-routes-2.png)

`A: Web`

![](https://raw.githubusercontent.com/guiRibas/aps-ruby/master/images/1-5-3-Heroku-deployment,-step-two-web-2.png)

`A: Command`, Ps: We can't omit the **master**. 

![](https://raw.githubusercontent.com/guiRibas/aps-ruby/master/images/1-5-3-Heroku-deployment,-step-two-command-2.png)

# 1.5.4 Heroku commands
Q: Run heroku help to see a list of Heroku commands. What is the command to display logs for an app? 

`A: The command to display logs is heroku logs`

![](https://raw.githubusercontent.com/guiRibas/aps-ruby/master/images/%201-5-4-Heroku-commands-1.png)

Q: Use the command identified in the previous exercise to inspect the activity on your application. What was the most recent event? (This command is often useful when debugging production apps.) 

`A: The last log is about my last commit in Heroku.`

![](https://raw.githubusercontent.com/guiRibas/aps-ruby/master/images/1-5-4-Heroku-commands-2.png)
