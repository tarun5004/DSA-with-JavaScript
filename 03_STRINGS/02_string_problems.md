# 📌 String Problems — Solved

## Problem 1: Anagram Check
**Genpact, Rubico — Common Question!**

Two strings **anagram** hain agar unke characters rearrange karke ek dusra ban sake.
"listen" ↔ "silent" ✅

```javascript
// Method 1: Sort & Compare — O(n log n)
function isAnagram(s1, s2) {
  if (s1.length !== s2.length) return false;
  return s1.split("").sort().join("") === s2.split("").sort().join("");
}

// Method 2: Frequency Map — O(n) ✅ Better
function isAnagramOptimal(s1, s2) {
  if (s1.length !== s2.length) return false;
  let freq = {};
  
  for (let char of s1) freq[char] = (freq[char] || 0) + 1;
  for (let char of s2) {
    if (!freq[char]) return false;
    freq[char]--;
  }
  return true;
}

console.log(isAnagramOptimal("listen", "silent")); // true
console.log(isAnagramOptimal("hello", "world"));   // false
```

---

## Problem 2: First Non-Repeating Character
**Amazon, TCS — Classic**

```javascript
function firstNonRepeating(str) {
  let freq = {};
  for (let char of str) freq[char] = (freq[char] || 0) + 1;
  
  for (let char of str) {
    if (freq[char] === 1) return char;
  }
  return null;
}

console.log(firstNonRepeating("aabccbd")); // "d"
// Time: O(n), Space: O(n)
```

---

## Problem 3: Count Vowels & Consonants
```javascript
function countVowelsConsonants(str) {
  let vowels = 0, consonants = 0;
  str = str.toLowerCase();
  
  for (let char of str) {
    if (/[a-z]/.test(char)) {
      if ("aeiou".includes(char)) vowels++;
      else consonants++;
    }
  }
  return { vowels, consonants };
}

console.log(countVowelsConsonants("Hello World")); // { vowels: 3, consonants: 7 }
```

---

## Problem 4: Longest Substring Without Repeating Characters
**LeetCode Classic — Medium Level**

```javascript
function lengthOfLongestSubstring(s) {
  let set = new Set();
  let left = 0, maxLen = 0;
  
  for (let right = 0; right < s.length; right++) {
    while (set.has(s[right])) {
      set.delete(s[left]);
      left++;
    }
    set.add(s[right]);
    maxLen = Math.max(maxLen, right - left + 1);
  }
  
  return maxLen;
}

console.log(lengthOfLongestSubstring("abcabcbb")); // 3 ("abc")
// Time: O(n), Space: O(n) — Sliding Window!
```

---

## Problem 5: String Compression
```javascript
function compress(str) {
  let result = "";
  let count = 1;
  
  for (let i = 0; i < str.length; i++) {
    if (str[i] === str[i + 1]) {
      count++;
    } else {
      result += str[i] + (count > 1 ? count : "");
      count = 1;
    }
  }
  
  return result.length < str.length ? result : str;
}

console.log(compress("aabcccccaaa")); // "a2bc5a3"
```

---

## Problem 6: Reverse Words in a String
```javascript
function reverseWords(str) {
  return str.trim().split(/\s+/).reverse().join(" ");
}

console.log(reverseWords("  Hello World  JS  ")); // "JS World Hello"
// Time: O(n), Space: O(n)
```

---

## 🏋️ Self Practice
1. Check if string is a **rotation** of another ("abcd" → "cdab")
2. Find **all permutations** of a string
3. **Longest palindromic substring** find karo
4. Count frequency of each character using **Map**

---

> ⏭️ **Next:** [03_mcq.md](./03_mcq.md) — String MCQs!
