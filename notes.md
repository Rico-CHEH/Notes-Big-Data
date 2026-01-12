## Chapter 1
3 V's of Big Data: _Volume, Variety, Velocity_

### Volume
```mermaid
flowchart LR
    A([kilo]) -->|10³| B([Mega])
    B -->|10³| C([Mega])
    C -->|10³| D([Giga])
    D -->|10³| E([Tera])
    E -->|10³| F([Peta])
    F -->|10³| G([Exa])
    G -->|10³| H([Zetta])
    H -->|10³| J([Yotta])
    J -->|10³| K([Ronna])
    K -->|10³| I([Quetta])
                
    I -->|10⁻³| K
    K -->|10⁻³| J
    J -->|10⁻³| H
    H -->|10⁻³| G
    G -->|10⁻³| F
    F -->|10⁻³| E
    E -->|10⁻³| D
    D -->|10⁻³| C
    C -->|10⁻³| B
    B -->|10⁻³| A
```
In CS we use that $10³≃ 2¹⁰$

### Variety
Data Shapes:
- Tables    -> (SQL)
    - More intuitive 
- Trees     -> (JSON, XML, Parquet)
    - Denormalized data
- Cubes
    - Multi-dimensional tables, used for business analytics
- Graphs    -> (neo4j, Orcal PGX)
    - Efficient traversal of data
- Vectors   -> 
    - Unstructured (Tokenized) data for Gen AI

### Velocity
3 Factors:
 - Capacity: How much data can be stored per unit of volume? 
 - Throughput: How many bytes can be read per unit of time?
 - Latency: How much time to wait before getting response?

Rate of increase:
Capacity >> Throughput > Latency

## Chapter 2
### Data Independence
Logical view on the data is separated from physical storage
Relation datatabase management system (RDBMS) is a 4-layer stack
 - Logical query language for the user
 - Logical model for the data
 - Physical compute layer that processes the 
 query on an instance of the model
 - Physical storage layer where data is stored

### Integrity
#### Relational Integrity
No holes in the row
```csv
name, year
Rin, 2024
, 34
```

#### Domain Integrity
Also called a schema. Essentially adding types to columns.
Allows for empty fields.
```csv
name (string), year (int)
Rin, 2024
Nezha, twenty-one
```

#### Atomic Integrity
Values are atomic, flat.
```csv
name, years
Rin, [ 23, 34, 12 ]
```

### Relational Algebra
 - Set queries          -> (union, intersection, ...)
 - Filter queries
    - Filter rows (selection), filter columns (projection)
 - Renaming queries     -> (Renames columns)
 - Shuffling queries    -> (Grouping, sorting, ...)
 - Joining queries      -> (Cartesian product, join)
    - Natural join
    - theta join
    - outer join
    - left-outer join
    - right-outer join
    - semi join

### Normal forms
Anomalies with poorly designed databases:
 - Deletion anomalies   -> Deleting causes inconsistency
 - Insertion anomalies  -> Inserting causes inconsistency
 - Update anomalies     -> Updating a record causes inconsistency

**(n+1)_th normal form = More restrictive n_th normal form**

1_st Normal Form: Atomic integrity
2_nd Normal Form: No partial dependencies
3_nd Normal Form: No multi-columnar partial dependencies
3.5_th Normal Form: Every functional dependency is a superkey

### SQL
_SQL is declarative_. The user does not care about the underlying implementation.
_SQL is set-based_. Manipulates sets, not single values at a time.
_SQL is functional_. Can have nested queries.

```sql
SELECT c.century AS cent,           -- Projection
COUNT(c.name) AS num_captains,
SUM(s.id) AS ships
FROM captains c, ships s            -- Implicit cartesian product
WHERE c.id = s.captain              -- Selection
GROUP BY century                    -- Group by
HAVING COUNT(c.name) >= 3           -- Selection after group by
ORDER BY century DESC               -- Shuffling
LIMIT 3 OFFSET 2;                   -- Selection after shuffling
```

### Transactions
ACID
 - Atomicity:   Update is applied fully or not applied
 - Consistency: Before and after transactions, data is consistent
 - Isolation:   System _feels like_ the user is the only one using it
 - Durability:  Any data written is durably stored and will not be lost
