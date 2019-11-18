
## Uninstall :boom: 
- First run this command: <br> `gem uninstall rails` <br><br>
**You should see a success message when it's done saying: "Successfully uninstalled rails-< version-number >"**

<br>

- Second run this command: <br> `gem uninstall railties` <br><br>
**You will get a message saying: "If you remove this gem, these dependencies will not be met.
Continue with Uninstall?" type "y" for all future messages.**
**You should see a success message when it's done saying: "Successfully uninstalled railities-< version-number >"**

<br>

## Check :bangbang: 
- Make a check before installing rails to make sure it has been successfully uninstalled by typing in your terminal: <br> `rails -v` <br> and it should show you a message saying: "rails: command not found"

**psst: if it doesn't show try restarting the terminal.**

<br>

## Install Version 5 :sparkles: 
- Now go ahead an install rails version 5.2.3: 
<br>`gem install rails --version=5.2.3`

<br>

## Check again :bangbang: 

<br> command: `rails -v`
<br> message: Rails 5.2.3
<br><br>
**psst: if it doesn't show try restarting the terminal.**

<br>

## DROP DATABASE :smiling_imp: 
- Let's get rid of the database we've created so far with rails 6 using these steps: <br>
  - in your terminal: `psql`
  - once you're in psql type: `DROP DATABASE muse_development;` and then `DROP DATABASE muse_test;`
**Don't forget the semicolons**

<br>

## Removing and Reinstalling the Rails App
- Remove the old muse file made with rails 6.0<br>
  - in your terminal go to the folder containing the muse file, run `rm -rf muse`
  - recreate the rails file in terminal, run `rails new muse -d postgresql`
  - create the db, cd into the muse folder, run `rails db:create`,then run `rails db:migrate`
  - test the app, run `rails s`
  - create the database, run `rails g model Artist name hometown img albums:integer`
  - migrate the database, run `rails db:migrate`

<br>
<h1 align="center"> And you're done!</h1>