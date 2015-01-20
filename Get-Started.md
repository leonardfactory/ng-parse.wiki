#Get started
> The documentation here provided is written in _CoffeeScript_, but you can use the component even with plain JavaScript.

##Installation
The first thing you will need in order to use NgParse is to install it.

The preferred way to do so, is via bower, just run in your project folder

```shell
$ bower install --save ng-parse
```

Then include sources in your HTML, just before loading app module i.e.

```html
<!-- ... -->
<script src="bower_components/ng-parse/dist/ng-parse.js"></script>
<!-- ... -->
```

Finally, add `ng-parse` to your module dependencies

```coffee
app = angular.module 'myApp', ['ng-parse']
```

##Extending `NgParse.Object`
In order to use all the features of this module, you must subclass `NgParse.Object` for each class stored on Parse.com, defining the attributes and their types.

For this example, we will create a simple `Movie` class. Furthermore, this definition is going to be defined in a factory, following angular best practices.

```coffee
angular
  .module 'myApp'
  .factory 'Movie', (NgParse) ->
    class Movie extends NgParse.Object
      @registerForClassName 'Movie'
      @defineAttributes [ 'title', 'genre', 'director' ]
```

Let's explain what's going on.
First, we are injecting NgParse into our factory. Then we are declaring a class, named 'Movie', based on a NgParse.Object: this class is the one we are going to use across our app to refer to movies.

* `@registerForClassName` static method allows us to declare the two-way binding between our class, Movie, and the Parse.com table named 'Movie', and will be used under the hood to perform all kind of sorcery.

* `@defineAttributes` instead generates the mapping between Parse.com fields and the properties of our objects. In this example we are using only raw attributes (they can be plain strings or numbers), however we will see in the next paragraphs how to use other attribute types such as **Relations**, **Arrays** and **Dates**.

###Creating new objects
To create a new object you can just type:

```coffee
movie = new Movie
movie.title = 'Blade Runner'
movie.director = 'Ridley Scott'

$scope.movie = movie
```

As you can see, since we defined our attributes, they are now available as object properties. For example, we can display the object we just created in a HTML template:

```html
<div class="movie"> {{movie.title}} - Directed By {{ movie.director }}</div>
<!-- this will show "Blade Runner - Directed By Ridley Scott" -->
```

###Saving an object
Now we need to save our movie to Parse. To do so we can call the `save()` method, that returns a `$q` promise.

```coffee
movie.save().then (savedMovie) ->
  console.log movie.id # Will print the `objectId` set by parse.
```

The promise will resolve with savedMovie as parameter, that due to the **shared models layer** behind NgParse, is going to be the same object as movie, so `movie === savedMovie` returns true.

> `objectId` and `id` properties can be used interchangeably, they refer to the same `objectId` property given by Parse.com.

###Updating objects
But wait, we forgot to add the genre! Updating objects is easily achieved calling again the `save()` method.

```coffee
movie.genre = 'Sci-Fi'
movie.save().then -> console.log "Updated object #{movie.objectId}"
```

###Deleting objects
To delete an object, call the `delete()` method.

```coffee
movie.delete().then -> console.log 'Movie has been deleted.'
```