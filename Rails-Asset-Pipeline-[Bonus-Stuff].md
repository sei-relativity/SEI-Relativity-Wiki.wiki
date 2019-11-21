
### Navbar
- create (_nav.html.erb) file in (app/views/layouts)
- paste this code in it

```html
<nav class="navbar navbar-expand-md navbar-dark bg-dark mb-4">
  <a class="navbar-brand" href="/">Muse</a>
  <button class="navbar-toggler" type="button" data-toggle="collapse" data-target="#navbarCollapse" aria-controls="navbarCollapse" aria-expanded="false" aria-label="Toggle navigation">
    <span class="navbar-toggler-icon"></span>
  </button>
  <div class="collapse navbar-collapse" id="navbarCollapse">
    <ul class="navbar-nav mr-auto">
      <li class="nav-item active">
        <%= link_to('Home', artists_path, class: 'nav-item nav-link active') %>
      </li>
      <li class="nav-item active">
        <%= link_to('New artist', new_artist_path, class: 'nav-item nav-link active') %>
      </li>
    </ul>
    <form class="form-inline mt-2 mt-md-0">
      <input class="form-control mr-sm-2" type="text" placeholder="Search" aria-label="Search">
      <button class="btn btn-secondary my-2 my-sm-0" type="submit">Search</button>
    </form>
  </div>
</nav>
```
- put `<%= render 'layouts/nav' %>` in (app/views/layouts/application.html.erb) before `<%= yield %>`



### Bootswatch
- download desired theme
- add to (app/assets/stylesheets)
- comment out bootstrap


### Boostrap file & adding images
- create (bootstrap.html.erb) file in (app/views/artists/bootstrap.html.erb)
- create route to link url to code in (config/routes.rb) and write `get "bootstrap", to: "artists#bootstrap"`
- paste this code in it

```html
<main role="main" class="container">

<div class="bd-example">
  <div id="carouselExampleCaptions" class="carousel slide" data-ride="carousel">
    <ol class="carousel-indicators">
      <li data-target="#carouselExampleCaptions" data-slide-to="0" class="active"></li>
      <li data-target="#carouselExampleCaptions" data-slide-to="1"></li>
      <li data-target="#carouselExampleCaptions" data-slide-to="2"></li>
    </ol>
    <div class="carousel-inner">
      <div class="carousel-item active">
        <%= image_tag("1.jpg", alt: "1", class: "d-block w-100", style: "margin: auto") %>
        <div class="carousel-caption d-none d-md-block">
          <h5 class="text-secondary">First slide label</h5>
          <p>Nulla vitae elit libero, a pharetra augue mollis interdum.</p>
        </div>
      </div>
      <div class="carousel-item">
        <%= image_tag("2.jpg", size: "300x300", alt: "2", class: "d-block w-100", style: "margin: auto") %>
        <div class="carousel-caption d-none d-md-block">
          <h5 class="text-secondary">Second slide label</h5>
          <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit.</p>
        </div>
      </div>
      <div class="carousel-item">
        <%= image_tag("3.jpg", alt: "3", class: "d-block w-100", style: "margin: auto") %>
        <div class="carousel-caption d-none d-md-block">
          <h5 class="text-secondary">Third slide label</h5>
          <p>Praesent commodo cursus magna, vel scelerisque nisl consectetur.</p>
        </div>
      </div>
    </div>
    <a class="carousel-control-prev" href="#carouselExampleCaptions" role="button" data-slide="prev">
      <span class="carousel-control-prev-icon" aria-hidden="true"></span>
      <span class="sr-only">Previous</span>
    </a>
    <a class="carousel-control-next" href="#carouselExampleCaptions" role="button" data-slide="next">
      <span class="carousel-control-next-icon" aria-hidden="true"></span>
      <span class="sr-only">Next</span>
    </a>
  </div>
</div>

<div class="jumbotron">
    <h3>Example</h3>
    <h6 class="lead">This example is a quick exercise to illustrate how the jumbotron works.</h6>
    <a class="btn btn-md btn-info" href="/bootstrap" role="button">View page »</a>
  </div>

</main>
```
- go to localhost:3000/bootstrap
