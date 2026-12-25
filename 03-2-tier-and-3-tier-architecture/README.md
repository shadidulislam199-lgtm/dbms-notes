# 2-Tier and 3-Tier Architecture

[Back to main page](../README.md)

A tier is a separate part of a system. Each tier has its own job and usually runs on its own machine.

## 2-Tier Architecture

The client talks directly to the database server.

```mermaid
flowchart TD
    C1["Client 1"] <--> DB[("Database Server")]
    C2["Client 2"] <--> DB
    C3["Client 3"] <--> DB
```

| Tier | Job |
|---|---|
| Client | Shows the interface and sends queries |
| Database server | Processes the queries and stores the data |

**Real-life example:** A shop has billing software on 3 computers. All 3 connect directly to one MySQL database in the same shop.

## 3-Tier Architecture

The client does not talk to the database directly. An application server works in the middle.

```mermaid
flowchart TD
    C1["Client 1"] <--> APP["Application Server"]
    C2["Client 2"] <--> APP
    C3["Client 3"] <--> APP
    APP <--> DB[("Data Source")]
```

| Layer | Part | Job |
|---|---|---|
| Client layer | Client application | Shows the interface to the user |
| Business layer | Application server | Checks rules and processes requests |
| Data layer | Data source | Stores the data |

**Real-life example:** Online banking.

1. You press "Send money" in the mobile app. (Client layer)
2. The bank's server checks your PIN and balance. (Business layer)
3. The database saves the new balance. (Data layer)

## Comparison

| Point | 2-Tier | 3-Tier |
|---|---|---|
| Parts | Client, database | Client, application server, database |
| Database access | Direct | Through the application server |
| Security | Lower, client reaches the database | Higher, database is hidden from the client |
| Number of users | Good for few users | Good for many users |
| Maintenance | Client software often needs an update on every computer | Business rules are updated in one place |
| Cost and setup | Simple and cheap | More complex, costs more |
| Example | Shop billing software | Online banking |

## In Cloud Computing

The same tiers can run in the cloud. The idea does not change. Only the place changes, from your own machines to a cloud provider's machines.

| Tier | Own computers | Cloud example (AWS) |
|---|---|---|
| Client | Browser or app | Browser or app (same) |
| Application server | Your own server | EC2 |
| Database | MySQL on your own server | RDS |

The main benefit is scaling. When more users come, more application servers can be added easily.

## Is There a 4-Tier Architecture?

Yes. Any design with more than 3 tiers is called **N-tier** (or multi-tier). A 4-tier design splits the middle part into two.

```mermaid
flowchart LR
    A["Client"] <--> B["Web Server"]
    B <--> C["Application Server"]
    C <--> D[("Database")]
```

| Type | Parts | Example |
|---|---|---|
| 1-tier | Everything on one computer | MS Access on a personal computer |
| 2-tier | Client, database | Shop billing software |
| 3-tier | Client, application server, database | Online banking |
| 4-tier | Client, web server, application server, database | Large shopping website |

There is no single fixed form of 4-tier. Different systems may split the parts in different ways. 2-tier and 3-tier are the common ones in a DBMS course.

## Handwritten Note

![Handwritten note on 2-tier and 3-tier architecture](06-2-tier-and-3-tier.jpg)
