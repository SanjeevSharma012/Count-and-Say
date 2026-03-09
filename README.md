Count and Say – Java Solution
📌 Problem

The Count and Say sequence is a sequence of digit strings defined by describing the previous term.

countAndSay(1) = "1"

Each subsequent term describes the previous term.

Example Sequence
n	Sequence
1	1
2	11 (one 1)
3	21 (two 1s)
4	1211 (one 2, one 1)
5	111221 (one 1, one 2, two 1s)

Given an integer n, return the nth term of the sequence.

💡 Approach

Base Case

If n == 1, return "1".

Recursive Step

Call countAndSay(n - 1) to generate the previous term.

Process the Previous String

Use two pointers:

i → start of a group

j → traverse the string

Count Frequency

If characters match → move j.

If characters change:

Calculate frequency freq = j - i

Append freq and the digit to result.

Update i = j.

Handle Last Group

After loop ends, process remaining characters.

⏱ Time Complexity

O(n × m)

n → recursion depth

m → length of generated string

📦 Space Complexity

O(n × m) due to recursion and string creation.

💻 Java Implementation
class Solution {
    public String countAndSay(int n) {
        if(n == 1) return "1";

        String s = countAndSay(n - 1);
        String ans = "";
        int i = 0, j = 0;

        while(j < s.length()){
            if(s.charAt(i) == s.charAt(j)) {
                j++;
            } else {
                int freq = j - i;
                ans += freq;
                ans += s.charAt(i);
                i = j;
            }
        }

        int freq = j - i;
        ans += freq;
        ans += s.charAt(i);

        return ans;
    }
}
🔎 Example
Input
n = 4
Output
1211
Explanation

1 → one 1 → 11

11 → two 1s → 21

21 → one 2, one 1 → 1211

✍️ Author

Sanjeev Sharma.
