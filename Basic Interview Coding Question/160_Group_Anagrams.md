# 160 - Group Anagrams Together

## Problem

Given an array of strings, group all anagrams together.

**Example:**
- Input: `["eat", "tea", "tan", "ate", "nat", "bat"]`
- Output: `[["eat", "tea", "ate"], ["tan", "nat"], ["bat"]]`

---

## Logic

1. For each string, sort its characters to create a **key**.
2. All anagrams produce the **same sorted key** (e.g., "eat" → "aet", "tea" → "aet").
3. Use a hash map with the sorted key → list of original strings.
4. Print all groups from the hash map.

---

## Code

### C

```c
#include <stdio.h>
#include <string.h>
#include <stdlib.h>

int cmpChar(const void *a, const void *b) {
    return (*(char *)a - *(char *)b);
}

void getSortedKey(const char *str, char *key) {
    strcpy(key, str);
    qsort(key, strlen(key), sizeof(char), cmpChar);
}

void groupAnagrams(char words[][10], int n) {
    char keys[100][10];
    int visited[100];
    memset(visited, 0, sizeof(visited));

    for (int i = 0; i < n; i++)
        getSortedKey(words[i], keys[i]);

    for (int i = 0; i < n; i++) {
        if (visited[i])
            continue;

        printf("[ %s", words[i]);
        for (int j = i + 1; j < n; j++) {
            if (!visited[j] && strcmp(keys[i], keys[j]) == 0) {
                printf(", %s", words[j]);
                visited[j] = 1;
            }
        }
        printf(" ]\n");
    }
}

int main() {
    char words[][10] = {"eat", "tea", "tan", "ate", "nat", "bat"};
    int n = 6;

    groupAnagrams(words, n);

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <unordered_map>
#include <vector>
#include <algorithm>
using namespace std;

vector<vector<string>> groupAnagrams(vector<string>& strs) {
    unordered_map<string, vector<string>> mp;

    for (string& s : strs) {
        string key = s;
        sort(key.begin(), key.end());
        mp[key].push_back(s);
    }

    vector<vector<string>> result;
    for (auto& pair : mp)
        result.push_back(pair.second);

    return result;
}

int main() {
    vector<string> strs = {"eat", "tea", "tan", "ate", "nat", "bat"};

    vector<vector<string>> groups = groupAnagrams(strs);

    for (auto& group : groups) {
        cout << "[ ";
        for (int i = 0; i < group.size(); i++) {
            cout << group[i];
            if (i < group.size() - 1) cout << ", ";
        }
        cout << " ]" << endl;
    }

    return 0;
}
```

### Python

```python
from collections import defaultdict

def group_anagrams(strs):
    groups = defaultdict(list)

    for s in strs:
        key = ''.join(sorted(s))
        groups[key].append(s)

    return list(groups.values())

strs = ["eat", "tea", "tan", "ate", "nat", "bat"]

result = group_anagrams(strs)
for group in result:
    print(group)
```

---

## Sample Output

```
['eat', 'tea', 'ate']
['tan', 'nat']
['bat']
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| Per String | O(k log k) | — |
| Overall | O(n × k log k) | O(n × k) |

> Where `n` = number of strings and `k` = max length of a string.  
> Sorting each string takes O(k log k). HashMap grouping is O(1) per insertion.

---

[⬅ Back to Index](0-index.md)
