### Week 1 - Command Pattern
_We want the commands/requests that we send through to start taking on a shape of their own. This week we implement the pattern and see what changes it forces in our application._
* Code: [e9b8449504be2d2ae8255726092ff32d3c9b3886] (https://github.com/ariugwu/storybox/tree/e9b8449504be2d2ae8255726092ff32d3c9b3886)
* Video: [YouTube] (https://www.youtube.com/watch?v=KaTacCWdT40)
* Resource(s):
 * Pattern Details: [Example from 'doFactory'] (http://www.dofactory.com/net/command-design-pattern)
   * Musing(s): We discovered that our Interpreter design pattern served as a decent 'Receiver' of commands. We also decided against encapsulating that receiver inside every Command. Instead we have the command inside the receiver. Hopefully this can be abstracted out using the dependency inversion principle later. Our Chain of Responsibility is still in control of our application flow, and our State pattern is doing a good job of isolating the business logic.
 * Vocabulary: Single Responsibility, Encapsulation, Dependency Inversion.

### Week 2 - Builder Pattern
_We're going to take advantage of our state pattern and the need for games to do some fancy stuff on creation. We already have a Factory pattern to find the game. Next we want to be able to finally control how exactly the game 'boots' depending on things like the current players position in the game._
* Code: 
* Video:
* Resource(s):
 * Pattern Details:
   * Musing(s): What does all of this single responsibility and abstraction buy us? Well, if we look at our Command Pattern: Each execute method inside a given command we only needs to code for it's needs, and to trap the exceptions which *it* might throw. That is, each command only needs to know about itself. Just like every state only needs to know about *itself*. 'Polymorphic' is a very lego-esque term. We're now using the builder pattern to introduce complexity to our game(s). However, the plumbing for how this will integrate is already established. In doing so we've cut through a lot of the initial design required for any module or component we wish to create. This is closely to related to the idea _api driven development_. If we were mechanical engineers we're say we're starting our design with the things it interfaces with. That interface is almost always driven by a constraint. i.e - "This valve as a through put of X and pressure of Y. Design a filter to attach to it." In our case we have this evolving chain of responsibility and a way to attach a game module as part of the flow. Our constraints (read: design patterns) free us to consider the "what" instead of losing time on the "how" or the "what".
 * Vocabulary: Polymorphic