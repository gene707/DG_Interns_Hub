# 6. Burp Intruder Attack Types

Burp Intruder automates sending requests while inserting payload values into marked positions. Its attack type determines how payload lists are combined.

Use Intruder only on applications and accounts that you are authorized to test.

## Attack type comparison

| Attack Type | How It Works | Example |
|---|---|---|
| **Sniper** | Uses one payload position at a time. If multiple positions are marked, it tests the payload list against each position separately. | Test a list of harmless search terms against the `q` parameter. |
| **Battering ram** | Inserts the same payload value into all marked positions in a request at the same time. | Put the same test identifier into both `user` and `confirm_user` fields. |
| **Pitchfork** | Uses multiple payload lists in parallel, taking the first item from each list together, then the second item from each, and so on. | Pair a set of test usernames with their corresponding test values in a controlled lab. |
| **Cluster bomb** | Tries combinations across multiple payload lists. Each position varies independently, producing a Cartesian-product-style set of combinations. | Test combinations of two small, approved input lists against a lab form. |

## Small conceptual example

Assume there are two marked positions: `field1` and `field2`.

Payload lists:

- List A: `A1`, `A2`
- List B: `B1`, `B2`

| Attack Type | Illustrative Combinations |
|---|---|
| Sniper | Tests each list against one marked position at a time. |
| Battering ram | `A1/A1`, then `A2/A2` when one list is used for both positions. |
| Pitchfork | `A1/B1`, then `A2/B2`. |
| Cluster bomb | `A1/B1`, `A1/B2`, `A2/B1`, `A2/B2`. |

## Choosing an attack type

- Choose **Sniper** when investigating one input at a time.
- Choose **Battering ram** when the same candidate must be placed in multiple locations.
- Choose **Pitchfork** when values must remain paired by row.
- Choose **Cluster bomb** when all combinations are required and the input lists are small.

## Operational notes

- Estimate the number of requests before starting.
- Keep payload lists small and relevant.
- Use conservative concurrency and respect rate limits.
- Watch for lockouts, unexpected state changes, and service instability.
- Record the attack type, payload positions, payload sources, and notable responses.
- Burp Community Edition Intruder is throttled compared with Professional Edition.
