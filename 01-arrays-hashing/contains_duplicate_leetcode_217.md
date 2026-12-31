# Problem: Contains Duplicate (LeetCode 217)

## Difficulty
Easy

## Pattern
Hash Set（集合 / 雜湊表）

## Brute Force Approach
使用雙層迴圈，依序把陣列中的每個數字 `nums[i]` 與它後面的所有數字 `nums[j]` 進行兩兩比較，若有相同的值就回傳 `True`，全部比完都沒重複則回傳 `False`。
* 時間複雜度：$O(n^2)$，陣列長度達 $10^5$ 時會超時（TLE）。
* 空間複雜度：$O(1)$。

## Optimized Approach
建立一個空的 `set()`（`seen`）用來記錄已經看過的數字。走訪陣列 `nums` 的每個數字 `num`：
1. 若 `num in seen`，代表重複出現，立刻回傳 `True`。
2. 否則將 `num` 加入 `seen`。
3. 迴圈結束後仍未發現重複，回傳 `False`。

```python
class Solution(object):
    def containsDuplicate(self, nums):
        seen = set()
        for num in nums:
            if num in seen:
                return True
            seen.add(num)
        return False
```

## Key Insight
將原本每次需要 $O(n)$ 搜尋的「是否已經看過？」改用雜湊集合（Hash Set）處理，把單次查詢壓縮到平均 $O(1)$，做到**用空間換取時間**。此外，迴圈遇到重複立即回傳（Early Exit），通常比 `len(set(nums)) != len(nums)` 更快。

## Complexity
- Time: $O(n)$
- Space: $O(n)$

## Mistakes
* 平台預設選擇到 **Python (Python 2)**，導致使用型別提示 `nums: list[int] -> bool` 時出現 `SyntaxError: invalid syntax`。需移除型別提示，或切換語言為 **Python3**。
* 誤用 `list` 而不是 `set` 來儲存已看過的數字，會導致查詢退化成 $O(n)$，整體時間複雜度變成 $O(n^2)$。

## Edge Cases
* 陣列只有 1 個元素（例如 `[1]`）→ 回傳 `False`。
* 包含負數或 0（例如 `[-1, 0, -1]`）→ 回傳 `True`。
* 所有元素皆相同（例如 `[5, 5, 5]`）→ 第 2 個元素就會立刻回傳 `True`。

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