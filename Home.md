This repository contains demo code representing a tiny application based on the [`doix`](https://github.com/do-/node-doix) framework.

Although doing nothing useful, it can be easily extended to make some sense.

This guide shows basic concepts and ways to customize, step by step.

# Setup

## Prerequisites

To run the demo, you will need:
* [`git`](https://git-scm.com/downloads) 1.x+
* [`node.js`](https://nodejs.org/en/download) 18.x+
* [`npm`](https://www.npmjs.com/) access (any household Internet connection should do).

## Installation

* `git clone https://github.com/do-/node-doix-template-app.git`;
* run `npm i` in this directory;
* copy [`conf/config.json.orig`](https://github.com/do-/node-doix-template-app/blob/f5f7d0c8ef3e3fe91811ec2ed31a9e9366f37e82/conf/config.json.orig) somewhere (say, `/path/to/your/config.json`);
* edit your local copy, set the `logs` property to an existing writeable directory path.

## Run

`node index.js /path/to/your/config.json`

Then, press `Ctrl-C`. Your log must look like:

```
2025-05-03 08:10:33.302 16396/def/b44a7380-bc0a-4030-8f0d-666231d4bab1 > App.doInit {"request":{"type":"app","action":"init"}}
2025-05-03 08:10:33.303 16396/def/b44a7380-bc0a-4030-8f0d-666231d4bab1 < 3 ms
2025-05-03 08:10:34.016 16396/sch/e2cce19c-77ff-4396-8b26-e73221256e60 > App.doTick {"request":{"type":"app","action":"tick"}}
2025-05-03 08:10:34.017 16396/def/ddc72002-478b-43d2-bb42-5683e3917275 > Message.doSend {"request":{"type":"message","action":"send","id":"e2cce19c-77ff-4396-8b26-e73221256e60"}}
2025-05-03 08:10:34.017 16396/sch/e2cce19c-77ff-4396-8b26-e73221256e60 < 3 ms
2025-05-03 08:10:34.017 16396/def/ddc72002-478b-43d2-bb42-5683e3917275 < 1 ms
2025-05-03 08:10:35.015 16396/sch/56fbc2a9-87e0-4913-b2f5-b1a2ff4e89eb > App.doTick {"request":{"type":"app","action":"tick"}}
2025-05-03 08:10:35.017 16396/def/3bf7e3f7-0db1-493c-91cd-611790bb0862 > Message.doSend {"request":{"type":"message","action":"send","id":"56fbc2a9-87e0-4913-b2f5-b1a2ff4e89eb"}}
2025-05-03 08:10:35.018 16396/sch/56fbc2a9-87e0-4913-b2f5-b1a2ff4e89eb < 5 ms
2025-05-03 08:10:35.018 16396/def/3bf7e3f7-0db1-493c-91cd-611790bb0862 < 2 ms
2025-05-03 08:10:35.918 16396/def/c6ee5bf3-751a-4f54-9a1f-e64ea7267c91 > App.doClose {"request":{"type":"app","action":"close"}}
2025-05-03 08:10:35.919 16396/def/c6ee5bf3-751a-4f54-9a1f-e64ea7267c91 < 1 ms
```

Now, you are ready to read the code and further explanations.

# Application Modules

The log is about method calls: start and stop events are shown here. Start lines contain method names and parameters.

Apparently, methods called are chosen based on some `request` properties: module names correspond to `type`, method names to `action` values. It really is, this is how [naming conventions](https://github.com/do-/node-doix/wiki/NamingConventions) work.

In our example, those modules' sources are located in the [`lib/Content`](https://github.com/do-/node-doix-template-app/tree/f5f7d0c8ef3e3fe91811ec2ed31a9e9366f37e82/lib/Content) directory. Further down we'll see how it's configured, now let's just explore the modules mocking some business logic.

The [`Message`](https://github.com/do-/node-doix-template-app/blob/f5f7d0c8ef3e3fe91811ec2ed31a9e9366f37e82/lib/Content/Message.js) module contains a single method, `doSend`, that emulates some specific operation.

In the [`App`](https://github.com/do-/node-doix-template-app/blob/f5f7d0c8ef3e3fe91811ec2ed31a9e9366f37e82/lib/Content/App.js) module, we can find stubs for the application [startup](https://github.com/do-/node-doix-template-app/blob/f5f7d0c8ef3e3fe91811ec2ed31a9e9366f37e82/lib/Content/App.js#L5)/[shutdown](https://github.com/do-/node-doix-template-app/blob/f5f7d0c8ef3e3fe91811ec2ed31a9e9366f37e82/lib/Content/App.js#L15) procedures (check the log: they are are actually called first and last) and one more method, called `doTick`, indirectly invoking the abovementioned `Message.doSend`, just to illustrate the use of some internals.

In general, application modules like these ones consist of asynchronous methods implementing a pure business logic, separated from transport protocols, file formats etc. as much as possible.

## The Execution Context: the Key to the API

We see that [App.doTick](https://github.com/do-/node-doix-template-app/blob/f5f7d0c8ef3e3fe91811ec2ed31a9e9366f37e82/lib/Content/App.js#L29) uses fields from the magic `this` variable. Each business method is called with `this` set to a  [special object](https://github.com/do-/node-doix/wiki/Job#public) which properties and methods represent the `doix` API.

In particular, `this.request` is the same `"request"` that is seen in the log above, it' like the PHP's [$_REQUEST](https://www.php.net/manual/en/reserved.variables.request.php). Business methods receive incoming data via `this.request`, function parameters are never used.

Another mandatory field is `this.logger` representing a [winston](https://github.com/winstonjs/winston) Logger instance. There is little need to use it directly however, because most meaningful events are logged automatically.

Let's note here, too `this.app`: a reference to the hosting application object described some sections further down.

# More on the Workflow

The abovementioned `this` is always an instance of the [`Job`](https://github.com/do-/node-doix/wiki/Job) class implementing a single call lifecycle. Such instance is created for each individual call of a business method. The workflow is always the same, its [steps](https://github.com/do-/node-doix/wiki/Job#events) are fixed, what makes it fully observable. For example, each `Job` has a unique identifier (available as `this.id`, generated as UUIDv4 by default) which makes it easy to track down all related activity (at least, in logs).

But where do these `Job`s come from? Well, from, [JobSource](https://github.com/do-/node-doix/wiki/JobSource)s. Normally, most of them are diverse protocol adapters receiving incoming messages, like `WebService` defined in a related, but still extra module: [`doix-http`](https://github.com/do-/node-doix-http). And our isolated demo features the unique purely internal source of requests covered next.

# The Sample JobSource: The Schedule

Consider [`Schedule`](https://github.com/do-/node-doix-template-app/blob/f5f7d0c8ef3e3fe91811ec2ed31a9e9366f37e82/lib/Schedule.js): the class which source is put aside from application modules (as it represents infrastructure, not business logic). It inherits from [`Queue`](https://github.com/do-/node-doix/wiki/Queue): a special case of `JobSource` conceived as a base for implementing _*MQ_ analogs, like [`DbQueue`](https://github.com/do-/node-doix-db/wiki/DbQueue) — but this, too, is a bit another story.

Back to our limited demo: `Queue` is used here only as a `JobSource` capable to use a built in [`croner`](https://www.npmjs.com/package/croner) instance. In our derived class we have:
* [fixed](https://github.com/do-/node-doix-template-app/blob/f5f7d0c8ef3e3fe91811ec2ed31a9e9366f37e82/lib/Schedule.js#L7) the `cron` option as `'* * * * * *'`
* [set](https://github.com/do-/node-doix-template-app/blob/f5f7d0c8ef3e3fe91811ec2ed31a9e9366f37e82/lib/Schedule.js#L8) the `request` to `{type: 'app', action: 'tick'}`
* [made](https://github.com/do-/node-doix-template-app/blob/f5f7d0c8ef3e3fe91811ec2ed31a9e9366f37e82/lib/Schedule.js#L16) the `peek ()` method always return `{}`, which means "non empty request with default content only";
* [redefined](https://github.com/do-/node-doix-template-app/blob/f5f7d0c8ef3e3fe91811ec2ed31a9e9366f37e82/lib/Schedule.js#L20) the `onJobNext ()` method as a non-op to prevent our `JobSource` to call `peek ()` again after each job completed (the default `Queue` behavior, to process all data available).

As a result, we have a sequence of `App.doTick ()`s, one per second — since our class is properly instantiated. Let's see when it happens.

# The Registry of JobSources: The Application

As we have seen above, the `App.doTick ()` method launches a child business operation: `Message.doSend ()`. It might do it directly, as a function call, but such option appears to be very inconvenient: no observability, no proper logging, tight coupling etc. It might use the original `Schedule`'s (available as `this.src`) [`createJob ()`](https://github.com/do-/node-doix/wiki/JobSource#createjob-request---options--) method, but that would be wrong too: `Schedule` must create only scheduled jobs.

To avoid the mess, we have another [`JobSource`](https://github.com/do-/node-doix/wiki/JobSource), dedicated to create nested jobs. More precisely:
* there is an [`Application`](https://github.com/do-/node-doix-template-app/blob/f5f7d0c8ef3e3fe91811ec2ed31a9e9366f37e82/lib/Application.js#L68) instance that hosts two job sources:
  * a `Schedule` instance named `'schedule'`;
  * a base `JobSource` instance named `'default'`.

And, in particular, `App.doTick ()` invokes `Message.doSend ()` by the means of the `'default'` source using it via `this.app`. This is why `App.doTick ()` log lines are marked with '/sch/', and `Message.doSend ()` ones with '/def/'.

In general, each `JobSource` is attached to some [`Application`](https://github.com/do-/node-doix/wiki/Application) (receiving a reference as a mandatory constructor parameter). And every job created has access to the totality of the application's internals. 

Aside from `JobSource`s, it contains global settings applied to each newly created `Job`, for instance:
* the global [`conf`](https://github.com/do-/node-doix-template-app/blob/f5f7d0c8ef3e3fe91811ec2ed31a9e9366f37e82/lib/Application.js#L16) — to be visible as `this.conf`;
* the basic [error handler](https://github.com/do-/node-doix-template-app/blob/f5f7d0c8ef3e3fe91811ec2ed31a9e9366f37e82/lib/Application.js#L33) performing certain normalization (in case someone throws a non-Error etc.)

## Job Launching Methods

Our Application has two wrapper methods doing pretty the same thing: creating an new Job by the means of the `'default'` source and launching it: [process ()](https://github.com/do-/node-doix-template-app/blob/f5f7d0c8ef3e3fe91811ec2ed31a9e9366f37e82/lib/Application.js#L82) and [do ()](https://github.com/do-/node-doix-template-app/blob/f5f7d0c8ef3e3fe91811ec2ed31a9e9366f37e82/lib/Application.js#L76). This is not a code duplicate. These methods have fundamental differences, and both a necessary:
* the synchronous `process ()` returns immediately, which allows process decoupling — it's used by `App.doTick ()` for invoking `Message.doSend ()`;
* the asynchronous `do ()`, contrarily, waits for the job to be done and fails if there are problems — this is how application modules are used during startup / shutdown (see below).

# How Application Boots

Now let's take a look on the main program file passed to the node.js runtime [`index.js`](https://github.com/do-/node-doix-template-app/blob/f5f7d0c8ef3e3fe91811ec2ed31a9e9366f37e82/index.js) and note most important lines there:

* the configuration is [loaded](https://github.com/do-/node-doix-template-app/blob/f5f7d0c8ef3e3fe91811ec2ed31a9e9366f37e82/index.js#L4) (we might just `require` a JSON file, but it's always better to add some validation and isolate it in a module);
* the logger instance is [created](https://github.com/do-/node-doix-template-app/blob/f5f7d0c8ef3e3fe91811ec2ed31a9e9366f37e82/index.js#L5) (there may be more than just one Application, and the Logger is better shared, so it's separated too);
* the Application is [instantiated](https://github.com/do-/node-doix-template-app/blob/f5f7d0c8ef3e3fe91811ec2ed31a9e9366f37e82/index.js#L6);
* `App.doInit ()` is [invoked](https://github.com/do-/node-doix-template-app/blob/f5f7d0c8ef3e3fe91811ec2ed31a9e9366f37e82/index.js#L55) (this asynchronous step is conceived for things like updating a database in a single user mode);
* `Schedule` is [launched](https://github.com/do-/node-doix-template-app/blob/f5f7d0c8ef3e3fe91811ec2ed31a9e9366f37e82/index.js#L57) (this mostly emulates starting listening to incoming messages).

## Planning Shutdown

Here we add some words about the procedure allegedly performing the necessary cleanup on application end. It's the [`exit ()`](https://github.com/do-/node-doix-template-app/blob/f5f7d0c8ef3e3fe91811ec2ed31a9e9366f37e82/index.js#L8) function [hooked](https://github.com/do-/node-doix-template-app/blob/f5f7d0c8ef3e3fe91811ec2ed31a9e9366f37e82/index.js#L51) on termination signals. It waits for `App.doClose ()` and then disposes the `Logger`, which in turn leads to ending the process.

## Multi Process Mode

Now it's time to highlight some lines of code that we omitted before: they relate to the [cluster](https://nodejs.org/docs/latest/api/cluster.html) module.

Our sample configuration file has the following [line](https://github.com/do-/node-doix-template-app/blob/f5f7d0c8ef3e3fe91811ec2ed31a9e9366f37e82/conf/config.json.orig#L2) in it: 
```js
"workers": 0,
```
With `conf.workers === 0`, [`cluster.fork ()`](https://github.com/do-/node-doix-template-app/blob/master/index.js#L53) is [never called](https://github.com/do-/node-doix-template-app/blob/master/index.js#L53), so `cluster.isWorker` is always `false` and, in general, the program runs in the single process, single thread mode. When `App.doTick ()` invokes `Message.doSend ()`, decoupling works, but based on `setImmediate ()` fundamentally.

Having set the `workers` number to a positive value or deleted the line (which sets the number based on `availableParallelism ()`) and rerun the program, we'll see slightly different logs:
```
2025-05-03 18:43:23.082 3060/def/96a2d3a0-d555-4c38-8d42-44cf05247389 > App.doInit {"request":{"type":"app","action":"init"}}
2025-05-03 18:43:23.084 3060/def/96a2d3a0-d555-4c38-8d42-44cf05247389 < 4 ms
2025-05-03 18:43:24.009 3060/sch/7308032a-c194-4395-9f7f-bdc734e8d202 > App.doTick {"request":{"type":"app","action":"tick"}}
2025-05-03 18:43:24.011 3060/sch/7308032a-c194-4395-9f7f-bdc734e8d202 < 4 ms
2025-05-03 18:43:24.018 3060/9392/def/f042c64f-2170-4865-b6e7-d7a8734302e4 > Message.doSend {"request":{"type":"message","action":"send","id":"7308032a-c194-4395-9f7f-bdc734e8d202"}}
2025-05-03 18:43:24.018 3060/9392/def/f042c64f-2170-4865-b6e7-d7a8734302e4 < 5 ms
2025-05-03 18:43:25.007 3060/sch/e2821c36-e4b7-480e-ac8b-990f0f5eeaf9 > App.doTick {"request":{"type":"app","action":"tick"}}
2025-05-03 18:43:25.007 3060/sch/e2821c36-e4b7-480e-ac8b-990f0f5eeaf9 < 3 ms
2025-05-03 18:43:25.011 3060/9392/def/ff153dfe-a35c-4741-8ef7-8bfac0381dc2 > Message.doSend {"request":{"type":"message","action":"send","id":"e2821c36-e4b7-480e-ac8b-990f0f5eeaf9"}}
2025-05-03 18:43:25.011 3060/9392/def/ff153dfe-a35c-4741-8ef7-8bfac0381dc2 < 3 ms
2025-05-03 18:43:25.998 3060/def/077bcaa5-d561-46cc-a38c-978efecc0547 > App.doClose {"request":{"type":"app","action":"close"}}
2025-05-03 18:43:25.999 3060/def/077bcaa5-d561-46cc-a38c-978efecc0547 < 1 ms
```
Now, `Message.doSend ()` are executed in worker processes, while the `Shedule` invoking `App.doTick ()` resides in the primary one. The decoupling works completely another way: [Application.invoke ()](https://github.com/do-/node-doix-template-app/blob/f5f7d0c8ef3e3fe91811ec2ed31a9e9366f37e82/lib/Application.js#L88) method (not [overridden](https://github.com/do-/node-doix-template-app/blob/f5f7d0c8ef3e3fe91811ec2ed31a9e9366f37e82/lib/Application.js#L70), unlike in single process mode), forwards the request object to a random available worker, and it [lets](https://github.com/do-/node-doix-template-app/blob/master/index.js#L62) its local Application process the data.

# More on Logging Customization

The [Logger](https://github.com/do-/node-doix-template-app/blob/f5f7d0c8ef3e3fe91811ec2ed31a9e9366f37e82/lib/Logger.js) initialization code may seem quite cumbersome, but in fact it mostly contains sample code better to have in hand: like the [path validation](https://github.com/do-/node-doix-template-app/blob/f5f7d0c8ef3e3fe91811ec2ed31a9e9366f37e82/lib/Logger.js#L18), for example.

Let's note just one thing concerning `cluster`: the [transport](https://github.com/do-/node-doix-template-app/blob/f5f7d0c8ef3e3fe91811ec2ed31a9e9366f37e82/lib/Logger.js#L47) sending `winston`'s info objects as messages to the primary process. This works together with [that](https://github.com/do-/node-doix-template-app/blob/f5f7d0c8ef3e3fe91811ec2ed31a9e9366f37e82/index.js#L25) line in `index.js` that routes those messages into the local, primary, Logger instance. As a result, all `winston`'s traffic will be recorded with a single file transport, which ensures consistency and proper rotation.

And, finally, let's explain the meaning of [`Application.addJobSource ()`](https://github.com/do-/node-doix-template-app/blob/f5f7d0c8ef3e3fe91811ec2ed31a9e9366f37e82/lib/Application.js#L56) method. It has nothing to do with the general workflow, it's only to do this:

```js
Object.defineProperty (jobSource, Tracker.LOGGING_ID, {value: `${prefix}/${name.substring (0, 3)}`, writable: false})
```
This line of code sets the [special property](https://github.com/do-/node-events-to-winston?tab=readme-ov-file#id-auto-discovery) used as an individual `JobSource` specific prefix in log messages (example: "3060/9392/def" for the "default" source running in PID=9392 forked from PID=3060).