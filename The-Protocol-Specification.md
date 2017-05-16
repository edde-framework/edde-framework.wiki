v1.1 (still work in progress)

## Changelog

* Initial release v1.0
* Added general data structure (Node) and referential implementation in JSON and XML

## Typography used

`Keyword` is specific to the *Protocol* and has different meaning than keyword, for example `Request` != request.

## Overview

The *Protocol* is generic way how to establish communication between internal components in an application and between components in general. Main goal is to create and define set of simple objects and rules, how they are interacting. With this general approach it is possible to create robust scalable application with native support of multiple languages, regardless of protocol and transport layer.

### Security

In general there is no security implementation directly in the *Protocol* as this should be up to implementer to decide if it is needed and how to implement it. Thus missing digests and `Packet` verifications are intentional to leave free implementation and keep `Packet` simple.

### Data format

There is no definition of transport format (for example json, xml, binary, ...); there is only general definition of `Packet` structure which must be followed.

### Transport

Transport is free to choose as it could be direct TCP connection or HTTP transport; it's up to individual `Node`s to implement compatible transport and data format. With this `Packet` format will be all the times same, there should be only small layer transforming incoming `Packet` to internal structure.

### Protocol state

Definition of an application state is not related to the *Protocol* itself so every implementation should do it's job by the character of the application. *Protocol* only provides way how to transfer data in standard way

## Common

The *Protocol* is built with efficiency in mind, that means any request can transfer set of objects and retrieve another set of objects, for example there could be sent `Request` which could get defined answer, including another `Response` and also some `Event` objects or whatever is actually available for the given target.

That means a side acceptig a *Protocol* `Packet` must be able to process all elements of the packet.

The *Protocol* is used as *open session*, that means any `Node` could say anything in any moment; for example there could be a `Request`, a `Response` to that request alongside with another `Response` to a previously sent `Message`. In general that *open session* does NOT mean statefull transfer.

## Elements

### Overview

* `Node` is general application implementing protocol (could be on same or foreign machine)
  * in this case does not matter of application language or transfer medium, application only should understand the protocol itself
* `Element` is general name for any object in the *Protocol*
* `Packet` is an envelope holding all transferred objects
* `Request` is an object requesting some exact action of some exact target
  * when a `Request` is marked as "async", response could came in the moment or later
* `Response` is a response to previously sent `Request`, not necessarily sent during one communication session
* `Message` is basically same as a `Request` but sender should not expect an answer (thus `Response` object)
* `Event` is used to spread data inside one `Node` or as an answer to another request to execute event on foreign `Node`; events are NOT supossed to be used across multiple `Node`s
* `Error` could be returned as an answer to some action with id of the original action (event, request, message); basically it corresponds with Exception (message, code, extra data, optional stack trace, ...)

### Node

##### General

A `Node` is implementation of a part of an application or even foreign application with compatible interface; `Node`s should implement end point where the protocol will be communicating (for example REST endpoint in HTTP application `/api/v1/protocol`).

A language of transfer is not specified and thus enforced; general HTTP protocol should use json, everything else could use binary based format (for example msgpack).

The `Node` can listen to external events (retrieved by a request or got by external call), but events should NOT be spread around another `Node`s. There could be another type of event **independently sent** to the other nodes (for example shutdown event).

##### Example

The implementation of an application is broken to individual independent services. Each of this service is a `Node`.

Every `Node` could internally use `Request`s to execute internal actions, there could be `Event`s telling what's happening. The `Node` could know about other `Node`s if it should be able to communicate, but one node can pull `Packet`s from another `Node`.

### Node

##### General

##### Definition

##### Example

### Element

##### General

An `Element` is parent of all objects of *Protocol* holding common stuff like id, scope, list of tags and so.

##### Definition

```
Element: Node {
	name: string,			// name (type) of the element
	id: string,				// id must be unique across all elements, so it should for example GUID or so
	[async]: bool,			// general async flag telling if an Element should be queued or not
	[reference]: string,	// reference to an original element if this one is a reaction to some action
	[scope]: string,		// kind of "namespace" of the element
	[tags]: string[],		// set of tags could be used for any purpose, usually filtering
	[data]: any[]		// general data of an element (usually used for data transfer)
}
```

