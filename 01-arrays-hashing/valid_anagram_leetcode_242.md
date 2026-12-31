# Problem: Valid Anagram (LeetCode 242)

## Difficulty
Easy

## Pattern
Hash Map（字典 / 字元計數）

## Brute Force Approach
將兩個字串各自排序（`sorted(s) == sorted(t)`），直接比較排序後的結果是否完全相同。
* 時間複雜度：$O(n \log n)$（取決於排序演算法）。
* 空間複雜度：$O(n)$ 或 $O(1)$（視語言與排序實作而定）。

## Optimized Approach
1. 先檢查 `len(s) != len(t)`，長度不同直接回傳 `False`。
2. 建立字典 `count = {}`，走訪字串 `s` 並統計每個字元出現的次數：`count[char] = count.get(char, 0) + 1`。
3. 走訪字串 `t` 並逐一扣除次數：若字元不存在於 `count` 或次數已歸零（`count[char] == 0`），立刻回傳 `False`；否則減 1。
4. 全部扣完沒出錯，回傳 `True`。

```python
class Solution(object):
    def isAnagram(self, s, t):
        if len(s) != len(t):
            return False
        
        count = {}
        
        for char in s:
            count[char] = count.get(char, 0) + 1
            
        for char in t:
            if char not in count or count[char] == 0:
                return False
            count[char] -= 1
            
        return True
```

## Key Insight
兩個字串互為字母異位詞（Anagram）的充要條件是：**每個字元出現的種類與頻率完全相同**。使用 Hash Map 不僅能將時間複雜度從排序的 $O(n \log n)$ 降到 $O(n)$，也天然支援 Follow-up 的 **Unicode 字元**（不需受限於長度 26 的英文字母陣列）。

## Complexity
- Time: $O(n)$
- Space: $O(1)$（僅限小寫英文字母，最多 26 個 key） / $O(k)$（若包含 Unicode，$k$ 為不重複字元數）

## Mistakes
* 忘記在開頭先判斷 `len(s) != len(t)`。
* 檢查 `t` 的字元時，只判斷 `char not in count` 而漏掉 `count[char] == 0`（會導致無法偵測 `s = "aab", t = "abb"` 這種同字母但次數不同的情況）。
* 直接寫 `count[char] += 1` 沒有處理 key 不存在的情況，會引發 `KeyError`（應使用 `count.get(char, 0) + 1`）。

## Edge Cases
* 長度不同（例如 `s = "a", t = "ab"`）→ 回傳 `False`。
* 字元種類相同但次數不同（例如 `s = "aab", t = "abb"`）→ 回傳 `False`。
* 單一字元相同或不同（例如 `s = "a", t = "a"` → `True`）。
* 包含 Unicode 或特殊符號（如中文、表情符號）→ 使用 `dict` 可直接支援。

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