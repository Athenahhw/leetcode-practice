# Problem: Two Sum (LeetCode 1)

## Difficulty
Easy

## Pattern
Hash Map（雜湊表 / `unordered_map`）

## Brute Force Approach
使用雙層迴圈，窮舉所有兩兩相加的組合（`i` 與 `j = i + 1`），檢查是否有 `nums[i] + nums[j] == target`，找到即回傳索引 `{i, j}`。
* 時間複雜度：$O(n^2)$。
* 空間複雜度：$O(1)$。

## Optimized Approach
使用 C++ 的 `unordered_map<int, int>`（key 存**數值**，value 存**索引**），走訪陣列一次（One-pass）：
1. 走訪到 `nums[i]` 時，先計算需要配對的另一半：`complement = target - nums[i]`。
2. 檢查 `complement` 是否已經在 `map` 裡（`map.find(complement) != map.end()`）。
   * 若存在，代表找到答案，直接回傳 `{map[complement], i}`。
3. 若不存在，才將當前的 `{nums[i], i}` 存進 `map` 裡，供後面的數字查表。

```cpp
class Solution {
public:
    vector<int> twoSum(vector<int>& nums, int target) {
        unordered_map<int, int> map; // key: 數值, value: 索引
        
        for (int i = 0; i < nums.size(); i++) {
            int complement = target - nums[i];
            
            // 檢查需要的數字是否已經出現過
            if (map.find(complement) != map.end()) {
                return {map[complement], i};
            }
            
            // 沒找到就把當前數字與索引存入 map
            map[nums[i]] = i;
        }
        
        return {};
    }
};
```

## Key Insight
換個角度思考：不需要用內層迴圈去「找」哪個數字能配對，而是直接算出「需要找的另一半」`complement = target - nums[i]`。搭配雜湊表（`unordered_map`）把平均查詢時間壓縮到 $O(1)$，做到**用空間換取時間**。

## Complexity
- Time: $O(n)$
- Space: $O(n)$

## Mistakes
* **先存再查**：如果在檢查 `complement` 之前就先把 `nums[i]` 存進 `map`，當遇到 `target = 6`、`nums[i] = 3` 時會誤配到自己（違反不能重複使用同一個元素的規定）。
* **Key/Value 存反**：應以「數值」作為 key（方便查詢 `complement`），以「索引」作為 value（方便最後回傳答案）。
* **語言選單不一致**：在 LeetCode 貼上 C++ 程式碼前，記得確認右側編輯器下拉選單已從 Python 切換為 C++。

## Edge Cases
* **重複元素組成答案**（例如 `nums = [3, 3], target = 6`）：因為採「先查再存」，走到索引 `1` 時才會查到索引 `0` 的 `3`，正確回傳 `{0, 1}`。
* **負數或 0**（例如 `nums = [-3, 4, 3, 90], target = 0`）：`complement` 的加減法同樣適用。
* **答案位於陣列最尾端**：會觸發最壞情況，`map` 幾乎存滿所有元素。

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