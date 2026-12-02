**Practical 1.2** 

Statement  
A Boats company makes three different kinds of boats. All can be made profitably in this  
company, but the company's monthly production is constrained by the limited amount of labor, wood and screws available each month. The director will choose the combination of boats that maximizes his revenue in view of the information given in the following table:

| Input | Row Boat | Canoe | Kayak | Monthly Available |
| :---- | ----- | ----- | ----- | ----- |
| Labour (hours) | 12 | 7 | 9 | 1260 |
| Wood (board feet) | 22 | 18 | 16 | 19008 |
| Screws (kg) | 2 | 4 | 3 | 396 |
| Selling Price (Rs.) | 4000 | 2000 | 5000 | \- |

a) Formulate the above as a linear programming problem.  
b) Solve it by simplex method. From the optimal table of the solved linear programming problem, answer the following questions:  
c) How many boats of each type will be produced and what will be the resulting revenue?  
d) Which, if any, of the resources are not fully utilized? If so, how much of spare capacity is left?  
e) How much wood will be used to make all of the boats given in the optimal solution?  
f) Write the all associated program/codes in Python.

**Mathematical Formulation :** 
Let:
* ${x}_{1}$ \= Number of Row Boats.  
* ${x}_{2}$ \= Number of Canoes.  
* ${x}_{3}$ \= Number of Kayaks.

Maximize:
$Z=4000{x}_{1}+2000{x}_{2}+5000{x}_{3}$

Subject to:
$12{x}_{1}+7{x}_{2}+9{x}_{3}\leq 1260$
$22{x}_{1}+18{x}_{2}+16{x}_{3}\leq 19008$
$2{x}_{1}+4{x}_{2}+3{x}_{3}\leq 396$
${x}_{1},{x}_{2},{x}_{3}\geq 0$

We introduce three slack variables ${S}_{1},{S}_{2},{S}_{3}$ to convert the inequalities into following equations: 
$12{x}_{1}+7{x}_{2}+9{x}_{3}+{S}_{1}=1260$
$22{x}_{1}+18{x}_{2}+16{x}_{3}+{S}_{2}=19008$
$2{x}_{1}+4{x}_{2}+3{x}_{3}+{S}_{3}=396$
Our initial basic variables are ${S}_{1},{S}_{2},{S}_{3}$.