##### Properties

- **"type"** holds general type of an `Element`; one can even create proprietary `Element`
- **"id"** is a general **unique** id of an `Element`; this must be generally unique, so for example guid implementation is advised to be used
- **"async"** is possibility to mark `Element` as asynchronous; a `Node` must queue this `Element` and execute it later (for example at the end of communication)
- **"reference"** is optional property pointing to an other `Element` when there is relation needed; for example there is an `Error` `Element` which contains in "reference" property "id" of `Element` which caused this `Error`
- **"scope"** is userland property saying kind of namespace of an `Element`; main idea is to be able select only some `Element`s on a `Node`
- **"tags"** are userland property to be used as an `Element` filter (usage is optional)
- **"data"** property is the place where arbitrary data could be placed

##### Example

There is a `Packet` sent to a `Node` which cannot process this `Packet`; the response is another `Packet` containing in **"elements"** an `Error` saying what's wrong and this `Error` also contains in "reference" "id" of the `Packet` which caused the problem.

Another example of **"reference"** could be simply a `Request` and a `Response`: an **"id"** of the `Request` must be set in the `Response` "reference" to mark the connection between them two. Theoretically one `Request` could have more `Response`s (and in general one `Element` could be referenced by more `Element`s),

### Packet

##### General

A `Packet` is general holder of the all stuff saying who sent the packet (origin), what is a content of packet (request, response, message, ...). An application side should be able to send a `Packet` and process the `Packet` given as an answer (that means execution of all requests, events, ...). This can generate another set of requests to origin `Node` but they could be sent after everything is processed.

If there is property without value or it is empty, it should NOT be transferred. That means when property is present, there is also value present.

The `Packet` contains "references" which holds all objects with references from "elements". This cause some redudancy, but it is simple to track all objects sent over. At lease as a response `Packet` should contain source `Packet` as it was sent.

As `Packet` could be "async", all items would be queued to be processed "later" (for example after request/thread finishes). This flag should supress any other "async" flag in any `Element`. The response to "async" `Packet` could contain `Error` and other `Element`s due to nature of `Protocol` not related to actual request `Packet`.

An "origin" of a `Packet` means the source of the `Packet` thus who sent (or replied). A `Node` called **Foo** sends the `Packet` where "origin" is set to **Foo**, a `Node` **Bar** responds with the `Packet` where "origin" is set to **Bar**. Bascially the source `Node` of the `Packet` should write itself as an "origin".

##### Definition

```
Packet: Element {
	version: string,		// version of the Protocol
	origin: string,			// origin of the Packet (who sent the Packet)
	[elements]: Element[],	// list of elements of this Packet
	[references]: Element[]	// list of reference Elements, including source Packet
}
```

#####  	Properties

- **"version"** is the major version of the `Protocol` in simple form '1.0', '1.1', ...
- **"origin"** is an origin of the `Packet`, kind of name of a `Node` who created the `Packet` (it could be for example base url of an application)
- **"elements"** are holding all objects to be processed; when a `Node` receives "elements" it must go through all of them and execute them
- **"references"** to eliminate duplications, this property holds all `Element`s which are somehow referenced by "reference" property of an `Element`

##### Example

A `Node` **Foo** sent a `Packet` to target `Node` **Bar** without any "element"s. This is explicit way, how to get forced answer, because if the `Node` **Bar** has something new for the `Node` **Foo** it should send the `Packet` with related `Element`s.

### Request

##### General

A `Request` is responsible for direct execution of an action of one exact target. The `Request` cannot be tracked or canceled; it should be routed directly to executor, take response and the `Protocol` implementor should send this response back. An application must be able to executed multiple `Request`s per one `Packet` and track all `Response`s on them.

When the `Request` is marked as "async" a sender `Node` should not expect a direct answer. The sender `Node` is supposed to ask for results in later communication.

##### Definition

```
Request: Element {
	request: string,		// interface name of the request (execution target)
}
```

##### Properties

- **"request"** is custom string used as an 'interface' name; the receiver of a `Request` must understand this, thus it's called 'interface' name

