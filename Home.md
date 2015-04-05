# Introduction

ProJS is a tiny JavaScript framework for object and component prototyping. It uses pure object prototyping instead of class-based inheritance (no need for class.prototype) and ordinary JavaScript variables for referencing DOM elements (no need for document.querySelector or document.getElementById).

# Hello world

The [Hello world](http://en.wikipedia.org/wiki/%22Hello,_World!%22_program) program in ProJS is:

`c('span', document.body, null, 'Hello world');`

[Hello world demo](http://jsfiddle.net/2vkekr71/)

# Creating elements

HTML elements are created with the `c()` function, with up to four arguments:

`c(tag, parent, className, text)`

## Ordinary HTML elements

To create plain elements, like a div, `tag` is the only argument needed:

`var div = c('div');`

The `text` argument is added as the `innerHTML` for the element. Since `text` is the fourth argument, the unused arguments need to be set to null (or any false value):

`var span = c('span', null, null, 'Some text');`

The `parent` argument allows elements to be added to a parent element. For example to add the span to the div:

`var span = c('span', div, null, 'Some text');` 

The `className` argument sets the CSS class for the element:

`var span = c('span', div, 'big-text', 'Some text');` 

## Adding already created element to parent

If an already created element needs to be added to a parent element, the `c()` function is called with that element as the first argument instead of a tag name:

`c(span, div);`

## Composite elements

The `o()` function in ProJS allows composite elements to be written as prototype objects. A `constructor()` function generates the composite element by setting it to `this.element`:

    CaptionImage = {};
    CaptionImage.constructor = function() {
       var compIm = c('div');
       var div = c('div', compIm);
       var image = c('img', div, 'image');
       image.src = this.src;
       div = c('div', compIm);
       var caption = c('span', div, 'caption', this.caption);
       this.element = compIm;    
    };

And to use the composite element the `o()` function creates an object from the prototype CaptionImage object:

    var ci = o(CaptionImage, {
        src:'http://s9.postimg.org/f1hvyh28f/James_Webb_Mirror.jpg',
        caption:'James Webb Space Telescope mirror. Wikimedia Commons.'
    });
    c(ci, document.body);

[Composite element demo](http://jsfiddle.net/g702L0po/)

# Components

JavaScript components in ProJS are written by using the `Component` prototype object which has methods for event listeners:

    ClickableImage = o(Component);
    ClickableImage.constructor = function() {
        var ci = this.captionImage;
        ci.image.addEventListener('click', function(event) {
            alert('Clicked on image. ' + event);
        });
        this.element = ci.element;
    };

The above example uses the composite CaptionImage object (modified with `this.image = image`). Here is an example of using the component ClickableImage:

    var ci = o(CaptionImage, {
        src:'http://s21.postimg.org/auf9hzc4n/energy_arc.jpg',
        caption:'Energy arc. Wikimedia Commons. (Click on image)'
    });
    var clickable = o(ClickableImage, {captionImage:ci});
    c(clickable, document.body);


[Component demo](http://jsfiddle.net/Lcpvboum/)

The first example doesn't use the event listener functionality in `Component`. In this second example the `on()`, `off()` and `updateView()` methods are used to make the alert box only appear for the first click on the image:

    ClickableImage = o(Component);
    ClickableImage.constructor = function() {
        var clickable = this;
        var ci = this.captionImage;
        ci.image.addEventListener('click', function(event) {
            clickable.updateView('click', event);
        });
        this.element = ci.element;
    };
    
    // Using the component
    
    var ci = o(CaptionImage, {
        src:'http://s21.postimg.org/auf9hzc4n/energy_arc.jpg',
        caption:'Energy arc. Wikimedia Commons. (Click on image)'
    });
    var clickable = o(ClickableImage, {captionImage:ci});
    var oneTime = function(event) {
        alert('Clicked on image. (only shown once) ' + event);
        clickable.off(oneTime);    
    };
    clickable.on('click', oneTime);
    c(clickable, document.body);

[Component demo with event listener](http://jsfiddle.net/wgjz7Lkz/)

# Constructors

## Constructor chaining

Constructors in ProJS can be chained by calling inherited prototype objects' constructors:

    Person = {}
    Person.constructor = function() {
        alert('Constructor for Person called.');
    };
    
    // Employee inherits from Person
    Employee = o(Person);
    Employee.constructor = function() {
        Person.constructor.call(this);
        alert('Constructor for Employee called.');
    };
    
    // Testing constructor chaining
    var joe = o(Employee);

Notice that when this constructor chaining example is run, the constructor for `Person` is called twice. The first call to `Person.constructor()` happens in `Employee = o(Person);`. This is object prototyping instead of class instantiation. The prototypes `Person` and `Employee` are ordinary objects and the capitalization of the names is just to indicate that these objects are used as prototypes.

[Constructor chaining demo](http://jsfiddle.net/dn85sfyy/)

## Passing arguments to constructors

In ProJS arguments to constructors can be added in the call to `o()`:

    var bob = o(Person, {name:'Bob'});
    var alice = o(Person, {firstName:'Alice', lastName:'Johnson'});
    var miles = o(Employee, {firstName:'Agent', lastName:'Smith', department:'Cyberdyne'});

If this was classical object-oriented programming with classes this would break encapsulation. ProJS uses pure object prototyping without classes and a different design principle than class-based inheritance. Instead of the arguments being given to the constructor they are added directly as attributes to the constructed object.

# Custom events

Components in ProJS can handle events or arbitrary types. Event types are identified with a type name and are sent to event listeners with the `updateView()` method. It's slightly different than the ordinary model-view-controller (MVC) design pattern. Each component in ProJS can be a model, view and/or controller. The view for a component are the surroundings connected to it through the `on()` method.

To use a custom event type, simply use a different name than the standard event type names in JavaScript. In this example an event type called `color-change` is used in a color picker component:

    function clicked() {
        picker.updateView('color-change', this.style.backgroundColor);
    }

Events in ProJS can be any JavaScript type or object. In the color picker example the event is a string with an RGB value.

[Demo of the color picker component](http://jsfiddle.net/aq4hjcp0/)

# Asserted objects

When many event types and objects are used in an application, asserted objects make it easier to manage how objects and event types are connected to each other. An asserted object only needs to communicate with other asserted objects via events, without having any knowledge about the other asserted objects. This decouples asserted objects from each other.

Asserted objects in ProJS inherit the `Asserted` prototype object. Event types and asserted objects are registered with the `Assert.register()` method together with assertion types `'sends'`, `'receives'` or `'io'`. The `'io'` type asserts that an object both receives and sends the specified event type. The arguments for `Assert.register()` are arrays in the form `[eventType, assertedObject, assertionType]`.

Example:

    // Asserted prototype objects
    ChatPanel = o(Asserted);
    MessageList = o(Asserted);
    ChatController = o(Asserted);
    
    // Register event types and asserted objects
    Assert.register(
        ['focus-chat', ChatPanel, 'receives'],
        ['chat-message', ChatPanel, 'sends'],
        ['chat-message', MessageList, 'receives'],
        ['chat-message', ChatController, 'io']);
    
    // Asserted object instantiation
    var chatPanel = o(ChatPanel);
    // Add asserted object to the app
    c(chatPanel, app);

When an asserted object tries to send or receive an event of an unregistered type an exception is thrown. This prevents asserted objects from sending or receiving events of wrong types.

Asserted objects send events with the `send()` method and receive events with the `receive()` method. To stop receiving events the `disconnect()` method is called.

Asserted event names are restricted to contain only `a-z`, `0-9` and dashes `-`. An asserted event name must begin with a letter and cannot end with a dash, only contain lowercase letters, only one dash between words and cannot end with a dash. An example of a valid asserted event name is `valid-event-name` while `Invalid--event-name-` is invalid.

Inherited asserted objects are allowed to send and received events according to the assertion types registered by their prototypes. If for example object `Employee` inherits from an asserted prototype object `Person` then it can send and receive events registered for `Person`.

[ Chat demo using asserted objects](http://jsfiddle.net/nmrspqj0/)

# Ajax event server

The `Server` object sends and receives events to and from an Ajax web server and acts as an ordinary asserted object.

Application code is added to the `Server.constructor` function, such as:

    Server.constructor = function() {
        var asserted = this;
        this.receive('tweet', function(tweetStatus) {
            asserted.ajax('tweet-sent', tweetStatus);		
        });
    };

In this case the event server will receive a tweet event from some asserted object(s) and send the tweet status to the web server. Events are sent to the web server as Ajax calls with HTTP parameter `'type'` set to an event type (`tweet-sent` in the example) and the HTTP parameter `'value'` set to a JSON string of the event (`tweetStatus`).

The web server returns a JSON string for `{type:eventType, value:event, error:errorObject}`. The JSON string from the web server is automatically converted and sent as an event to asserted objects that are registered as receivers of the event type (`tweet-sent`), or if an error occurred as the original event type with `-error` added, which in the example becomes `tweet-error`.

Errors can either be generated by the web server application or as HTTP errors. In both cases the error will be sent with the event type that was given as argument to `Server.ajax()` with `-error` added. Only when both the HTTP status code is 200 (OK) and no error in the event received from the web server will the event type be the same as the argument given to `Server.ajax()`.

The `Server.connect(eventType)` method makes the server object listen to the specified event type and redirect every event received to the Ajax web server.

The event types are registered with `Assert.register()`, for example:

    Assert.register(
            ['tweet', TweetInputArea, 'sends'],
            ['tweet', Server, 'receives'],
            ['tweet-error', Server, 'sends'],
            ['tweet-error', TweetController, 'receives'],
            ['tweet-sent', TweetController, 'receives'],
            ['tweet-sent', Server, 'sends']); 

The server is instantiated by:

    o(Server, {uri:'/some/path/'});

The value of `uri` is used for all Ajax calls.

# App container

The `App` object is a prototype for an application container. This allows the whole application to be contained within a single global instance variable. Objects are added to the application with the `add()` method.

    window.app = o(App);
    app.add(o(MyComponent));

The `element` parameter defaults to adding a `div` to `document.body` with CSS class name `app` (.app). The `element` argument can be specified to override the default behavior: 

    (function(ns) {
        var app = o(App, {element:rootElement});
        var testComponent = o(MyComponent);
        app.add(testComponent);
        app.add(o(Server, {uri:'/test'}));
        ns.app = app;
    })(this);





# Syntax

    c(tag, parent, className, text)

The function `c()` creates and adds HTML elements.

Purpose | Example
--- | ---
Create a standard element | `c('div')` 
Create and add element to parent | `c('span', div)`  
Add already existing element to parent |  `c(span, div)` 
Create an element with CSS class | `c('img', td, 'my-image-class')`
Create an element with CSS class and inner HTML | `c('span', td, 'my-text', 'Hello world')`
Using null for unused parameters | `c('span', null, null, 'Some text')`

***

    o(prototype, ...attribute objects)

The function `o()` creates an object from a prototype object.

Purpose | Example
--- | ---
Create object from prototype | `o(Person)` 
Create object from prototype with attribute | `o(Person, {name:'Joe'})` 
Define constructor for prototype | `Person.constructor = function() {}`
Define composite element | `Person.element = topParent`

***

    o(Component)

The `Component` prototype object has methods for sending and receiving custom events.

Purpose | Example
--- | ---
Create component | `o(Component)` 
Send event | `component.updateView('some-event-type', anyObject)`
Receive events | `component.on('event-type', listenerFunction)`
Stop receiving events | `component.off(someListenerFunction)`

***

    Assert.register(...registryEntries)
    registryEntry = [eventType, assertedObject, assertedType]

The method `Assert.register()` registers event types for asserted objects.

Purpose | Example
--- | ---
Register to receive events | `['init-app', MyApp, 'receives']` 
Register to send events | `['open-document', Menu, 'sends']` 
Register to both receive and send | `['tweet', TweetController, 'io']`

***

    o(Asserted)

The `Asserted` object is the base prototype for asserted objects.

Purpose | Example
--- | ---
Send event | `assertedObject.send('user-logged-in', currentUser)`
Send event with timeout | `viewController.send('show-user-status', userStatus, 1000)`
Receive events | `userView.receive('show-user-status', userListener)`
Stop receiving events | `userView.disconnect('show-user-status', userListener)`

***

    o(Server, {uri:uri})

The `Server` object has methods for sending and receiving events between asserted objects and an Ajax web server.

Purpose | Example
--- | ---
Redirect event to web server | `this.connect('my-event-type');` 
Send data to web server | `this.ajax('add-user', userData);` 
Receive data from web server | `this.ajax('get-user', userId);` 

***

    o(App, {element:rootElement})

The `App` object is a container for all objects in the application.

Purpose | Example
--- | ---
Create app container | `app = o(App);` 
Add component to the app | `app.add(component);` 

# Licensing

ProJS is license and copyright free.

# Source

[The ProJS source](https://github.com/AndersLindman/ProJS/blob/master/js/projs.js)