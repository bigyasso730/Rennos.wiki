## Introduction to Control Flow
Rennos is a **parallel-sequential and imperative** language, it executes code from **line 1** to **line 256**. Control Flow commands allow you to manipulate this path to create branches, and complex conditional logic.
## Instruction Pointer
Rennos reads your **IDE top-down**. However, certain lines can be **skipped or targeted**:
* **Active Lines**: Standard functions execute immediately.
* **Deferred Lines**: Lines starting with the `::`, are **ignored** and do not **affect** anything, unless **called** by another function.
## Conditional Branching
The `Rn.if` function is the **most powerful** tool in the Rennos language, it evaluates a comparison of a **Variable/Array** and, if **true** calls a **target line**.

**Basic Syntax:** `Rn.if(value1,operator,value2,target_line_number)`
> **NOTICE:** You can compare between an **Array-to-Literal, an Array-to-Variable, an Array-to-Array**, and vice-versa! Ensure that you use `{my_variable}` for **Variables** and `[my_array,index]` for **Arrays**.

### Chaining Logic
Rennos supports **multi-stage decision making** in a single line, using `&else` and `$elseif` in the end of an `Rn.if` condition, this supports **multiple** `$elseif` conditions for **complex decision making!**

**Else/ElseIf Syntax**
`Rn.if(value1,operator,value2,target_line&else/&elseif,value3,operator,value4,alternate_target_line...)`

> Rennos provides mappings for operators:

> Equal to: **==**/**=**

> Not Equal to: **!=**

> Greater than: **>**

> Less than: **<**

> Greater than or Equal to: **>=**

> Less than or Equal to: **<=**
***
> **NOTICE:** Writing a simple `Rn.if` function without the use of `else` or `elseif` will result in a `SkippedExec: Condition not met`!
## Direct Calling
Rennos provides a way to **directly call** a specific line regardless of conditions by using `Rn.call`. This is primarily used to **repeat** a line or activate **Deferred Functions**.

**Syntax:** `Rn.call(target_line_number)`
> **NOTICE:** You cannot call other lines containing `Rn.call` functions, even its own line!
## Deferred Functions
Deferred functions act as **bookmarks** in the Rennos language, they don't execute unless called by a direct `Rn.call()` or a conditional `Rn.if`. They consist of a prefixed `::` and a regular command.
> **NOTICE:** Writing a **Deferred Function** will display as `DeferredExec: Awaiting call`. Do note that calling a function will only make the line **calling** the function execute as the line **being called**.