### Week 1 - Command Pattern
_We want the commands/requests that we send through to start taking on a shape of their own. This week we implement the pattern and see what changes it forces in our application._
* Code: [e9b8449504be2d2ae8255726092ff32d3c9b3886] (https://github.com/ariugwu/storybox/tree/e9b8449504be2d2ae8255726092ff32d3c9b3886)
* Video: [YouTube] (https://www.youtube.com/watch?v=KaTacCWdT40)
* Resource(s):
 * Pattern Details: [Example from 'doFactory'] (http://www.dofactory.com/net/command-design-pattern)
   * Musing(s): We discovered that our Interpreter design pattern served as a decent 'Receiver' of commands. We also decided against encapsulating that receiver inside every Command. Instead we have the command inside the receiver. Hopefully this can be abstracted out using the dependency inversion principle later. Our Chain of Responsibility is still in control of our application flow, and our State pattern is doing a good job of isolating the business logic.
 * Vocabulary: Single Responsibility, Encapsulation, Dependency Inversion.