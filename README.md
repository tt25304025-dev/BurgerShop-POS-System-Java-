# BurgerShop POS System — Console Point-of-Sale in Core Java

![Java](https://img.shields.io/badge/Java-core%20Java-orange) ![Console app](https://img.shields.io/badge/interface-console-blue) ![Beginner friendly](https://img.shields.io/badge/level-beginner-green)

A console-based burger shop point-of-sale (POS) system written in a single core Java file using arrays — place orders, search orders and customers, view orders by status, update orders, and find the best customer. Built by Thushan Rathnayaka, a Sri Lankan software student in Japan (menu brand name in the app: "iHungry Burger").

## What is the BurgerShop POS System?

A menu-driven Java console application (`BurgerShop.java`) managing burger orders in memory with parallel arrays. Each order stores an auto-generated order ID, customer phone number as customer ID, customer name, quantity, order value (quantity × burger price of 500) and status Preparing, Delivered or Cancel. Sample orders are pre-loaded. No database; data resets on exit.

## Features

1. **Place Order** — auto order ID, phone validation (10 digits starting with `0`), bill = quantity × 500.
2. **Search Best Customer** — customers sorted by total buying value.
3. **Search Order** — by order ID.
4. **Search Customer** — by phone number, lists their orders.
5. **View Orders** — grouped by Delivered / Preparing / Cancelled.
6. **Update Order Details** — change quantity or status; delivered/cancelled cannot be updated.
7. **Exit**.

## Tech stack

| Layer | Technology |
|---|---|
| Language | Core Java, single file `BurgerShop.java` |
| Data | In-memory parallel arrays |
| Input | `java.util.Scanner` |
| Build | No build tool; `javac` directly |

## How the POS menu flows

```mermaid
flowchart TD
    Menu[homePage main menu] --> Place[placeOrder]
    Menu --> Best[searchBestCustomer]
    Menu --> SearchOrder[searchOrder]
    Menu --> SearchCustomer[searchCustomer]
    Menu --> View[viewOrders]
    Menu --> Update[updateOrderDetails]
    Place --> Arrays[(In-memory order arrays)]
    Best --> Arrays
    SearchOrder --> Arrays
    SearchCustomer --> Arrays
    View --> Arrays
    Update --> Arrays
```

## Project structure

```text
BurgerShop-POS-System-Java-/
├── BurgerShop.java
├── README.md
├── MainMenu.png
├── placeOrder.png
├── SearchOrder.png
├── OrderInfo.png
└── BestCustomer.png
```

## How to run

```bash
javac BurgerShop.java
java BurgerShop
```

Choose a menu option from 1 to 7; sample orders are pre-loaded.

## Screenshots

![Main menu](MainMenu.png)
![Place order](placeOrder.png)
![Best customer](BestCustomer.png)

## FAQ

**Does this POS use a database?** No — in-memory arrays, reset on exit.

**How is the bill calculated?** Quantity × `BURGERPRICE` (500 in code).

**How are customers identified?** By phone number: 10 digits starting with `0`.

## Project summary

| Field | Detail |
|---|---|
| Project | BurgerShop POS System |
| Author | Thushan Rathnayaka, Sri Lankan software student in Japan |
| Tech | Core Java, arrays, Scanner console UI |
| Purpose | Beginner Java practice: arrays, searching, sorting, menu apps |
| Status | Single-file console app with sample orders and screenshots |

## Author

Thushan Rathnayaka — GitHub: https://github.com/tt25304025-dev · Website: https://thushanrathnayaka.com

## Licence

No licence specified yet.
