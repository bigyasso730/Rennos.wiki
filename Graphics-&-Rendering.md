**Rennos** supports **graphics rendering** with the `Rennos Vector Engine`.

Its **main command** is the `Rn.graph()` command, which utilizies **coordinate mapping** and **color coding** to produce custom shapes on a **32x32** grid.

## Plotting Shapes
Rennos coordinates start at the **top left** with `(1,1)`. To produce a simple point on the grid, you must mention the coordinate brackets 2 times such as `(x,y),(x,y)`, as the system automatically connects all plotted dots in a single IDE line.

**Basic Syntax:** `Rn.graph((x,y),(x,y),(x,y)...,color)`
> **NOTICE:** Rennos supports as many points as the sheet can process, but **too many points** can make the system reach its **calculation limit**.

> Rennos supports colors for **graphing**, such as:
> `white`
> `yellow`
> `red`
> `green`
> `cyan`
> `blue`
>`pink`

## Data Compatibility 
The `Rennos Vector Engine` supports plotting with **variables**. However, arrays are currently **not supported**. 

For **variables**, replace **x, y, or both** of a single coordinate point with `{my_variable}`.

## Logic Compatibility
The `Rennos Vector Engine` also supports logic such as only executing if turned into a **deferred function** or if a **succeeded `Rn.if` function** calls its line.
