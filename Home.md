The Elation Engine is a lightweight framework for developing 3d world simulations using HTML5 and JavaScript.

* [[Systems|Systems]]
* [[Things|Things]]
* [[Getting Started||GettingStarted]]

```javascript
var engine = new elation.engine.loop("test");
engine.systems.add("physics");
engine.systems.add("render");
engine.systems.add("controls");
engine.systems.add("world").load({...});

engine.start();
```