##### Example

A `Node` sent a `Request` to itself to execute some action and get a result of it (`Response`).

A `Node` send a `Request` to another `Node` to execute an action and get a `Response`; if the action is unknown for the target `Node`, an `Error` should be returned with reference to source `Element`, in this case `Request`.

### Response

##### General

A `Response` is used as a response to `Request` as a direct answer or as a later answer to **"async"** `Request`. Basically pair of request/response is for example close to classic HTTP communication.

##### Definition

```
Response: Element {
}
```

##### Example

An **"async"** `Request` has been sent and a `Node` sent an empty `Packet` to see if there is a `Response` which could be returned.

### Message

##### General

A `Message` is like a `Request` without any `Response`. There could be only `Error` as an answer related to `Message`. Because *Protocol* is bidirectional, there could be a `Response` to `Message` from the previous "async" `Request` so it's important to check relations between `Element`s.

Idea of a `Message` is to execute action without expecting direct result; it does NOT mean that there would be no answer at all; the `Message` could get for example `Error` as an answer because target `Node` is not able to process the given `Message`.

`Message`s shoud not be used for execution an "async" requests; the main idea of the `Message` is to execute an action without any `Response` in any time. Use "async" `Request` to call asynchronous operation with expected output.

##### Definition

```
Message: Element {
	message: string		// interface name of the message (execution target)
}
```

##### Example

A `Node` want to execute some action without worrying about the `Response` so it send a `Message`.

The same example, but target `Node` don't understand that `Message`; `Error` is returned with reference to original `Message`.

### Event

##### General

An `Event` could be used locally on `Node` when there are some extra features, which could mark an `Event` as canceled or whatever `Event` definition supports. This kind of behavior is NOT supported across multiple `Node`s.

However an `Event` could be sent to another `Node`. This `Event` would be executed but has not further effect on current `Node` that means origin `Node` CANNOT wait for an answer. There could be `Packet` with `Element`s as a reaction on the `Event` but `Event` itself cannot directly expect an answer.

Only exception is when `Event` cannot be processed or generate exception on a target `Node`, so there could be a `Packet` containing related `Error`.

##### Definition

```
Event: Element {
	event: string		// interface name of the event
}
```

##### Example

On a `Node` there is need to send some `Event` around which could be even canceled or marked as done.

Incoming `Request` caused that `Node` needs to execute event on another `Node`, so it is possible to send an `Event`. The origin `Node` don't take care about that `Event` any more.

If a `Node` wants to execute an `Event` on set of another `Node`s it must send individual `Event` to each `Node`, thus new `Packet` per `Node`.

Another example should be a `Node` **Foo** which has known list of services **Bar**, **Boo** and **FooBar**. The `Node` is shutting down, so it sends an `Event` saying shutdown to all services; independently means it will generate three events and sends them to three different targets (thus there would be three different `Packet`s to **Bar**, **Boo** and **FooBar**). Target `Node`s will accept `Event` and execute them locally without any other answer to the original `Node` **Foo**.

### Error

##### General

An `Error` could be a response to any of an `Element` of the `Packet`. The `Error` basically reflects properties of an exception.

Code range and usage is free to use, there is no specification related, because every `Error` is an `Element` and it holds "scope". `Packet` also holds "origin" which all together are unique enough to leave code specification free.

##### Definition

```
Error: Element {
	code: int,				// code representation of an error
	message: string,		// human readable message of the error; should be descriptive and eventually try to explain, how to solve a problem
	[exception]: string,	// optional exception class 
	[stack]: string[]		// optional stack trace, how the error happend; could be classic stack trace
}
```

##### Example

A `Node` sends a `Request` to another `Node` which don't know the action of `Request`. So an answer is `Error` with proper description.

A `Node` emits an `Event` which cause some failure. There could be more `Error`s with reference to one `Element` in this case related to the `Event`.

A `Message` sent to another `Node` has failed; target `Node` returns `Error` saying what happend and how to solve the problem.

## Workflow

### General

A `Node` could emit a `Packet` to another node saying what to do. Target `Node` should execute all `Element`s in the `Packet` and return immediate `Packet` as an answer. The returned `Packet` could have even no **"elements"** present.

