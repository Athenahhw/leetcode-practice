# Problem: Ransom Note (LeetCode 383)

## Difficulty
Easy

## Pattern
Hash Map / Frequency Counting（固定長度陣列 `int count[26]` 計數）

## Brute Force Approach
針對 `ransomNote` 的每一個字元，都到 `magazine` 字串裡線性搜尋一次：
* 若找到，就把 `magazine` 裡對應的字元刪掉或標記為已使用（避免重複使用）。
* 若找不到，直接回傳 `False`。
* 時間複雜度：$O(m \cdot n)$，其中 $m$ 與 $n$ 分別為兩個字串的長度。
* 空間複雜度：$O(1)$（若直接修改 `magazine`）。

## Optimized Approach
因為題目限定兩個字串都只包含**小寫英文字母**，可以直接用長度為 26 的整數陣列 `count[26]` 來代替雜湊表，效能更快、空間也固定為常數：
1. 先檢查長度：若 `ransomNote.size() > magazine.size()`，字母一定不夠用，直接回傳 `false`。
2. 建立 `int count[26] = {0}`，走訪 `magazine` 並統計每個字母出現的次數（利用 `c - 'a'` 對應到 `0–25`）。
3. 走訪 `ransomNote` 並扣除對應字母的次數；只要扣完後 `count[c - 'a'] < 0`，代表 `magazine` 的該字母數量不夠，立刻回傳 `false`。
4. 全部扣完都沒出現負數，回傳 `true`。

```cpp
class Solution {
public:
    bool canConstruct(string ransomNote, string magazine) {
        if (ransomNote.size() > magazine.size()) {
            return false;
        }

        int count[26] = {0};

        // 1. 統計 magazine 中每個字母的數量
        for (char c : magazine) {
            count[c - 'a']++;
        }

        // 2. 用 ransomNote 的字母扣掉對應數量
        for (char c : ransomNote) {
            count[c - 'a']--;
            if (count[c - 'a'] < 0) {
                return false;
            }
        }

        return true;
    }
};
```

## Key Insight
這題的本質是判斷「`ransomNote` 每個字母的出現次數，是否都小於或等於 `magazine` 中該字母的出現次數」（跟 `Valid Anagram` 非常像，只是不需要兩邊數量完全相等，只要 `magazine` 夠用即可）。當字元範圍確定是小寫英文字母時，用 **`int count[26]` 陣列搭配 `c - 'a'`** 作為索引，比 `unordered_map` 更省記憶體且無雜湊開銷。

## Complexity
- Time: $O(m + n)$（$m$ 為 `magazine` 長度，$n$ 為 `ransomNote` 長度；實際上因為開頭有檢查 $n \le m$，也可簡寫為 $O(m)$）
- Space: $O(1)$（固定只使用長度為 26 的整數陣列）

## Mistakes
* **減法順序寫反**：誤把 `ransomNote` 加進去、用 `magazine` 扣，會導致條件判斷混亂；應該先存「供應源（`magazine`）」，再用「需求（`ransomNote`）」去扣。
* **忘記檢查 `count[c - 'a'] < 0`**：先扣再判斷小於 `0`（或扣之前判斷 `== 0`）都可以，但漏掉會無法攔截字母不夠用的情況。
* **陣列未初始化**：C++ 的區域陣列若只寫 `int count[26];` 裡面會是垃圾值，務必加上 `= {0}` 初始化為零。

## Edge Cases
* `ransomNote` 長度大於 `magazine`（例如 `ransomNote = "aa", magazine = "a"`）→ 開頭判斷直接回傳 `false`。
* 兩者字母種類相同，但 `magazine` 某個字母數量不足（例如 `ransomNote = "aa", magazine = "ab"`）→ 第二個 `'a'` 扣完會變 `-1`，回傳 `false`。
* `ransomNote` 是 `magazine` 的子集合且 `magazine` 有多餘字元（例如 `ransomNote = "aa", magazine = "aab"`）→ 順利扣完回傳 `true`。

## Review Dates
- 1st Review: 2027-01-01
- 2nd Review: 2027-01-04
- 3rd Review: 2027-01-11

## Mastery Level
- [ ] 1 - 看解答才懂
- [ ] 2 - 能解釋但寫不出來
- [ ] 3 - 有點卡住但能寫出
- [ ] 4 - 獨立流暢寫出
- [ ] 5 - 能向別人清楚教學