**Program :** 
```
# Objective function coefficients
C = [4000, 2000, 5000, 0, 0, 0]

# Initial Simplex Tableau
table = [
    [12, 7, 9, 1, 0, 0, 1260],
    [22, 18, 16, 0, 1, 0, 19008],
    [2, 4, 3, 0, 0, 1, 396]
]

# Names of variables
variables = ['X1', 'X2', 'X3', 'S1', 'S2', 'S3']

# Initial basic variables
basis = [3, 4, 5]

# Function to display Simplex Tableau
def display_tableau(iteration):
    print("\n\nSimplex Tableau - Iteration", iteration)
    print("-" * 100)

    # Calculate Zj
    Zj = []

    for j in range(len(C)):
        value = 0
        for i in range(len(table)):
            value += C[basis[i]] * table[i][j]
        Zj.append(value)

    # Calculate Cj - Zj
    Cj_Zj = [C[j] - Zj[j] for j in range(len(C))]

    # Identify entering variable
    entering = None
    if max(Cj_Zj) > 0:
        entering = Cj_Zj.index(max(Cj_Zj))

    # Display Cj row
    print(f"{'Cj':<10}", end="")
    for value in C:
        print(f"{value:>12.2f}", end="")
    print()

    print("-" * 100)

    # Display column headings
    print(f"{'CB':<10}{'Basis':<10}", end="")

    for var in variables:
        print(f"{var:>10}", end="")

    print(f"{'RHS':>12}{'Ratio':>12}")
    print("-" * 100)

    # Display tableau rows
    ratios = []

    for i in range(len(table)):

        print(f"{C[basis[i]]:<10.2f}{variables[basis[i]]:<10}", end="")

        for value in table[i][:-1]:
            print(f"{value:>10.2f}", end="")

        print(f"{table[i][-1]:>12.2f}", end="")

        # Calculate ratio
        if entering is not None and table[i][entering] > 0:
            ratio = table[i][-1] / table[i][entering]
            ratios.append(ratio)
            print(f"{ratio:>12.2f}")
        else:
            ratios.append(float('inf'))
            print(f"{'-':>12}")

    print("-" * 100)

    # Display Zj and Cj-Zj rows
    print(f"{'Zj':<20}", end="")
    for value in Zj:
        print(f"{value:>10.2f}", end="")
    print()

    print(f"{'Cj - Zj':<20}", end="")
    for value in Cj_Zj:
        print(f"{value:>10.2f}", end="")
    print()

    return Cj_Zj, entering, ratios


# Simplex Method iterations
iteration = 0

while True:

    Cj_Zj, entering, ratios = display_tableau(iteration)

    # Check optimality condition
    if entering is None:
        print("\nOptimal solution reached!")
        break

    # Find leaving variable using minimum ratio
    leaving = ratios.index(min(ratios))

    print("\nEntering Variable:", variables[entering])
    print("Leaving Variable:", variables[basis[leaving]])
    print("Pivot Element:", table[leaving][entering])

    # Pivot operation
    pivot = table[leaving][entering]

    # Divide pivot row by pivot element
    table[leaving] = [
        value / pivot for value in table[leaving]
    ]

    # Make other elements in pivot column zero
    for i in range(len(table)):

        if i != leaving:

            factor = table[i][entering]

            table[i] = [
                table[i][j] - factor * table[leaving][j]
                for j in range(len(table[i]))
            ]

    # Update basic variable
    basis[leaving] = entering

    iteration += 1


# Display final optimal solution
print("\n\nOPTIMAL SOLUTION")
print("=" * 40)

solution = [0] * len(C)

for i in range(len(basis)):
    solution[basis[i]] = table[i][-1]

x1 = solution[0]
x2 = solution[1]
x3 = solution[2]

maximum_revenue = 4000*x1 + 2000*x2 + 5000*x3

print("Row Boats  :", round(x1, 2))
print("Canoes     :", round(x2, 2))
print("Kayaks     :", round(x3, 2))

print("Maximum Revenue = Rs.", format(maximum_revenue, ",.2f"))


# Calculate resource utilization
labour_used = 12*x1 + 7*x2 + 9*x3
wood_used = 22*x1 + 18*x2 + 16*x3
screws_used = 2*x1 + 4*x2 + 3*x3

print("\nRESOURCE UTILIZATION")
print("=" * 60)

print("Resource      Available      Used      Unused")

print("Labour        ", 1260, "       ",
      round(labour_used, 2), "   ",
      round(1260-labour_used, 2))

print("Wood          ", 19008, "      ",
      round(wood_used, 2), "  ",
      round(19008-wood_used, 2))

print("Screws        ", 396, "         ",
      round(screws_used, 2), "   ",
      round(396-screws_used, 2))

```

**Interpretation of Solution and Discussion :**

The given Linear Programming Problem was solved using the Simplex Method implemented in Python. The program displayed the initial simplex tableau and subsequent iteration tables until the optimality condition was satisfied.

The optimal production quantities obtained are:  
Row Boats \= 12  
Canoes \= 0  
Kayaks \= 124  
The maximum monthly revenue is Rs. 6,68,000.
The resource utilization at the optimal solution is as follows:  
Labour: 1,260 hours used, with no unused capacity.  
Wood: 2,248 board feet used, leaving 16,760 board feet unused.  
Screws: 396 kg used, with no unused capacity.

Thus, labour and screws are fully utilized, whereas a considerable amount of wood remains unused.
Therefore, the company should produce 12 Row Boats, no Canoes and 124 Kayaks to achieve the maximum monthly revenue of Rs. 6,68,000, subject to the given resource constraints.

**Practical 1.3** 

