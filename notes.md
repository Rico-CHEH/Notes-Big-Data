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


## Chapter 3
_CAP_ theorem: (Consistency, Availability, Partition tolerant)

### Databases vs. Data Lakes
Databases:
 - More work for the user
 - User has to import all the data before querying it
 (ETL, Extract-Transform-Load)

Data Lake:
 - Stored in some file system and queried in place
 - Slower
 - Does not require ETLing
 - Best if full scan is needed

### Local File Systems
File = <metadata, content>
 - Files are split into blocks of ~4kB (file is read block by block)
 - Optimizes between throughput and latency
 - Metadata contains filename, access rights, owner, owner group...
 - File hierarchy
 - Local File system has problems if made concurrent
 (problems if 2 ppl edit same file at the same time)
 - FS cannot handle Billions of file

### Object Storage
A response to FS
 - No hierarchy (no directories)
 - Metadata is flexible, differs from file to file
 - Simple/trivial data model -- list of files (objects) with id,
 (blocks are not exposed to user)
 - Shitton of cheap machines

### Scaling up vs. Scaling out
Scaling up = Buy bigger better machine
 - cost (money) grows exponentially, if not more

Scaling out = Buy more cheap machine 
 - 1 cluster in a data center has 10.000+ servers
 - Worth if data does not fit in one machine OR if bottleneck is
 disk I/O

Rule of scaling:
 - Optimizing -> Scaling out -> Scaling up

### Data Center
 - Almost impossible to communicate with 100.000+ servers
 - Server is also called a node
 - has between (1, 64) cores
 - has memory between (16GB, 6TB)
 - has local storage between (1, 20) TB
 - bandwidth between (1, 100) Gb/s. Highest within the same cluster.
 Slower across clusters or data centers.
 - Nodes are piled in a rack (big rectangular box)
 - cluster = room with racks
 - module in a rack = (server | pure storage | network switch)
 - module height between (1, 4) rack units
 - Data centers (AWS, Microsoft Azure, Google Cloud)

### Object Stores
#### Amazon S3
Amazon storage is called Simple Storage Service (S3)
Description:
 - objects are in buckets
 - objects within a bucket have object id
 - buckets have bucket id
 - objects <= 5TB
 - cannot upload file with more than 5GB at once, needs
 to be uploaded in blocks
 - users have by default 100 buckets

#### Azure Blob Storage
Similar to S3, although:
 - architecture is publicly documented
 - objecs have 3 ids, (account, container, blob)
 - difference between BLOCK blobs, APPEND blobs and PAGE blobs
 - append blob <= 195GB
 - block blob <= 190.7GB

Physical level:
 - storage stamp = 10 to 20 racks
 - rack = 18 nodes
 - storate stamp has ~30PB of data, however avoids being full

### Service Level Agreements
Promises durability     (i.e. not losing your files)
Promises availability   (i.e. system not shutting down)
Promises Throughput, usually not latency

### CAP Theorem
A system cannot satisfy all C, A and P
 - C: Output does not depend on which server you query
 - A: System is available at all times
 - P: System functions even if the network is sometimes partitioned

If there is a partition, 2 options:
 1. System is halted, until network partition is resolved and
 propagation. (CP)
 2. System keeps working, but may give different responses. (AP)
 Update is propagated asynchronously, making it eventually consistent.

 CA is possible, but useless

### HTTP
Resource = document/person/...
is accessed through a URI
URI = `http://www.example.com/api/collection/foobar?id=foobar#head`
 - `http`                   -> scheme/protocol
 - `//www.example.com`      -> authority
 - `/api/collection/foobar` -> path
 - `?id=foobar`             -> query
 - `#head`                  -> fragment

Methods:
 - GET 
    -> no body
    -> get a representation
    -> should have no side effects
 - PUT
    -> creates or updates a resource
    -> Two identical puts result in the same output
 - DELETE
    -> no body
    -> deletes a resource
 - POST
    -> does whatever you want

### More on Object Stores
They simulate a file hierarchy through '/' characters, allows
for virtual paths
Can be used for static website holding
High latency ~100ms (classic DB has ~9ms)

### Key-Value Stores
Gigantic `dict`
Middle point between Object Stores and classic DB:
 - Similar latency as classic DB
 - Smaller objects (~400kB for Dynamo) 
 - No metadata along objects
 - AP with eventual consistency
 - Simpler API (`get(k)`;`put(k,v)`;`delete(k)`)
 - Scales out

#### Dynamo
Example of Key-Value Store from Amazon:
 - Uses _Chord Protocol_ (i.e. Distributed hash table)
    - Highly scalable
    - Robust against failure
    - No range queries
    - Made out of nodes
    - keys are hashed AND id = h(k)
    - Uses Ring theory 
 - Has _incremental stability_ (i.e. nodes can join and leave at any time)
 - Has _symmetry_              (i.e. all nodes are equal)
 - Is _decentralized_          (i.e. no central node)
 - Is _heterogeneity_          (i.e. nodes may have different specs.)
 - Dynamo has 128 bit keys

2 Main Paradigms for connection:
 1. Peer-to-peer  <-- what Dynamo uses
 2. Centralized

#### Nodes Under the Hood
Ring details:
 - Machines have random position on ring
 - Machines are responsible of their right (inclusive)
 - Uses gossip protocol so that the machines know about each other 
 and about each of the machines' responsibility
 - If new node joins, old responsible machine transfers relevant
 content to new one
 - If node exits:
    -> Ideally, informs network and transfers content to node on the
    left
 - Crashes are "patched" with data replication, (data is stored in
 the N nodes on the left of it)

#### Communication
Communication details (General case):
 - Nodes have a _finger table_, they know about the 1,2,4,8... nodes
 on the left
 - Can use binary search to find appropriate node

Communication details (Dynamo case):
 - Uses _preference lists_, for each key compute a list of nodes that
 have access to it (decreasing priority)
 - R + W > N
    -> R minimum number of nodes on which to run the query to contrast
    answers
    -> W minimum number of confirmed writes before put or delete is
    confirmed
 - Timeline of execution
    1. Request is given to random node through load balancing
    2. Computes preference list from the key and redirects to the 1st
    one (or next one in case of failure)
    3. That node contacts the other N-1 nodes
    4. Waits for either R or W responses
    5. Answer back

