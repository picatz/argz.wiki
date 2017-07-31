# 🐲 Argz
Welcome to the **Argz** wiki!

## What is Argz?
Simply put: [Argz](https://github.com/picatz/argz) is a [command-line](https://en.wikipedia.org/wiki/Command-line_interface) application [library](https://crystalshards.xyz/?filter=argz) for [Crystal](https://crystal-lang.org/). 

##### What does it do though?
It provides several features for building full-fledged command-line applications or for being a starting off point to build your own command-line application framework. Or perhaps something I haven't thought of yet.

## Hello World
In Crystal, much like in Ruby ( _or even Python_ ) -- a simple application to print hello world to the screen would be a simple one-line program. 

```crystal
puts "Hello World"
```
This is probably one of the first things you may write when beginning to program in many languages or following tutorials.

### Extending Hello World to a Full Fledged Command-Line Application
Now that we know how to print `Hello World` to the screen, we may want to ship our brand new project out for all of our friends and co-workers to use to see the speed and efficiency of writing Crystal code. 

You may want to revise the application or extend features later on ( because, well, it is just a hello world application ) so you decide to make it a bit more official and use **Argz** to quickly bootstrap a decent looking command-line application.

```crystal
require "argz"

Argz::App.build do 
  name    "Example Application"
  version "1.0.0"

  command "Example" do
    long    "--hello-world"
    summary "Basic hello world command-line option."

    action do
      puts "Hello World!"
    end
  end
end

Argz::App.run!
```

After compiling your program `crystal build hello_world.cr`, when someone runs it `./hello_world` without providing any command-line arguments, they'll be greeted with a default help menu that looks like this:

```shell
Hello World
Version: 1.0.0
Usage: app.cr [Options]
   --hello-world 	Basic hello world command-line option.
-h        --help 	Print out this help menu. 
```

If they were to provide the `--hello-world` command line flag when they run the program `./hello_world --hello-world` they would see the best thing ever printed to the screen:

```shell
$ ./hello_world --hello-world
Hello World!
```

### Understanding the App Layout

The `Argz::App.build` block is meant to essentially wrap up all of the work to build a command-line application in one single DSL. `Argz::App` is just one of the modules/DSLs within `Argz` that make things work or that can be used, customized or extended by yourself for your needs.

#### Basic Metadata
Most metadata is optional, but should probably be provided to add context to your application in some way. Spaces between the keyword and the argument to that keyword is pretty much irrelevant. So, align stuff however makes you happy.
* `name` Provides a way to change the name of your application to something kick-ass.
* `version` Allows you to change / revise the versions of your applications, as you make it more kick-ass.
* `summary` Provides a short, concise description of your application.
* `description` Provides a place to have a long description of your application including whatever other metadata you want to put in there.
```crystal
Argz::App.build do 
  name    "Example Application"
  version "1.0.0"
  summary "Basic command-line app example with Argz."
  description "Argz provides many ways to pin relevant metadata to the application and event commands!"
end
```
#### Adding Commands
The `command name do` block ( like `command "Example" do` ) is use to create a new command for your application. 
* `short` Will allow you to specify the shorter form of the command-line flag.
* `long` Will allow you to specify the longer form of the command-line flag.
* `summary` Provides a short, concise description of your command-line flag.
* `description` Provides a longer, usually more flamboyant description of your command-line flag that might be ignored by most people but you move on with your life and accept that as fact. But, look, it's so easy to do! 😸 

The `example title do` block ( like `example "Basic Usage" do` ) within the `command name do` block is a way to create one or more examples for your command-line flag. Useful for people who may not know how to use more complex applications.

Lastly, the `action do` block is used to actually specify the actions that may be taken by a command-line flag when the application is run with that set.
```Crystal
Argz::App.build do 
  # previous metadata ...
  
  command "Example" do
    short   "-e"
    long    "--example"
    summary "This is just an example."
    example "Basic Usage" do
      "--example"
    end
    description "Essentially just a useless example that won't print hello world..."
    action do
      puts "Goodbye world!"
    end
  end
end
```

