Here's how to manually test the site:

1. The db/seeds.rb file contains dummy data for the site. You can look in here to see what is generated when running rake db:seed; it includes users, reviews, feedback, and so on.

2. The "Dev Environment" panel, which can be seen at the top of the page in both local and QA environments, contains an input field where you can change who you're viewing the site as. To change your perspective, you need to type in the correct "Okta Name". Below are some defaults contained in db/seeds.rb:

To view as an admin => okta_name = "admin"
To view as an AC => okta_name = "sally" 
To view as a random person => okta_name = "george"
To view as someone without an account => okta_name = {make up some gibberish}