Rennos supports **simple** mathematical calculations, with support for basic arithmetic.
## Arithmetic Instructions
Mathematical operations in Rennos are **standalone instructions**. They calculate a value based on **two inputs** and return the result to the **Terminal**.
> Rennos provides **mappings** for all mathematical commands:

> `Rn.add(value1,value2)`: calculates **addition** between two values

> `Rn.sub(value1,value2)`: calculates **subtraction** between two values

> `Rn.mul(value1,value2)`: calculates **multiplication** between two values

> `Rn.div(value1,value2)`: calculates **division** between two values

## Randomization
Rennos provides a function for generating a **random value** between two values.

**Syntax:** `Rn.rand(value1,value2)`
> **NOTICE:** Using a `Rn.rand` command always updates with a new result when the sheet is **recalculated** by changing the sheet in any way, which is a **limitation** with how **Google Sheets** works.
## Data Compatibility
Rennos is **flexible** with how you provide **numbers to math** commands. You can mix and match three different sources:
* **Literals:** Raw numbers like 5 or 3.14.
* **Variables:** Registered **Variables** containing numbers. `{my_variable}`
* **Arrays:** **Array indexes** containing numbers. `[my_array,index]`
> **NOTICE:** as of **Rennos Alpha 1.1**, math outputs now affect the data mentioned. **For example**, `Rn.add({x},1)` where `x=5` will now change to `x=6`.
## Math Troubleshooting
**Calculations** are protected by **several safety checks** to prevent the **IDE** from crashing.
1. **MathDivZeroError:** Triggered if you attempt to divide a number by zero.
2. **MathTypeError: Numbers only:** Triggered if you try to perform math on a String 
3. **MathError: Reference not found:** Triggered if a **Variable** or **Arrays** used in the math has not been registered or contains no value **(N/V)**.