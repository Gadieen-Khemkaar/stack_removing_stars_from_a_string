## 📌 Problem: Remove Stars from a String

Given a string `s`, remove every `' * '` character and the character immediately preceding it. This is equivalent to simulating typing with backspace behavior, where a `'*'` means "delete the character before me".

---

## ✅ Solution Approach

We use a **stack** to simulate the behavior of backspacing:

* Traverse each character in the string.
* If the character is not a star (`'*'`), push it onto the stack.
* If it is a star, pop the top character from the stack (i.e., delete the previous character).
* After traversing the string, pop all characters from the stack and reverse the result to get the final answer.

---

## 💡 Algorithm Steps

1. Initialize an empty stack.
2. Loop over each character in the string:

   * If it's not `'*'`, push it to the stack.
   * If it is `'*'`, pop the top of the stack.
3. Build the final string by popping all characters from the stack and appending them in reverse order.
4. Return the final string.

---

## 🧠 Time and Space Complexity

| Complexity | Value      |
| ---------- | ---------- |
| Time       | O(n)       |
| Space      | O(n) stack |

---

## 🧾 Code

```cpp
#include <iostream>
#include <stack>
#include <string>
using namespace std;

class Solution {
public:
    string removeStars(string s) {
        stack<char> st;
        int n = s.length();
        
        for(int i = 0; i < n; i++) {
            if(s[i] != '*') {
                st.push(s[i]);
            } else {
                st.pop();
            }
        }

        string result = "";
        while(!st.empty()) {
            result = st.top() + result;
            st.pop();
        }

        return result;
    }
};
```

---

## 🧪 Example

**Input:**

```
s = "leet**cod*e"
```

**Output:**

```
"lecoe"
```

**Explanation:**

* Remove `t` and `e` due to the two stars.
* Remove `d` due to the last star.

---

## 📘 Alternative (Optimized Version Using `std::string` as Stack)

```cpp
string removeStars(string s) {
    string result = "";
    for(char c : s) {
        if(c == '*') {
            if(!result.empty()) result.pop_back();
        } else {
            result.push_back(c);
        }
    }
    return result;
}
```