#### Virtualization
Instead of nodes, use virtual nodes (or tokens) which is fixed.
Each machine gets a proportional amount of virtual nodes to their
compute power.
Exiting and joining just means redistributing virtual nodes.

#### Vector clocks
A vector clock:
 - Is a "timeline" per entry
 - Is a DAG instead of a line, is a `list[(node, node_counter)]`
 - It is partially ordered

## Chapter 4
### Distributed File System
Distributed file system vs. Object store
 - Distributed file system has a large amount of HUGE files
 - Object store has a HUGE amount of large files

 - Distributed file system has file hierarchy
 - Object store does not have file hierarchy

 - Distributed file system has native block-storage
 - Object store does not have native block-storage

 - Distributed file system does not have key-value model
 - Object store has key-value model

note: huge >> large

Requirements:
 - Bottleneck must be throughput
 - Resilient to failure:
    a) Self-monitoring
    b) Detects failures
    c) Automatically recovers
    d) fault tolerant
 - Access file:
    a) Scans entire file
    b) Appends data to file

Supports natively parallelism and batch processing

### Blocks
file = `list[block]`
block <= 128MB, not optimized for random access

block is stored and replicated (3 by default)
Replicas are all equals (In HDFS)
 - 1 in receiving machine
 - 1 in machine in the same rack
 - 1 in machine in different rack

blocks are sent in packets (64kB in size) in a streaming fashion
Received all packets != block was written

### Architecture
Runs on a cluster of machines
Is centralized (NameNode & DataNodes)

#### NameNode
Responsible for the activity of the HDFS system
Does not store data.
Stores:
 - file namespace
 - (file -> blockId_list) map
 - (blockId -> node_list) map

Updates information whenever a client does connects to the system

Execution timeline:
 1. Client connects to NameNode
 2. Request operation (directory operation or file operation)
 3. Also checks if user is allowed to perform operation through Kerberos
 4. If read or write file, NameNode sends blockId_list or node_list 
 (sorted by distance to client), and Block Access Token
 5. Client connects to DataNode and proves validity with Block Access
 Token
 If write (NameNode locks the file):
    6. DataNode creates the pipeline with other DataNodes to replicate
    blocks
    7. DataNode makes the packets flow
    8. DataNode sends received acknowledgments back to client (does not
    guarantee that its been stored)
    9. Client reconnects to NameNode for location of next block
    10. When the loop ends, client reconnects to NameNode to release lock
    11. Checks (synchronously) for minimal replication (1 by default)
    12. Sends acknowledgment to client
    13. Checks further replication asynchronously 
 If read:
    6. Output is streamed, practical because it can be WAY larger than
    working memory

#### DataNode
Store blocks
Always initiates connection
Send heartbeats to NameNode     (by default every ~3s)
Send full-reports to NameNode   (by default every ~6hr)

Sends `BlockReceived` messages to NameNode to confirm the operation,
and update the corresponding maps

Alerts NameNode if block is corrupted (asynchronously), so that it
can be replicated

If new DataNode receives order to replicate a block, then it was an
answer to a heartbeat

### Fault tolerance 
snapshot = backed up metadata
         = namespace + (file -> blockId_list) map

Each update is recorded in edit log

snapshot + edit log --> stored outside of HDFS and StandyNode (optional)
edit log gets periodically dumped into snapshot

System can also have multiple NameNodes, each taking care of 
non-overlapping directories

### Command Line
path is a URI
```bash
# hdfs dfs <command>
# OR
# hadoop fs <command>
# 2nd is more versatile, it can connect to other file systems

# Equivalent to ls
hadoop fs -ls

# Equivalent to cat foo.txt
hadoop fs -cat foo.txt

# Equivalent to rm foo.txt
hadoop fs -rm foo.txt

# Equivalent to mkdir bar
hadoop fs -mkdir bar

# Upload from local
hadoop fs -copyFromLocal source1 source2 dest

# Download to local
hadoop fs -copyToLocal source local_dest
```

## Chapter 5
Something is well-formed if it has appropriate colours
### CSV
```csv
smth1, smth2
"comma,", no comma
```

### JSON
JavaScript Object Notation
6 types `strings, numbers, bool, null, object, array`

Annoying notes:
 - scientific notation, allows both e and E
 - leading 0 not allowed
 - skipping 0 not allowed (example .34)
 - some JSON parsers accept unquoted keys
 - some JSON parsers do not accept duplicate keys

```json
{
    "product": "Phone",
    "price": 800,
    "orders": [
        {"customer": "Peter", "quantity": 1}
    ],
    "other_num": -1.4e3,
    "some_bool": true,
    "nothing": null,
}
```

### XML
eXtensible Markup Language

Annoying notes:
 - Can have multiple times the same key
 - Top level, must only have one element
 - not allowed for general user to have element name starting with xml
 - can use alphanumerical and '.', '-', ':', '_' for element names 
 - Cannot have unquoted values in attribute
 - Cannot have attribute in closing tag
 - Cannot nest in attribute values
 - XML document may have an option text declaration
 - Doctype is optional and must have the same name as top-level element

```xml
<?xml version="1.0"?>   <!-- the optional txt declaration-->
<!DOCTYPE country>
<!-- lives inside the http://www.example.com/country namespace -->
<country code="CH" xmlns="http://www.example.com/country">
    <empty/>
    <name>Switzerland</name>
    <population>800</population>
    <currency code="CHF">Swiss Franc</currency>
    <cities> 
        <city>Zurich</city>
        <city>Geneva</city>
        <city>Bern</city>   <!-- comment -->
    </cities>
    <description>
        We produce <b>very</b> good chocolate.
    </description>
    <multi_atribute one="1" two="2"/>
    <single_quote val='34'/>
</country>
```

