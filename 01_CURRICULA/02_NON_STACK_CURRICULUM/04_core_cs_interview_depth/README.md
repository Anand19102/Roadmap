# Domain 4: Core CS Fundamentals — Interview Depth

**Target Depth:** Strong across OOP, DBMS, OS, and Networks (selected concepts Master). Focuses strictly on the conceptual interview layer, Java terminology, and internals beyond the practical backend stack.

---

## 7.1 Object-Oriented Programming and Java Interview Vocabulary *(Strong; selected Master)*

### 7.1.1 OOP Foundations
* Class vs. object; state, behaviour, and identity; fields/attributes and methods; object creation and references.
* Encapsulation: bundle state and behaviour; control access through methods; invariants; information hiding (not merely getters/setters).
* Abstraction: expose essential operations while hiding implementation; distinguish abstraction from encapsulation.
* Inheritance: IS-A relationship; reuse and specialisation; base/superclass and derived/subclass; constructor chaining; method visibility and overriding.
* Polymorphism: compile-time/static polymorphism (overloading) and runtime/dynamic polymorphism (overriding and dynamic dispatch); reference type vs. runtime object type.
* Composition and aggregation: HAS-A relationships; ownership/lifecycle; composition for replaceable components; when inheritance creates fragile coupling.
* Association: general object relationship; distinguish association, aggregation, and composition conceptually.
* Interfaces/contracts: what a caller can rely on; program to an abstraction; dependency inversion in practical code.

### 7.1.2 Java-Specific Interview Terms
* `abstract class` vs. `interface`: abstract class can hold instance state, constructors, and shared implementation; interface defines a contract and can include `default`/`static` methods in modern Java. A class extends one class but implements multiple interfaces.
* Overloading vs. overriding: overloading uses same method name with different parameter lists (compile-time); overriding redefines an inherited instance method with compatible signature (runtime dispatch). Return type alone does not overload.
* Access modifiers: `public`, `protected`, package-private (no modifier), and `private` (including `protected` nuances across packages).
* `static`: belongs to class rather than instance; static fields/methods; class-level shared state; static methods cannot directly access instance members without an object.
* `final`: final variable cannot be reassigned; final method cannot be overridden; final class cannot be subclassed. A `final` reference does not make the referenced object immutable.
* `this` and `super`: current object reference; parent-class access/constructor invocation; constructor chaining rules.
* Constructor: object initialisation; default vs. parameterised; constructor overloading; constructors are not inherited or overridden.
* Static binding vs. dynamic binding: compile-time resolution (`static`/`private`/`final`/overloads) vs. runtime dispatch (overridden instance methods).
* `equals()` and `hashCode()`: equality contract — equal objects must have equal hash codes; why overriding one without the other breaks hash-based collections.
* `String` immutability: pooling, safe sharing, hash-key stability; `StringBuilder` vs. `StringBuffer`.
* Checked vs. unchecked exceptions: compile-time handling requirement vs. `RuntimeException`/`Error` families.
* Collections overview: `List`, `Set`, `Map`, `Queue`; `ArrayList` vs. `LinkedList`; `HashSet`/`HashMap`; `TreeMap`/`TreeSet`; iteration and ordering guarantees.

### 7.1.3 `HashMap` Internal Working
* Hashing: `key.hashCode()` produces a hash value; implementation spreads/mixes bits and maps the hash to a bucket index (exact details vary by JDK version).
* Collision: different keys map to the same bucket; handled via bucket structures (linked nodes and, under thresholds/conditions, tree bins).
* Equality: hash narrows search; `equals()` identifies the actual key.
* Insertion: calculate hash/bucket; inspect existing nodes; replace value for equal key or add new node; resize when size crosses `capacity * load factor`.
* Capacity/load factor: resizing and rehashing cost.
* Average vs. worst case: expected near-constant lookup under good hash distribution; collisions degrade performance; tree bins improve collision-heavy cases.
* Null handling & iteration: Java `HashMap` permits one `null` key and `null` values; iteration order is not guaranteed.
* Thread safety: `HashMap` is not thread-safe for concurrent mutation; distinguish `ConcurrentHashMap` and external synchronisation conceptually.

