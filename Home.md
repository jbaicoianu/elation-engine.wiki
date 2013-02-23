```javascript
var engine = new elation.engine.loop("test");
engine.systems.add("physics");
engine.systems.add("render");
engine.systems.add("controls", {                         
  "default": {
    "menu": ["keyboard_esc", showMenu]
  },
  "player": {
    "move_forward": ["keyboard_w,gamepad_0_axis0", elation.bind(player, player.moveForward)],
    "move_back":    ["keyboard_s",                 elation.bind(player, player.moveBack)],
    "move_left":    ["keyboard_a",                 elation.bind(player, player.moveLeft)],
    "move_right":   ["keyboard_d,gamepad_0_axis1", elation.bind(player, player.moveRight)],
    "turn_left":    ["keyboard_left",              elation.bind(player, player.turnLeft)],
    "turn_right":   ["keyboard_right,gamepad_0_axis3,mouse_delta_x", elation.bind(player, player.turnRight)],
    "pitch_up":     ["keyboard_up,gamepad_0_axis2,mouse_delta_y",    elation.bind(player, player.pitchUp)],
    "pitch_down":   ["keyboard_down",              elation.bind(player, player.pitchDown)],
  }
});
engine.systems.add("world").load({...});

function showMenu() {
  ...
}
```

* [[Systems|Systems]]
* [[Things|Things]]