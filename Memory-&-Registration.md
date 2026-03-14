##  Data Types
Rennos currently has two data types, those being **Variables** and **Arrays**
> Variables are single-slot data type that can be of 4 types, **Int**, **Float**, **String**, and **Bool**, it uses **braces `{}`** for its syntax.

> Arrays are a 64-slot data type that can also store **strings**, **integers**, and **floats** in its slots, it uses **brackets `[]`** for its syntax.
## Registering Data
Registering data does not use the normal **Rennos IDE**.
* For registering **Variables**, go to the `RENNOS VARIABLE REGISTRY` section in your IDE sheet, and write `Rn.reg{(my_variable)}`
* For registering **Arrays**, go to the `RENNOS ARRAY REGISTRY` section in your IDE sheet, and write `Rn.reg[(my_array)]`
> **NOTICE:** Each data type has **64 slots** for registering a new **Variable/Array**, for example, writing `Rn.reg[(FishTypes)]` in **line 5** of the `RENNOS ARRAY REGISTER` will register that array to **slot 5** of the **Array Memory**. Also note that **Array slots** begin with **1**, not **0**
## Writing to Data
Writing to data uses the normal **Rennos IDE**.
* For writing to a **Variable**, write `Rn.write{(my_variable),value}`
* For writing to an **Array**, write `Rn.write[(my_array,index_number),value]`
> **NOTICE:** Writing to **Arrays** do not depend on the line number for writing to an index, unlike registering **Arrays**, writing `Rn.write[(FishTypes,1),"Mullet"]` on **line 5** will write **"Mullet"** to **index 1** and not **index 5**.
## Inspecting Written Data
Rennos provides a function for listing types of **Variables/Arrays**, with the `Rn.type(input1&input2&input3)` function, you can list **Literals, Variables, Array Indexes** in the function and get their types, It supports any amount of inputs and lists them in the order you put them in.
> A provided mapping for `Rn.type`

> Text: **STRING**

> Integer: **INT**

> Float: **FLOAT**

> Boolean(TRUE/FALSE): **BOOL**

## Data Troubleshooting:
If you seem to have problems with writing/registering data, check the hidden **VarMem** and **ArrayMem** sheets to see a table of all of your registered data.
> **NOTICE:** Rennos uses placeholder names for **unregistered** or **unwritten** data, `N/R` is short for `NOT REGISTERED`, while `N/V` is short for `NO VALUE`. You will usually see them if you haven't **registered** data or **written** to data yet.