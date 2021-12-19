# Info
* Condition is one of the interesting parts of the plugin.
* It is used when you want to check if the player meets some sort of conditions before opening the board.
* There are many types of conditions, which will be listed below. A developer can also make his own condition type and register it to the plugin.
# Type of Condition
## First Played
* **The format**
```yaml
first-played: <true/false>
```
* This condition will check if the player has not played before
* If you set this value to `false`, then it'll check the opposite (if the player has played before)
## Expression
* **The format**
```yaml
expression: <expression>
```
```yaml
expression:
- <expression>
- <expression>
- <expression>
...
```
* This condition will check if the player meets some certain `<expression>`
* [How to make an expression](https://github.com/BetterGUI-MC/BetterGUI/wiki/Expression-&-Condition)
## Level
* **The format**
```yaml
level: <level>
```
* This condition will check if the level of the player is higher or equal to the `<level>`
## Permission
* **The format**
```yaml
permission: <permission>
```
```yaml
permission:
- <permission>
- <permission>
- <permission>
...
```
* This condition will check if the player has the `<permission>`
* You can add `-` before `<permission>` to indicate that the plugin should check if the player doesn't have the `<permission>`