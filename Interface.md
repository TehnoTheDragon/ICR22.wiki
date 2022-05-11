### Create IPlayer Interface
```lua
local IPlayer = interface.new("IPlayer")
IPlayer.virtual("get_name")
IPlayer.virtual("get_health")
IPlayer.virtual("take_damage")
```
### Create Player Class
```lua
local Player = class.new("Player")

function Player:_init(name)
    self.name = name
    self.health = 100
end

function Player:get_name()
    return self.name
end

function Player:get_health()
    return self.health
end

function Player:take_damage(dmg)
    self.health = self.health - dmg
end
```
### Use Interface Object
```lua
local iplayer = IPlayer(Player("player0"))
print(iplayer:get_name()) -- player0
print(iplayer:get_health()) -- 100
iplayer:take_damage(10)
print(iplayer:get_health()) -- 90
```