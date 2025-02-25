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

### **Salience**

In Drools, **salience** is used to determine the order in which rules are fired when multiple rules could potentially be triggered in response to the same set of facts. Salience is essentially a priority mechanism that helps control the firing sequence.

**1.Rule Prioritization:**

     * Salience is particularly useful when you want certain rules to have higher priority than others. By assigning a salience value to each rule, 
       you can influence which rule is executed first when multiple rules match the same facts.
     * Rules with a higher salience value will be fired first. If two rules have the same salience value, the order in which they are declared in the           
       rule file will decide the firing order (unless other conditions like activation-group or no-loop are involved).

**2.Conflict Resolution:**

     * When multiple rules are eligible to fire and there is a conflict, Drools uses the salience value to resolve the conflict. Higher salience values 
       have priority over lower ones.
     * For example, if you have multiple rules that handle different stages of an order process (e.g., "OrderReceived", "OrderProcessed"), you might 
       assign higher salience to the rule that should fire first in the order processing lifecycle.

**3.Prevents Unnecessary Rule Firing:**

     * Sometimes, you may have a rule that should only fire if it’s the last rule to execute. In such cases, you can assign it a low salience (negative 
       or zero value) so it fires later than rules with higher salience.
     * This can be useful in scenarios like updating a status or performing a final action when all other related actions have been completed.

Here in below example the rule with highest Salience value got executed first and the rule with the lowest Salience value got executed last

