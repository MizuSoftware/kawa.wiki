# Introduction

While being an extremely small library, keen is designed to provide full control over how it works.  
To achieve this, a complete abstraction layer composed of few classes is described here.

## Subscription

A `Subscription` is an object able to consume a given event instance.  
In addition to the function that consumes an event, a `priority` and `topic` are required to simplify manipulation by buses.

Even if this object seems fairly easy to implement, most of the performances optimizations come from it.  
Compilation inlining, JIT inlining, ASM... All these features result in major performance results, either at instantiation or invocation.

## Listener

A `Listener` is an object that associates event topics to a list subscriptions. `Listener`s are only for registration purposes, they can be seen as "subscription holders" and are not stored by buses.

Once again, many way to represent listeners are possible: Classes, instantiated by builders...

## Bus

A `Bus` is an object used to actually publish events and allow subscriptions to consume them.
