# Drools Rule Language (DRL)
Drools Rule Language (DRL) is a notation established by the [Drools](https://www.drools.org/) open source business automation project for defining and describing business rules. You define DRL rules in .drl text files. A DRL file can contain one or more rules that define at a minimum the rule conditions (when) and actions (then).

DRL files consist of the following components:

Components in a DRL file

```
package
unit

import

declare   // Optional

query  // Optional

rule "rule name"
    // Attributes
    when
        // Conditions
    then
        // Actions
end

rule "rule2 name"
        // Attributes
    when
        // Conditions
    then
        // Actions
end

```
Sample Drools Application 

https://github.com/NeverGiveUp143/Drools/tree/main/Drools-Sample-Drool-Application/Order


