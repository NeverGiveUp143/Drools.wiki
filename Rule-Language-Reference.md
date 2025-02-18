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

## 1. Rule Structure
A rule consists of:

* rule "Rule Name" → Defines the rule name.
* when → The conditions (LHS - Left Hand Side).
* then → The actions (RHS - Right Hand Side).
* end → Marks the end of a rule.

**Example:**

![image](https://github.com/user-attachments/assets/37572a1b-c8dd-4045-a54f-35902b13f359)

## 2. Rule Attributes

Rule attributes modify rule behavior.

![image](https://github.com/user-attachments/assets/a5ac056d-383e-45fa-991b-3de10a64ca2b)

**Salience** is a useful in Drools for controlling the execution order of rules, ensuring that certain rules are given priority over others based on their salience values. It helps in managing complex rule engines where the firing sequence impacts the overall logic and system behavior.

Here in below example the rule with highest Salience value got executed first and the rule with the lowest Salience value got executed last

![image](https://github.com/user-attachments/assets/5b83c275-75b1-44cc-9c0a-3da3a69a296c)

![image](https://github.com/user-attachments/assets/cbf9dcfa-3da2-4b04-ad4d-0e4399bdab9d)


Sample Drools Application 

https://github.com/NeverGiveUp143/Drools/tree/main/Drools-Sample-Drool-Application/Order


