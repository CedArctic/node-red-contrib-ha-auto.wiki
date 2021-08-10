# Entity Node

Use this node to represent an Entity in your HA-Auto setup. When this node receives a message from a Broker node, 
it updates its internal broker property and forwards the combined Broker and Entity information to its output.
  
## Properties
- **Label:** The display label for the node in the Node-RED editor.
- **Name:** The Entity name used when defining Automation conditions. Must start with letter and only contain
  letters, numbers and underscores.
- **Topic:** The Broker topic for communicating with this Entity.
- **Attributes:** The list of Attributes that belong to this Entity. See paragraph bellow on declaring
  Attributes.

## Declaring Attributes
To declare an Attribute, you have to write its name and its type.
The Attribute name must start with letter and only contain letters, numbers and underscores.
The Attribute type can be a string, float, int (integer), list, dictionary or bool (boolean).
Attributes must be separated with a comma and a change of line (newline).
Dictionary attributes must be indented with a single tab.
For all types except dictionaries, you can declare attributes in the following form:

```
attribute_name_1: type_1,
attribute_name_2: type_2,
attribute_name_3: type_3
```

Dictionaries can be declared like the following example:

```
my_dictionary: {
  attribute_1: int,
  attribute_2: bool,
  attribute_3: {
    sub_attribute_1: bool
  }
}
```