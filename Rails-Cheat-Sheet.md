## Activation Record (ORM Framework)
ORM stands for O: Object, R: Relational, M: Model
- Represent Model and it's Data
- Represents Associations between Models
- Validate Models before they get saved to the DB
- Active Record is the M in MVC
- Model is also your business data logic
Create a new rails app with postgresql database.
<br>
<br>
`rails new app_name -d postgresql`

Create database.
<br>
`rails db:create db:migrate`

Start rails server.
<br>
`rails s`

Create model
<br>
`rails g model Model name:string age:integer alive:boolean`

Alter the database.
<br>
`rails db:migrate`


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

ِAfter adding to seeds file , in the terminal: 
<br> 
`rails db:seed`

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

To return the previous version before migrate 
<br>
`rails db:rollback STEP=1`
<br>

Clear and seed the database
<br>
`rails db:reset`

For connection issue with the Database not allowing you to drop the the Database, it will disconnect from the database
<br>
```
psql
\c muse_development
SELECT pid, pg_terminate_backend(pid) 
FROM pg_stat_activity 
WHERE datname = current_database() AND pid <> pg_backend_pid();
```
<br>
Create a dependent model
<br>

```
rails g model ChildModel parent_model:references name info
```

<br>
then
<br>

 `rails db:migrate`

<br>
then edit the child model file to ensure the once the parent model is destroy, children get destroy also.
<br>

```has_many :child_models, dependent: :destroy```

<br>
check parent to make sure it have this many to one relationship
<br>

`belongs_to :parent_model`

<br>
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

`db:setup` = `db:drop db:create db:migrate db:seed`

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