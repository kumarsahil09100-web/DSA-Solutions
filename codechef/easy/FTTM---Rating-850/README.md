# FTTM - Rating 850

![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green)

## Problem

_Description not available._

## Solution

**Language:** Python  
**Runtime:** N/A  
**Memory:** N/A  
**Submitted:** 2026-12-01T17:26:57.938Z  

```py
# cook your dish here
s = input()
s = s.lower()
freq  = {}
for ch in s:
    if ch.isalpha():
        freq[ch]=freq.get(ch,0)+1
ans = min(freq,key = lambda x :(-freq[x],x))
print(ans)
    
```

---

[View on CodeChef](https://www.codechef.com/problems/FTTM)