# Intro
All conversations consist of nodes - there are no additional structures making up dialogue trees, everything related to the flow of the conversation is contained within these objects.

These config files are parsed on launch and automatically converted into a form used by the conversation system. There's no additional setup required beyond triggering a conversation with specific node ID.

Node config files are located at:
`/assets/conversations/<filename>.cfg`

# Template
```
id="conversation_node_ID"
next_node_id="next_conversation_node_ID"
generic_text_id="generic_text_key"
requirements=["requirement_1", "requirement_2"]
effects=["effect_1", "effect_2"]
player_reply_ids=["player_node_ID", "player_node_ID_2"]
```

# Explanation
- **id** - string used to identify this specific node in the database. It will also be used as a term key for grabbing the dialogue content from the localisation database if no **generic_text_id** has been provided. [Mandatory, String]
- **next_node_id** - **id** of a dialogue node displayed directly after this one or "end". [Optional, String]
- **generic_text_id** - term key of a generic line to use as a content for this node. Grabbed from the localisation database. [Optional, String]
- **requirements** - array of requirements to make this node available. Mostly used for player's dialogue options. [Optional, Array of strings]
- **effects** - results of accessing this node, possible effects include: opening shop UI, modifying a variable, setting quest status, adjusting time and modifying player's money. Triggered only for player choices. [Optional, Array of strings]
- **player_reply_ids** - array containing **id** of conversation nodes representing player reply choices to this node. Leave empty `[]` to disable player replies and proceed directly to the next node/end conversation. [Mandatory, Array of strings]

# Special Parameters
Some parameters act as commands which can be parsed to trigger various in-game effects. Check the list below for possible actions.

## Next Node ID
```
next_node_id="sample_conversation_node_2"
next_node_id="end"
```

Providing dialogue node id will continue the conversation while using *"end"* will close it.

## Requirements
```
requirements=["var:test_var:eq:0", "time:compare:lt:6:59", "stamina:compare:gt:40:player", "money:gt:100:player"]
```

### Options:
- **var:<variable_id>:<comparator\>:<value\>** - check how variable "variable_id" compares to "value".
- **time:compare:<comparator\>:<value\>** - check how current time compares to "value".
- **stamina:<comparator\>:<value\>:<target_id>** - check how target's stamina compares to "value".
- **money:<comparator\>:<value\>:<target_id>** - check how target's money compares to "value".

**Comparators:**
- **eq** - equals
- **gt** - greater than
- **lt** - less than

Time checks use 24 hour format, money is always an integer.

## Effects
```
effects=["shop:store_node_ID", "var:test_var:set:123", "quest:quest_1:set:2", "time:change:1:30", "stamina:change:-30:player", "money:change:100:player"]
```

### Options:
- **shop:<shop_node_id>** - open shop attached to the interacted object under the provided "shop_node_id" node.
- **var:<variable_id>:<operation\>:<value\>** - modify variable "variable_id" to/by provided value, based on operation.
- **quest:<quest_id>:<operation\>:<value\>** - modify quest with id "quest_id" to/by provided value, based on operation.  **Quest manager isn't implemented yet.**
- **time:<operation\>:<hours\>:<minutes\>** - change time to/by "hours" and "minutes" values.
- **stamina:<operation\>:<value\>:<target_id>** - change target's money to/by provided value, based on operation. Won't go into negatives.
- **money:<operation\>:<value\>:<target_id>** - change player money to/by provided value, based on operation. Won't go into negatives.

**Operations:**
- **set** - set variable to specified value.
- **change** - change variable by specified value (positive or negative).

---
**Important note:** *<target_id>* only supports "player" as a value at the moment, anything else will return the NPC player is currently interacting with.