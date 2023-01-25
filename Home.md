Welcome to the CifoJava2023 wiki!

# Movie/Review Project

## Movie and Review classes: core model

The `Movie` and `Review` classes are two separate classes that are used in the **Movie/Review** project.

The `Movie` class represents a movie, it will have properties like `title`, `director`, `release date`, etc. and `methods` to access those properties. For example, it might have a `getTitle` method to get the title of the movie, a `setDirector` method to set the director of the movie, etc. It could also have a property `reviews` which is a `List` of `Review` objects associated with the movie.

The `Review` class represents a review of a movie, it will have properties like the reviewer's `name`, review `date`, `rating`, etc. and methods to access those properties. It could also have a property movie which is the movie that is being reviewed.

In this project, the `Movie` class **has a relationship** with `Review` class, where a `Movie` **has many** `Reviews`, **and each `Review` belongs to a `Movie`**. This relationship is represented by the reviews property in `Movie` class and the movie property in the `Review` class.

Both classes are used by the `MovieManager` class to store, update, retrieve and delete data related to the movies and reviews. The MovieManager class uses the HashMap to store the Movie objects and their Reviews and also allows to save them in a json file using the saveMoviesToJson method.

## MovieManager

The `MovieManager` class is a class that is responsible for managing a collection of `Movie` and `Review` objects. It has a HashMap named movies, which stores the movies as key-value pairs, with the key being a String representing the title of the movie, and the value being a Movie object.

The class has several static methods that allow you to perform CRUD (Create, Read, Update, and Delete) operations on the movies HashMap. These methods include:

- The `createMovie` method, which takes in a title and a Movie object, adds the movie to the movies HashMap, and increments the quantity of movies.
- The `getMovie` method, which takes in a title and returns the corresponding Movie object from the movies HashMap.
- The `updateMovie` method, which takes in a title and a new Movie object, replaces the existing Movie object in the movies HashMap with the new one.
- The `deleteMovie` method, which takes in a title and removes the corresponding Movie object from the movies HashMap.
- The class also has a method saveMoviesToJson which convert the movies HashMap to a JSON string, then saves the JSON string to a file in the home directory of the current Linux user.

The class is also implemented as singleton, this way all the methods are related to one instance and make sure that the data is managed in a centralized and consistent way.

In general this project allows to create, read, update and delete Movie and Review objects and store them in a HashMap and also save them in a json.

![Movie_review_uml](https://github.com/AlbertProfe/wiki/blob/master/images/javase/uml_moviemanager.png)