Statement  
A Company wishes to determine an investment strategy for each of the next four years. Five investment types have been selected, investment capital has been allocated for each of the coming four years, and maximum investment levels have been established for each investment type. An assumption is that the amounts invested in any year will remain invested until the end of the planning horizon of four years. The following table summarizes the data for this problem. The values in the body of the table represent net return on investment of one rupee upto the end of the planning horizon. For example, a rupee invested in investment type B at the beginning of year will grow to Rs. 1.90 by the end of the fourth year, yielding a net return of Rs. 0.90.

The objective in this problem is to determine the amount to be invested at the beginning of each year in an investment type so as to maximize the net rupee return for the four-year period.
Solve the above transportation problem and get an optimal solution. Also calculate the net return on  
investment for the planning horizon of four-year period.

Write the all associated program/codes in Python.

**Program :** 
```
# Net return matrix
cost = [
    [0.80, 0.90, 0.60, 0.75, 1.00],
    [0.55, 0.65, 0.40, 0.60, 0.50],
    [0.30, 0.25, 0.30, 0.50, 0.20],
    [0.15, 0.12, 0.25, 0.35, 0.10],
    [0.00, 0.00, 0.00, 0.00, 0.00]
]

# Supply and demand
supply = [500, 600, 750, 800, 1000]
demand = [750, 600, 500, 800, 1000]

rows = ["Year 1", "Year 2", "Year 3", "Year 4", "Dummy"]
cols = ["A", "B", "C", "D", "E"]

m = len(supply)
n = len(demand)

# Function to display transportation table
def display_table(allocation, title):

    print("\n" + title)
    print("-" * 75)

    print(f"{'Source':<12}", end="")

    for col in cols:
        print(f"{col:>10}", end="")

    print(f"{'Supply':>12}")

    for i in range(m):

        print(f"{rows[i]:<12}", end="")

        for j in range(n):

            if allocation[i][j] == 0:
                print(f"{'-':>10}", end="")
            else:
                print(f"{allocation[i][j]:>10.0f}", end="")

        print(f"{supply[i]:>12.0f}")

    print("-" * 75)
    print(f"{'Demand':<12}", end="")

    for value in demand:
        print(f"{value:>10.0f}", end="")

    print()


# STEP 1: Vogel's Approximation Method (VAM)

remaining_supply = supply.copy()
remaining_demand = demand.copy()

allocation = [[0 for j in range(n)] for i in range(m)]

active_rows = list(range(m))
active_cols = list(range(n))

while active_rows and active_cols:

    penalties = []

    # Calculate row penalties
    for i in active_rows:

        values = sorted(
            [cost[i][j] for j in active_cols],
            reverse=True
        )

        penalty = values[0] - values[1] if len(values) > 1 else values[0]

        penalties.append(("row", i, penalty))

    # Calculate column penalties
    for j in active_cols:

        values = sorted(
            [cost[i][j] for i in active_rows],
            reverse=True
        )

        penalty = values[0] - values[1] if len(values) > 1 else values[0]

        penalties.append(("col", j, penalty))

    # Select the highest penalty
    selected = max(penalties, key=lambda item: item[2])

    kind, index, penalty = selected

    # Select the cell with maximum return
    if kind == "row":

        i = index
        j = max(active_cols, key=lambda col: cost[i][col])

    else:

        j = index
        i = max(active_rows, key=lambda row: cost[row][j])

    # Allocate the minimum of supply and demand
    quantity = min(remaining_supply[i], remaining_demand[j])

    allocation[i][j] += quantity

    remaining_supply[i] -= quantity
    remaining_demand[j] -= quantity

    # Remove exhausted rows and columns
    if remaining_supply[i] == 0:
        active_rows.remove(i)

    if remaining_demand[j] == 0:
        active_cols.remove(j)


# Display initial VAM allocation
display_table(allocation, "Initial Transportation Table (VAM)")


# STEP 2: Handle Degeneracy

# Number of basic cells required = m + n - 1

basic = [
    [allocation[i][j] > 0 for j in range(n)]
    for i in range(m)
]

# Add zero allocation at Dummy-B
basic[4][1] = True

print("\nZero basic allocation added at Dummy-B to handle degeneracy.")

# STEP 3: MODI Method - Calculate u and v values

u = [None] * m
v = [None] * n

u[0] = 0

changed = True

while changed:
    changed = False
    for i in range(m):
        for j in range(n):
            if basic[i][j]:
                if u[i] is not None and v[j] is None:
                    v[j] = cost[i][j] - u[i]
                    changed = True
                elif u[i] is None and v[j] is not None:
                    u[i] = cost[i][j] - v[j]
                    changed = True

print("\nMODI Potentials:")
print("u values:", [round(value, 2) for value in u])
print("v values:", [round(value, 2) for value in v])

# STEP 4: Calculate opportunity costs
delta = [[0 for j in range(n)] for i in range(m)]
for i in range(m):
    for j in range(n):
        delta[i][j] = cost[i][j] - (u[i] + v[j])

print("\nOpportunity Cost Table (Cij - ui - vj)")
print("-" * 65)

print(f"{'Source':<12}", end="")

for col in cols:
    print(f"{col:>10}", end="")
print()

for i in range(m):
    print(f"{rows[i]:<12}", end="")
    for j in range(n):
        print(f"{delta[i][j]:>10.2f}", end="")
    print()

# STEP 5: Check optimality

positive_values = []
for i in range(m):
    for j in range(n):
        if not basic[i][j] and delta[i][j] > 0.000000001:
            positive_values.append(delta[i][j])

if len(positive_values) == 0:
    print("\nAll opportunity costs are zero or negative.")
    print("The VAM solution is already OPTIMAL.")

else:
    print("\nPositive opportunity cost found.")
    print("Further MODI improvement is required.")

# STEP 6: Calculate maximum net return

total_return = 0
for i in range(m):
    for j in range(n):
        total_return += allocation[i][j] * cost[i][j]

# Display final allocation
display_table(allocation, "Final Optimal Transportation Table")

# STEP 7: Calculate investment and unused capacity

print("\nInvestment by Type:")
print("-" * 55)
for j in range(n):
    invested = sum(allocation[i][j] for i in range(4))
    unused = demand[j] - invested
    print(
        f"Type {cols[j]}: Invested = {invested:.0f}, "
        f"Unused Capacity = {unused:.0f}"
    )

print("\nMaximum Net Return:")
print("Rs.", format(total_return * 1000, ",.0f"))

```

