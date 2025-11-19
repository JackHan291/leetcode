# 二分法
### 根据数学区间[ ] 和[ ) 是否能存在决定缩小范围时的边界
#### 704.二分查找 https://leetcode.cn/problems/binary-search/description/
```Java
    class Solution {
    public int search(int[] nums, int target) {
        // // 左闭右闭
        // int left = 0;
        // int right =nums.length-1;
        // while(left <=right ){
        //     int middle = left + (right-left)/2;
        //     if(nums[middle] > target){
        //         right = middle -1;
        //     }else if(nums[middle] < target){
        //         left = middle +1;
        //     }else{
        //         return middle;
        //     }
        // }
        // return -1;
        // 左闭右开
        int left =0;
        int right = nums.length;
        while(left < right){
            int middle = left + (right-left)/2;
            if(nums[middle] < target){
                left = middle+1;
            }else if(nums[middle] > target){
                right = middle;
            }else{
                return middle;
            }
        }
        return -1;
    }
}
```
时间复杂度 O(log(n))

# 双指针
#### 27. 移除元素 https://leetcode.cn/problems/remove-element/description/
```Java
class Solution {
    public int removeElement(int[] nums, int val) {
        int slow = 0;
        int fast =0;
        while(fast < nums.length){
            if(nums[fast] != val){
                nums[slow] = nums[fast];
                slow ++;
            }
            fast++;
        }
        return slow;
    }
}
```
#### 977. 有序数组的平方 https://leetcode.cn/problems/squares-of-a-sorted-array/description/
```Java
class Solution {
    public int[] sortedSquares(int[] nums) {
        int left = 0;
        int right = nums.length-1;
        int[] res = new int[nums.length];
        int pos = nums.length-1;
        while(left<=right){
            if(nums[left]*nums[left]>nums[right]*nums[right]){
                res[pos]=nums[left] *nums[left];
                left++;
            }else{
                res[pos]=nums[right]*nums[right];
                right--;
            }
            pos--;
        }
            return res;
    }
}
```
##### 今天因为是第一天，项目也比较忙，没有提前看题，没有做额外的题，后面规划早上地铁看视频，额外的题周末补充