### 7.1.4 Design Quality and SOLID
* **S — Single Responsibility:** One reason to change; cohesive responsibility.
* **O — Open/Closed:** Extend behaviour without repeatedly modifying stable code.
* **L — Liskov Substitution:** Subtype must preserve expected behaviour/contracts of the base type; do not strengthen preconditions or break invariants.
* **I — Interface Segregation:** Prefer focused interfaces over large unused contracts.
* **D — Dependency Inversion:** High-level policy depends on abstractions rather than concrete low-level details.
* Practical code smells: god classes, tight coupling, duplicated business rules, deep inheritance, feature envy, hidden global state, premature abstraction.
* Patterns (awareness/working): Strategy, Factory, Adapter, Observer, Decorator, Repository — explain problem solved and trade-off rather than reciting catalogues.

### Mastery Gate — OOP Readiness
* Explain the four OOP pillars with a small example and distinguish abstraction from encapsulation.
* Compare `abstract class`/`interface`, overloading/overriding, `static`/`final`, and composition/inheritance without mixing definitions.
* Trace a simple overridden method call and explain runtime dispatch.
* Explain `HashMap` insertion, collision resolution, `equals`/`hashCode`, resizing, and average/worst-case lookup.
* Identify at least one SOLID violation in a small code sample and propose a proportionate improvement.
* *Do not advance when:* Answers are definition-only, or you cannot connect a term to a small code example.

---

## 7.2 DBMS — Conceptual Interview Layer *(Strong)*

### 7.2.1 Relational Model and Keys
* Relation/table, tuple/row, attribute/column, domain, schema; relation vs. physical storage.
* Super key, candidate key, primary key, alternate key, composite key, foreign key, natural vs. surrogate key.
* Entity integrity and referential integrity; uniqueness and nullability; referential actions (`RESTRICT`, `CASCADE`, `SET NULL`).
* Functional dependency $X \to Y$: determinant; full, partial, and transitive dependency.
* ER modelling: entities, attributes, relationships, cardinality, participation; map 1:1, 1:N, and M:N to tables.

### 7.2.2 Normalisation
* Purpose: reduce avoidable redundancy and update/insert/delete anomalies (design tool, not absolute ban on duplication).
* **1NF:** Atomic attribute values; no repeating groups.
* **2NF:** 1NF + no partial dependency of a non-prime attribute on a proper subset of a candidate key.
* **3NF:** 2NF + no inappropriate transitive dependency of non-key attributes on candidate keys.
* **BCNF:** Every determinant is a superkey (Awareness/Working).
* Lossless decomposition and dependency preservation (no spurious tuples or lost constraints).
* Denormalisation: deliberate read-performance/reporting trade-off with a source of truth and consistency strategy.

### 7.2.3 Transactions, Concurrency and Isolation
* ACID (Atomicity, Consistency, Isolation, Durability) with bank-transfer or inventory example.
* Transaction lifecycle (`BEGIN`/`COMMIT`/`ROLLBACK`, savepoints awareness, autocommit).
* Concurrency anomalies: dirty read, non-repeatable read, phantom read, lost update, write skew (Awareness/Working).
* Isolation levels: Read Uncommitted, Read Committed, Repeatable Read, Serializable (guarantees + DBMS-specific nuances).
* Locks: shared/read and exclusive/write; row-level vs. table-level; intention locks; lock compatibility.
* Pessimistic vs. optimistic concurrency; version columns; compare-and-swap; retry after serialization failure.
* Deadlocks: circular wait; detection/timeout; consistent lock ordering; short transactions; retry strategy.
* MVCC: multiple row versions/snapshots; reader-writer interaction vs. lock-only explanations.
* Durability & recovery: write-ahead logging (WAL), checkpoints, crash recovery awareness.

### 7.2.4 Indexing and Query Performance
* Index as auxiliary access structure; lookup speed vs. storage and write-maintenance overhead.
* B-tree vs. B+ tree: balanced multiway search tree; B+ tree stores data pointers/records at leaves and links leaves for range scans.
* Clustered vs. non-clustered index; primary/secondary indexes; covering index.
* Composite index and leftmost-prefix intuition; column order, selectivity, equality/range filters.
* Hash index & bitmap index awareness.
* Query plan & tuning sequence: measure first → inspect plan → identify cardinality/selectivity → check indexes & joins → avoid unnecessary `SELECT *` → reduce row volume → retest.
* $N+1$ query concept at application/DB boundary.