Order of the execution is defined by order of `Element`s send in `Packet` "elements".

A `Node` **Foo** sends a `Packet` with empty "elements" and id set to '123' to a `Node` **Bar**. Even with empty "elements" the `Node` **Bar** must send a `Packet` as a response to the original `Packet` with id for example '963' and reference set to '123' as it was the original `Element` (`Packet`). The `Packet` with id '123' should also be present in "references" property of the `Packet` id '963'.

## General format Reference

### Common

Whole format is based on `Node`s and rules, how to convert input to a `Node` structure.

### JSON format Reference

### General

It is not necessary to follow this proposal but in general it would create natively side compatibility if this Reference would be used.

### Conversion rules

Rules are based on idea that there are Object and Array as a different types.

- Object value should be converted to a `Node` and put as a child `Node` to the parent `Node`; the name of the `Node` should be actual property name
- Array of Objects should be converted to array of `Node`s and put as children to the parent `Node`; the name of `Node` should be "name" property; if this property is not present, data structure is not valid
- Any other values should be put as "attribute" to parent `Node`

### Example

**Input**

```javascript
{
        "packet": {
                "version": "1.0",
                "id": "some-guid-of-this-packet-even-this-text-could-be-used!",
                "elements": [
                        {
                                "name": "request",
                                "id": "aa-bb-cc",
                                "request": "//some.namespace/execute-this",
                                "foo": "bar",
                                "name-of-node": {}
                        },
                        {
                                "name": "request",
                                "id": "aa-dd-cc",
                                "request": "//some.namespace/another-request"
                        },
                        {
                                "name": "event",
                                "id": "cc-bb-aa",
                                "request": "//namespace.of.event/yapee"
                        }
                ]
        }
}
```

**Output**

```javascript
{
        "name": "packet",
        "attribute-list": {
                "version": "1.0",
                "id": "some-guid-of-this-packet-even-this-text-could-be-used!"
        },
        "node-list": [
                {
                        "name": "elements",
                        "node-list": [
                                {
                                        "name": "request",
                                        "attribute-list": {
                                                "id": "aa-bb-cc",
                                                "request": "//some.namespace/execute-this",
                                                "foo": "bar"
                                        },
                                        "node-list": [
                                                {
                                                        "name": "name-of-node"
                                                }
                                        ]
                                },
                                {
                                        "name": "request",
                                        "attribute-list": {
                                                "id": "aa-dd-cc",
                                                "request": "//some.namespace/another-request"
                                        }
                                },
                                {
                                        "name": "event",
                                        "attribute-list": {
                                                "id": "cc-bb-aa",
                                                "request": "//namespace.of.event/yapee"
                                        }
                                }
                        ]
                }
        ]
}
```

## Example Snapshots

**Input**

```javascript
{
        "type": "packet",
        "id": "1",
        "version": "1.0",
        "origin": "//my-application",
        "elements": [
                {
                        "type": "request",
                        "id": "2",
                        "request": "//execute.this.action/in-here"
                }
        ]
}
```

**Output**

```javascript
{
	"type": "packet",
	"id": "acf6a874-62b9-7ef6-fa9e-e2d1-5033ae8aca83",
	"reference": "1",
	"version": "1.0",
	"origin": "http:\/\/127.0.0.1:80\/",
	"elements": [
		{
			"type": "error",
			"id": "a3fc7dbc-419f-7150-944e-b2a7-219b9bd6d93f",
			"reference": "2",
			"code": 100,
			"message": "Unhandled request [\/\/execute.this.action\/in-here (Edde\\Common\\Protocol\\Request\\Request)].",
			"exception": "Edde\\Api\\Protocol\\Request\\UnhandledRequestException"
		}
	],
	"references": [
		{
			"type": "packet",
			"id": "1",
			"version": "1.0",
			"origin": "\/\/my-application",
			"elements": [
				{
					"type": "request",
					"id": "2",
					"request": "\/\/execute.this.action\/in-here"
				}
			]
		},
		{
			"type": "request",
			"id": "2",
			"request": "\/\/execute.this.action\/in-here"
		}
	]
}
```