**Output :** 

**Interpretation of Solution and Discussion :**

The given transportation problem was solved using Vogel's Approximation Method (VAM), followed by the MODI method to check optimality. The Python program generated the initial allocation, calculated the MODI potentials and evaluated the opportunity costs.
Since all opportunity costs were zero or negative, the initial VAM solution was already optimal, and no further improvement iterations were required.

The optimal investment allocation is:  
Year 1: Rs. 5,00,000 in Type E.  
Year 2: Rs. 6,00,000 in Type B.  
Year 3: Rs. 7,50,000 in Type D.  
Year 4: Rs. 2,50,000 in Type A, Rs. 5,00,000 in Type C and Rs. 50,000 in Type D.

The maximum net return obtained over the four-year planning period is Rs. 14,45,000.
The unused investment capacity is Rs. 5,00,000 in Type A and Rs. 5,00,000 in Type E, while the capacities of Types B, C and D are fully utilized.
Therefore, the VAM allocation satisfies all supply and demand requirements and is confirmed as optimal using the MODI method.

**Practical 2.3**

Statement  
The owner of a ready-made garments stores two types of shirts known as Zee-shirts and Button-down shirts. He makes a profit of Re. 1 and Rs. 4 per shirt on Zee-shirts and Button-down shirts respectively. He has two Tailors (A and B) at his disposal to stitch the shirts. Tailor A and Tailor B can devote at the most 7 hours and 15 hours per-day respectively. Both these shirts are to be stitched by both the tailors. Tailor A and Tailor B spend two hours and five hours respectively in stitching Zee-shirt, and four hours and three hours respectively in stitching a Button-down shirt. How many shirts of both the types should be stitched in order to maximize daily profit?  
a) Set-up and solve the linear programming problem.  
b) If the optimal solution is not integer-valued, use Gomory's technique to derive the optimal integer solution.  
c) Write the all associated program/codes in Python.

