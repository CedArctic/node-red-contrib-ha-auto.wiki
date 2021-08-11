# Automation Node

Use this node to define a HA-Auto Automation. The node accepts connections from multiple Entities, specifically
all the Entities involved in the Automation's condition and actions. All received messages from Entity nodes
containing Brokers, Attributes and Entities are merged and sent out in a message with the Automation added in
`msg.automations.automation_name` .


## Properties:

- **Label:** The display label for the node in the Node-RED editor.
- **Name:** The Automation name used internally by HA-Auto.
It must start with a letter and only contain letters, numbers and underscores.
- **Condition:** The condition used to determine when the actions will be executed.
See the paragraph on writing conditions bellow.
- **Enabled:** A toggle indicating if the Automation is enabled, i.e: whether the condition should be
evaluated.
- **Continuous:** A toggle indicating if the Automation should remain enabled so it can be run again after
the actions have been executed.
- **Actions:** A set of actions to execute when the condition has been evaluated successfully.
See the paragraph on writing conditions bellow. 


## Writing Conditions

HA-Auto Conditions are very similar to conditions in imperative programming languages such as Python, Java, C++
or JavaScript. You can use Entity Attributes in a condition just like a variable by inserting it in the condition
as such: <i>entity_name.attribute_name.</i>


### Condition Formatting:

You can combine two conditions into a more complex one using logical operators. A HA-Auto condition looks like this:

```(condition_1) LOGICAL_OP (condition_2)```

Make sure to not forget the parenthesis. Also, note that currently HA-Auto only supports grouping conditions with
logical operators in pairs. This means that an expression like:

```condition_1 AND condition_2 AND condition_3```

will have to be rephrased to an equivalent like:

```((condition_1) AND (condition_2)) AND (condition_3)```


### Lists and Dictionaries:

HA-Auto has support for Lists and Dictionaries and even nesting them. However, for now the use of lists and
dictionaries in conditions are treated as full objects and their individual elements cannot be accessed and used in
conditions. This means that you can compare a List to a full other List, but cannot compare individual list items.
Similarly, you can compare a full dictionary to another but cannot use individual dictionary items in conditions.


### List of operators:

- **String Operators:** `~`, `!~`, `==`, `!=`
- **Numeric Operators:** `>`, `<`, `==`, `!=`
- **Boolean / Logical Operators:** `AND`, `OR`, `NOT`, `XOR`, `NOR`, `XNOR`, `NAND`
- **List and Dictionary Operators:** `==`, `!=`


### Example Conditions:

Bellow you will find some example conditions for HA-Auto. You can find more by visiting the examples folder in the
HA-Auto repository <a href="https://github.com/eellak/gsoc2021-HA-Auto-Node-RED">here</a>.


- ```(bedroom_humidity.humidity < 0.3) AND (bedroom_humidifier.state == 0)```
- ```((bedroom_human_detector.position != []) AND (bedroom_thermometer.temperature < 27.5)) AND (bedroom_thermostat.state == 0)```


## Writing Actions

Actions are essentially messages to actuators in your HA-Auto setup such as air conditioners, lights or speakers.
Each action takes a single line and follows the following format:

```yaml
entity_name.attribute_name: object
```

Where object can be a string, number, boolean (true/false), list or dictionary. Actions must be separated by a comma
and a change of line (newline).

### Examples:
```yaml
aircondition.temperature: 25,
aircondition.mode: "cool",
aircondition.on: true
```