![image](https://github.com/user-attachments/assets/5b83c275-75b1-44cc-9c0a-3da3a69a296c)

![image](https://github.com/user-attachments/assets/cbf9dcfa-3da2-4b04-ad4d-0e4399bdab9d)

**Summary:**
Salience is a useful in Drools for controlling the execution order of rules, ensuring that certain rules are given priority over others based on their salience values. It helps in managing complex rule engines where the firing sequence impacts the overall logic and system behavior.


### **no-loop**

In Drools, the **no-loop** attribute is used to prevent a rule from firing repeatedly if it modifies the facts that trigger the rule in the first place. It is a way to avoid an infinite loop or redundant rule executions that might arise when a rule causes changes to the data, which then causes the same rule to be fired again.

**Use Case of no-loop:**
When a rule fires and modifies a fact (for example, by updating a fact’s properties), that fact could trigger the same rule again, leading to a loop or repeated execution. The no-loop attribute ensures that once a rule fires, it won't fire again due to the same fact being modified by that rule.

**How it works:**
When the no-loop attribute is set to true for a rule, Drools will prevent that rule from firing again for the same fact, even if the fact is modified by the rule itself. Essentially, it ensures that a fact’s update won’t trigger the same rule.

**Example:**
Here in below example we are updating the fact property which resulted in turn triggering the same rule infinitely.

![image](https://github.com/user-attachments/assets/5c00607c-5915-414b-9e6b-2a7e08145081)

Here, We used no-loop attribute to eliminate infinite execution of the same rule again and again

![image](https://github.com/user-attachments/assets/9f8ceea8-ec6f-4d8a-8f3f-6b8e410dc598)

### **Agenda-group**

The **agenda-group** feature in Drools allows you to group rules into logical sets and control their execution order. This is useful when you have multiple rules but want to ensure a specific order of execution.

**How agenda-group Works**

      * Rules with the same agenda-group name are grouped together.
      * When rules are inserted into the working memory, they will not fire automatically unless their agenda group is explicitly activated.

**Example:** 
In Below DRL file we have two agenda-group's 

![image](https://github.com/user-attachments/assets/d40f5c38-4544-4d07-bb12-86749054a118)

Here we are setting agenda-group to "Discount" in the below code.

![image](https://github.com/user-attachments/assets/f5105489-db88-475d-86eb-f6071644bb79)

when we set agenda-group to "No-Discount" below is the output.

![image](https://github.com/user-attachments/assets/d7874852-5c9d-478e-88d2-679f44646cee)

### **lock-on-active**

**lock-on-active** is a rule attribute in Drools that prevents a rule from reactivating while its agenda group is active, even if facts are updated.

**When to Use lock-on-active?**

    * Prevents infinite loops when a rule modifies a fact and updates it.
    * Ensures a rule fires only once per agenda-group activation, even if updates occur.
    * Useful in decision-based rule executions, where rules should execute only once.

**How lock-on-active Works?**

    * When a rule with lock-on-active is activated in an agenda-group, it fires only once while the agenda group is in focus.
    * Even if the rule updates a fact (using update($fact)), it won't re-fire until the agenda group loses and regains focus.

**Example:**
Here in below example the rules are firing infinitely.
![image](https://github.com/user-attachments/assets/3fb3456e-8dfa-477d-b22f-5c08c4f0d136)

even after using **no-loop** attribute the rules are still continuing to fire infinitely because the no-loop attribute handles infinite execution of rules when no agenda group is focused but in below example we are setting agenda group as a result the no-loop attribute unable to handle the infinite loop execution of rule firing.

![image](https://github.com/user-attachments/assets/91f66423-23a8-4b48-ad35-9c3f35ad21bc)


After using **lock-on-active** attribute the rules stopped re-firing again and again.

![image](https://github.com/user-attachments/assets/1bba03f3-8e5d-43e7-bf1d-7ab581ceefd1)

Why Use Both lock-on-active and no-loop?

![image](https://github.com/user-attachments/assets/c9ae6f45-9e51-4104-bb4d-c9a775b0a17f)


### **activation-group**

The **activation-group** attribute ensures that only one rule fires within a group of rules, even if multiple rules match the conditions.

🚀 **Summary**

✅ activation-group prevents multiple rules from firing if they belong to the same group.

✅ Only the highest-priority rule (salience) fires.

✅ Useful for exclusive conditions, like selecting only one rule.


✅ Key Differences: activation-group vs agenda-group

![image](https://github.com/user-attachments/assets/48e8c4d5-b62e-40d0-a625-259118d05b5d)

**Example:**
Without using activation-group attribute

![image](https://github.com/user-attachments/assets/cb9e7273-2218-41f8-ae75-7901df09aaa5)


After using activation-group attribute

![image](https://github.com/user-attachments/assets/a1cb1b5f-e472-4564-b97a-59a4896ecc39)


### **date-effective** and **date-expires**

![image](https://github.com/user-attachments/assets/e93e44d8-e5d8-44dc-a49d-fbf800d918c9)


![image](https://github.com/user-attachments/assets/b5abcb12-c62d-43ed-8f98-321f082ec0b7)


**3. Fact Insertion & Modification**

![image](https://github.com/user-attachments/assets/c285d77e-f275-48bd-b091-0388a795b429)

**Insert**

![image](https://github.com/user-attachments/assets/ddddb649-4a08-47d4-b15a-3ce7cf4f5eb9)


**Modify**

![image](https://github.com/user-attachments/assets/a2122c81-7def-455d-a198-e0c6ed355605)


**Retract**

![image](https://github.com/user-attachments/assets/d989359f-ef28-4c33-a447-d5b7040d9754)



### **4. Conditional Operators**

![image](https://github.com/user-attachments/assets/f6315486-8fcd-464e-8183-3fe4bd6b889f)


### **5. Logical Operators**

![image](https://github.com/user-attachments/assets/2fa9fa6e-4527-466d-92e2-e13f06430e80)


### **6.Accumulators**

![image](https://github.com/user-attachments/assets/f29e67da-71d4-407d-b921-3a51b08306de)


![image](https://github.com/user-attachments/assets/16c70d72-00fe-4d33-bdd9-495cbef3205d)

### **7. Global Variables**

Global allow external objects (like services or logs) to be accessed in rules.

![image](https://github.com/user-attachments/assets/38a4937a-60c1-4c38-bf89-81de75b1a365)


### ** 8. Queries**

Queries extract information from the working memory.

![image](https://github.com/user-attachments/assets/5d6742aa-5deb-4412-bbfe-e6b6ff9be661)


### **9. Agenda Groups**

Controls rule execution order by grouping rules.

![image](https://github.com/user-attachments/assets/00093b5e-6fb4-498a-9e4f-224c90cd57ce)


### ** 10. Rule Flow Groups**

Used in Drools Flow for process-driven rule execution.

![image](https://github.com/user-attachments/assets/c438cd82-3d01-40f6-ae0e-0cbd74199b9a)


_reference Link:_ https://nheron.gitbooks.io/droolsonboarding/content/gettingStarted/lesson_4__ruleflow.html


### **11. Declaring Custom Types (Pojo Alternative)**

![image](https://github.com/user-attachments/assets/47c1eef5-657a-4c79-8f96-f2c65fb30f0b)


### **12. Timers & Schedulers**

![image](https://github.com/user-attachments/assets/b1b777cb-e5ff-4ba6-a834-5b8c33ec3525)


![image](https://github.com/user-attachments/assets/b5ae5801-2396-43f4-b98c-fac4322a6897)


### **13. Using Functions**

![image](https://github.com/user-attachments/assets/6f34ef8d-c872-46ff-bf4b-0ffa0db79f06)


### **14. Using Metadata Annotations**

![image](https://github.com/user-attachments/assets/2d192d45-46b0-4d0e-87cc-f98660839e7c)


### **15. Using Decision Tables**

![image](https://github.com/user-attachments/assets/cece21ba-b14c-4596-af35-cf497a3a6b79)




Sample Drools Application 

https://github.com/NeverGiveUp143/Drools/tree/main/Drools-Sample-Drool-Application/Order


