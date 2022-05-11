## Require
```lua
local IC = require("IC")
local class = IC.class
local interface = IC.interface
```
```lua
local class = require("class")
local interface = require("interface")
```
Here no difference, you can use first or second variants

## Class
### Create Wallet Class
```lua
local Wallet = class.new("Wallet")

function Wallet:_init(cash)
    self.cash = cash
end
```
### Create Object
```lua
local wallet = Wallet(10)
print(wallet.cash) -- output: 10
```
### Adding Methods to our class
```lua
function Wallet:deposite(value)
    self.cash = self.cash + value
end

function Wallet:withdraw(value)
    self.cash = self.cash - value
end

function Wallet:get(value)
    return self.cash
end
```
### Use our new methods
```lua
local wallet = Wallet(10)
print(wallet:get()) -- output: 10
wallet:deposite(20)
print(wallet:get()) -- output: 30
wallet:withdraw(25)
print(wallet:get()) -- output: 5
```