### 7.2.5 Joins and Query Semantics for Interviews
* `INNER`, `LEFT`, `RIGHT`, `FULL`, `CROSS`, and `SELF` joins (which rows survive).
* `WHERE` vs. `HAVING`; `NULL` and three-valued logic.
* `UNION` vs. `UNION ALL`; `EXISTS` vs. `IN` awareness; correlated subqueries.
* `DELETE` vs. `TRUNCATE` vs. `DROP`; DDL/DML/DCL/TCL classification (Awareness).

### Mastery Gate — DBMS Readiness
* Normalise a small unstructured order/customer table through 3NF and explain the anomalies removed.
* Explain ACID and at least three concurrency anomalies using concrete transaction examples.
* Compare isolation levels and describe when a lock or optimistic version check is appropriate.
* Draw or describe a B+ tree index and explain why composite-index column order matters.
* Read a simple query plan and propose a measurable tuning hypothesis rather than blindly adding indexes.

---

## 7.3 Operating Systems *(Strong)*

### 7.3.1 Process and Thread Model
* Program vs. process; address space; PID; process states and state transitions; PCB contents.
* Process creation/termination; parent/child; context switch; system calls; user mode vs. kernel mode.
* Thread as execution unit within a process; shared code/data/heap vs. per-thread stack/register state.
* User-level vs. kernel-level threads; multithreading benefits/overhead; process isolation vs. thread sharing.
* Concurrency vs. parallelism; CPU-bound vs. I/O-bound; race conditions and shared mutable state.
* IPC: pipes, message queues, shared memory, sockets, signals.

### 7.3.2 CPU Scheduling
* Goals: utilisation, throughput, turnaround, waiting time, response time, fairness, deadline behaviour.
* Algorithms: FCFS, non-preemptive/preemptive SJF, SRTF, Priority, Round Robin, multilevel/feedback queue awareness.
* Calculate waiting/turnaround/response times from a process table and Gantt chart.
* Starvation and aging; convoy effect; time quantum trade-offs; preemption overhead.
* Real-time scheduling awareness: hard vs. soft deadlines; Rate Monotonic, Earliest Deadline First.