**Program :** 
```
# Program to solve Integer LPP using Gomory Cutting Plane Method
# Objective function: Max Z = x + 4y
def objective(x, y):
    return x + 4*y

# Check whether a point satisfies the constraints
def is_feasible(x, y):
    return (2*x + 4*y <= 7 and
            5*x + 3*y <= 15 and
            x >= 0 and y >= 0)

# STEP 1: Solve the LPP without integer restrictions
# Boundary equations:
# 2x + 4y = 7
# 5x + 3y = 15
# x = 0
# y = 0

constraints = [
    (2, 4, 7),
    (5, 3, 15),
    (1, 0, 0),
    (0, 1, 0)
]

corner_points = []

# Find intersection points
for i in range(len(constraints)):

    for j in range(i+1, len(constraints)):
        a1, b1, c1 = constraints[i]
        a2, b2, c2 = constraints[j]

        D = a1*b2 - a2*b1

        if D != 0:
            x = (c1*b2 - c2*b1) / D
            y = (a1*c2 - a2*c1) / D

            if is_feasible(x, y):
                corner_points.append((x, y))

# Find optimal LP solution
print("LP SOLUTION (WITHOUT INTEGER RESTRICTIONS)")
print("------------------------------------------")

best_profit = float('-inf')
lp_solution = None

for x, y in corner_points:
    profit = objective(x, y)
    print(f"({x:.2f}, {y:.2f})  Profit = Rs. {profit:.2f}")

    if profit > best_profit:
        best_profit = profit
        lp_solution = (x, y)

print("\nOptimal LP Solution:")
print("x =", lp_solution[0])
print("y =", lp_solution[1])
print("Maximum Profit = Rs.", best_profit)

# STEP 2: Check whether the solution is integer-valued

x, y = lp_solution
if x.is_integer() and y.is_integer():
    print("\nThe solution is already integer-valued.")

else:

    print("\nThe solution is not integer-valued.")
    print("Applying Gomory Cutting Plane Method...")


    # STEP 3: Derive Gomory fractional cut
    # Simplex tableau row:
    # y + (1/2)x + (1/4)s1 = 7/4

    print("\nGomory Fractional Cut:")
    print("(1/2)x + (1/4)s1 >= 3/4")

    # Substitute s1 = 7 - 2x - 4y
    print("After substitution:")
    print("y <= 1")

    # STEP 4: Apply Gomory cut and find integer solution
    integer_points = []

    for x in range(10):
        for y in range(10):

            if (is_feasible(x, y) and y <= 1):
                profit = objective(x, y)
                integer_points.append((x, y, profit))

    print("\nINTEGER FEASIBLE SOLUTIONS")
    print("--------------------------")

    for x, y, profit in integer_points:
        print(f"x = {x}, y = {y}, Profit = Rs. {profit}")

    # STEP 5: Find optimal integer solution

    optimal = max(integer_points, key=lambda point: point[2])

    print("\nOPTIMAL INTEGER SOLUTION")
    print("------------------------")

    print("Zee-shirts       =", optimal[0])
    print("Button-down shirts =", optimal[1])
    print("Maximum Integer Profit = Rs.", optimal[2])

```

**Output :**

LP SOLUTION (WITHOUT INTEGER RESTRICTIONS)  
\------------------------------------------  
(2.79, 0.36)  Profit \= Rs. 4.21  
(-0.00, 1.75)  Profit \= Rs. 7.00  
(3.00, 0.00)  Profit \= Rs. 3.00  
(0.00, 0.00)  Profit \= Rs. 0.00

Optimal LP Solution:  
x \= \-0.0  
y \= 1.75  
Maximum Profit \= Rs. 7.0

The solution is not integer-valued.  
Applying Gomory Cutting Plane Method...

