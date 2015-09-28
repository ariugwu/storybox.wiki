### Week 1 - Factory Pattern
_It helps to start with a "thing". This will help to give our application an identity to drive context and brainstorming._
* Code: [ccc9587dc716795c08fdeeb092415de852ae5395] (https://github.com/ariugwu/storybox/tree/ccc9587dc716795c08fdeeb092415de852ae5395)
* Video: [YouTube] (https://www.youtube.com/watch?v=6E0xRffXS0Y)
* Resource(s):
 * Pattern Details: [Example from Code Project] (http://www.codeproject.com/Tips/737117/Factory-Pattern-Example-in-Csharp)
 * Pattern Kata: [Trello] (https://trello.com/b/06otOYJh/code-kata-c-factory-pattern-creational) | [Github] (https://github.com/ariugwu/FactoryPatternKata)
 * Project Structure: [David Fowler's Gist](https://gist.github.com/davidfowl/ed7564297c61fe9ab814)
 * Vocabulary: Switch, Dictionary, Enum, Interface

### Week 2 - Interpreter Pattern
_The next step in our critical thinking is to decide how user input will be translated into something our context can understand._
* Code: [a753882eb37feec5bc36ec9af95685ea074c6873] (https://github.com/ariugwu/storybox/tree/a753882eb37feec5bc36ec9af95685ea074c6873)
* Video: [YouTube] (https://www.youtube.com/watch?v=l8RDVPuuh3w)
* Resource(s):
 * Pattern Details: [Source Making] (https://sourcemaking.com/design_patterns/interpreter/c-sharp-dot-net)
 * Vocabulary: [Value vs Reference] (http://blogs.msdn.com/b/tq/archive/2005/10/06/478059.aspx), Abstract

### Week 3 - Context Object Pattern
_A context is a container that logically groups related data. Usually aware of what it's currently doing and what it's already done (within reason). It provides a convenient (lightweight) object that can be passed between tiers and modules._
* Code: [4a04833ede591c1342db4773b31844dbac374938] (https://github.com/ariugwu/storybox/tree/4a04833ede591c1342db4773b31844dbac374938)
* Video:[YouTube] (https://www.youtube.com/watch?v=-H3nylcB1ro)
* Resource(s):
 * Pattern Details: [White Paper from Vanderbilt University] (http://www.cs.wustl.edu/~schmidt/PDF/Context-Object-Pattern.pdf)
 * Rant Talking Point(s):
   * [Barbara Oakley: "Learning How to Learn"] (https://www.youtube.com/watch?v=vd2dtkMINIw)
    * [Stop Treading Water: Learning to Learn] (https://yow.eventer.com/yow-2014-1222/stop-treading-water-learning-to-learn-by-edward-kmett-1750)
    * [The Feynman Algorithm] (http://drtomcrick.com/2011/04/26/feynman-problem-solving-algorithm/)
  * Vocabulary: [Property] (https://msdn.microsoft.com/en-us/library/x9fsa0sw.aspx), [Namespace] (http://stackoverflow.com/a/16092975)

### Week 4 - State Pattern
_A critical part of our context is the ability to tell what state it is currently in. This along with other metadata can be used to implicitly drive functionality._
* Code: [ebf53b109f21a45217ffd57b679afa287a866d0c] (https://github.com/ariugwu/storybox/tree/ebf53b109f21a45217ffd57b679afa287a866d0c)
* Video: [YouTube] (https://www.youtube.com/watch?v=T-12cIGx1Vc)
* Resource(s):
 * Pattern Detail: [DoFactory] (http://www.dofactory.com/net/state-design-pattern) | [The State Design Pattern vs. State Machine] (http://www.codeproject.com/Articles/509234/The-State-Design-Pattern-vs-State-Machine)
 * Pattern Kata:
 * Musing: The _State_ pattern is very similar to the _Strategy_ pattern. Where they differ is that the _State_ pattern when changed should give the appearance that the context itself has changed classes. For example: A video game has a 'Menu' state and a 'Playing' state however the input device is the same. The buttons take on a totally different personality between the two states. One state is designed for option navigation and the other is for player control. Now when inside the game a different _strategy_ might be loaded in order to control a player differently in different scenarios. The 'attack' button may employ in different ways but it always attacks. When in the 'Menu' state you'd never expect the attack button to start firing missiles! Because of this the changing of state can be an expensive operation. Assets need to be loaded or disposed of or entire subsystems may need to be brought online or taken down. While this is a behavioral pattern it offers performance and maintenance benefits that rival most of the _Structural_ and _Creation_ patterns when compared in isolation.

### Week 5 - Chain of Responsibility Pattern
_Now we want to give some basic flow to how our application moves input through the system. This canal system of locks and channels allows for well structured and extensible code._
* Code: [8fa01cff4e7d51cd287a593a30c38cfcd9ae5763] (https://github.com/ariugwu/storybox/tree/8fa01cff4e7d51cd287a593a30c38cfcd9ae5763)
* Video: [YouTube] (https://www.youtube.com/watch?v=_DCAErKmDmo)
* Resource(s):
 * Style Guide:
 * Rant Talking Point(s):
   * [Saving Agile with BDD and Cucumber – Interview with Matt Wynne] (http://blog.fogcreek.com/saving-agile-with-bdd-and-cucumber-interview-with-matt-wynne/)
 * Vocab: [Accessibility Levels] (https://msdn.microsoft.com/en-us/library/ba0a1yw2.aspx) , virtual, technical debt, [Single responsibility principle] (https://en.wikipedia.org/wiki/Single_responsibility_principle)

### Week 6 - Facade Pattern
_Lastly, let's give our context something of an API so that using it is less confusing. Moving forward we'll pay a lot of attention to keeping our API clean, and intuitive._
* Code: [8c015c1eda93851e72e28bd6473aae1ea5ffc29f] (https://github.com/ariugwu/storybox/tree/8c015c1eda93851e72e28bd6473aae1ea5ffc29f)
* Video:
* Resource(s):
 * Musing(s): We're starting to create something fairly 'opinionated'. I think this has a very special and well meaning definition in the software world. Ideally it means that you give up some creative freedom in exchange for built in functionality, solid architecture, and some level of abstraction from lower level programming. This 'buy in' is a big part of what makes programming in C# (or any high level language) so productive. Especially in MS frameworks stacked on stop of .NET (i.e. WCF, MVC, WebAPI, MEF, etc). We don't have to *really* understand the code running close to the metal. We can appreciate and digest as we go. This allows us to be productive on day one. Design patterns can be very opinionated in this way. We want to give ourselves and other developers a way to use, develop, and extend the application will still giving all code a sense of consistency. So hopefully as we close out on the facade pattern what you've gained is an opinionated approach to starting off a project with good architecture. *tl;dr - All code should appear to be written in the same 'voice'. This requires an _opinionated_ approach with guidelines and constraints.*
 * Vocab: Process Flow Diagram, Business Process Diagram, [Open / Closed Principle] (http://joelabrahamsson.com/a-simple-example-of-the-openclosed-principle/)