#### Escape Sequences in XML
 - '<'      -> &lt;         -> Must be escaped
 - '>'      -> &gt;         ->
 - '"'      -> &quot;       -> Must be escaped when inside ""
 - '''      -> &apos;       -> Must be escaped when inside ''
 - '&'      -> &amp;        -> Must be escaped

#### Namespaces
Adding an alias (QName) to a namespace
```xml
<foo:math xmlns:foo="http://www.w3.org/1998/Math/MathML">
    <foo:apply>
    <foo:apply/>
<foo:math/>
```

## Chapter 6
Wide column stores = nice sweet spot Object Storage and RDBMS
 - Runs on top of HDFS 
 - Integrated with parallel data processing systems
 - Handles well small values
 - No data model of values, just bytes
 - No query language, API instead
 - Very sparse tables

### HBase
Design principles:
 1. Precompute the join, as they are very expesive
 2. Store together what gets accessed together

 HBase is key-value store "on steroids":
 - key = (row, col, version), and col = (family, qualifier)
 - keys are sortable
 - values <= 10MB
 - Each row has a rowId = `array[bytes]`
 - Columns are split into families, and have a qualifier (a name also
 bytes), but no type, only bytes

Has a simple `get`, `put`, `scan` and `delete`. But also supports range
queries (unlike Dynamo) for row ids and timestamps.

Different rows can be edited concurrently, but not different cells within
the same row.

There is a big lookup table that lists regions with the corresponding
RegionServer.

To improve latency, HBase might cache frequently accessed KeyValues.

To avoid looking at multiple HFiles looking for a KeyValue, we use a
Bloom Filter. Abusing properties of hashing which allows to skip over
a large amount of HFiles.

#### Get
Get retrieves a row
One can further specify a specific version, or range over them

#### Put
Put puts a new value in a cell on input (table, rowId, family, qualifier)
One can further specify the version, default is current time

#### Scan
Scan can query a whole or part of the table.
One can further restrict it to column families and even columns
                restrict it to an interval of rows
                restrict it to a specific version or range

Provide high throughput in parallel

#### Delete
Delete can remove a value on input (table, rowId, family, qualifier)
One can further specify the version or range

### Partitioning
Rows are split into consecutive regions. Each region is identified by
a minimum (included) and a maximum row key (excluded).
`[minId, maxId)`

A store is the intersection between a family and a region

### Architecture
HBase has the same architecture as HDFS (HMaster, RegionServer)

HMaster and RegionServer are in practice processes running on nodes,
instead of the nodes themselves.
It is common for the HMaster to run on the same node as the NameNode,
and the RegionServer to run on the same node as the Datanode.

#### HMaster
Assigns region responsibility to RegionServers.
All Stores within the same region are handled by the same RegionServer.
No need to replicate responsability, fault tolerance is already handled
by HDFS

If a RegionServer has too many regions (due to splitting) or fails,
the HMaster will reassign them to other RegionServers.

To create, delete or update tables. Clients communicate with the HMaster.

#### RegionServer
If a region starts having too many values, the responsible RegionServer
will split the region.

Since, in the usual case, RegionServer and DataNode cohabit, the
RegionServer can abuse that and directly access the HFile without
communicating with the DataNode.
And with the compaction the RegionServer writes to itself first.

### Physical Storage
All the cells get stored into HDFS, which are called HFiles (same as
the underlying blocks)
HFile = Flat list of KeyValue sorted by (row, family, qualifier, 
version decreasing)
All versions of given cell are together

KeyValue = (key_length, value_lenght, key, value)
length is always in 32 bits
key = (row_id_len, family_len, row_id, family, qualifier,
timestamp, key_type)
timestamp = 64 bits
key_type indicates if the content of the cell was deleted

HFile is split into HBlocks (size 64kB)

### Logging
KeyValues are first stored in memory, once that is full we flush
them into an HFile.
Use of a datastructure that keeps the things sorted so that the flush
is done linearly

We also keep an HLog, in case of crashing to recreate the tree data
structure and repopulate the memory.

Once we have too many HFiles, we merge them, in linear time, since both
are sorted.

We have minor and major compaction:
 - Minor compaction might involve few files (between 3 and 10)
 with the same size. They do not drop KeyValues
 - Major compaction are triggered every ~7day and they drop non-current
 KeyValues (if the versioning system only keeps most recent)


## Chapter 7
### JSON
Json is a tree
labels are: attribute names
leaves are atomic values are: number, booleans, nulls, strings
Intermeardiary nodes (leaves if empty) are: objects and arrays

model = _information set_
nodes = _information items_

_Serialization_ -> "Go from AST to JSON"

### XML
XML is a tree
information items are: elements, attributes, text...

example:
```xml
<a>
    <d e="f"/>
    <c> This is <b>text</b>.</c>
<a/>
```

Gives the following tree:
```
a
├── d ── (e, f)
└── c
    ├── "This is "
    ├── b
    ├   └── "text"
    ├
    └── "."
```

Note that string is not a children officially, but each character is
a different child/information item.

#### XML Information items
Information items:
 · Important ones:
     - Document 
        -> Root of an XML tree, corresponds to Doctype if
           present (empty otherwise). Has 2 properties (children,
           version)
     - Element 
        -> properties are: (local name, children, attributes, parent)
     - Attribute 
        -> properties are: (local name, value, owner element)
     - Character 
        -> properties are: (character code, parent)

 · Secondary:
     - Comment 
     - Processing 
     - Namespace 
     - Unexpanded entity reference 
     - DTD 
     - Unparsed entity 
     - Notation 

### Validation
JSON/XML is valid = document/tree respect the schema
Validation happens after reading the data
Steps are:
 1. Check Well-formedness
 2. Check validity against given schema

### Validating JSON
JSound
```json
{
    "name": "string",
    "first": "string",
    "!age": "integer",    // mandatory field
    "arr": [ "integer" ]
}
```

JSon Schema
```json
{
    "type": "object",
    "required": ["name"],
    "properties": {
        "name" : { "type" : "string" },
        "first" : { "type" : "string" },
        "age" : { "type" : "string" },
        "arr" : {
            "type" : "array",
            "items" : "integer",
        },
    },
    "additionalProperties" : false
}
```

Note:
 - By def, neither enforce key presence unless explicitly specified
 - Jsound does not allow extra keys
 - Json schema allows for extra keys
    - Can be turned off with "additionalProperties"
 - Jsound allows for nulls with the '?'
 - Jsound allows for primary keys with the '@'
 - Jsound allows for default value with the '='
 - Jsound allows for accepting anything with "item"
 - Json schema allows for accepting anything with {} or true
 - Json schema allows for forbid a field with false
 - Json schema allows for union types with `[obj1, obj2]`
 - Jsound allows for union types with `type1|type2`
 - Json schema allows for intersection type
 - Json schema allows for xor type
 - Json schema allows for not type

Validation allows for a more efficient storage format than just JSON
syntax. And allows to leverage more accurate types for situation, for
more efficiency in code.

### XML Validation
```xml
<?xml version="1.0" encoding="UTF-8"?>
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">
    <xs:element name="foo" type="xs:string"/>

    <!-- Defining a type -->
    <xs:simpleType name="airportCode">
        <xs:restriction base="xs:string">
            <xs:length value="3"/>
        <xs:restriction/>
    <xs:simpleType/>

    <xs:element name="bar" type="airportCode"/>
<xs:schema/>
```

#### Complex types
Used for:
 - Complex content  -> nested elements, but no text nodes as 
 direct children
 - Simple content   -> no nested elements, just text but with attributes
 - Empty content    -> Neither nested elements nor text, but attributes
 are allowed
 - Mixed content    -> Nested elements and can be intermixed with text

```xml
<?xml version="1.0" encoding="UTF-8"?> 
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">
  <xs:complexType name="complex"> 
    <xs:sequence> 
        <xs:element name="twotofour" 
            type="xs:string" 
            minOccurs="2" 
            maxOccurs="4"/> 
        <xs:element name="zeroorone" 
            type="xs:boolean" 
            minOccurs="0"
            maxOccurs="1"/>
    </xs:sequence> 
  </xs:complexType>
  <xs:element name="foo" type="complex"/>
</xs:schema>


<?xml version="1.0" encoding="UTF-8"?>
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">

  <!-- Simple content Complex type -->
  <xs:complexType name="dateCountry">
    <xs:simpleContent>
      <xs:extension base="xs:date">
        <xs:attribute name="country" type="xs:string"/>
      </xs:extension>
    </xs:simpleContent>
  </xs:complexType>
  <xs:element name="foo" type="dateCountry"/>
</xs:schema>


<?xml version="1.0" encoding="UTF-8"?>
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">

  <!-- Empty complext type -->
  <xs:complexType name="complex">
    <xs:sequence/>
  </xs:complexType>
  <xs:element name="foo" type="complex"/>
</xs:schema>


<?xml version="1.0" encoding="UTF-8"?>
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">
  
  <!-- MixedContent complex type -->
  <xs:complexType name="mixedContent" mixed="true">
    <xs:sequence>
      <xs:element name="b" type="xs:string" 
                minOccurs="0"
                maxOccurs="unbounded"/>

    </xs:sequence>
  </xs:complexType>
  <xs:element name="foo" type="mixedContent"/>
</xs:schema>


<?xml version="1.0" encoding="UTF-8"?>
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">

  <!-- Complex type with attribute -->
  <xs:complexType name="withAttribute">
    <xs:sequence/>
    <xs:attribute name="country" type="xs:string" 
            default="Switzerland"/>
  </xs:complexType>
  <xs:element name="foo" type="withAttribute"/>
</xs:schema>


<?xml version="1.0" encoding="UTF-8"?>
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">

  <!-- Anonymous types -->
  <xs:element name="c">
    <xs:complexType>
      <xs:sequence/>
    </xs:complexType>
  </xs:element>
</xs:schema>
```

### Dataframes
Datafames are semi-structured datasets that are valid against
some schema.
The schema has restrictions:
 - Disallows additional fields
 - No any values
 - objects and arrays can't be too permissive
 - allow for null types
 - And missing attributes

Dataframes are "somewhat" homogeneous, since it allows for missing
attributes

Dataframe can be stored in efficient formats that are usually in binary:
 - Parquet
 - Avro
 - Root
 - Google's Protocol Buffers
 - ...

This provides space and performance efficiencies

3 dimensions of data format
 - dataframe compatible vs not
 - nested vs flat
 - textual vs binary

## Chapter 8
MapReduce has 3 phases: Map, Shuffle and Reduce
Performing MapReduce should end/involve a lot of small files 
instead of a big file, to prevent BIG network errors
End result could be stored in shards in Object Storage or HDFS with 
files larger than block size

### Querying
Data flowing in parallel      = MAP
Data flowing like spaghetti   = shuffle
Reduce is a map-like phase

### MapReduce Model
input/intermediate/output data = key-value pairs
 - keys might not be unique
 - keys might not be sorted

Keys and types are known at compile-time, no requirement to be the 
same type across types of data

Task is processing a partition, sequentially within task
Slot corresponds to a CPU core and some Memory, processes tasks seq.
Parallelims occurs accross slots

If map task fail, task can be reassigned. Otherwise, when task is
finished another one is assigned to the slot

MapReduce API gives the option to partially read a block, for the 
last block that isnt exactly 128MB.

#### Steps
 1. Split data
 2. Each key-value goes through map function (in batches, on each split)
 3. Sort by key
 4. Resplit by key (some splits might have more than 1 key)
 5. Call reduce on every new split, may output 0+ pairs

### Architecture
On a cluster, same centralized architecture as HDFS and HBase
 - JobTracker & TaskTracker

JobTracker usually runs in the same node as NameNode
TaskTracker usually runs in the same node as DataNode

If using HDFS, there usually is a replica of current block in
the same machine
When memory is full, intermediate pairs are sorted by key and
flushed to disk as a Sequence File
As more Files get Flushed, they get merged and compacted

After the map phase, the TaskTrackers run an HTTP server listening
for connections, to ship the intermediate data with the appropriate
data.

After reduce phase, each partition gets output to a shard

### Mapping File to Pairs
For DBMS can be interpreted with key-value pair
 - where key = primary key

Txt -> key-value pair
 - Cut by line (or more efficiently by reading N lines at a time)
 - (key, value) = (start position, line)

 - Cut by char (e.g. ' '), 
 - (key, value) = (first word, second word)

**NOTE:** MapReduce is not aware of syntax, this means responsibility of
parsing the text (in case of JSON) is passed to user

### Optimizing
Within the map phase, we can combine, to reduce space and precompute
some of the work in the reduce phase
Combine function is provided by user as well, sorto of "compress"
function.
Might be called at every flush to Sequence File, but no guarantee.

Most cases:
 - combine = reduce
 - since usually type(intermediate) = type(output)
 - and usually reduce is associative and commutative

### Implementation
Java has it as Mapper and Reducer

## Chapter 9
### Limitations of MapReduce
JobTracker has a lot of responsibility:
 - Resource management
 - Scheduling
 - Monitoring
 - Job lifecylce
 - Fault tolerance

Issues:
 - Doesn't scale well, breaks after 4K nodes and 40K tasks
 - Bottleneck at the JobTracker level
 - Hard to design system that is great everywhere
 - Resources are taken at compile-time, so many parts of the cluster are idle
 - In theory Map != Reduce, although in practice Map ≃ Reduce

### YARN
Yet Another Resource Negotiator:
 - Gives generic support for allocating resources
 - Made for optimizing resource and cost

Centralized architecture (ResourceManager & NodeManager)

NodeManagers provide slots known as containers
 - Send heartbetas to ResourceManager

ResourceManager:
 - Assigns one of the containers to be the _ApplicationMaster_, which
 allows the JobTracker to not take care of it
 - ApplicationMaster communicates with the ResourceManager to reserve
 and use more containers

Can have multiple ApplicationMasters running concurrenty. Allows for
multiple applications to run at the same time in the same cluster
(i.e. multi-tenancy).

### Resource Management
ApplicationMaster can request and release containers, if request is 
granted by the ResourceManager (even partly granted) it receives a token
and communicates with the corresponding NodeManager by sending the token
to authorize the action. And the ApplicationMaster then sends over the
code that needs to be run.

slot != container
containers have several cores (but they use the same memory) and 
can run multiple tasks concurrently i.e. a container might have 
multiple slots.

10 containers with 4 cores > 40 containers with 1 core

When the map phase is near to end:
 - ApplicationMaster starts allocating containers for the Reduce phase
 and shuffling
 - Once Reduce phase ends, the containers are freed

MapReduce 2 support 10K nodes and 100K tasks, over 2x improvement

Note:
 - If container crash, might need to reallocate a container
 - If data loss during Reduce phase, might have to restart the
 entire job

### Scheduling
ResourceManager grants resources based on:
 - Capacity guarantees
 - Fairness
 - SLA (Service Level Agreements)

ResourceManager does:
 - Aims to maximize cluster utilization
 - Provides interface to clients and maintains a queue with statistics
 - Keeps track of available NodeManagers and status
 - Does not monitor tasks 

Types of schedules:
 - FIFO     -> Run application on entire cluster, move to next one
 - Capacity -> Parition cluster into sub-clusters (not necessarily 
 identical), each running FIFO
   - Can exist in dynamically where resources can be lent
   - Can also have sub-sub-clusters
 - Fair     -> Uses economic and game theory; dynamic allocation

#### Fair Scheduling
Steady Fair Share:
 - Share of the cluster officially allocated. Static, decided by
 the departments.

Instantaneous Fair Share:
 - Share of the cluster that is ideal for the dept, according to game
 and economic theory at any point in time
 - Changes constantly based on the state of the cluster

Current Share:
 - Share of the cluster actually used
 - Not necessarily equal to Instantaneous Fair Share

Uses _Dominant Resource Fairness_ algorithm
Calculates cluster use by calculating the percentage of the 
dominant resource 
Grants requests to get close to the fair ratio

## Chapter 10
We allow the dataflow to be any DAG
We refer to intermidiate data as _resilient disributed datasets_ (RDD)
 - Resilient: they are in memory or disk, and can be recomputed 
 if necessary
 - Distributed: partitioned and spread over multiple machines

RDDs, can be (ordered) collections of anything.
Constraint, values in the same RDD share the same static type (allows
polymorphism)

### Lifecycle
1. Creation
   - By reading a dataset from disk/cloud storage/DFS/RDBMS/on the fly
2. Transformation
   - Can transform RDD into RDD
3. Action
   - Storing, or printing to screen
   - Can be stored to a sharded dataset, as text or binary object

RDDs are lazy f(RDD) does nothing, until an action is triggered

### Example Transformations
#### Unary Transformations
`filter(RDD, g)`:          Filters based on g
`map(RDD, g)`:             Applies g to the RDD
`flatmap(RDD, g)`:         Applies g to the RDD and flattens
`distinct(RDD)`:           Eliminates duplicates in the input
`sample(RDD)`:             Sample the input into smaller list

#### Binary Transformations
`union(s1, s2)`:           Gives s1 union s2
`intersection(s1, s2)`:    Gives s1 intersection s2
`substraction(s1, s2)`:    Gives s1 setminus s2

#### Pair Transformations
Transformations on RDDs of pairs
`key(s)`:                  Gives the keys of s
`values(s)`:               Gives the values of s
`reduceByKey(s, f)`:       Reduces the values that have the same key
`groupByKey(s)`:           Group the values with the same key into array
`sortByKey(s, f)`:         Sorts RDD by key
`mapValues(s, f)`:         Map the values
`join(s, s1)`:             Joins the values that has the same keys
`subractByKey(s, s1)`:     s setminus s2, based on the key

### Actions
`collect(s)`:              Collects RDD into list
`count(s)`:                Counts (in parallel) total items
`countByValue(s)`:         Counts (in parallel) amount of each value
`take(s, n)`:              Returns first n values into list
`top(s, n, f)`:            Returns largest n values into list
`takeOrdered(s, n, f)`:    Returns smallest n values into list
`takeSample(s)`:           Returns randomly picked n values into list
`reduce(s, f)`:            Reduces

#### Actions Pair Transformation
`countByKey(s)`:           Returns count per key in list of key-value
`lookup(s, k)`:            Returns value(s) associated with k

### Architecture
Narrow dependency transformation, is a transformation where each output
value requires a single input
It is easily parallelizable, every input is independent
(easy example `map`)

By default, if transformation is applied to RDD created from HDFS,
each partition is an HDFS block

Evaluation is similar to MapReduce + YARN (containers are called 
executors)

Chained narrow dependency transformations are evaluated in one go
if we want f(g(s)), we dont have intermediate data g(s)
This chain is called _stage_

Can specify number of executors, cores and memory on the command line
```
spark-submit
   --num-executors 42
   --executor-cores 2
   --executor-memory 3G
   my-application.jar
```

### Shuffling
Wide-dependency transformations (not narrow-dependency)
Requires shuffling

### Spark Optimizations
Pinning RDDs:
 - if intermediary data is required for evaluation of other rdd, its
 evaluation is pinned, to avoid recomputing it. Can be done in mem or
 disk. But not always possible.

Pre-Partitioning:
??

### Dataframes
Spark can be used for JSON or other. However burden is put on
the user. Requires to reimplement all the needed primitives (e.g. 
parsing JSON)

Dataframes can be seen as a RDD of rows, uses sparkSQL to query 
dataframes. Useful as they can be optimized by Spark due to known
schema and since they are stored column-wise.

SparkSQL gets converted to DF transformations then to a query plan.
Catalyst (optimizer) can then find many ways to make the execution
faster

Example: if spark notices that columns are no longer used after a 
certain point, they might be dropped ("projecting away")

Spark infers automatically the schema of JSON after reading
_JSON Lines_ file which adds overhead

Also possible to convert DF to RDD (easily), converse is hard, esp when
not using Scala 

No guarantee that DF transformations will happen in the declared order

### SparkSQL
dialect of SQL,      with limitations (no OFFSET clause)
GROUP BY, ORDER BY   trigger a shuffle
SORT BY,             sorts rows within each partition without shuffling
DISTRIBUTE BY,       repartitions the data
   CLUSTER BY, is DISTRIBUTE BY SORT BY 
EXPLODE(arr),        Creates deduplicates each entry with each element
   of the array
LATERAL VIEW,        More general EXPLODE

Possible to "unnest" structs with the '.' notation

## Chapter 11
Document Stores meant to get closer to a RDBMS for collection of trees
Mapping trees as tables is intractable

Therefore important features:
 - Discovering schemas
 - Doesn't contain documents (millions or billions) each <= ~16MB
 - Schema not required
   - Can provide schema, to validate documents before adding documents
   (schema-on-write), can also be added after, or while processing data
   (schema-on-read)
 - Operations:
   - Selection
   - Projection
   - Aggregation
   - Sorting
 - No optmized for join, or not even allowed

Examples: MongoDB, CouchDB, ElasticSearch...

Mongo sorts:
 - Null
 - Numbers
 - Strings
 - Objects
 - Arrays
 - Binary data 
 - Object ids
 - Boolean
 - Dates
 - Timestamps

### Physical Storage MongoDB
Stores JSON in binary (BSON).
 - (null, true false) are single bytes
 - Can support dates

CRUD paradigm = Create Update Read Delete

Each object has special field "__id" (12-byte size)

### Code
```js
// inserting
db.scientists.insertOne(
   { "name" : "Einstein" }
)
db.scientists.insertMany(
   { "name" : "Einstein" },
   { "name" : "Your mom" }
)

// ----------------------

db.collection.find()    // SELECT * FROM collection
                        // Returns pointer to collection

// ----------------------
db.collection.find({"name": "Einstein})   // Selection
// Also matches if "name" : ["Einsten", "your mom in a bikini"]

// OR conditional
// Can use $in for ORs on single fields
db.collection.find(
   { "$or" : [ 
      { "Theory":"Relativity" },
      { "Last":"Einstein" } 
      ] 
   }

)

// >=
db.collection.find(
   {
      "num" : {"$gte" : 100}     // >= 100
   }
).count()                        // counts the number of elements

// -----------------------
// Projection
db.collection.find(
   {"name": "Einstein"},
   {"name": 1}             // only include name in output (and __id)
   // Cannot mix 0 and 1s, excpet for _id
)


// Sorting
db.collection.find(
   {"name": "Einstein"}
).sort(
   {
      "num": 1,            // First sort num ascending
      "name": -1           // Then sort on name descending
   }
).skip(30).limit(10)       // Skips 30 and limit to 10

// Distinct
db.scientist.distinct("name") // all distinct value of one field

// Nested query
db.scieentits.find(
   {
      "Name.First" : "Albert"
   }
)

//------------------------
// INSERTING
db.scientists.deleteOne({ "name": "Einstein"})
db.scientists.deleteMany({ "name": "Einstein"})

//-------------------------
// UPDATING ($set, $unset, $replaceWith)
db.scientists.updateOne(
   { "name": "Einstein"},           // filter
   { "$set": {"Century": 20} }      // setter 
)
db.scientists.updateMany(
   { "name": "Einstein"},
   { "$set": {"Century": 20} }
)

//-------------------------
db.scientists.aggregate(
   { $match : { "Century" : 20 } },    // Where
   { $group : {
      "Year" : "$year",                // group by
      "Count" : { "$sum" : 1 }         // sum(count)
      } 
   },
   { $sort : { "Count" : -1 } },       // order by
   { $limit : 5 }                      // limit 
)
```

### Architecture
Collections can be sharded (determined by 1+ fields)
Similar as in HBase
Shards are stored in different physical location
Fields must be organized in tree index structure

Replica set = nodes running MongoDB server process (all have copy of 
same data)
Each shard of each collection goes to exactly 1 replica set

Writing is done similarly as in dynamo with the W parameter

### Indices
Fastens search and range queries

#### Hashing
This is done through value hashing, and stored in hash table
value -> list[document]

building indices can be done (a)synchronously which makes the document
store (un)available during build time

#### Tree indices
Uses B+ trees,
 - can have a large number of children
 - Nodes roughly size of a block (minimizes disk accesses)
 - all leaves must be the same depth
 - All nodes must have between d+1 and 2d+1 children (except root)
 - leaves make up an ordered list

#### Creating indices
by default done on "__id"

For hashing
```json
db.scientists.createIndex(
   { "Name.Last" : "hash" }
)
```

For Tree (1 asc), -1 desc 
Can also do secondary tree indices
```json
db.scientists.createIndex(
   { "Name.Last" : 1 },
   { "Name.First" : -1 }
)
```

## Chapter 12
JSONiq made for querying denormalized data (XQuery for JSON)
Alternatives, using imperative lang. or dot-SQL

Query lang features:
 - Declarative
 - Functional
 - Set-Based

### Code JSONiq
```jsoniq
// Variable declaration
let $i := 1
return $i + 2

// Array index (1-indexed)
return [1,2,3][[1]]         

// Seq return
{ foo: [3,4,5] }.foo[]

// shorthand seq (both inclusive
1 to 4

// Loops 
for $i in 1 to 3
return { string($i): $i }

// Files
json-file(<path>)
parquet-file(<path>)

// Filtering
[{"a": 0}, {"a": 1}][].a[$$ = 1]

// Sequence indexing
[{"a": 0}, {"a": 1}][].a[1]

// Seq
(1,2,3)

// Gets sequence from collection
collection(<url>)

// Gets distinct keys from seq
keys()

// Gets distinct
distinct-values((1,2,3,3))

// Count num elements in seq
count((1,2,3))
```

### Data Model
JSONiq always returns a seq of items (not necessarily structured)

Cannot have sequences of sequences, but scale to billions of items.
Arrays can store arrays
empty seq != null

Aggregation has functions such as: count, sum, avg, min, max

Atomic values/obj/arrays are constructed with the exact same 
syntax as JSON
If involved types of an operation are inconsistent returns empty seq
if null is involved, returns null
Date + Period = Date

```jsoniq
>>> ([1,2], [3,4])[2]
[3,4]

>>> ([1,2], [3,4])[[2]]
(2,4)

>>> (3,4,5,6,7)[position() le 3]
(3,4,5)

// Casting
>>> nonNegativeInteger("42")
42
>>> "42" as nonNegativeInteger

// Sequences (parentheses optional)
>>> 1,2,{ "foo": 3 },4
1
2
{ "foo": 3 }
4

// Division and Integer division and mod
>>> 5 div 2
2.5
>>> 5 idiv 2
2
>>> 5 mod 2
1

// String concatenation
>>> "foo" || "bar"
"foobar"
>>> concat("foo", "bar")

// String manipulation
>>> string-join(("foo", "bar"), "-")
"foo-bar"
>>> substr("foobar", 4, 3)
"bar"
>>> string-length("foobar")
6

// Value comparison
>>> 1 + 1 eq 2
true
>>> 6*7 ne 21*2
false
>>> 234 gt 123
true
```

### Logic
```jsoniq
// all
every $i in 1 to 10
satisfies $i gt 0

// any
some $i in 1 to 10
satisfies $i gt 5

// eq
>>> (1, 2, 3, 4, 5) = 1
true
>>> (1, 2, 3, 4, 5) eq 1
true
```

Precedence (low first)
 1.  Comma
 2.  Data Flow (FLOWR, if-then-else, switch, ...)
 3.  Logic
 4.  Comparison
 5.  String concatenation
 6.  Range
 7.  Arithmetic
 8.  Path expressions
 9.  Filter predicates, dynamic function calls
 10. Literals, constructors and variables
 11. Function calls, named function references, inline functions

### FLOWR Expressions
For Let Order by Where Return
```jsoniq
>>> project({"a": 1, "b": 2}, ("a"))
{"a": 1}

>>> order by $x ascending
>>> order by $x descending
>>> order by $x ascending empty greatest
>>> order by $x ascending empty least
>>> order by $x, $y


>>> for $x in -2 to 2
   let $square = $x * $x
   order by $square
   return { "number": $x, "square": $square }

{ "number" : 0, "square" : 0 }
{ "number" : -1, "square" : 1 }
{ "number" : 1, "square" : 1 }
{ "number" : -2, "square" : 4 }
{ "number" : 2, "square" : 4 }
```

FLOWR expression are internally implemented as Spark Dataframes

Regexes
```
>>> let $x as integer* := (1,2,3)

>>> ([1], [2,3]) instance of array+
true

>>> "3.14" castable as decimal
true

// equivalent to asser
>>> (1,2,3) treat as integer+

// typeswitch switches on type
>>> typeswitch($x)
   case integer+ return "integers"
   case string return "string"
   default return "other"

// Function (argument and return types are optional)
declare function is-big-data($threshold as integer,
   $objects as object*
) as boolean {
count($objects) > $threshold
};

// declaring user defined types
declare type local:histogram as {
   "commits": "short"
   "count": "short"
};

// Validating types
validate type local:histogram* {
   <flowr exp>
}
```

`cast` does not cast an entire sequence

### Architecture
#### Static Phase
AST transforms into expression tree (every node is expression or clause)

Optimizations happens on the expression tree
user defined functions are inlined

Post optimizations, DB decides the mode of evaluation (locally,
sequentially, in parallel, in DFs,..)

Resulting expression becomes a runtime iterator tree (every node
is a sequence of times, or a tuple stream)

#### Dynamic Phase
Asks the root of the tree to produce a sequence of items, does so 
recursively

Iterator can produce output by:
 - materializing seq of items in local mem
 - iterating over the seq
 - working in parallel over the seq (stored as RDD or DF)
 - converting the semantics to Spark SQL

### Materialization
Function call           -> null
Items' sequence         -> list[items]
Single item sequence    -> item
Empty item sequence     -> null

### Streaming
Use stream when too big with Iterator pattern (`open()`, `close()`,
`hasNext()`, `next()`)
2 constraints:
 - Slow, one by one processing
 - Not compatible with other clauses group by, order by 

### Parallel execution
When sequence is too big, RumbleDB does stuff in parallel
RumbleDB squeezes runtime iterator into UDF

#### Parallel DataFrames
Homogeneous data (against a schema) gets stored in DataFrames
for efficiency purposes
Also used for tuple streams, and for parallelizing FLOWR clauses

FLOWR DF:
variable <- column(native or binary/serialized)

#### Parallel SQL
In some cases RumbleDB converts query into Spark SQl (faster than UDF)
RumbleDB can switch between all the different modes

## Chapter 13
Graph databases generalize traversing data where there are cycles, this
is _index free adjancency_

Types of graph databases:
 - Labeled property graph model  VS.   Triple stores
 - Read-intensive (OLAP)         VS.   Write intensive (OLTP)
 - Local (Single machine)  VS.   Distributed (multiple machines, shards)
 - Native (from scratch)   VS.   Non-Native (diff underlying DB shape)

### Labeled Property Graphs
Matrix (node x edges); -1 if leaving, 1 if receiving
Label Property graphs have:   (Nodes, edges, properties, labels)
 - Label is a sort of tag, can be repeated
 - Property, sort of flat JSON, cannot contain objects but can have
   atomic array

Relational tables can be Labeled property graphs

### Triple Stores
Digraph with labels, no properties. Simpler by typically larger in size
graph = `list[edge]`
edge (v->u) = (_subject_ (label of v), _property_ (label of edge),
     _object_ (label of u)) 

Labels = URIs | Literal | Blank

### Querying
Graph Query Language (GQL) is the new standard
 - Main feature: finding specific subgraphs (matches)

```gql
// Binding nodes
// 3 cols output of type NODE
MATCH (alpha) - [:A] -> (beta) - [:B] -> (gamma)
RETURN alpha, beta, gamma


// Binding nodes and edges
// columns of type RELATIONSHIP
MATCH (alpha) - [edge1:A] -> (beta) - [edge2:B] -> (gamma)
RETURN alpha, edge1, beta, edge2, gamma

// Can return DISTINCT to avoid duplicate results
// filter based on edge and node label
// Can filter on node label (blue in this case) and node 
// property ({name: 'ETH'} in this case)
MATCH (alpha) - [:A] -> (beta) - [:B] -> (gamma: blue {name: 'ETH'})
RETURN DISTINCT alpha, beta, gamma

// Possible to match on reverse edges and different components
// Match on longer paths
// Match on specific tag of any length
// Can be done with multiple matches
MATCH (alpha) - [*1..4] -> (beta) <- [:B*] - (gamma),
      (delta) - [:A] -> (zetta)
RETURN alpha, beta, gamma

// MATCH shortest 10 paths
MATCH p = SHORTEST 10 (alpha: A) - [:R*] - (beta: b)
RETURN alpha, beta 
```

Neo4j may optmize with:
 - indices to look up nodes by label/property
 - shortest path algorithms

#### "FLOWR" Expressions
```gql
WITH [ { foo:1 }, { foo:2 } ] AS a  
WITH a, a[0].foo AS c               // Requires stating vars 
UNWIND a as b
RETURN b

WITH [ { foo:1 }, { foo:2 }, { foo:3 } ] AS a
UNWIND a as b
WITH b.foo + 1 AS c
WHERE c >= 3
ORDER BY c
LIMIT 2
RETURN [ c ]

// Insead of RETURN can have:
// CREATE, REMOVE or MERGE

// Other keywords with:
// UNION, WHEN, NEXT, EXIST, COLLECT, COUNT, CALL
```

### Architecture
Similar to MongoDB with primary and secondary node
Secondary node contain replication of graph db

nodes, edges, properties and labels are stored (on the disk) on
their respective store
In memory, the components get connected with pointer using single/doubly
linked lists

Example Linked List: Node -> label -> property
Example Doubly Linked List: on edges (roundabout shape)

_neo4j Fabric_: Neo4j allows to connect multiple graph dbs with
same query known as

Graph sharding: nodes exist on multiple machines but with different
edges. nodes are "teleport points".

## Chapter 14
Data cubes for business intelligence, detailed high-level reports, 
(OLAP) vs. High pace of updates with consitency (OLTP)

### Data Warehousing
~Synonym to OLAP
Distinctions:
 1. Subject-oriented: Focused on specific use case
 2. Time-variant: We can go back to see past data
 3. Non-volatile: Data does not move and is not updated
 4. Integrated: Architecture to regularly import data

Companies examples: Oracle (EssBase), Microsoft (Analysis Services),
      Databricks, Snowflake (merging data lakes and data warehouses)

### ETL
Querying outside the day-to-day systems to avoid massive slow downs.
Each update has 3 steps:
 - Extract: Desired data is extracted from source (using gateways)
 - Transform: Data is transformed
 - Load: Data is imported into data warehouse, trigger contraints 
 checks, build indices...

### Data Cubes
Data cube = bunch of cells (or _facts_) arranged across dimensions
cell = 1 value; combination of dimensions (_dimensional coordinates_) that 
associate each dimension to a value (or _member_)

dimensional coordinates = flat JSON object (dimension -> member)
All cells typically have values (even if it's 0)

Fact Table: Table with dims. as cols, and last col is value
 - sliced dimensions (slicers) appear in header above
 - diced dimensions (dicers) are the multiple dimensions of a table
 - if complete roll-up, appears with slicers

Alternative fact table, has multiple col values (called _measures_)
can be seen as merging multiple cubes together

Can switch between both tables by pivoting and unpivoting
example:
```csv
who,measure, value
Peter, Revenue, 100
Peter, Profit, 50

//  pivot is going from top table to bottom one
//  unpivot is going from bottom table to top one

who, revenue, profit
Peter, 100, 50
```

#### Operations on Cubes
Slicing: Can focus in a single member of a dimension
Dicing: double entry table, (maybe has tabs)
Roll up: Aggregate over 1 dimension, or partially
Dimension Hierarchies: For diced tables, l-shaped

### ROLAP Architecture
Option 1: Do it from scratch, called _MOLAP_ (Multidimensional OLAP)
Option 2: Have DB underneath, called _ROLAP_ (Relational OLAP)

cube is stored as a fact table
Also have one table per dimension (statellite tables).
Star schema:
 - Dimension members of the fact table are foreign keys to their
   respective tables

Snowflake schema:
 - Star Schema
 - Satellite tables are further normalized

### SQL for Data Cubes
MDX (MultiDimensional eXpressions) = Query Language for Data Cubes
 - Can cross-tabulate cubit data
 - Gets compiled to SQL when fetching for cross-tabulation

Example:
```sql
SELECT
[Measures].Members ON COLUMNS,
[Location].[Geo].Members ON ROWS
FROM [Sales]
WHERE [Products].[Line].[Laptops].[MBP]
```

Slicing can be done with a `WHERE` clause
Rolling up (and drilling down) can be done with a `GROUP BY` clause,
need to use as group by keys the things that won't be rolled up
Can build cross-tabulation tables with union of multiple queries
or with (in postgres):
```sql
(SELECT Year, Brand, SUM(Quantity)
FROM Sales
GROUP BY GROUPING SETS (
   (Year, Brand),
   (Year),
   (Brand),
   ()
)

// or equivalently (only used in the case we want the powerset)
SELECT Year, Brand, SUM(Quantity)
FROM Sales
GROUP BY CUBE (Year, Brand)

// Alternative we can use this if we dont want the powerset
SELECT Year, Brand, SUM(Quantity)
FROM Sales
GROUP BY ROLLUP (Year, Brand)       // only doesnt group by Brand
```

### Syntax
Data cubes syntax is XBRL (for financial reports)
XBRL report is made of 2 parts:
 - Instance (list of facts), in XML/JSON/CSV/... 
 - Taxonomy schema = list of report elements (concepts, dims, members...)
 - Taxonomy linkbase = graph that links report elements with resources 
   (i.e. labels)
