---

**ATTENTION: This is an incomplete (yet) document. Checkit again in few hours/days**

---

# Bussiness Case: European Retail Bank Credit Scoring Card

As a European retail bank, we use a scoring card system to evaluate customer credit applications and determine the associated risk factor. This process helps automate and standardize lending decisions.

## 1. Scoring Factors

The following four factors are used to assess client risk:

1.  **Payment History:** This is the most critical factor, indicating a client's past reliability in repaying debts.
2.  **Credit Utilization Ratio:** The amount of credit a client is using compared to their total available credit limit. A **lower ratio** indicates lower risk.
3.  **Length of Credit History:** The time the client has managed credit. A **longer, positive history** generally suggests more experience and stability.
4.  **Employment Stability (Years at Current Employer):** A proxy for income stability and the likelihood of the client maintaining their repayment capacity.

---

## 2. Customer Scoring Card (Rank Calculation)

This table assigns a **rank** (score) to each criterion. **Higher ranks** represent lower risk (more favourable to the bank).

`if is younger than 22 yo the Score or this section is negative 10 (-10)`

`if is over than 65 yo the Score or this section is negative 3 (-3)`


| Scoring Factor | Value/Criterion | Rank (Points) if < 45 yo | Rank (Points) if > 45 yo |
| :--- | :--- | :--- | :--- |
| **Payment History** | **0** missed payments in the last 24 months | 40 | 30 |
| | **1** missed payment in the last 24 months | 25 | 15 |
| | **2** missed payments in the last 24 months | 10 | 7 |
| | **3+** missed payments or major delinquency (e.g., CCJs) | 3 | 0 |

Additional:  

| Scoring Factor | Value/Criterion | Rank (Points) |
| :--- | :--- | :--- |
| **Credit Utilization Ratio** | $\le 10\%$ | 30 |
| | $11\% - 30\%$ | 20 |
| | $31\% - 50\%$ | 10 |
| | $> 50\%$ | 5 |
| | No credit history (i.e., new to credit) | 15 |
| **Length of Credit History** | **10+** years | 15 |
| | **5 - 9** years | 10 |
| | **2 - 4** years | 5 |
| | **< 2** years | 0 |
| **Employment Stability (Years at Current Employer)** | **5+** years | 15 |
| | **2 - 4** years | 10 |
| | **1 - 2** years | 5 |
| | **< 1** year or unemployed | 0 |

---

## 3. Total Rank and Decision Matrix

The **Total Rank** is the sum of the ranks for all four factors. This total determines the final lending decision.

| Total Rank Range | Decision | Risk Factor Interpretation |
| :--- | :--- | :--- |
| **0 - 30** | **Automatic Reject** | Unacceptable risk. High likelihood of default. |
| **31 - 70** | **Risk Controller Manual Check** | Borderline risk profile. Requires a human risk controller to review specific details and exceptions before a final decision. |
| **71 - 100** | **Automatic Approve** | Low risk. Meets all primary criteria for immediate approval. |


# The solution 

## FBasic programs 

### ScoreCard1.bas

This sub-program defines the part of the score card with the weights (`Rank`) for the combination `Age` and `Payment History`
In a real case it is very easy to constructed:
* by a service reading a configuration table
* by a diagram that visualize the decision table
* by a business consultant or a business analyst in the current format. 

```basic
rem Scorecard:
rem 
rem Age, PaymentHistory, Rank

dtrow SCard1, <22, 0, 10 ' PaymentHistory here is irrelevant  -10

dtrow SCard1, 23:45, 0, 40
dtrow SCard1, 23:45, 1, 25
dtrow SCard1, 23:45, 2, 10
dtrow SCard1, 23:45, >=3, 3

dtrow SCard1, 46:65, 0, 30
dtrow SCard1, 46:65, 1, 15
dtrow SCard1, 46:65, 2, 7
dtrow SCard1, 46:65, >=3, 0

dtrow SCard1, >=66,0 , 3  ' PaymentHistory here is irrelevant  -3
```

### Score.bas

This is the main program than getting the use inputs (`arguments`) and returning the final score 

```basic

rem Scorecard:
rem 
dtdim SCard1, 0, Age, PaymentHistory, Rank

 ' Load the score cards
chain "ScoreCard1.bas"

'input birthday
'input missedPayments
let birthday="31-12-1970"
let missedPayments=1

let age=datediff("YEAR", birthday,date())
LogInfo "Age:"+age

DTFIND SCard1, Rank, score1, age, missedPayments

Print "Score - Part1 : "+score1 



```

### C# Score method 

```csharp


```

---






xxx

