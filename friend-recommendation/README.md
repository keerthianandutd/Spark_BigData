# Friend Recommendation using Mutual Friends

Given a list of users and their existing friends, this project recommends new friends based on mutual connections — the more mutual friends two non-friends share, the higher they're ranked.

## Files
- `Friend_Recommendation_using_Mutual_Friends.ipynb` — main notebook
- `data/FriendList.txt` — tab-separated `UserID <TAB> comma-separated friend IDs`, ~50k users

## Approach
1. Parse `UserID -> [Friends]` into a flat `(UserID, Friend)` pair table.
2. Self-join the pair table to find friends-of-friends (mutual connections).
3. Count mutual friends per candidate pair.
4. Exclude people who are already friends (`left_anti` join).
5. Rank candidates per user by mutual friend count and return the top 10 recommendations.

## Running
```bash
jupyter notebook Friend_Recommendation_using_Mutual_Friends.ipynb
```
Make sure `data/FriendList.txt` is present relative to the notebook (already set up if you clone this repo as-is).

## Output
For each user, a ranked list of the top 10 recommended friends, ordered by descending mutual-friend count.