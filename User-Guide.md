# User Guide

This guide provides a step-by-step walkthrough on how to use the **Ohm Finder** application to find the perfect resistor combinations for your needs.

---

## 1. Input Parameters

This is the main control section where you define your target requirements.

![Input Parameters Section](https://placehold.co/600x150/f0f2f6/333333?text=Input+Parameters+UI)

### Step 1: Enter Target Resistance

In the `Target Resistance` text box, enter the resistance value you want to achieve. The application supports standard engineering notations.

* **Examples:**
    * `470` for 470 Ω
    * `4.7k` or `4k7` for 4,700 Ω (4.7 kΩ)
    * `1.2M` for 1,200,000 Ω (1.2 MΩ)

### Step 2: Set Allowed Tolerance

Use the `Allowed Tolerance (%)` slider to define the maximum acceptable error for the resulting combination. A lower tolerance will yield more precise results but may find fewer combinations. A higher tolerance will find more potential combinations.

### Step 3: Choose the Number of Resistors

From the `Number of Resistors` dropdown menu, select the number of components to be used in each combination.

* **Automatic (Recommended):** The application will search for the best combinations using 1, 2, 3, or 4 resistors and will prioritize solutions with fewer components if they have similar accuracy.
* **1, 2, 3, or 4:** Restricts the search to combinations with exactly that number of resistors.

### Step 4: Find Combinations

Once you have set your parameters, click the **`Find Combinations`** button to start the calculation.

---

## 2. Understanding the Results

After the calculation is complete, the results are displayed in two main tabs: **Series** and **Parallel**.

![Results Section](https://placehold.co/600x400/f0f2f6/333333?text=Results+Section+UI)

### Results Tabs

* **Series Tab:** Shows all suitable combinations where resistors are connected in series ($R_{total} = R_1 + R_2 + ...$).
* **Parallel Tab:** Shows all suitable combinations where resistors are connected in parallel ($1/R_{total} = 1/R_1 + 1/R_2 + ...$).

### The Result Card

Each valid combination is displayed in a result card with the following information:

* **🏆 Best Match:** The first card in each tab is marked as the "Best Match" because it has the lowest error.
* **Resulting Value:** The actual resistance value of the combination.
* **Error:** The percentage difference between the resulting value and your target value.
* **Circuit Diagram:** A visual representation of the circuit configuration.
* **Component Breakdown:** A list of the standard E12 resistors used in the combination, along with their corresponding 3-band color codes.

### Show More Results

By default, the application shows the top 5 results. If more combinations are found, a **`Show More`** button will appear at the bottom of the list. Click it to load more results.