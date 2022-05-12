### Entity Class
```lua
local Entity = class.new("Entity")

function Entity:_init(name)
    self._name = name
end

function Entity:get_name()
    return self._name
end
```

### PlayerEntity Class
```lua
local PlayerEntity = class.new("PlayerEntity", Entity)

function PlayerEntity:_init(name, id)
    self.super:_init(name)
    self._id = id
end

function PlayerEntity:get_id()
    return self._id
end
```

### Use PlayerEntity
```lua
local playerEntity = PlayerEntity("player0", 102)
print(playerEntity:get_name()) -- output: player0
print(playerEntity:get_id()) -- output 102
```