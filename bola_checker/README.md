# bola_checker.py - BOLA/IDOR detector on orders (crAPI)

A Python script that log in as two users and checks whether the second user can read the first user's orders (Broken Object Level Authorization - BOLA/IDOR). Written as a portfolio PoC.

**What it does**

1. Logs in as user A and user B (separate sessions with cookies).

2. For each `order_id` in range 1-39, fetches the order as both accounts.

3. If user B gets `200` and th response contains user A's data (e.g. email) - reports **BOLA**.

4. Otherwise prints user B's response status (e.g. `403`, `404`, `500`).

5. **Requirements**

* Python 3.8+
  
* `requests` (`pip install requests`)

* A running crAPI instance (default `http://localhost:8888`)

**Installation**

```code
pip install requests
```

**Usage**

1. Fill in `BASE`

2. **Before running, log in as user A and place at least one order** - the script needs a real resource owned by user A to test against.

3. Run:

```code
python3 bola_checker.py
```

Example output:

```code
[ok]   order1: userB 403
[BOLA] order5: userB see userA data
[ok]   order6: userB 404
```

# How it works (short)

* `requests.Session()` per user - cookies from one login do not mix with the other.

* `Authorization: Bearer <token>` header (JWT from crAPI identity).

* `X-CSRFToken` taken from the `csrftoken` cookie - required for community (Django) endpoints. 

* `raise_for_status()` - the script fails on an HTTP error instead of silently returning garbage.

# Ethics and scope

This script was built for **crAPI** - a deliberately vulnerable app for learning. Run it only against systems you have written permission to test (your own lab, a bug bounty program in scope). Never against production systems without authorization.

# Structure

```code
1. bola_checker.py   # main script
2. README.md         # this file
```

# License

MIT - use, modify, and publish, keeping the author credit.
