
## Activation Record (ORM Framework)
ORM stands for O: Object, R: Relational, M: Model
- Represent Model and it's Data
- Represents Associations between Models
- Validate Models before they get saved to the DB
- Active Record is the M in MVC
- Model is also your business data logic

<hr>

# Steps to Create new Rails app
<table>
<tr>
<th>What it does</th>
<th>Command</th>
</tr>
<tr>
<td>Create a new rails app with postgresql database.
</td>
<td><code>rails new app_name -d postgresql</code></td>
</tr>
<tr>
<td>Create database</td>
<td><code>rails db:create db:migrate</code></td>
</tr>
<td>Start rails server</td>
<td><code>rails s</code></td>
</tr>

</table>

# Steps to Create new Rails Model
<table>
<tr>
<th>What it does</th>
<th>Command</th>
</tr>
<tr>
<td>Create model and migration files</td>
<td><code>rails g model Model name:string age:integer alive:boolean</code></td>
</tr>
<tr>
<td>Alter the database and create the table</td>
<td><code>rails db:migrate</code></td>
</table>

# Rails Database Commands
<table>
<tr>
<th>What it does</th>
<th>Command</th>
</tr>
<tr>
<td>Create Database</td>
<td><code>rails db:create</code></td>
</tr>
<tr>
<td>Drop Database</td>
<td><code>rails db:drop</code></td>
</tr>
<tr>
<td>Drop then Create databse</td>
<td><code>rails db:reset</code></td>
</tr>
<tr>
<td>Alter/create/change tables in the database </td>
<td><code>rails db:migrate</code></td>
</tr>
<tr>
<td>Return to a previous migration, STEP=1 will return 1 migration back, STEP= n will return n migration back </td>
<td><code>rails db:rollback STEP=1</code></td>
</tr>
<tr>
<td>Seed data from the seed file  to the database</td>
<td><code>rails db:seed</code></td>
</tr>
</table>

For connection issue with the Database not allowing you to drop the the Database, these commands will disconnect all users  from the database
<br>
```
psql
\c yourDatabaseName_development
SELECT pid, pg_terminate_backend(pid) 
FROM pg_stat_activity 
WHERE datname = current_database() AND pid <> pg_backend_pid();
```


# Creating has_many models:

### 1- create models
```
rails g model Artist name albums:integer
```

```
rails g model Song artist:references name 
```
### 2- migrate 
```rails db:migrate```

### 3- Add the Active record relationship

```
# app/models/artist.rb
class Artist < ApplicationRecord
  has_many :songs, , dependent: :destroy
end

# app/models/song.rb
class Song < ApplicationRecord
  belongs_to :artist
end
```

# Creating has_and_belongs_to_many models:

### 1- Create models

```
rails g model recipe name
```

```
rails g model ingredient name
```
### 2- Create migration file for a join table between recipe and ingredient
``` rails g migration CreateJoinTableRecipesIngredients recipe ingredient```
### 3- Migrate
```rails db:migrate```
### 4- Add the Active record relationship

`models/recipe.rb`

```
class Recipe < ApplicationRecord
  has_and_belongs_to_many :ingredients
end
```

`models/ingredient.rb`

```
class Ingredient < ApplicationRecord
  has_and_belongs_to_many :recipes
end
```
# Creating has_many thorugh:
### 1- Create models

```
rails g model doctor name
```

```
rails g model patient name
```

```
rails g scaffold appointment reason:string doctor_id:integer patient_id:integer
```
### 2- Migrate
```rails db:migrate```
### 4- Add the Active record relationships
`models/doctor.rb`
```
   class Doctor < ActiveRecord::Base
      has_many :appointments
      has_many :patients, through: :appointments
    end
```
`models/patient.rb`
```
    class Patient < ActiveRecord::Base
      has_many :appointments
      has_many :doctors, through: :appointments
    end
```
`models/appointment.rb`
```
    class Appointment < ActiveRecord::Base
      belongs_to :doctor
      belongs_to :patient
    end
```
<hr>
<hr>
<hr>
Rails console
<br>
`rails c`

Access the Active Record (Model / Database)
<br>
`ModelName.action` (create , all , count ...)

Input a Database Record from the Rails console
<br>
`ModelName.create(name:"ExampleName", age:9000, alive:true)`
<br>
or
<br>
`object = ModelName.new(name:"ExampleName", age:9000, alive:true)`
<br>
`object.save()`

Delete a Database input
<br>
`object.destroy`


To view all data in the db in Rails Console
<br>
`ModelName.all`

To search for a certain data by id
<br>
`ModelName.find(:id)`

To search for a certain data by attribute 
<br>
`ModelName.find_by(Attribute:'value')`
<br>
Find returns one data row in an object (hash)

<br>
To search and get multiple rows
<br>

`ModelName.where(Attribute:'value')`
<br>
Where returns multiple data rows, in an array of objects (hash)


To update an element in db
<br>
(First Method using variable)
<br>
1- We need to search for the element 
<br>
`variable= find_by(:id)`
<br>
2- Update
<br>
`variable.Attribute = 'newValue'`
<br>
3- Save
<br>
`variable.save`
<br>

(Second Method using key and value)
<br>
`ModelName.update(key: value)`

To delete an element
<br>
`object.destroy`




<br>
Show routes
<br>

`rails routes`

Edit the router so it access both parent and child models, and gives it RESTful access
router file should be
```
Rails.application.routes.draw do
  root 'parent#index'  
  resources :parents, :children
end
```
<br>
Creating a controller
<br>
run the command 

```
rails g controller models
```

<br>

In the controller add action methods #Index (to show all)
<br>
```
class ModelsController < ApplicationController
  def index 
      @models = Model.all  
  end
end
```
<br>

In the view create

```
 <% @models.each do |model| %>
      <tr>
        <td><%= link_to model.name, model_path(model) %></td>
      </tr>
<% end %>
```

This will iterate through the model data and get the name
<br>

In the controller add action methods #show (to show a specific one)
<br>
```
def show
  @parent_model = ParentModel.find(params[:id])
  @children_model = @parent_model.children_model
end
```
<br>

Creating the models controller
```
class ModelsController < ApplicationController
  def index 
      @models = Model.all  
  end
end
```

This is a model for the dependents controller, ChildrenController, Or Songs
this will allow you to add a new child to the parent

```
   def new
        @parent_model = ParentModel.find(params[:parent_model_id])
        @child_model = ChildModel.new
    end

    def create 
        parent_model = ParentModel.find(params[:child_model][:parent_model_id])
        ChildModel.create(params.require(:child_model).permit(:title, :genre, :parent_model_id))
        
        redirect_to parent_model
    end
```

Creating a Form in the view to go to the controller
```
<%= form_for @child_model do |f| %>
  <div class="input-field col s6">
      <%= f.label :title, 'Title' %>
      <%= f.text_field :title %>
  </div>
  <div class="input-field col s6">
      <%= f.label :genre, 'Genre' %>
      <%= f.text_field :genre %>
  </div>
  <%= f.submit "Submit", :class => "btn waves-effect waves-light" %>
<% end %>
```
to pass information from the view from the URL to the child's controller, use hidden field

```
 <%= f.hidden_field :parent_model_id, :value => @parent_model.id %>
```

<br>
Database commands (rails db:example_command)
<br>

`db:reset` = `db:drop db:create`

<br>


For connecting tables to be joined  go to the controller and use through
```
class ModelOne < ApplicationRecord
    has_many :joined_models
    has_many :modelTwos, through: :joined_tables
end

```

migrating joined tables
```
rails g migration CreateJoinTableModelOnes1ModelTwos model_one model_two
```