# Info
* This is where you define what the player will see in the scoreboard, and its [conditions](https://github.com/HSGamer/BetterBoard/wiki/Condition)
* There are 2 built-in types of board providers. A developer can add his own type to the plugin

# Type Of Board Providers
## Simple Board
* The format
```yaml
#type: simple # You don't have to set this value. It's the plugin's default type
condition:
  cond_1: value_1
  cond_2: line_2
  #...
title: "The title"
lines:
- "Line 1"
- "Line 2"
- "Line 3"
- "Line 4"
- "..."
```
* This provider is the simplest provider of the plugin, which provides a static board.
  * `title`: the title of the board
  * `lines`: the lines (contents) of the board
* You can set the `condition` value to define the [conditions](https://github.com/HSGamer/BetterBoard/wiki/Condition) where the player can see the board. It's optional
* Example
```yaml
# The board will be displayed if the player has not played before and has the level higher or equal to 10
condition:
  first-played: true
  level: 10

title: "&eGreat Run"
lines:
- "&fYou came this far"
- "&fOn first run"
- ""
- "&eA compliment"
```
## Animated Board
* The format
```yaml
type: animated
condition:
  cond_1: value_1
  cond_2: line_2
  #...
title: title
lines:
- line1
- line2
- line3
- line4
- ...
```
* This is similar to [Simple Board](#simple-board), but it gives different kinds of the board, or you can tell it's `animated`
* There are two ways to set the `title`
```yaml
# Simple title
title: "&c The Title"
```
```yaml
# Compound title
title:
  list:
    - "&c The &f Title"
    - "&f The &c Title"
  async: false
  update: 5
```
* There are also two ways to set a single line of `lines`
```yaml
lines:
# Simple line
- "&f Line 1"

# Compound line
- list:
   - "&f Line 2"
   - "&a Line 2"
   - "&b Line 2"
  async: false
  update: 5
```
* For the compound title and line, there are three options:
  * `list`: This is the list of frames of the animation. It's **required**
  * `update`: How many ticks to wait before going to the next frame. It's **optional**, default is 0 tick
  * `async`: Whether or not the animation runs asynchronously. It's **optional**, default is false
* You can set the `condition` value to define the [conditions](https://github.com/HSGamer/BetterBoard/wiki/Condition) where the player can see the board. It's optional
* Example (combine all features):
```yaml
type: animated

# The board will be displayed if the player has played before
condition:
  first-played: false

title:
  update: 10
  list:
    - "&cHello"
    - "H&cello"
    - "He&cllo"
    - "Hel&clo"
    - "Hell&co"
    - "Hello"
    - "&cH&fello"
    - "&cHe&fllo"
    - "&cHel&flo"
    - "&cHell&fo"

lines:
- list:
    - "&c&m         "
    - "&f&m &c&m         "
    - "&f&m  &c&m        "
    - "&f&m   &c&m       "
    - "&f&m    &c&m      "
    - "&f&m     &c&m     "
    - "&f&m      &c&m    "
    - "&f&m       &c&m   "
    - "&f&m        &c&m  "
    - "&f&m         &c&m "
    - "&f&m         "
  update: 10
  async: false
- ""
- "&cYou're back"
- ""
- list:
    - "&c&m         "
    - "&f&m &c&m         "
    - "&f&m  &c&m        "
    - "&f&m   &c&m       "
    - "&f&m    &c&m      "
    - "&f&m     &c&m     "
    - "&f&m      &c&m    "
    - "&f&m       &c&m   "
    - "&f&m        &c&m  "
    - "&f&m         &c&m "
    - "&f&m         "
  update: 20
  async: true
```

# Use [MiniMessage](https://docs.advntr.dev/minimessage/index.html)

* The built-in providers support [MiniMessage](https://docs.advntr.dev/minimessage/index.html).
* To enable it, set `use-minimessage` to `true` in your board provider's config.
* Example:
```yaml
use-minimessage: true
title: "<rainbow><b>BetterBoard</b></rainbow>"
lines:
  - "<st><white>                   </white></st>"
  - ""
  - "<green>Hello, </green><yellow>{player}</yellow>"
  - ""
  - "<st><white>                   </white></st>"
```
* By enabling it, you can also use [MiniPlaceholders](https://modrinth.com/plugin/miniplaceholders) for the title and lines.

# Custom Score Text

* Since 1.20.3, there is a way to set the text at the score of each line.
* To enable the feature, first set `score-separator` to what you want to split your line into the text and the score text. Then use the separator in your `lines`
* Example:
```yaml
score-separator: "||"
title: "&c&lBetterBoard"
lines:
  - "&f&m             "
  - ""
  - "&aHello, &e{player}"
  - "&cThis line has ||&bScore"
  - "&cYour level is ||&e{level}"
  - ""
  - "&f&m             "
```