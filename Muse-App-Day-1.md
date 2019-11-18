## Generate the Muse Rails App
1. `cd` into the directory that you want to create your app
1. Run this in your Terminal `rails new muse -d postgresql` to generate a new Rails app called Muse
	- `-d postgresql` tells Rails that we want to use a Postgresql database instead of SQLite3 (the default). This adds `gem pg` to our `Gemfile`
2. Be sure to `cd` into the `muse` project folder and open the project in your IDE of choice
4. Run `rails db:create db:migrate` to initialize our database and create a `db/schema.rb` file
5. Open a new Terminal tab and start the Rails server with `rails s`. You'll want to keep the server running in a seperate window to make your workflow easier.
6. In your browser, navigate to `http://localhost:3000`. You should see the Rails welcome page
6. Let's go ahead and make our first `git` commit:

    - `git add -A`
    - `git commit -m "first commit - created and migrated database"`

<br>

## Create our `Artist` Model

Let's kick the tires with Rails, Postgresql and Active Record. We'll start building the data layer of our Muse app by creating an `Artist` model.

1. Make sure to `cd` into your Muse App directory. Some starter code is [here](https://github.com/marcwright/muse-wdir) if you want to clone. Be sure to pull the `muse-setup` branch. That's the starting point for this lesson.


2. `rails g model Artist name hometown img albums:integer`
	- This command will create a **migration file** that will let the database know about our new Model
3. Run `rails db:migrate`
	- This command will write the **migration** file information to our `schema.rb`. It'll tell our Postgresql database to create an `artists` table with the appropriate fields.
