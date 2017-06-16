## Scenario 1: Adding to an existing Nymph project

You're just getting started working on a new (to you) Nymph-based project, and you've never used Nymph before.  You've read up about the concepts of Processors and Data objects, but you're not quite sure how to go about making new ones.  You're also familiar with the layer model of Nymph: User, Application, and Data.  You have an idea of what you want to accomplish, and now you need to get it into code.

Here's the prototypical Nymph-based development process:

1. You have an idea for a task that needs to be done in an analysis.  This is an action, a verb, so it's going to be a new Processor.

1. You then think of what Data you'll be acting on, the nouns.  For now you're just thinking about the non-extensible data objects that exist at the Data Layer.

1. With those in mind, you should know something about the Data that will be the output of your Processor.

1. You copy the template Processor header and source files from Nymph, and rename them appropriately.

1. So your processor will have a function to do its job, `void DoSomething(const InputData& inData, OutputData& outData)`, and that's where you start the development work.  That's where the action of your processor goes (or in functions called by that function, of course).

1. Note that you're doing all of this at the Data Layer.  You're not yet worrying about Application Layer concerns like Signals, Slots, Extensible Data, or configuring the Processor.

1. You also have to create the output Data class.

1. You add configurable parameters to you processor as you need them (but again, not worrying about filling out the Configure() function).

1. And of course you then need to test the basic functionality, so you make a test program that creates some fake InputData, and makes sure the OutputData that results is right.

1. Once you have all of that (it doesn't necessarily have to be finished completely, but it should be in some reasonably usable state), you can start adding the Application Layer components.  This should be pretty straightforward with everything else already in place.

    1. You add Signal and Slot objects.

    1. You fill out the Configure() function.

    1. You create the Extensible Data class with one of the two macros used for that purpose.

1. Now you're ready to test your Processor integrated with the rest of the project!