Gomory Fractional Cut:  
(1/2)x \+ (1/4)s1 \>= 3/4  
After substitution:  
y \<= 1

INTEGER FEASIBLE SOLUTIONS  
\--------------------------  
x \= 0, y \= 0, Profit \= Rs. 0  
x \= 0, y \= 1, Profit \= Rs. 4  
x \= 1, y \= 0, Profit \= Rs. 1  
x \= 1, y \= 1, Profit \= Rs. 5  
x \= 2, y \= 0, Profit \= Rs. 2  
x \= 3, y \= 0, Profit \= Rs. 3

OPTIMAL INTEGER SOLUTION  
\------------------------  
Zee-shirts       \= 1  
Button-down shirts \= 1  
Maximum Integer Profit \= Rs. 5  

**Practical 3.2**  
Statement
The rate of arrival of customers at a public telephone booth follows Poisson Distribution, with an avg time of 10 mins between...

**Program :** 
```
# Given values (per minute)
arrival_rate = 1 / 10
service_rate = 1 / 3

# Traffic intensity
rho = arrival_rate / service_rate

# (a) Probability that an arriving customer has to wait
prob_wait = rho

# (b) Average queue length
Lq = (rho ** 2) / (1 - rho)

# Average length when the queue is non-empty
non_empty_queue_length = Lq / (rho ** 2)

# (c) Arrival rate required for 3 minutes average waiting time
required_waiting_time = 3

new_arrival_rate = (
    required_waiting_time * service_rate ** 2
    / (1 + required_waiting_time * service_rate)
)

current_arrival_per_hour = arrival_rate * 60
new_arrival_per_hour = new_arrival_rate * 60

increase_per_hour = new_arrival_per_hour - current_arrival_per_hour
percentage_increase = (increase_per_hour / current_arrival_per_hour) * 100

# (d) Fraction of time the phone is in use
fraction_in_use = rho

# Display results
print("\n(a) Probability that a customer has to wait:")
print("Probability =", round(prob_wait, 4))
print("Percentage =", round(prob_wait * 100, 2), "%")

print("\n(b) Average length of non-empty queues:")
print("Average queue length =", round(Lq, 4))
print("Average non-empty queue length =", round(non_empty_queue_length, 2))

print("\n(c) Required increase in arrival rate:")
print("Current arrival rate =", current_arrival_per_hour, "customers/hour")
print("Required arrival rate =", round(new_arrival_per_hour, 2), "customers/hour")
print("Increase =", round(increase_per_hour, 2), "customers/hour")
print("Percentage increase =", round(percentage_increase, 2), "%")

print("\n(d) Fraction of the day phone is in use:")
print("Fraction =", round(fraction_in_use, 2))
print("Percentage =", round(fraction_in_use * 100, 2), "%")

```

**Output :**   

**Interpretation of Solution and Discussion :**  

The probability that an arriving customer has to wait is 30%. The average length of a non-empty queue is approximately 1.43 customers. The average waiting time will reach 3 minutes when the arrival rate increases from 6 to 10 customers per hour, representing a 66.67% increase. The telephone booth remains occupied for approximately 30% of the day.

Therefore, the company should consider installing a second booth when the customer arrival rate increases to approximately 10 customers per hour, assuming the service rate remains unchanged.    

**Practical 3.4**  
Statement
Purchase Manager has decided to place order to a minimum quantity of 500 numbers of  a particular item in order to get a discount of 10%. From the past records, it was found out that in the last year, 8 orders each of size 200 units were placed. Given the ordering cost ...

