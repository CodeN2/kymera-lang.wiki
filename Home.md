### Welcome to the kymera-lang wiki!
![Chimera Card - Ragnarok](https://vignette1.wikia.nocookie.net/ragnarok8812/images/6/64/ChimeraCard.png/revision/latest?cb=20130219000434)

Kymera lang is a new programming language based on some parts of Python 3.x, Ruby, Go, C#, C and TypeScript.


## Naming
Kymera is based on word **"Chimera"** that is:
> _"...a mythological, fire-breathing monster, commonly represented with a lion's head, a goat's body, and a serpent's tail."_
 [[1]](http://www.dictionary.com/browse/chimera)

Like a chimera, Kymera is created based on some parts of another languages:
* Use the simple syntax and semantics like Python 3.x and Ruby;
* Use Object-oriented programming from C#;
* Use pointer and assembly like C;
* Use .Net Core 2.x to compile like C#;
* Use parallel programming like Go;
* Use module system like Ruby and Go;
* Use package manager like npm;
* And other things from this languages.


## Features


## Philosophy
Kymera use python ([PEP 20](https://en.wikipedia.org/wiki/Zen_of_Python)) and ruby on rails ([DRY](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself) and [CoC](https://en.wikipedia.org/wiki/Convention_over_configuration)) philosophy.

Besides these philosophies, Kymera uses some of the [Unix Philosophy](https://en.wikipedia.org/wiki/Unix_philosophy) below:

**Note:** In some cases, replace the word 'program' by module or package.
* Write programs that do one thing and do it well.
* Write programs to work together.
* Small is beautiful.
* Build a prototype as soon as possible.
* Choose portability over efficiency.
* Rule of Modularity.
* Rule of Composition.
* Rule of Separation.
* Rule of Simplicity.
* Rule of Parsimony. 
* Rule of Transparency.
* Rule of Robustness.
* Rule of Representation.
* Rule of Least Surprise.
* Rule of Silence.
* Rule of Repair.
* Rule of Economy.
* Rule of Generation.
* Rule of Optimization.
* Rule of Extensibility.

Kymera also has its own philosophy:
* Ever use Kymera design pattern.
* Stop to use Java now.
* Do more, write less.
* Play Ragnarok.


## Uses
As it works with .Net Core, the Kymera can run in windows, linux and mac os.


## Sample code


    package main # Define main module like Go lang.

    from standard import *

    class Post(){

        get int id
        get_set string title, string body, string author

        # Initialize method
        func constructor(int id, string author, string title, string body){
            this.id = id # The 'this' is optional.
            this.title = title
            this.body = body
        }
    }

    func main() {

        post = Post(0, 'Chewbacca' 'Programming language', 'Lorem ipsum dolor sit amet, consectetur adipiscing elit...')

        println("The title is: ${post.title}.")
        println("The author is: ${post.author}.")

        println("The body before: ${post.body}")

        post.body = "Sed pharetra turpis vehicula orci sodales, interdum blandit libero scelerisque."
        println("The body after: ${post.body}")
    }

    # The output
    > The title is: Programming language.
    > The author is: Chewbacca
    > The body before: Lorem ipsum dolor sit amet, consectetur adipiscing elit...
    > The body after: Sed pharetra turpis vehicula orci sodales, interdum blandit libero scelerisque.


## Tools
* Kymera CLI



