# Intro
All conversations consist of dialogue nodes. There are no additional structures making up dialogue trees, everything related to the flow of the conversation is contained within these objects.

These config files are parsed on launch and automatically converted into a form used by the dialogue system. There's no additional setup required beyond triggering a conversation with specific node ID.

These files are located in:
`/assets/dialogs/<filename>.cfg`

# Template
```
id="dialogue_node_ID"
next_node_id="next_dialogue_node_ID"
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
- **player_reply_ids** - array containing **id** of dialogue nodes representing player reply choices for this node. Leave empty `[]` to disable player replies and proceed directly to the next node/end conversation. [Mandatory, Array of strings]

# Special Parameters
Some parameters act as commands which can be parsed to trigger various in-game effects. Check the list below for possible actions.

## Next Node ID
```
next_node_id="sample_dialog_node_2"
next_node_id="end"
```

Providing dialogue node id will continue the conversation while using *"end"* will close it.

## Requirements
```
requirements=["var:test_var:eq:0", "var:test_var:gt:0", "var:test_var:lt:0", "time:compare:gt:6:59", "time:compare:lt:9:00", "time:compare:eq:9:00"]
```

### Options:
- **var:test_var:eq:0** - check if variable "test_var" equals 0.
- **var:test_var:gt:0** - check if variable "test_var" is greater than 0.
- **var:test_var:lt:0** - check if variable "test_var" is less than 0.
- **time:compare:gt:6:59** - check if current time is after 06:59.
- **time:compare:lt:9:00** - check if current time is before 09:00.
- **time:compare:eq:9:00** - check if current time is equal to 09:00.

Time checks use 24 hour format.

## Effects
```
effects=["shop:store_ID", "var:test_var:set:123", "var:test_var:change:7", "quest:quest_1:set:2", "time:1:30", "money:100"]
```

### Options:
- **shop:shop_1** - open shop kept with id "shop_1".
- **var:test_var:set:123** - set variable "test_var" to value "123".
- **var:test_var:change:7** - increase variable "test_var" by 7.
- **quest:quest_1:set:2** - set quest with id "quest_1" to state "2".  **Quest manager isn't implemented yet.**
- **time:1:30** - advance time by 1 hour 30 minutes.
- **money:100** - increase player money by 100.