## Introduction

Signal handling is one of most fundamental concepts of PGGI, indeed it's what make the application interact.
The purpose of PGGI is to make event-driven applications. Every time an action is performed or when a user interacts with the application a signal is launched. This signal will inform the different component of PGGI of the event that occurred so they can react accordingly.

Signal handling basically consists of connecting a signal to its signal handler, and of course, writing the signal handler itself. The job of generating the signal whenever an action occurs is taken care by PGGI.
Although signal generation does not guarantee that the user has performed some action. It is possible to manually generate a signal, and PGGI generates signals internally all the time.

## Signals

As discussed before, it is essential for any application to respond to some action that is triggered either by the user or automatically. Signals help the program in knowing when a particular action has taken place so that you can act on it.

Every widget has a set of signals associated with it. This means that, the widget is capable of emitting any of those signals depending on the action it receives. Also remember that signals are inherited across classes, and hence the child class always derives all of the signals of its parent and may add a few of its own.

An important concept to know here is that it is possible to emit a signal without the user performing an action at all. Most widgets have functions that will emit a particular signal when you use them, irrespective of whether the user has actually performed an action or not. An example of such a function is the clicked() method of GButton, which will emit the clicked signal for the button. 