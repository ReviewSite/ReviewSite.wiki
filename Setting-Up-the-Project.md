Here's how to get started:

1. Fork the main Git Repo
2. Clone your fork locally
3. Install VirtualBox
4. Install Vagrant
5. Spin up the Vagrant box:
    $ cd ReviewSite/vagrant_postgres91_utf8_rails
    $ vagrant up # vagrant up will provision the Vagrant box, create the databases, and run the bundler
    $ vagrant ssh
    $ cd workspace
6. Set up local environment:
    $ echo "PORT=9292" > .env
    $ echo "RACK_ENV=development" >> .env
    $ rake db:migrate
    $ rake db:seed # add dummy data to local environment
7. Set up test environment:
    $ RAILS_ENV=test rake db:migrate