### 7.3.3 Synchronisation and Deadlocks
* Critical section; race condition; mutual exclusion; progress; bounded waiting.
* Mutex, semaphore (binary/counting), spinlock, monitor, condition variable (distinguish lock ownership vs. counting permits).
* Producer-consumer, readers-writers, dining philosophers.
* Atomic operations & compare-and-swap; memory visibility/ordering awareness.
* **4 necessary deadlock conditions:** mutual exclusion, hold-and-wait, no preemption, circular wait.
* Deadlock prevention, avoidance (Banker's algorithm awareness), detection, recovery; deadlock vs. starvation vs. livelock.

### 7.3.4 Memory Management and Virtual Memory
* Logical/virtual vs. physical address; MMU; base/limit and protection.
* Contiguous allocation; internal/external fragmentation; compaction awareness.
* Paging: pages, frames, page table, page offset, multi-level page tables, TLB.
* Segmentation concept and comparison with paging.
* Virtual memory and demand paging; page fault; working set; locality; thrashing.
* Page replacement: FIFO, Optimal, LRU, Clock/Second Chance; solve small reference-string examples; Belady's anomaly awareness.
* Stack vs. heap; memory leak; dangling pointer/use-after-free; garbage collection overview.

### 7.3.5 Storage and File Systems
* File, directory, metadata, inode concept, permissions, links.
* Disk scheduling awareness: FCFS, SSTF, SCAN/C-SCAN; seek time & rotational latency.
* Buffering, caching, journaling, crash consistency (Awareness).

### Mastery Gate — OS Readiness
* Draw process-state and thread/process memory diagrams and explain what a context switch saves/restores.
* Solve a scheduling table for FCFS, SJF/SRTF, and Round Robin and calculate waiting/turnaround times.
* Explain mutex vs. semaphore, race condition, and all four deadlock conditions with examples.
* Translate virtual addresses using a simple paging example and explain TLB/page fault.
* Compare FIFO, LRU, and Optimal page replacement on a short reference string.

---

## 7.4 Computer Networks *(Strong)*

### 7.4.1 Network Models and Encapsulation
* OSI 7 layers (Physical, Data Link, Network, Transport, Session, Presentation, Application) — purpose and examples at each layer.
* TCP/IP model and mapping to OSI.
* Encapsulation/decapsulation; payload, segment, packet, frame, bits; headers and trailers.
* MAC address vs. IP address vs. port; switch vs. router; LAN/WAN; unicast, broadcast, multicast.

### 7.4.2 IP Addressing, Subnetting and Routing
* IPv4 dotted-decimal notation; network/host portions; subnet mask and CIDR prefix.
* Calculate network address, broadcast address, usable host range, and host capacity for basic subnet questions.
* Private vs. public IPv4 ranges; loopback; APIPA awareness; NAT/PAT purpose and trade-offs.
* IPv6 notation, address-space motivation, compression basics, link-local/global-unicast awareness.
* Default gateway; routing table; static vs. dynamic routing; hop count and next hop.
* Distance-vector vs. link-state; RIP/OSPF/BGP awareness only (no configuration).
* ARP (IPv4 → link-layer address on LAN); ICMP and `ping`/`traceroute`.

### 7.4.3 Transport Protocols
* TCP: connection-oriented reliable byte stream; sequence numbers, ACKs, retransmission, ordering, flow control; 3-way handshake, teardown, `TIME_WAIT` awareness; congestion control vs. flow control (slow start, congestion avoidance awareness).
* UDP: connectionless datagrams; lower overhead; application handles reliability/order if required.
* TCP vs. UDP use cases (web/API/file transfer vs. DNS query, streaming/real-time/voice/games with nuance).
* Ports and sockets; well-known ports (HTTP 80, HTTPS 443, DNS 53, SSH 22, SMTP 25/587, PostgreSQL 5432).

### 7.4.4 Application and Security Protocols
* HTTP keep-alive, connection reuse, HTTP/1.1 vs. HTTP/2 multiplexing, HTTP/3 over QUIC (Awareness).
* HTTPS = HTTP over TLS; certificate, CA, public/private key, handshake, session key, certificate validation.
* Symmetric vs. asymmetric cryptography; hashing vs. encryption; digital signatures and certificate purpose.
* DNS resolution: recursive resolver, root, TLD, authoritative server; `A`, `AAAA`, `CNAME`, `MX`, `TXT` records; caching and TTL.
* DHCP address allocation (DORA sequence, Working); DNS vs. DHCP distinction.
* Email awareness (SMTP, IMAP, POP3); FTP/SFTP distinction; SSH secure remote access.
* Proxy vs. reverse proxy; firewall; VPN; IDS/IPS concepts.

### 7.4.5 Network Troubleshooting
* Layer-by-layer diagnosis: link → IP config → gateway → DNS resolution → TCP port reachability → TLS/certificate → HTTP response → application.
* Interpret `ping`, `traceroute`, `nslookup`/`dig`, `ip`/`ifconfig`, `ss`/`netstat`, and `curl` (practised on Pop!_OS).
* Common failures: wrong DNS record, refused connection, timeout, TLS certificate mismatch, blocked port, incorrect subnet/gateway, HTTP 4xx/5xx.
* Distinguish bandwidth vs. throughput vs. latency vs. jitter vs. packet loss.

### Mastery Gate — Networks Readiness
* Explain OSI/TCP-IP and trace a browser/API request from DNS resolution through TCP/TLS and HTTP.
* Compare TCP and UDP with reliability, ordering, overhead, and realistic use cases.
* Solve basic IPv4 subnet questions involving prefix, network/broadcast address, and host range.
* Explain DNS record types, DHCP, NAT, routing, and the roles of switch/router.
* Diagnose a simple "API unreachable" scenario layer by layer rather than jumping straight to application code.
