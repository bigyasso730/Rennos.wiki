## Printing Data & Text
The `Rn.print` command is the **primary interface** between the Rennos engine and the user. It outputs text and data directly to the **Terminal**.
### Basic text:
To print **simple messages**, wrap your text in **double quotes**.

**Syntax**: `Rn.print("Hello World!")`
## Data Concatenation 
You can join multiple pieces of data together using the `&` symbol. This allows you to combine **static text** with **dynamic values**.

**Syntax:** `Rn.print("my text"&{my_variable}&[my_array,index])`
## Printing Dynamic Data
`Rn.print` supports three types of data injection:
* **Variables:** Use `{my_variable}` to print a **stored value**.
* **Arrays:** Use `[my_array,index]` to print a **specfic array index**.
* **Whole Arrays:** Use `[my_array]` to print the **entire array**.
> **NOTICE:** You can also print **Array ranges** using `[my_array,min-max]` or list specific array indexes using `[my_array,num1,num2,num3...]`