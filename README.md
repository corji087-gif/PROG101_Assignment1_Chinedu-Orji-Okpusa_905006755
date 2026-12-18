# PROG101_Assignment1_CHINEDU ORJI OKPUSA_905006755 DIT1102

**Farmer Crop and Sale Advisor**
A logical design to help smallholder farmers in Sierra Leone decide what to plant and when to sell.

> PROG101: Principles of Programming Logic and Design
> Assignment 1: Designing Logical Solutions for Sierra Leone Community Challenges
> Limkokwing University of Creative Technology, Sierra Leone
> Semester 01, September 2026 to January 2027

---

## Author

| | |
|---|---|
| **Name** | Chinedu orji okpusa |
| **Student ID** | 905006755 |
| **Programme** | PROG_ASSIGNMENT1_FARMING |

---

## The Problem

Many smallholder farmers in Sierra Leone must decide **which crop to plant** and **when to sell** without reliable information. Wrong choices lead to failed crops or sales at the lowest prices of the year.

- **Who is affected:** rice, cassava and groundnut farmers and their families.
- **Why it happens:** little access to season and price information, few extension officers, and no storage.
- **How this design helps:** it turns five simple inputs into clear advice on what to plant and whether to sell now, store, or sell part of the harvest.

---

## How It Works

**Inputs**

| Input | Values |
|---|---|
| Month | 1 to 12 |
| Rainfall | 1 = Low, 2 = Moderate, 3 = High |
| Price | Today's price of the crop |
| Average price | The usual price of the crop |
| Storage | YES or NO |

**Rules**

- **Season:** months 5 to 10 are *Rainy*; all other months are *Dry*.
- **Crop recommendation:**
  - Low rainfall: **Cassava**
  - Otherwise, Dry season: **Vegetables (okra, pepper)**
  - Otherwise, High rainfall: **Lowland rice**
  - Otherwise: **Upland rice or groundnut**
- **Sale advice:** target price = average price x 1.10
  - Price is at or above the target: **SELL NOW**
  - Otherwise, storage is available: **STORE** and check again in two weeks
  - Otherwise: **SELL PART** (sell only what is needed for cash)

**Outputs:** the season, the recommended crop, and the sale advice.

---

## Sample Run

| Input | Output |
|---|---|
| Month 8, rainfall 3, price 9,000, average 7,500, storage NO | Rainy season, **Lowland rice**, target 8,250, **SELL NOW** |
| Month 2, rainfall 1, price 5,000, average 6,000, storage YES | Dry season, **Cassava**, target 6,600, **STORE** |
| Month 15 | Invalid input. Please try again. |

Prices are sample values in Leones (SLE) per 50 kg bag, used only to test the logic.

---

## Design Concepts Demonstrated

- **Computational thinking:** decomposition, pattern recognition, abstraction, algorithm design
- **Decision structures:** IF / ELSE in `recommendCrop` and `adviseSale`
- **Repetition structures:** `REPEAT...UNTIL` in `getValidInputs` and `WHILE` in the main program
- **Modular design:** `getValidInputs`, `determineSeason`, `recommendCrop`, `adviseSale`, `displayAdvice`

---

## Repository Contents

```
PROG101_Assignment1_StudentName_StudentID/
|-- README.md          This file
|-- report.pdf         Full assignment report
|-- algorithm.md       Step-by-step algorithm
|-- pseudocode.txt     Main program and modules
|-- flowcharts/        Main flow, recommendCrop, adviseSale
```

---

## Sustainable Development Goals

- **SDG 2: Zero Hunger.** Supports higher productivity and incomes for small-scale food producers.
- **SDG 1: No Poverty.** Helps farm families earn more from what they already grow.

---

## Open Source and Digital Public Good

This design is open so that anyone can read, check and improve it. It could become a Digital Public Good because it is free to reuse, works in plain language on simple phones, keeps its rules public, and supports food security without charging farmers.

---

## Note

This assignment is a **logical design only** (algorithm, pseudocode and flowcharts). No source code is included, as required by the assignment brief.

---

## Licence

MIT Licence (open source)
