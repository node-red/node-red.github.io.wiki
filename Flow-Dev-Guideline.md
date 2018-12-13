**This page is for discussing about how to make Flow Dev Guideline.**

You can check the original contents at [HERE](https://github.com/node-red/node-red.github.io/wiki/Flow-Guideline-Contents).

>  - Designing a flow
>    - Designing messages
>      - Parameter that stores data shared between nodes
>      - Parameters that control the functionality of a unique node
>      - In a node to which multiple messages with different types are input, add tag information for identification to each message.
>      - Store a large amount of data in persistent storage outside Node-RED and reference the data.
>      - Processing depending on the order of arrival of messages
>  - Design pattern
>    - Pattern regarding the structure between flows
>      - Facade pattern

# Designing a flow

## Designing messages

Messages can cause dependencies between multiple nodes.
For other developers to reuse flows, it is important to design messages so that dependencies get to be relaxed.
Therefore, this chapter propose a guide about designing message.

### Parameter that stores data shared between nodes

* Do not make multiple nodes use same property
* Importance of dividing data processed by node(msg.payload property) and controlling feature of node(msg.).
* How to prevent 

### Parameters that control the functionality of a unique node

* Recommended pattern of parameter setting

### In a node to which multiple messages with different types are input, add tag information for identification to each message.

* Necessity of tag due to the fact that there is only one input port of node

### Store a large amount of data in persistent storage outside Node-RED and reference the data.

* Points to note when handling large amounts of data

### Processing depending on the order of arrival of messages

* The order of arrival of messages when processing multiple messages

```javascript
// Accumulation of messages
var msgs = context.get('messages') || [];
msgs.push(msg);
if(msgs.length === ...) {
  ... // Process messages
}
context.set('messages', msgs);
```
# Design pattern

With only individual know-how, sometimes development may not progress well. This chapter introduce general design patterns by using the flow that registered in the template manager and seen by engineers of our company.

## Pattern regarding the structure between flows

### Facade pattern