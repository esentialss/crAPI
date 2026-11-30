# business_logic_checker.py - negative quantity (crAPI)

A python script that exploits a business logic flaw: placing an order with a negative quantity increases the account balance.

## What it does

1. Logs in as a single user

2. Reads the current balance from `GET /workshop/api/shop/products` ( `credit` field).

3. Sends `POST /workshop/api/shop/orders` with `quantity: -1000` - the server adds credit instead of charging.

4. Prints the difference (balance before vs. after)

5. Confirms impact by purchasing a product with the gained credit.

# Requirements 

* Python 3.8+

* `requests` (`pip install requests`)

* A running crAPI instance (default `http://localhost:8888`)

# Usage

1. Fill in `BASE` and login credentials in the script.

2. Run:

```code
python3 business_logic_checker.py
```

Example output:

```code
1. Balance before: 10070.0
2. Balance after payload: 20070.0
3. Difference: 10000.0
4. Balance after free purchase: 19970.0
```

# How it works (short)

* Single session per user - no second account needed (the flaw is in own state)

* `Authorization: Bearer <token>` header (JWT from crAPI identity)

* `X-CSRFToken` taken from the `csrftoken` cookie.

* Balance is read from the products endpoint response, since crAPI does not expose a dedicated balance endpoint in this version.

* `raise_for_status()` - the script fails on a HTTP error instead of silently returning garbage.

# Ethics and scope

This script was built for **crAPI** - a deliberately vulnerable app for learning. Run it only against systems you have written permission to test. Never against production systems without authorization.

# Structure

```code
1. business_logic_checker.py  # main script
2. README.md                  # this file
```

# License

MIT - use, modify, and publish, keeping the author credit.
