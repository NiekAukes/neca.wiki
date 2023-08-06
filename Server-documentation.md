# Rules and Contexts

## General
Rules and Contexts form the backbone of neca. they are used to handle events and store data. A rule is a function that is invoked when an event is fired in a context. A context is a place where events can be fired and data can be stored. Every program has a global context, using the global ruleset. A context can have its own ruleset, which can be used to override the global ruleset.

## Rules
a rule is a function that takes a context and an event as arguments.
it is invoked when an event is received in the `Context`

example of a rule:
```python
from neca.events import event
@event('message') # @event is a decorator that registers the function as a rule, the function attached will be invoked when an event of type 'message' is received
def message(context, event):
    print(event)
```
this code creates a rule in the global ruleset. this ruleset is used as a default ruleset for all contexts. a context can have its own ruleset.


the example below shows how to create your own ruleset and add a rule to it.
```python
from neca.events import Ruleset, event
my_ruleset = Ruleset()

@my_ruleset.event('message')
def message(context, event):
    print(event)
```

### Conditions
you can add a condition to a rule by using the `@condition` decorator.
```python
from neca.events import Ruleset, event, condition

@event('message')
@condition(lambda context, event: event == 'hello')
def message(context, event):
    print(event)
```
the condition is a function that takes a context and an event as arguments and returns a boolean value. if the condition returns `True` the rule will be invoked, otherwise it will be ignored.

<div class="warning">
    When using custom rulesets, you need to use 
    <code>@my_ruleset.condition</code> 
    instead of 
    <code>@condition</code>
</div> 

## Contexts
a context is a class that inherits from `neca.Context`. it is used to store data and rules. a context must have a `Ruleset`, if no ruleset is provided, the global ruleset will be used.

a context is a place where events can be fired. when an event is fired in a context, all rules will be checked and invoke if the conditions are met.

example of how to use a context:
```python
@event('message') # this rule will be added to the global ruleset
def message(context, event):
    context.fire('message', context['abc']) # this will fire the 'message' event in the context
```

a context may store data. this data can be accessed by using the operator (`[]`).

### Creating a context
you can also create your own context by using `create_context()` in `neca.events`.
```python
from neca.events import create_context, Ruleset
my_ruleset = Ruleset()
ctx = create_context(ruleset=my_ruleset, "MyContext")
```

<style>
    .warning {
        background-color: #eed20220;
        padding: 10px;
        border-radius: 5px;
    }

</style>


# Events
## Firing events
Events can be fired in a context by using the `fire` method.
```python
context.fire('message', 'hello world')
```
The `fire` method takes two arguments: the event type and the event data.

### firing events in other contexts
in addition to the `fire` method in a specific context, there is also the `fire_global` method in `neca.events`, and a `fire_all` method in `neca.Context`. the `fire_global` method fires an event in the global context, and the `fire_all` method fires an event in all contexts.
```python
from neca.events import fire_global, fire_all

fire_global('message', 'hello world') # fires only in the global context
fire_all('message', 'hello world') # fires in all contexts
```

### Delayed events
you can also specify a delay for the event to be fired after a specific amount of time.
```python
context.fire('message', 'hello world', delay=5) # fires after 5 seconds
```

### fire_immediate
Events fired with the `fire`, `fire_global` or `fire_all` methods are executed by the event loop. This means that the code after the `fire` method will be executed before or at the same time as the event is fired. if you want to wait for the event to be handled before continuing, you can use the `fire_immediate` method.
```python
context.fire_immediate('message', 'hello world') # fires immediately without waiting for the event loop
```

# Extending your web server with Flask
the neca web server is based on flask, a python web framework. this means that you can use flask to extend your web server with new features, such as new endpoints or pages (if that's desired).

new endpoints can be used to transfer data from your brows

to use the flask framework, you need to import it and import the app object from `neca.settings`.
```python
from flask import Flask
from neca.settings import app, socket
```

for more information about flask, visit the [flask documentation](https://flask.palletsprojects.com/en/2.0.x/).

### Adding a new endpoint
to add a new endpoint, you need to use the `route` decorator from flask. this decorator takes the path of the endpoint as an argument.
```python
@app.route('/hello')
def hello():
    return 'hello world', 200 # returns 'hello world' with a status code of 200 (OK)

@app.route('/hello/<name>')
def hello_name(name):
    return f'hello {name}', 200 # returns 'hello <name>'
```

see the [routing](https://flask.palletsprojects.com/en/2.0.x/quickstart/#routing) section of the flask documentation for more information.

### Adding a new page
to add a new page, you need to use the `render_template` function from flask. this function takes the name of the template as an argument.
```python
from flask import render_template

@app.route('/hello')
def hello():
    return render_template('hello.html') # returns the contents of the 'hello.html' template
```

templates are stored in the `templates` folder. see the [templates](https://flask.palletsprojects.com/en/2.0.x/quickstart/#rendering-templates) section of the flask documentation for more information.