
squire-rails has generator which can make sample easily.

before you run generator, you must prepare some code.
this generator needs twitter-bootstrap and font-awesome.

1, best easy way is to use twitter-bootstrap gem.
twitter-bootstrap gem already has font-awesome.

2, Or manual
other way, you get twitter bootstrap css and font-awesome font and css and put code on rails assets manually.

So This articl explains using twtiter-bootstrap gem.

Write to Gem

```ruby
gem 'twitter-bootstrap-rails', github: 'seyhunak/twitter-bootstrap-rails', branch: 'bootstrap3'
gem 'squire-rails'
```

run to install

```bash
bundle install
```
Create scaffold

```bash
rails g scaffold Post title:string description:text
```
And run.

```bash
bundle exec rake db:migrate
```
Run the following command to adapt the design of twitterbootstrap in view of the posts.

```bash
rails g bootstrap:themed Posts
```

expand the javascript and css of squire in assets.

```bash
bundle exec rails g squire_rails:example
```

if you use `require_tree .` in application.js, it require squire example code automatically. 

But if you use `require_directory .`, open the `app/assets/javascripts/application.js` to add the following.


```javascript
//= require_tree ./squire
```

this is same thing.if you use `require_directory .` in application.css,open the `app/assets/stylesheets/application.css` and add the following.

```scss
*= require squire/Squire-UI 
```

Open the `app/views/posts/_form.html.erb` 
Turn off the display of description.


```ruby
<%= f.text_field :description, :class => 'form-control', :style => 'display:none' %>
```
Add the following in the form_for instead.

```ruby
<%= f.text_area :description, :id=>"seditor" %>
```

Open the `app/views/posts/edit.html.erb`, add the following.

```ruby
<%= javascript_tag do %>
var $post_description = '<%= raw @post.description.gsub("'", "\\\\'") %>';
<% end %>
```
Open the `app/assets/javascripts/posts.js.coffee`, add the following.

```coffeescript
$(document).on 'ready page:load', ->

  $editor_id = "seditor"

  if document.getElementById($editor_id)
    UI = new SquireUI(
      replace: 'textarea#'+$editor_id,
      buildPath: "/",
      height: 300
      id: "post_editor"
    )

    if typeof $post_description != 'undefined'
      UI.setHTML $post_description

    $('form').submit ->
      $('#post_description').val(UI.getHTML()).change()
      return

```
##result

![](https://raw.githubusercontent.com/wiki/cndlhvn/squire-rails/images/collection.jpg)
