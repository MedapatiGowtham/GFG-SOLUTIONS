## 01. Digits in N that Divide it

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/count-digits-in-given-number-n-which-divide-n3331/1?source=explore)

### Problem Description

**Task:** Given a non-negative integer s represented as a string, count the number of digits in s that divide the number represented by s.A digit is considered valid only if it is non-zero and the number represented by s is divisible by that digit.If a digit appears multiple times in s, each occurrence should be counted separately.Examples:Input: s = "35"

#### Examples

##### Example 1

- **Output:**
```text
7
```
- **Explanation:** Every digit in "1122324" divides 1122324. So the answer is 7.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-11 11:40:09
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    public int divisibleByDigits(String s) {
        // code here

        boolean[] divisible = new boolean[10];

        for(int d = 1;d<=9;d++){
            int rem = 0;
            for(int i = 0;i<s.length();i++){
                int digit = s.charAt(i) - '0';
                rem =( rem * 10 + digit) % d;

            }
            if (rem==0){
                divisible[d]=true;
            }
        }

        int count = 0;
        for(int i =0;i<s.length();i++){
            int digit = s.charAt(i) - '0';
            if (digit!=0 && divisible[digit]){
                count++;
            }
        }

        return count;

    }
}
```

*Generated on: 11/12/2026, 11:40:38*