# Split-the-Array
class Solution:
    def isPossibleToSplit(self, nums: List[int]) -> bool:
        count=Counter(nums)
        for i,c in count.items():
            if c>2:
                return False
        return True
