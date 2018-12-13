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
Messages can cause dependencies on multiple nodes.
Therefore, it is necessary to design messages that ralax dependencies when other developers reuse flows.
This chapter propose a guide about what is proper designing message.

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

## Pattern regarding the structure between flows

### Facade pattern