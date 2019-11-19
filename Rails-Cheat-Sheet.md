Create a new rails app with postgresql database.
<br>
`rails new app_name -d postgresql`

create database.
<br>
`rails db:create db:migrate`

Start rails server.
<br>
`rails s`

create model
<br>
`rails g model Model name:string age:integer alive:boolean`

Alter the database.
<br>
`rails db:migrate`


Rails console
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
1- We need to search for the element 
<br>
`variable= find_by(:id)`
2- Update
<br>
`variable.Attribute = 'newValue'`
3- Save
`variable.save`

(Update using key and value)
<br>
`modelName.update(key: value)`

To delete an element
<br>
`modelName.destroy`

To return the previous version before migrate 
<br>
`rails db:rollback STEP=1`