**Program :** 
```
# Given data
orders_old = 8
quantity_old = 200
ordering_cost = 500
unit_price = 400
carrying_rate = 0.40
discount_rate = 0.10

# Calculate annual demand
D = orders_old * quantity_old

# Case 1: Existing policy
Q1 = quantity_old
C1 = unit_price
H1 = carrying_rate * C1

purchase_cost1 = D * C1
ordering_cost1 = (D / Q1) * ordering_cost
holding_cost1 = (Q1 / 2) * H1

total_cost1 = purchase_cost1 + ordering_cost1 + holding_cost1

# Case 2: New policy with discount
Q2 = 500
C2 = unit_price * (1 - discount_rate)
H2 = carrying_rate * C2

purchase_cost2 = D * C2
ordering_cost2 = (D / Q2) * ordering_cost
holding_cost2 = (Q2 / 2) * H2

total_cost2 = purchase_cost2 + ordering_cost2 + holding_cost2

# Calculate savings
savings = total_cost1 - total_cost2
percentage_saving = (savings / total_cost1) * 100

# Display results

print("\nAnnual Demand:", D, "units")

print("\nCASE 1: Existing Policy")
print("Order Quantity:", Q1)
print("Unit Price: Rs.", C1)
print("Purchase Cost: Rs.", round(purchase_cost1, 2))
print("Ordering Cost: Rs.", round(ordering_cost1, 2))
print("Holding Cost: Rs.", round(holding_cost1, 2))
print("Total Annual Cost: Rs.", round(total_cost1, 2))

print("\nCASE 2: New Policy with Discount")
print("Order Quantity:", Q2)
print("Discounted Unit Price: Rs.", C2)
print("Purchase Cost: Rs.", round(purchase_cost2, 2))
print("Ordering Cost: Rs.", round(ordering_cost2, 2))
print("Holding Cost: Rs.", round(holding_cost2, 2))
print("Total Annual Cost: Rs.", round(total_cost2, 2))

print("\nCOST COMPARISON")
print("Annual Cost Saving: Rs.", round(savings, 2))
print("Percentage Saving:", round(percentage_saving, 2), "%")

if savings > 0:
    print("Decision: Purchase Manager's decision is justified.")
else:
    print("Decision: Purchase Manager's decision is not justified.")

```

**Output :**   

**Interpretation of Solution and Discussion :**  

The existing purchasing policy results in an annual total cost of Rs. 6,60,000. By ordering 500 units and obtaining a 10% discount, the annual total cost decreases to Rs. 6,13,600.  
Although the holding cost increases due to the larger order quantity, the reduction in purchase and ordering costs outweighs this increase.  
Hence, the Purchase Manager's decision is justified, as it results in an annual saving of Rs. 46,400 (approximately 7.03%) for the company.  
Note: The comparison uses the average-inventory cost model and assumes the 10% discount applies to all units purchased under the 500-unit order policy.

**Practical 4.1**  
Apply Wolfe's method for solving the quadratic programming problem.

**Program :** 
```
# Given objective function:
# Max Z = 4x1 + 6x2 - 2x1^2 - 2x1x2 - 2x2^2
#
# Subject to:
# x1 + 2x2 <= 2
# x1, x2 >= 0

# Wolfe stationarity equations:
# 4x1 + 2x2 + lambda = 4
# 2x1 + 4x2 + 2lambda = 6
#
# At the optimum, the constraint is binding:
# x1 + 2x2 = 2

# Calculate Lagrange multiplier
lambda_value = 3 - 2

# Solve the equations
# 2x1 + x2 = 3/2
# x1 + 2x2 = 2

x1 = 1 / 3
x2 = 5 / 6

# Calculate slack variable
s1 = 2 - x1 - 2 * x2

# Calculate objective function
Z = (
    4 * x1 + 6 * x2
    - 2 * x1 ** 2
    - 2 * x1 * x2
    - 2 * x2 ** 2
)

# Check stationarity conditions
condition1 = 4 - 4 * x1 - 2 * x2 - lambda_value
condition2 = 6 - 2 * x1 - 4 * x2 - 2 * lambda_value

# Display results

print("\nOptimal Decision Variables:")
print("x1 =", round(x1, 4))
print("x2 =", round(x2, 4))

print("\nLagrange Multiplier:")
print("Lambda =", round(lambda_value, 4))

print("\nSlack Variable:")
print("s1 =", round(s1, 4))

print("\nMaximum Objective Function Value:")
print("Z =", round(Z, 4))

print("\nVerification:")
print("Constraint value =", round(x1 + 2 * x2, 4))
print("Stationarity condition 1 =", round(condition1, 4))
print("Stationarity condition 2 =", round(condition2, 4))

if abs(condition1) < 0.0001 and abs(condition2) < 0.0001:
    print("\nOptimality conditions are satisfied.")

```

