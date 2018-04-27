Structure
---------

| Key       | Type       | Description                               |
|-----------|------------|-------------------------------------------|
| x         | Double     | X coordinate                              |
| y         | Double     | Y coordinate                              |
| z         | Double     | Z coordinate                              |
| world     | String     | World in which the `Location` lives.      |
| yaw       | Float      | Yaw of the `Location` _(optional)_        |
| pitch     | Float      | Pitch of the `Location` _(optional)_      |
| direction | [Vector](https://github.com/Freggy/labs-framework/wiki/Vector-JSON-Scheme) | Direction of this `Location` _(optional)_     |

Example
-------
```JSON
{
  "x": 1337,
  "y": 69,
  "z": 666,
  "direction": {
    "x": 12,
    "y": 123,
    "z": 132
  },
  "yaw": 13.4,
  "pitch": 4.3
}
```