# Algorithm: Farmer Crop and Sale Advisor

PROG101 Assignment 1: Designing Logical Solutions for Sierra Leone Community Challenges

---

## Purpose

To help a smallholder farmer decide **what to plant** and **when to sell** by turning simple inputs into clear advice.

---

## Inputs, Processing and Output

| Stage | Details |
|---|---|
| **Input** | Month (1 to 12), rainfall (1 = Low, 2 = Moderate, 3 = High), today's price, average price, storage (YES or NO) |
| **Processing** | Validate input, find the season, choose a crop, compare the price with the target price |
| **Output** | Season, recommended crop, sale advice |

---

## Main Algorithm (Step by Step)

1. START.
2. Display a welcome message.
3. Ask the farmer for:
   - the month (1 to 12)
   - the rainfall level (1 = Low, 2 = Moderate, 3 = High)
   - today's price of the crop
   - the usual average price
   - whether storage is available (YES or NO)
4. Check the input. If the month is not between 1 and 12, the rainfall is not 1, 2 or 3, or a price is zero or negative, display an error message and go back to Step 3.
5. Determine the season:
   - If the month is 5 to 10, the season is **Rainy**.
   - Otherwise, the season is **Dry**.
6. Recommend a crop:
   - If rainfall is Low, recommend **Cassava**.
   - Otherwise, if the season is Dry, recommend **Vegetables (okra, pepper)**.
   - Otherwise, if rainfall is High, recommend **Lowland rice**.
   - Otherwise, recommend **Upland rice or groundnut**.
7. Calculate the target price: `target = average price x 1.10`.
8. Advise on the sale:
   - If today's price is greater than or equal to the target, advise **SELL NOW**.
   - Otherwise, if storage is available, advise **STORE** and check the price again in two weeks.
   - Otherwise, advise **SELL PART** (sell only what is needed for cash).
9. Display the season, the recommended crop and the sale advice.
10. Ask: "Check another crop? (YES/NO)". If YES, go back to Step 3.
11. Display a goodbye message.
12. STOP.

---

## Module Algorithms

### getValidInputs

1. Ask for the month, rainfall, price, average price and storage.
2. Set `valid` to TRUE.
3. If the month is less than 1 or greater than 12, set `valid` to FALSE.
4. If the rainfall is less than 1 or greater than 3, set `valid` to FALSE.
5. If the price or average price is zero or less, set `valid` to FALSE.
6. If `valid` is FALSE, display "Invalid input. Please try again." and go back to Step 1.
7. Return the inputs.

### determineSeason

1. If the month is 5 or more and 10 or less, return "Rainy".
2. Otherwise, return "Dry".

### recommendCrop

1. If rainfall is 1, return "Cassava".
2. Otherwise, if the season is "Dry", return "Vegetables (okra, pepper)".
3. Otherwise, if rainfall is 3, return "Lowland rice".
4. Otherwise, return "Upland rice or groundnut".

### adviseSale

1. Set `target` to average price x 1.10.
2. If price is greater than or equal to `target`, return "SELL NOW".
3. Otherwise, if storage is "YES", return "STORE and check the price again in two weeks".
4. Otherwise, return "SELL PART: sell only what you need for cash".

### displayAdvice

1. Display "Season: " followed by the season.
2. Display "Recommended crop: " followed by the crop.
3. Display "Sale advice: " followed by the advice.

---

## Control Structures Used

| Structure | Where it is used |
|---|---|
| **Sequence** | The overall order of the main algorithm |
| **Decision (IF / ELSE)** | `recommendCrop`, `adviseSale`, `determineSeason`, validation checks |
| **Repetition (loop)** | Re-asking invalid input in `getValidInputs`; repeating for another crop in the main algorithm |
| **Modules / functions** | `getValidInputs`, `determineSeason`, `recommendCrop`, `adviseSale`, `displayAdvice` |

---

## Worked Example

**Input:** month 8, rainfall 3 (High), price 9,000, average price 7,500, storage NO

1. Input is valid.
2. Month 8 is between 5 and 10, so the season is **Rainy**.
3. Rainfall is not Low, the season is not Dry, and rainfall is High, so the crop is **Lowland rice**.
4. Target = 7,500 x 1.10 = 8,250.
5. Price 9,000 is greater than or equal to 8,250, so the advice is **SELL NOW**.

**Output:**

```
Season: Rainy
Recommended crop: Lowland rice
Sale advice: SELL NOW
```