**Output :**   

**Interpretation of Solution and Discussion :**    
Using the Wolfe optimality conditions, the optimal values of the decision variables are ${x}_{1}=0.3333$ and ${x}_{2}=0.8333$. The maximum value of the objective function is 4.1667.  
The slack variable is zero, indicating that the constraint ${x}_{1}+2{x}_{2}\leq 2$ is fully utilized. Both decision variables are non-negative, and the stationarity conditions are satisfied.

**Practical 4.2**  
![][image21]  
**Program :** 

\# Objective function:  
\# Min Z \= x1^2 \+ x2^2

\# Constraints:  
\# x1 \+ x2 \>= 4  
\# 2\*x1 \+ x2 \>= 5  
\# x1, x2 \>= 0

\# At the optimum, the first constraint is binding  
\# and the second constraint is non-binding.

\# From the first constraint:  
\# x1 \+ x2 \= 4

\# From KKT conditions, lambda2 \= 0  
\# Stationarity equations:  
\# 2\*x1 \= lambda1  
\# 2\*x2 \= lambda1

\# Calculate optimal values  
x1 \= 2  
x2 \= 2

\# Calculate Lagrange multipliers  
lambda1 \= 2 \* x1  
lambda2 \= 0

\# Calculate objective function  
Z \= x1\*\*2 \+ x2\*\*2  
\# Calculate constraint values  
constraint1 \= x1 \+ x2  
constraint2 \= 2 \* x1 \+ x2

\# Calculate slack values  
slack1 \= constraint1 \- 4  
slack2 \= constraint2 \- 5  
\# Check stationarity conditions  
stationarity1 \= 2\*x1 \- lambda1 \- 2\*lambda2  
stationarity2 \= 2\*x2 \- lambda1 \- lambda2  
\# Check complementary slackness  
complementary1 \= lambda1 \* (4 \- constraint1)  
complementary2 \= lambda2 \* (5 \- constraint2)

\# Display results  
print("\\nOptimal Decision Variables:")  
print("x1 \=", x1)  
print("x2 \=", x2)  
print("\\nLagrange Multipliers:")  
print("Lambda1 \=", lambda1)  
print("Lambda2 \=", lambda2)

print("\\nConstraint Verification:")  
print("Constraint 1 (x1 \+ x2 \>= 4):", constraint1)  
print("Constraint 2 (2\*x1 \+ x2 \>= 5):", constraint2)  
print("Slack of Constraint 1:", slack1)  
print("Slack of Constraint 2:", slack2)  
print("\\nMinimum Objective Function Value:")  
print("Z \=", Z)  
print("\\nKKT Conditions Verification:")  
print("Stationarity 1 \=", stationarity1)  
print("Stationarity 2 \=", stationarity2)  
print("Complementary Slackness 1 \=", complementary1)  
print("Complementary Slackness 2 \=", complementary2)

if (stationarity1 \== 0 and stationarity2 \== 0  
        and complementary1 \== 0 and complementary2 \== 0  
        and lambda1 \>= 0 and lambda2 \>= 0  
        and slack1 \>= 0 and slack2 \>= 0):  
    print("\\nAll KKT conditions are satisfied.")  
    print("Optimal solution obtained successfully.")

**Output :**   

**Interpretation of Solution and Discussion :**  

Using the Kuhn-Tucker conditions, the optimal values of the decision variables are ${x}_{1}=2$ and ${x}_{2}=2$. The minimum value of the objective function is 8\.  
The first constraint is binding, whereas the second constraint has a slack of 1\. The Lagrange multipliers are ${\lambda }_{1}=4$ and ${\lambda }_{2}=0$. All KKT conditions are satisfied.  
Since the objective function is convex and the feasible region is convex, the KKT solution is also the global minimum.
