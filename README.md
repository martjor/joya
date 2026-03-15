# The Multiplex Ledger Manifesto

Modern command-line accounting tools have lost the plot. By attempting to be financial advisors, price oracles, and automated tax calculators all at once, they introduce "out of the blue" syntax, invisible state, and implicit layer bleed that corrupts the fundamental mathematical truth of a transaction.

We are building something different. We are returning to the pure physics of double-entry bookkeeping: **a temporal, directed hypergraph.** This system does not guess; it records. It leaves the data mathematically intact so that modern engineering—Network Science, AI, and high-performance DataFrame engines like Polars—can operate on it natively.

## Core Principles

**1. A Ledger is a Fact, Not a Valuation (ELT, Not ETL)**
A ledger must be an immutable record of historical events. Traditional tools perform ETL (Extract, Transform, Load)—they transform your multi-currency reality into a single fiat net-worth before loading the report, destroying the raw facts. We use the ELT paradigm. We extract the text, load the pure facts into Polars, and leave market valuations as an optional, query-time transformation. 

**2. Currencies are Graph Layers, Not Conversions**
We reject the classical assumption of a *numéraire* (a universal base currency). Fiat currencies (USD, MXN) and commodities (GAL) are first-class citizens. They act as distinct, parallel layers in a multiplex graph. A node exists entirely within its own layer; unless an explicit exchange is recorded, layers remain logically isolated.

**3. No Implicit State or "Magic" Prices**
Standard tools rely on hidden historical price databases that bleed into unrelated transactions. We reject this. The conversion rate between two layers is a **localized property of the edge**. If a projection is not explicitly recorded at the moment of the transaction using our projection operators (`@` or `@@`), the software will not invent one. 

**4. The Topology Must Be Explicit**
While we embrace the practicality of "single-plug" auto-balancing for data entry, we refuse to let the computer guess the graph's topology. If a transaction spans multiple layers, the user must explicitly declare the identity of the balancing node. Ambiguity halts the system. We prioritize mathematical integrity over data-entry convenience.

**5. Mechanism, Not Policy (The Unix Philosophy)**
A tool should provide a sharp, reliable mechanism, but it should not dictate policy. Our system provides the framework to store and query a multiplex graph. It delegates the responsibility of aggregation to the user. If you want to run a Polars query that calculates your net worth by adding your Checking USD directly to your Gallons of Gas, the system assumes you know what you are doing and will let you do it. 

**6. Practical Syntax, Zero Clutter**
Plain text is the ultimate user interface, but it should not require memorizing arcane brackets, braces, and flags. We rely on the "Two-Space Rule" and fixed projection operators. The text remains highly legible to the human eye while parsing instantly into a strictly typed Polars `List[Struct]`.

---

## The Architectural Divide

| Feature | Traditional CLI Tools | Our Network Architecture |
| :--- | :--- | :--- |
| **Data Structure** | Flattened chronological logs. | Temporal hyperedges containing adjacency lists. |
| **Multi-Currency** | Guesses historical prices via hidden databases. | Stores fixed projections (`@@`) directly on the edge. |
| **Balancing** | Silently infers accounts or creates "ghost" layer balances. | Throws a strict validation error if the layer topology is undefined. |
| **Valuation** | Hardcoded into the core engine via complex syntax. | Delegated to the user via explicit Polars DataFrame joins. |
| **Reporting Paradigm** | Proprietary CLI query language. | Native Python (Polars, NetworkX, AI tooling). |
