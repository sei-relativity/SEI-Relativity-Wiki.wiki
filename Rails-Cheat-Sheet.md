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
