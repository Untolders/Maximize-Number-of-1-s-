Given a binary array arr[] containing only 0s and 1s and an integer k, you are allowed to flip at most k 0s to 1s. Find the maximum number of consecutive 1's that can be obtained in the array after performing the operation at most k times.

Examples:
```
Input: arr[] = [1, 0, 1], k = 1
Output: 3
Explanation: By flipping the zero at index 1, we get the longest subarray from index 0 to 2 containing all 1’s.
```
```
Input: arr[] = [1, 0, 0, 1, 0, 1, 0, 1], k = 2
Output: 5
Explanation: By flipping the zeroes at indices 4 and 6, we get the longest subarray from index 3 to 7 containing all 1’s.
```
```
Input: arr[] = [1, 1], k = 2
Output: 2
Explanation: Since the array is already having the max consecutive 1's, hence we dont need to perform any operation. Hence the answer is 2.
```
Constraints:
1 ≤ arr.size() ≤ 105
0 ≤ k ≤ arr.size()
0 ≤ arr[i] ≤ 1

```cpp
class Solution {
  public:
    int maxOnes(vector<int>& arr, int k) {
        int n = arr.size();
        int last_zero = 0;
        int current = 0;
        int ans = 0;
        
        for(int i=0;i<n;i++){
            if(arr[i] == 0)current ++;
            if(current > k){
                while(arr[last_zero] != 0)last_zero ++;
                last_zero++;
                current--;
            }
                ans = max(ans,i-last_zero+1);
        }
        ans = max(ans,n-last_zero);
        return ans;
        
    }
};

```
