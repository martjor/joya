# Implementation Guide: Multiplex Ledger Engine

## 1. System Overview
This repository implements a plain-text accounting engine based on Network Theory. It parses a two-space delimited text file, validates the transactions as balanced hyperedges using Pydantic, and loads the data into a strictly typed Polars DataFrame. 

**Core Philosophy:**
* **Be Practical:** No "out of the blue" syntax. Plain text must be highly legible.
* **ELT Paradigm:** The engine extracts facts and loads them into Polars. Valuations and aggregations are delegated to the user at query time.
* **No Magic:** The system must not infer missing layers. Ambiguity must result in a strict validation error.

## 2. Core Dependencies
* `python >= 3.10`
* `pydantic` (for mathematical/topological validation)
* `polars` (for the graph storage and reporting engine)

---

## 3. Data Structures (Pydantic Models)

The agent must create two Pydantic models: `Posting` and `Transaction`.

### `Posting` Model
The atomic unit of our network.
* `account` (str): The node identity (e.g., "Assets:Checking").
* `amount` (Optional[float]): The native weight of the edge.
* `currency` (Optional[str]): The native layer.
* `cost_amount` (Optional[float]): The projected weight (extracted via `@` or `@@`).
* `cost_currency` (Optional[str]): The projected layer.
* `meta` (Optional[str]): Any inline comments or metadata.

### `Transaction` Model (The Validator)
A hyperedge containing a list of `Posting` objects. The agent must implement an `@model_validator(mode='after')` that enforces the following topological rules:

1.  **The Single-Plug Rule:** Only *one* posting in the transaction can have a missing `amount`.
2.  **Cost-Basis Routing:** To balance the transaction, the validator must group postings by their "Effective Layer." 
    * If a posting has a `cost_currency`, its effective layer is the `cost_currency`.
    * Otherwise, its effective layer is its native `currency`.
3.  **The Unity Assumption:** If the transaction only has one active layer, the plugged posting inherits that layer automatically.
4.  **Parallel Layer Identity:** If multiple layers are active and there are no projections (`@/@@`), the user *must* provide the `currency` string on the plugged line. If missing, raise a `ValueError`.
5.  **Zero-Sum Enforcement:** After the plug is calculated, every active layer in the transaction must sum exactly to `0.00`.

---

## 4. The Text Parser

The agent must write a parser to convert the plain text into raw Python dictionaries before passing them to Pydantic. 

**Parsing Rules:**
* **Header Line:** `YYYY-MM-DD Payee`. (e.g., `2026-03-15 Shell Station`).
* **Posting Lines:** Indented. Separated by at least **two spaces**.
    * *Format:* `Account  [Amount] [Currency] [@/@@ CostAmount CostCurrency]`
* **Projection Logic (`@` vs `@@`):**
    * `@` means "per unit". (`cost_amount = amount * specified_cost`).
    * `@@` means "total". (`cost_amount = specified_cost`).

---

## 5. The Polars Integration (`Ledger` Class)

The agent must implement the primary `Ledger` class that orchestrates the pipeline.

**Initialization (`__init__`)**:
* Accepts a `journal_path`.
* Reads the text, parses it, passes it through the `Transaction` Pydantic model.
* Calls `.model_dump()` on the validated data and loads it into a `polars.DataFrame`.

**Methods**:
1.  `reg(self) -> pl.DataFrame`:
    * Returns the exploded register. 
    * Implementation: `self.df.explode("postings").unnest("postings")`.
2.  `bal(self, account_filter: str = "") -> pl.DataFrame`:
    * Returns a balance report.
    * Implementation: Calls `self.reg()`, filters by the account string, groups by `account` and `currency`, and sums the `amount` column into a `balance` column.

---

## 6. Mandatory Test Cases

The agent must write `pytest` cases ensuring the validator handles these exact scenarios correctly:

* **Test 1: Standard Intra-Layer (Unity Assumption)**
    * Food is 4.50 USD. Checking is blank. 
    * *Expect:* Checking is plugged with -4.50 USD.
* **Test 2: Inter-Layer Fixed Projection (Cost-Basis Routing)**
    * GasTank is 15.00 GAL `@@` 60.00 USD. Checking is blank.
    * *Expect:* Checking is plugged with -60.00 USD.
* **Test 3: Parallel Layers (Strict Identity)**
    * Parents owe 100.00 USD. Parents owe 500.00 MXN. Checking reduces by -100.00 USD. Checking reduces by blank `MXN`.
    * *Expect:* The final line is plugged with -500.00 MXN.
* **Test 4: Ambiguity Failure**
    * Same as Test 3, but the final line has *no* currency specified.
    * *Expect:* `ValueError` (Ambiguous layer).
