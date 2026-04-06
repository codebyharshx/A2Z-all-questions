# A2Z DSA Sheet - All Questions & Solutions

**Total Questions: 369**

---


## 01.Arrays

### 1.Easy

#### 01.Largest_element_in_array

```cpp
/*
QUESTION:-
Given an array A[] of size n. The task is to find the largest element in it.

Example:

Input:
n = 5
A[] = {1, 8, 7, 56, 90}
Output:
90
Explanation:
The largest element of given array is 90
*/

/*
APPROACH:-
-> Intialize the ans with starting element
-> Traverse the entire array and update the ans if the element is greater then ans
-> Finally, return the ans
*/

// CODE:-
int largest(int arr[], int n)
{
    int ans = arr[0];
    for (int i = 1; i < n; i++)
    {
        if (arr[i] > ans)
            ans = arr[i];
    }
    return ans;
}

// TIME COMPLEXITY = O(N)
// SPACE COMPLEXITY = O(0)```

#### 02.Second_largest_element_in_array

```cpp
/*
QUESTION:-
Given an array Arr of size N, print second largest distinct element from an array.

Example:

Input:
N = 6
Arr[] = {12, 35, 1, 10, 34, 1}
Output: 34
Explanation: The largest element of the
array is 35 and the second largest element
is 34.
*/

/*
APPROACH
-> If the current element is larger than ‘large’ then update second_large and large variables
-> Else if the current element is larger than ‘second_large’ then we update the variable second_large.
-> Once we traverse the entire array, we would find the second largest element in the variable second_large.
*/

// CODE:-
int print2largest(int arr[], int n)
{
    int prev = -1, curr = arr[0];
    for (int i = 1; i < n; i++)
    {
        if (arr[i] > curr)
        {
            prev = curr;
            curr = arr[i];
        }
        else if (arr[i] > prev && arr[i] != curr)
            prev = arr[i];
    }
    return prev;
}

// TIME COMPLEXITY = O(N)
// SPACE COMPLEXITY = O(0)```

#### 03.Check_if_array_is_sorted_and_rotated

```cpp
/*
QUESTION:-
Given an array nums, return true if the array was originally sorted in non-decreasing order, then rotated some number of positions (including zero). Otherwise, return false.
There may be duplicates in the original array.
Example 1:

Input: nums = [3,4,5,1,2]
Output: true
Explanation: [1,2,3,4,5] is the original sorted array.
You can rotate the array by x = 3 positions to begin on the the element of value 3: [3,4,5,1,2].
Example 2:

Input: nums = [2,1,3,4]
Output: false
Explanation: There is no sorted array once rotated that can make nums.

*/

/*
APPROACH:-
Compare all neignbour elements (a,b) in A,
the case of a > b can happen at most once.

Note that the first element and the last element are also connected.

If all a <= b, A is already sorted so answer is true.
If all a <= b but only one a > b, and the first element is greater than equal to last element
we can rotate and make b the first element so answer is true.
Other case, return false.
*/

// CODE:-
bool check(vector<int> &nums)
{
    int cnt = 0;
    int n = nums.size();
    for (int i = 0; i < n - 1; i++)
    {
        if (nums[i] > nums[i + 1])
            cnt++;
    }
    if (cnt == 0)
        return true;
    else if (cnt == 1 && nums[0] >= nums[n - 1])
        return true;
    return false;
}

// TIME COMPLEXITY = O(N)
// SPACE COMPLEXITY = O(0)
```

#### 04.Remove_duplicates_from_sorted_array

```cpp
/*
QUESTION:-

Given an integer array nums sorted in non-decreasing order, remove the duplicates in-place such that each unique element appears only once. The relative order of the elements should be kept the same. Then return the number of unique elements in nums.
Consider the number of unique elements of nums to be k, to get accepted, you need to do the following things:
Change the array nums such that the first k elements of nums contain the unique elements in the order they were present in nums initially. The remaining elements of nums are not important as well as the size of nums.
Return k.

Example 1:

Input: nums = [1,1,2]
Output: 2, nums = [1,2,_]
Explanation: Your function should return k = 2, with the first two elements of nums being 1 and 2 respectively.
It does not matter what you leave beyond the returned k (hence they are underscores).
Example 2:

Input: nums = [0,0,1,1,1,2,2,3,3,4]
Output: 5, nums = [0,1,2,3,4,_,_,_,_,_]
Explanation: Your function should return k = 5, with the first five elements of nums being 0, 1, 2, 3, and 4 respectively.
It does not matter what you leave beyond the returned k (hence they are underscores).
*/

/*
APPROACH:-
-> The idea, is to use keep a pointer k which signifies that upto here the array is sorted
-> Now travese the entire array and if arr[k]!=arr[j] that is arr[j] is a unique value hence it should be included
   so increment the k and swap arr[k] with arr[j]
-> Return k+1, +1 is because of 0 based indexing
*/

// CODE:-
int removeDuplicates(vector<int> &nums)
{
    int k = 0; // upto k array contains unique elements
    for (int j = 1; j < nums.size(); j++)
    {
        if (nums[k] != nums[j])
        {
            k++;
            swap(nums[k], nums[j]);
        }
    }
    return k + 1;
}

// TIME COMPLEXITY = O(N)
// SPACE COMPLEXITY = O(0)```

#### 05.Rotate_array_left_by_1place

```cpp
/*
QUESTION:-
Given an array "ARR' containing 'N' elements, rotate this array Left by once means to shift all elements by one place to the left and move the first element to the last position in the array.

Example:
Input: 'N' 5, 'ARR' = [1, 2, 3, 4, 5]
Output: [2, 3, 4, 5, 1]

Explanation:
We moved the 2nd element to the 1st position and 3rd element to the 2nd position and 4th element to the 3rd position and 5th element to the 4th position and move oth element to the 5th position.
*/

/*
APPROACH:-
-> By observing we can the ans is the arr where arr[i] = arr[i+1] and at last place we will have arr[0]
-> Before traversing store the arr[0] in temp and then traverse the array and make arr[i] = arr[i+1]
-> Make arr[n-1] = arr[0], where n is the size of the array
*/

// CODE:-
vector<int> rotateArray(vector<int> &arr, int n)
{
    int temp = arr[0];
    for (int i = 0; i < n - 1; i++)
    {
        arr[i] = arr[i + 1];
    }
    arr[n - 1] = temp;

    return arr;
}

// TIME COMPLEXITY = O(N)
// SPACE COMPLEXITY = O(0)```

#### 06.Rotate_array_left&right_by_k_places

```cpp
/*
QUESTION:-

Given an integer array nums, rotate the array to the right by k steps, where k is non-negative.

Example 1:

Input: nums = [1,2,3,4,5,6,7], k = 3
Output: [5,6,7,1,2,3,4]
Explanation:
rotate 1 steps to the right: [7,1,2,3,4,5,6]
rotate 2 steps to the right: [6,7,1,2,3,4,5]
rotate 3 steps to the right: [5,6,7,1,2,3,4]
Example 2:

Input: nums = [-1,-100,3,99], k = 2
Output: [3,99,-1,-100]
Explanation:
rotate 1 steps to the right: [99,-1,-100,3]
rotate 2 steps to the right: [3,99,-1,-100]
*/

/*
APPROACH:-
To rotate the array k places to right follow below steps
-> Reverse first n-k elements
-> Reverse last k elements
-> Reverse the entire array

To rotate the array k places to left follow below steps
-> Reverse first k elements
-> Reverse last n-k elements
-> Reverse the entire array
*/

// CODE:-

// RIGHT ROATATE:-
void rightRotate(int arr[], int n, int k)
{
    k = k % n; // to keep k within the range
    reverse(arr, arr + (n - k));
    reverse(arr + (n - k), arr + n);
    reverse(arr, arr + n);
}

// LEFT ROATATE:-
void leftRotate(int arr[], int n, int k)
{
    k = k % n; // to keep k within the range
    reverse(arr, arr + k);
    reverse(arr + k, arr + n);
    reverse(arr, arr + n);
}

// TIME COMPLEXITY = O(N)
// SPACE COMPLEXITY = O(0)```

#### 07.Move_0's_to_end

```cpp
/*
QUESTION:-
Given an integer array nums, move all 0's to the end of it while maintaining the relative order of the non-zero elements.

Note that you must do this in-place without making a copy of the array.

Example 1:

Input: nums = [0,1,0,3,12]
Output: [1,3,12,0,0]
Example 2:

Input: nums = [0]
Output: [0]
*/

/*
APPROACH:-
-> The idea is while traversing the array if we found any zero then we have to swap it with next non-zero
*/

// CODE:-
// function to find the next non-zero element
int next_nonzero(vector<int> &a, int &j)
{
    while (j < a.size())
    {
        if (a[j] != 0)
            return j;
        j++;
    }
    return -1;
}
void moveZeroes(vector<int> &nums)
{
    int j = -1; // is to find the next non zero element
    // i signifies that upto here all elements are non-zero
    for (int i = 0; i < nums.size(); i++)
    {
        if (nums[i] != 0)
            continue;
        if (j == -1)
            j = i + 1;
        int nxt_non0 = next_nonzero(nums, j);
        if (nxt_non0 == -1)
            return;
        swap(nums[i], nums[nxt_non0]);
    }
}

// TIME COMPLEXITY = O(N) (as we moving j throught the array only once)
// SPACE COMPLEXITY = O(0)```

#### 08.Linear_search

```cpp
/*
I don't think anyone needs it's solution. The idea is to traverse the array using loop and when the element
is equal to k return the same
*/```

#### 09.Union_of_2_sorted_arrays

```cpp
/*
QUESTION:-
Union of two arrays can be defined as the common and distinct elements in the two arrays.
Given two sorted arrays of size n and m respectively, find their union.


Example 1:

Input:
n = 5, arr1[] = {1, 2, 3, 4, 5}
m = 3, arr2 [] = {1, 2, 3}
Output: 1 2 3 4 5
Explanation: Distinct elements including
both the arrays are: 1 2 3 4 5.


Example 2:

Input:
n = 5, arr1[] = {2, 2, 3, 4, 5}
m = 5, arr2[] = {1, 1, 2, 3, 4}
Output: 1 2 3 4 5
Explanation: Distinct elements including
both the arrays are: 1 2 3 4 5.
*/

/*
APPROACH:-
-> Take two pointer i and j where i is for arr1 and j is for arr2 and traverse
-> While travsersing 3 cases arises
    -> arr1[ i ] == arr2[ j ]
        Here we found a common element, so insert only one element in the union.
        Let’s insert arr[i] in union and whenever we insert element we increment pointer while pointer is not equal to the inserted element
    -> arr1[i]<arr2[j]
        Here insert arr[i]
    -> arr1[i]>arr2[j]
        Here insert arr2[j]
-> Now check if elements of any array is left to traverse then traverse that array
*/

// CODE:-
vector<int> findUnion(int arr1[], int arr2[], int n, int m)
{
    int i = 0; // i to keep track in arr1
    int j = 0; // j to keep track in arr2
    vector<int> ans;

    while (i < n && j < m)
    {

        if (arr1[i] < arr2[j])
        {
            ans.push_back(arr1[i++]);
            while (i < n && arr1[i] == arr1[i - 1])
                i++;
        }
        else if (arr2[j] < arr1[i])
        {
            ans.push_back(arr2[j++]);
            while (j < m && arr2[j] == arr2[j - 1])
                j++;
        }
        // means arr1[i] = arr2[j] in that case we can insert anyone
        else
        {
            ans.push_back(arr1[i++]);
            j++;
            while (i < n && arr1[i] == arr1[i - 1])
                i++;
            while (j < m && arr2[j] == arr2[j - 1])
                j++;
        }
    }

    while (i < n)
    {
        ans.push_back(arr1[i++]);
        while (i < n && arr1[i] == arr1[i - 1])
            i++;
    }
    while (j < m)
    {
        ans.push_back(arr2[j++]);
        while (j < m && arr2[j] == arr2[j - 1])
            j++;
    }

    return ans;
}

// TIME COMPLEXITY = O(N+M)
// SPACE COMPLEXITY = O(0)```

#### 10.Missing_number

```cpp
/*
QUESTION:-
Given an array nums containing n distinct numbers in the range [0, n], return the only number in the range that is missing from the array.

Example 1:

Input: nums = [3,0,1]
Output: 2
Explanation: n = 3 since there are 3 numbers, so all numbers are in the range [0,3]. 2 is the missing number in the range since it does not appear in nums.
Example 2:

Input: nums = [0,1]
Output: 2
Explanation: n = 2 since there are 2 numbers, so all numbers are in the range [0,2]. 2 is the missing number in the range since it does not appear in nums.
*/

/*
APPROACH:-
-> Calculate the optimum sum i.e. sum when all elements were present
-> Calculate the actual array's sum
-> Return the optimum sum - actual sum
*/

// CODE:-
int missingNumber(vector<int> &nums)
{
    int n = nums.size();
    long long optimum_sum = (n * (n + 1)) / 2; // the sum if no number is absent
    long long actual_sum = 0;
    for (auto it : nums)
    {
        actual_sum += it;
    }
    return optimum_sum - actual_sum;
}

// TIME COMPLEXITY = O(N)
// SPACE COMPLEXITY = O(0)```

#### 11.Max_consecutive_1's

```cpp
/*
QUESTION:-
Given an array nums containing n distinct numbers in the range [0, n], return the only number in the range that is missing from the array.

Example 1:

Input: nums = [3,0,1]
Output: 2
Explanation: n = 3 since there are 3 numbers, so all numbers are in the range [0,3]. 2 is the missing number in the range since it does not appear in nums.
Example 2:

Input: nums = [0,1]
Output: 2
Explanation: n = 2 since there are 2 numbers, so all numbers are in the range [0,2]. 2 is the missing number in the range since it does not appear in nums.
*/

/*
APPROACH:-
-> Traverse the entire array and within it run a loop while element's are equal to 1 and store the count
-> Update the ans as max(ans,cnt)
*/

// CODE:-
int findMaxConsecutiveOnes(vector<int> &nums)
{
    int ans = 0;
    for (int i = 0; i < nums.size(); i++)
    {
        int cnt = 0; // to store the count of consecutive 1's
        while (i < nums.size() && nums[i] == 1)
        {
            cnt++;
            i++;
        }
        ans = max(ans, cnt);
    }
    return ans;
}

// TIME COMPLEXITY = O(N)
// SPACE COMPLEXITY = O(0)
```

#### 12.Longest_subarray_with_given_sum

```cpp
/*
QUESTION:-
You are given an array 'A' of size 'N' and an integer 'K'. You need to print the length of the longest subarray of array 'A' whose sum = 'K'.
Example:
Input: 'N' = 7 'K' = 3
'A' = [1, 2, 3, 1, 1, 1, 1]
Output: 3
Explanation: Subarrays whose sum = '3' are:
[1, 2], [3], [1, 1, 1], [1, 1, 1]
Here, the length of the longest subarray is 3, which is our final answer.
*/

/*
APPROACH:-
-> Use sliding window approach using two pointers start and end
-> Run a loop to traverse the entire array add from end and subtract from start when sum>k
-> If sum==k then, update the ans now, window size = end-start+1
*/

// CODE:-
int longestSubarrayWithSumK(vector<int> a, long long k)
{
    int start = 0;
    int ans = 0;
    long long sum = 0;
    int n = a.size();

    for (int end = 0; end < n; end++)
    {
        sum += a[end];
        while (sum > k)
        {
            sum -= a[start];
            start++;
        }
        if (sum == k)
        {
            ans = max(ans, end - start + 1);
        }
    }
    return ans;
}

// TIME COMPLEXITY = O(N)
// SPACE COMPLEXITY = O(0)```

#### 13.Find_element_present_only_once

```cpp
/*
QUESTION:-
Given a non-empty array of integers nums, every element appears twice except for one. Find that single one.
You must implement a solution with a linear runtime complexity and use only constant extra space.


Example 1:
Input: nums = [2,2,1]
Output: 1

Example 2:
Input: nums = [4,1,2,1,2]
Output: 4
*/

/*
APPROACH:-
-> We can use XOR operation as we know xor cancles out the same elements
-> Intial xr=0 then traverse the entire array and xor each element with xr
-> Since only one element is present once and all other are present twice so the remaining element would be the
    one which is present only once cause all other gets cancels out
*/

// CODE:-
int singleNumber(vector<int> &nums)
{
    int xr = 0;
    for (int i = 0; i < nums.size(); i++)
    {
        xr = nums[i] ^ xr;
    }
    return xr;
}

// TIME COMPLEXITY = O(N)
// SPACE COMPLEXITY = O(0)```

### 2.Medium

#### 01.2_sum_problem

```cpp
/*
QUESITON:-
Given an array of integers nums and an integer target, return indices of the two numbers such that they add up to target.
You may assume that each input would have exactly one solution, and you may not use the same element twice.
You can return the answer in any order.

Example 1:

Input: nums = [2,7,11,15], target = 9
Output: [0,1]
Explanation: Because nums[0] + nums[1] == 9, we return [0, 1].
Example 2:

Input: nums = [3,2,4], target = 6
Output: [1,2]
*/

/*
Approach:

-> Create an empty map to store the elements and their corresponding indices.
>  Iterate through the input array, nums, and for each element:
    Calculate the complement by subtracting the current element from the target value.
    Check if the complement exists in the map.
    If the complement exists, return the indices of the current element and the complement.
    If the complement does not exist, add the current element and its index to the map.
-> If no solution is found, return an empty vector or a message indicating no solution exists.
*/

// CODE:-
vector<int> twoSum(vector<int> &nums, int target)
{
    unordered_map<int, int> mp;
    for (int i = 0; i < nums.size(); i++)
    {
        int remain = target - nums[i];
        if (mp.find(remain) != mp.end() && mp[remain] != i)
            return {i, mp[remain]};
        mp[nums[i]] = i;
    }
    return {-1, -1};
    // If the question asks to just return whether pair exists or not, not the indexes in that case we can sort and easily find the pair sum without extra space
}

// TIME COMPLEXITY = O(N)
// SPACE COMPLEXITY = O(N)```

#### 02.Sort_0_1_2

```cpp
/*
QUESTION:-
Given an array nums with n objects colored red, white, or blue, sort them in-place so that objects of the same color are adjacent, with the colors in the order red, white, and blue.
We will use the integers 0, 1, and 2 to represent the color red, white, and blue, respectively.
You must solve this problem without using the library's sort function.

Example 1:

Input: nums = [2,0,2,1,1,0]
Output: [0,0,1,1,2,2]

Example 2:

Input: nums = [2,0,1]
Output: [0,1,2]
*/

/*
APPROACH:-
-> Initialize three pointers: low at the beginning of the array, mid at the beginning of the array, and high at the end of the array.
-> Iterate through the array while the mid pointer is less than or equal to the high pointer:
1. If the current element at the mid pointer is 0 (red), we swap it with the element at the low pointer and increment both low and mid pointers. This ensures that red elements are moved to the left side of the array.
2. If the current element at the mid pointer is 1 (white), we simply increment the mid pointer. This keeps white elements in the middle of the array.
3. If the current element at the mid pointer is 2 (blue), we swap it with the element at the high pointer and decrement the high pointer. This ensures that blue elements are moved to the right side of the array.

Repeat step 2 until the mid pointer crosses the high pointer.
At the end of the algorithm, the array will be sorted in the desired order.
*/

// CODE:-
void sortColors(vector<int> &nums)
{
    int low = 0, mid = 0, high = nums.size() - 1;
    while (mid <= high)
    {
        if (nums[mid] == 0)
            swap(nums[mid++], nums[low++]);
        else if (nums[mid] == 1)
            mid++;
        else
            swap(nums[mid], nums[high--]);
    }
}

// TIME COMPLEXITY = O(N)
// SPACE COMPLEXITY = O(0)```

#### 03.Majority_element

```cpp
/*
QUESTION:-
Given an array nums of size n, return the majority element.
The majority element is the element that appears more than ⌊n / 2⌋ times. You may assume that the majority element always exists in the array.

Example 1:

Input: nums = [3,2,3]
Output: 3

Example 2:

Input: nums = [2,2,1,1,1,2,2]
Output: 2
*/

/*
APROACH:-
-> Initialize two variables: candidate and count. Set candidate to the first element of the array, and count to 1.
-> Iterate through the array starting from the second element:
    If the current element is equal to the candidate, increment the count by 1.
    If the current element is different from the candidate, decrement the count by 1.
    If the count becomes 0, update the candidate to the current element and set the count to 1 again.
-> After the iteration, the candidate variable will hold the majority element.
Return the candidate as the result.
*/

// CODE:-
int majorityElement(vector<int> &nums)
{
    int candidate = nums[0];
    int vote = 1;
    for (int i = 1; i < nums.size(); i++)
    {
        if (vote <= 0)
            candidate = nums[i];
        if (nums[i] == candidate)
            vote++;
        else
            vote--;
    }
    return candidate;
}

// TIME COMPLEXITY = O(N)
// SPACE COMPLEXITY = O(0)```

#### 04.Kadane's_algorithm

```cpp
/*
QUESTION:-
Given an integer array nums, find the subarray with the largest sum, and return its sum.

Example 1:

Input: nums = [-2,1,-3,4,-1,2,1,-5,4]
Output: 6
Explanation: The subarray [4,-1,2,1] has the largest sum 6.

Example 2:

Input: nums = [1]
Output: 1
Explanation: The subarray [1] has the largest sum 1.
*/

/*
APPROACH:-
-> Initialize two variables: maxSum and currentSum. Set both variables to the first element of the array.
-> Iterate through the array starting from the second element:
    Update currentSum by adding the current element to it.
    If currentSum becomes negative, reset it to 0. This step ensures that we consider only the subarrays with positive sums.
    Update maxSum by taking the maximum value between maxSum and currentSum. This keeps track of the maximum subarray sum encountered so far.
-> After the iteration, the maxSum variable will hold the largest sum of any subarray.
-> Return the maxSum as the result.
*/

// CODE:-
int maxSubArray(vector<int> &nums)
{
    int curr_sum = 0;
    int ans = INT_MIN;
    for (int i = 0; i < nums.size(); i++)
    {
        curr_sum += nums[i];
        ans = max(ans, curr_sum);
        if (curr_sum < 0)
            curr_sum = 0;
    }
    return ans;
}

// TIME COMPLEXITY = O(N)
// SPACE COMPLEXITY = O(0)```

#### 05.Number_of_subarray_sum_equal_k

```cpp
/*
QUESTION:
Given an array of integers nums and an integer k, return the total number of subarrays whose sum equals to k.

Example:
Input: nums = [1,1,1], k = 2
Output: 2

APPROACH:
To find the total number of subarrays with sum equal to k, we can use the technique of prefix sum along with a hashmap.
1. Initialize a variable `count` to keep track of the count of subarrays with sum equal to k.
2. Initialize a variable `prefixSum` to keep track of the prefix sum while iterating through the array.
3. Initialize a hashmap `sumCount` to store the frequency of prefix sums encountered so far.
4. Set the initial prefix sum to 0 and set its count to 1 in the `sumCount` hashmap.
5. Iterate through the array and update the prefix sum by adding each element.
6. Check if the current prefix sum minus k exists in the `sumCount` hashmap. If it does, add the count of that prefix sum to the `count` variable.
7. Increment the count of the current prefix sum in the `sumCount` hashmap.
8. Finally, return the `count` variable as the total number of subarrays with sum equal to k.

CODE:
*/

int subarraySum(vector<int> &nums, int k)
{
    int pref_sum = 0;
    unordered_map<int, int> mp;
    int ans = 0;

    for (int i = 0; i < nums.size(); i++)
    {
        pref_sum += nums[i];

        if (pref_sum == k)
            ans++;

        if (mp.find(pref_sum - k) != mp.end())
        {
            ans += mp[pref_sum - k];
        }

        mp[pref_sum]++;
    }

    return ans;
}

/*
TIME COMPLEXITY: O(n), where n is the size of the input array nums.
SPACE COMPLEXITY: O(n), as we are using a hashmap to store the prefix sums and their corresponding counts.
*/
```

#### 06.Stock_buy_sell

```cpp
/*
QUESTION:-
You are given an array prices where prices[i] is the price of a given stock on the ith day.
You want to maximize your profit by choosing a single day to buy one stock and choosing a different day in the future to sell that stock.
Return the maximum profit you can achieve from this transaction. If you cannot achieve any profit, return 0.

Example 1:

Input: prices = [7,1,5,3,6,4]
Output: 5
Explanation: Buy on day 2 (price = 1) and sell on day 5 (price = 6), profit = 6-1 = 5.
Note that buying on day 2 and selling on day 1 is not allowed because you must buy before you sell.

Example 2:

Input: prices = [7,6,4,3,1]
Output: 0
Explanation: In this case, no transactions are done and the max profit = 0.
*/

/*
APPROACH:-
Initialize two variables: min_price and max_profit.

-> min_price = minimum price in the array.
-> max_profit = 0.

Iterate through the array, and for each price:

-> Update min_price to the minimum price seen so far.
-> Update max_profit to the maximum profit seen so far, or the current price minus min_price, whichever is greater.

Return max_profit.
*/

// CODE:-
int maxProfit(vector<int> &prices)
{
    int minprice = prices[0];
    int ans = 0;
    for (int i = 1; i < prices.size(); i++)
    {
        ans = max(ans, prices[i] - minprice);
        minprice = min(minprice, prices[i]);
    }
    return ans;
}

// TIME COMPLEXITY = O(N)
// SPACE COMPLEXITY = O(0)```

#### 07.Rearange_elements_by_sign

```cpp
/*
QUESTION:-
You are given a 0-indexed integer array nums of even length consisting of an equal number of positive and negative integers.
You should rearrange the elements of nums such that the modified array follows the given conditions:
Every consecutive pair of integers have opposite signs.
For all integers with the same sign, the order in which they were present in nums is preserved.
The rearranged array begins with a positive integer.
Return the modified array after rearranging the elements to satisfy the aforementioned conditions.


Example 1:

Input: nums = [3,1,-2,-5,2,-4]
Output: [3,-2,1,-5,2,-4]
Explanation:
The positive integers in nums are [3,1,2]. The negative integers are [-2,-5,-4].
The only possible way to rearrange them such that they satisfy all conditions is [3,-2,1,-5,2,-4].
Other ways such as [1,-2,2,-5,3,-4], [3,1,2,-2,-5,-4], [-2,3,-5,1,-4,2] are incorrect because they do not satisfy one or more conditions.
*/

/*
APPROACH:-
Initialize two pointers, pos_ptr and neg_ptr. pos_ptr will point to the first positive integer in the array, and neg_ptr will point to the first negative integer in the array.
Iterate over the array.
If the current integer is positive, swap it with the element at neg_ptr.
Increment pos_ptr by 1.
Increment neg_ptr by 1.
Repeat steps 3-5 until the end of the array is reached.
The array will now be rearranged such that every consecutive pair of integers have opposite signs.
*/

// CODE:-
vector<int> rearrangeArray(vector<int> &nums)
{
    int i = 0; // for +ve integers
    int j = 1; // for -ve integers
    vector<int> ans(nums.size());
    for (int k = 0; k < nums.size(); k++)
    {
        if (nums[k] >= 0)
        {
            ans[i] = nums[k];
            i += 2;
        }
        else
        {
            ans[j] = nums[k];
            j += 2;
        }
    }
    return ans;
}

// TIME COMPLEXITY = O(N)
// SPACE COMPLEXITY = O(0)```

#### 08.Next_permutation

```cpp
/*
QUESTION:-

A permutation of an array of integers is an arrangement of its members into a sequence or linear order.

For example, for arr = [1,2,3], the following are all the permutations of arr: [1,2,3], [1,3,2], [2, 1, 3], [2, 3, 1], [3,1,2], [3,2,1].
The next permutation of an array of integers is the next lexicographically greater permutation of its integer. More formally, if all the permutations of the array are sorted in one container according to their lexicographical order, then the next permutation of that array is the permutation that follows it in the sorted container. If such arrangement is not possible, the array must be rearranged as the lowest possible order (i.e., sorted in ascending order).

For example, the next permutation of arr = [1,2,3] is [1,3,2].
Similarly, the next permutation of arr = [2,3,1] is [3,1,2].
While the next permutation of arr = [3,2,1] is [1,2,3] because [3,2,1] does not have a lexicographical larger rearrangement.

Given an array of integers nums, find the next permutation of nums.

The replacement must be in place and use only constant extra memory.

Example 1:
Input: nums = [1,2,3]
Output: [1,3,2]
*/

/*
APPROACH:-

To find the next permutation of an array, we can follow these steps:

1. Find the first index `i` from the right such that `nums[i] < nums[i+1]`. This is the first element that needs to be swapped.
2. Find the first index `j` from the right such that `nums[j] > nums[i]`. This is the element that will replace `nums[i]`.
3. Swap `nums[i]` and `nums[j]`.
4. Reverse the subarray starting from `i+1` till the end of the array.
5. If step 1 does not find any index `i`, it means the array is in descending order. In that case, reverse the entire array to get the lowest possible order.

*/

// CODE:

void nextPermutation(vector<int> &nums)
{

    int bp = -1;
    // finding the break point
    for (int i = nums.size() - 2; i >= 0; i--)
    {
        if (nums[i] < nums[i + 1])
        {
            bp = i;
            break;
        }
    }
    // first greater element from back
    if (bp != -1)
    {
        for (int i = nums.size() - 1; i >= 0; i--)
        {
            if (nums[i] > nums[bp])
            {
                swap(nums[i], nums[bp]);
                break;
            }
        }
    }
    // reverse the array from bp+1 to end
    reverse(nums.begin() + bp + 1, nums.end());
}

// TIME COMPLEXITY: O(n), where n is the size of the input array.
// SPACE COMPLEXITY: O(1)
```

#### 09.Leaders_in_array

```cpp
/*
QUESTION:-

Given an array A of positive integers. Your task is to find the leaders in the array. An element of the array is a leader if it is greater than or equal to all the elements to its right side. The rightmost element is always a leader.

Example 1:
Input:
n = 6
A[] = {16,17,4,3,5,2}
Output: 17 5 2
Explanation: The first leader is 17 as it is greater than all the elements to its right. Similarly, the next leader is 5. The rightmost element is always a leader, so it is also included.

*/

/*
APPROACH:-

To find the leaders in the array, we can follow these steps:

1. Initialize a variable `maxRight` with the rightmost element of the array.
2. Iterate the array from right to left:
   - If the current element is greater than or equal to `maxRight`, it is a leader. Print the current element and update `maxRight` to the current element.
3. Finally, print `maxRight` as it is always a leader.

*/

// CODE:

vector<int> leaders(int a[], int n)
{
    vector<int> ans;
    ans.push_back(a[n - 1]);
    int maxi = a[n - 1]; // represent maximum encountered till now

    for (int i = n - 2; i >= 0; i--)
    {
        if (a[i] >= maxi)
        {
            ans.push_back(a[i]);
            maxi = a[i];
        }
    }

    reverse(ans.begin(), ans.end());
    return ans;
}

// TIME COMPLEXITY: O(n), where n is the size of the array.
// SPACE COMPLEXITY: O(1)

```

#### 10.Longest_consecutive_subsequence

```cpp
/*
QUESTION:-

Given an unsorted array of integers nums, return the length of the longest consecutive elements sequence.

Example 1:
Input: nums = [100,4,200,1,3,2]
Output: 4
Explanation: The longest consecutive elements sequence is [1, 2, 3, 4]. Therefore its length is 4.

Example 2:
Input: nums = [0,3,7,2,5,8,4,6,0,1]
Output: 9
*/

/*
APPROACH:-

To find the length of the longest consecutive elements sequence, we can follow these steps:

1. Create a set to store all the elements of the array.
2. Iterate through the array and insert each element into the set.
3. For each element, check if its previous consecutive element (num-1) exists in the set. If it does not exist, it means the current element is the starting element of a sequence.
4. For each starting element, keep incrementing the current element (num+1) and checking if it exists in the set. This will help find the consecutive elements in the sequence.
5. Keep track of the maximum length of consecutive elements encountered.
6. Return the maximum length as the result.

*/

// CODE:
int longestConsecutive(vector<int> &nums)
{
    unordered_map<int, int> mp;
    for (int i = 0; i < nums.size(); i++)
    {
        mp[nums[i]]++;
    }
    int ans = 0;
    for (int i = 0; i < nums.size(); i++)
    {
        int start = nums[i];
        // check whehter this can be the start of the subsequence
        if (mp.find(nums[i] - 1) == mp.end())
        {
            int temp = 1;
            int nxt = nums[i];
            while (mp.find(nxt + 1) != mp.end())
            {
                temp++;
                nxt++;
            }
            ans = max(ans, temp);
        }
    }
    return ans;
}

// TIME COMPLEXITY: O(n), where n is the size of the input array.
// SPACE COMPLEXITY: O(n), as we are using a set to store the elements of the array.
```

#### 11.Set_matrix_0's

```cpp
/*
QUESTION:
Given an m x n integer matrix matrix, if an element is 0, set its entire row and column to 0's.

Example 1:
Input: matrix = [[1,1,1],[1,0,1],[1,1,1]]
Output: [[1,0,1],[0,0,0],[1,0,1]]

Example 2:
Input: matrix = [[0,1,2,0],[3,4,5,2],[1,3,1,5]]
Output: [[0,0,0,0],[0,4,5,0],[0,3,1,0]]

APPROACH:
To solve this problem in-place, we can follow these steps:
1. Use two boolean variables, firstRowZero and firstColZero, to check if the first row and first column contain zeros initially.
2. Iterate through the matrix and if an element is zero, set the corresponding element in the first row and first column to zero.
3. Iterate through the matrix again, excluding the first row and first column. If an element in the first row or first column is zero, set the current element to zero.
4. Finally, based on the values in firstRowZero and firstColZero, set the first row and first column to zero if needed.

TIME COMPLEXITY: O(m * n), where m and n are the dimensions of the matrix.
SPACE COMPLEXITY: O(1), as we are using constant extra space.

*/

// CODE:
void setZeroes(vector<vector<int>>& matrix) {
    int m = matrix.size();
    int n = matrix[0].size();
    bool firstRowZero = false;
    bool firstColZero = false;

    // Check if the first row contains zero
    for (int j = 0; j < n; j++) {
        if (matrix[0][j] == 0) {
            firstRowZero = true;
            break;
        }
    }

    // Check if the first column contains zero
    for (int i = 0; i < m; i++) {
        if (matrix[i][0] == 0) {
            firstColZero = true;
            break;
        }
    }

    // Mark zeros in the first row and column
    for (int i = 1; i < m; i++) {
        for (int j = 1; j < n; j++) {
            if (matrix[i][j] == 0) {
                matrix[i][0] = 0;
                matrix[0][j] = 0;
            }
        }
    }

    // Set rows to zero
    for (int i = 1; i < m; i++) {
        if (matrix[i][0] == 0) {
            for (int j = 1; j < n; j++) {
                matrix[i][j] = 0;
            }
        }
    }

    // Set columns to zero
    for (int j = 1; j < n; j++) {
        if (matrix[0][j] == 0) {
            for (int i = 1; i < m; i++) {
                matrix[i][j] = 0;
            }
        }
    }

    // Set first row to zero
    if (firstRowZero) {
        for (int j = 0; j < n; j++) {
            matrix[0][j] = 0;
        }
    }

    // Set first column to zero
    if (firstColZero) {
        for (int i = 0; i < m; i++) {
            matrix[i][0] = 0;
        }
    }
}

// TIME COMPLEXITY: O(m * n), where m and n are the dimensions of the matrix.
// SPACE COMPLEXITY: O(1), as we are using constant extra space.
```

#### 12.Rotate_matrix

```cpp
/*
QUESTION:-

You are given an n x n 2D matrix representing an image, rotate the image by 90 degrees (clockwise).

Example 1:
Input: matrix = [[1,2,3],[4,5,6],[7,8,9]]
Output: [[7,4,1],[8,5,2],[9,6,3]]

Example 2:
Input: matrix = [[5,1,9,11],[2,4,8,10],[13,3,6,7],[15,14,12,16]]
Output: [[15,13,2,5],[14,3,4,1],[12,6,8,9],[16,7,10,11]]

*/

/*
APPROACH:-

To rotate the image by 90 degrees clockwise in-place, we can follow these steps:

1. Transpose the matrix: Iterate over the matrix and swap each element (i, j) with its corresponding element (j, i). This step transforms rows into columns.

2. Reverse each row: Iterate over each row in the transposed matrix and reverse the elements. This step ensures the rotation in a clockwise direction.

*/

// CODE: 

void rotate(vector<vector<int>>& matrix) {
    // Transpose the matrix
    int n = matrix.size();
    int m = matrix[0].size();
    for(int i=0; i<n; i++){
        // note here we move 
        for(int j=0; j<i; j++){
            swap(matrix[i][j],matrix[j][i]);
        }
    }

    // Reverse each row
    for(int i=0; i<n; i++){
        reverse(matrix[i].begin(),matrix[i].end());
    }
}

// TIME COMPLEXITY = O(N^2), where N is the size of the matrix.
// SPACE COMPLEXITY = O(1)
```

#### 13.Spiral_traversal

```cpp
/*
QUESTION:-

Given an m x n matrix, return all elements of the matrix in spiral order.

Example 1:
Input: matrix = [[1,2,3],[4,5,6],[7,8,9]]
Output: [1,2,3,6,9,8,7,4,5]

Example 2:
Input: matrix = [[1,2,3,4],[5,6,7,8],[9,10,11,12]]
Output: [1,2,3,4,8,12,11,10,9,5,6,7]

*/

/*
APPROACH:-

To traverse the matrix in a spiral order, we can use the following steps:

1. Initialize four variables: top, bottom, left, and right to keep track of the boundaries of the current spiral.
2. Create an empty vector called 'ans' to store the elements in spiral order.
3. While the top boundary is less than or equal to the bottom boundary and the left boundary is less than or equal to the right boundary:
   - Traverse the top row from left to right and add each element to 'ans'.
   - Increment the top boundary.
   - Traverse the right column from top to bottom and add each element to 'ans'.
   - Decrement the right boundary.
   - Check if the top boundary is still less than or equal to the bottom boundary:
     - Traverse the bottom row from right to left and add each element to 'ans'.
     - Decrement the bottom boundary.
   - Check if the left boundary is still less than or equal to the right boundary:
     - Traverse the left column from bottom to top and add each element to 'ans'.
     - Increment the left boundary.
4. Return the 'ans' vector containing all the elements in spiral order.

*/

// CODE:

vector<int> spiralOrder(vector<vector<int>>& matrix) {
    int n = matrix.size(); 
    int m = matrix[0].size();
    int top = 0, bottom = n - 1;
    int left = 0, right = m - 1;
    vector<int> ans;

    while (top <= bottom && left <= right) {
        // Traverse top row
        for (int i = left; i <= right; i++) {
            ans.push_back(matrix[top][i]);
        }
        top++;

        // Traverse right column
        for (int i = top; i <= bottom; i++) {
            ans.push_back(matrix[i][right]);
        }
        right--;

        // Traverse bottom row
        if (top <= bottom) {
            for (int i = right; i >= left; i--) {
                ans.push_back(matrix[bottom][i]);
            }
            bottom--;
        }

        // Traverse left column
        if (left <= right) {
            for (int i = bottom; i >= top; i--) {
                ans.push_back(matrix[i][left]);
            }
            left++;
        }
    }

    return ans;
}

// TIME COMPLEXITY: O(N), where N is the total number of elements in the matrix.
// SPACE COMPLEXITY: O(1)
```

### 3.Hard

#### 01.Pascal_triangle

```cpp
/*
**Question:**

Given an integer `rowIndex`, return the `rowIndex`th (0-indexed) row of Pascal's triangle.

In Pascal's triangle, each number is the sum of the two numbers directly above it.

Example:

Input: `rowIndex = 3`

Output: `[1, 3, 3, 1]`
*/

/*
**APPROACH:**
To generate the `rowIndex`th row of Pascal's triangle, we can use the property that each number is the sum of the two numbers directly above it. We start with the base case of the first row, which is `[1]`. Then, for each subsequent row, we calculate the elements using the formula `C(n, k) = C(n-1, k-1) * (n-k+1) / k`, where `C(n, k)` represents the binomial coefficient.

**CODE:**
*/

vector<int> getRow(int rowIndex) {
    vector<int> row(rowIndex + 1, 1); // Initialize the row with 1s
    long long coefficient = 1;
    
    for (int col = 1; col <= rowIndex; col++) {
        coefficient = coefficient * (rowIndex - col + 1) / col;
        row[col] = coefficient;
    }
    
    return row;
}

/*
**COMPLEXITY ANALYSIS:**
- Time Complexity: O(rowIndex)
  - We iterate over each element in the row and calculate its value using the binomial coefficient formula.
- Space Complexity: O(rowIndex)
  - We use additional space to store the row of Pascal's triangle.

Overall, the algorithm has a linear time complexity and linear space complexity.
*/
```

#### 02.Majority_element_2

```cpp
/*
QUESTION:
Given an integer array of size n, find all elements that appear more than ⌊ n/3 ⌋ times.

Example 1:
Input: nums = [3,2,3]
Output: [3]

Example 2:
Input: nums = [1]
Output: [1]

APPROACH:
To find all elements that appear more than ⌊ n/3 ⌋ times, we can use the Boyer-Moore Majority Vote algorithm. This algorithm helps us find potential candidates that could appear more than ⌊ n/3 ⌋ times in a single pass. After finding the candidates, we count their occurrences and return the elements that meet the criteria.

1. Initialize two candidate variables, c1 and c2, and their corresponding vote counters, vote1 and vote2.
2. Iterate through the array:
   - If the current element matches c1, increment vote1.
   - Else if the current element matches c2, increment vote2.
   - Else if vote1 is 0, assign the current element to c1 and set vote1 to 1.
   - Else if vote2 is 0, assign the current element to c2 and set vote2 to 1.
   - Else, decrement both vote1 and vote2.
3. After finding the potential candidates, count the occurrences of each candidate using cnt1 and cnt2.
4. If cnt1 is greater than ⌊ n/3 ⌋, add c1 to the result vector.
5. If cnt2 is greater than ⌊ n/3 ⌋ and c2 is different from c1, add c2 to the result vector.
6. Return the result vector containing the elements that appear more than ⌊ n/3 ⌋ times.


*/

vector<int> majorityElement(vector<int> &nums)
{
    int c1 = 0, c2 = 0, vote1 = 0, vote2 = 0;

    // Finding potential candidates
    for (int i = 0; i < nums.size(); i++)
    {
        if (c1 == nums[i])
        {
            vote1++;
        }
        else if (c2 == nums[i])
        {
            vote2++;
        }
        else if (vote1 == 0)
        {
            c1 = nums[i];
            vote1 = 1;
        }
        else if (vote2 == 0)
        {
            c2 = nums[i];
            vote2 = 1;
        }
        else
        {
            vote1--;
            vote2--;
        }
    }

    vector<int> ans;
    int cnt1 = 0, cnt2 = 0;

    // Counting occurrences of potential candidates
    for (auto it : nums)
    {
        if (it == c1)
        {
            cnt1++;
        }
        if (it == c2)
        {
            cnt2++;
        }
    }

    // Checking if candidates appear more than ⌊ n/3 ⌋ times
    if (cnt1 > nums.size() / 3)
    {
        ans.push_back(c1);
    }
    if (cnt2 > nums.size() / 3 && c2 != c1)
    {
        ans.push_back(c2);
    }

    return ans;
}

// TIME COMPLEXITY: O(n), where n is the size of the input array.
// SPACE COMPLEXITY: O(1), as we are using a constant amount of extra space.
```

#### 03.3_sum

```cpp
/*
QUESTION:
Given an integer array nums, return all the triplets [nums[i], nums[j], nums[k]] such that i != j, i != k, and j != k, and nums[i] + nums[j] + nums[k] == 0.

Example:
Input: nums = [-1,0,1,2,-1,-4]
Output: [[-1,-1,2],[-1,0,1]]
Explanation:
nums[0] + nums[1] + nums[2] = (-1) + 0 + 1 = 0.
nums[1] + nums[2] + nums[4] = 0 + 1 + (-1) = 0.
nums[0] + nums[3] + nums[4] = (-1) + 2 + (-1) = 0.
The distinct triplets are [-1,0,1] and [-1,-1,2].
Notice that the order of the output and the order of the triplets does not matter.
*/

/*
APPROACH:
To find all triplets that sum up to zero, we can follow these steps:
1. Sort the input array in non-decreasing order.
2. Iterate through the array and fix the first element as nums[k] (where k = 0 to n-1).
3. Use two pointers (i and j) to find the other two elements such that nums[i] + nums[j] = -nums[k].
4. Move the pointers accordingly to find all possible triplets.
5. Skip duplicate elements to avoid duplicate triplets.
6. Return the resulting triplets.
*/

vector<vector<int>> threeSum(vector<int> &nums)
{
    vector<vector<int>> ans;
    sort(nums.begin(), nums.end());

    for (int k = 0; k < nums.size(); k++)
    {
        int i = k + 1;
        int j = nums.size() - 1;
        int target = -nums[k];

        while (i < j)
        {
            int sum = nums[i] + nums[j];

            if (sum == target)
            {
                ans.push_back({nums[k], nums[i], nums[j]});
                i++;
                j--;

                // Skip duplicate elements
                while (i < j && nums[i] == nums[i - 1])
                    i++;
                while (i < j && nums[j] == nums[j + 1])
                    j--;
            }
            else if (sum < target)
            {
                i++;
            }
            else
            {
                j--;
            }
        }

        // Skip duplicate elements
        while (k + 1 < nums.size() && nums[k + 1] == nums[k])
            k++;
    }

    return ans;
}

/*
TIME COMPLEXITY: O(n^2), where n is the size of the input array.
The sorting step takes O(n log n), and the two-pointer traversal takes O(n^2) in the worst case.
Hence, the overall time complexity is O(n^2).

SPACE COMPLEXITY: O(1), as we are using a constant amount of extra space for storing the output and variables.
*/
```

#### 04.4_sum

```cpp
/*
QUESTION:
Given an array nums of n integers, return an array of all the unique quadruplets [nums[a], nums[b], nums[c], nums[d]] such that:
- 0 <= a, b, c, d < n
- a, b, c, and d are distinct.
- nums[a] + nums[b] + nums[c] + nums[d] == target

Example:
Input: nums = [1,0,-1,0,-2,2], target = 0
Output: [[-2,-1,1,2],[-2,0,0,2],[-1,0,0,1]]

APPROACH:
To find the unique quadruplets that sum up to the target, we can use a similar approach as the threeSum problem. We will fix two elements (nums[a] and nums[b]) and use two pointers to find the remaining two elements (nums[c] and nums[d]) that sum up to the target.

1. Sort the input array nums in ascending order.
2. Iterate through the array with two pointers: a and b.
3. For each pair of elements nums[a] and nums[b], use two pointers c and d to find the remaining two elements that sum up to the target.
   - Initialize c as b + 1 and d as the last index of the array.
   - Calculate the target sum as trgt = target - (nums[a] + nums[b]).
   - While c < d, compare the sum of nums[c] and nums[d] with the target sum.
     - If the sum is equal to the target sum, we found a quadruplet. Add it to the answer and move the pointers c and d.
       - Important: Skip any duplicate elements while moving c and d.
     - If the sum is greater than the target sum, decrement d.
     - If the sum is less than the target sum, increment c.
4. Skip any duplicate elements for pointers a and b to avoid duplicate quadruplets.
5. Return the answer array containing unique quadruplets.


CODE:
*/

vector<vector<int>> fourSum(vector<int> &nums, int target)
{
    vector<vector<int>> ans;
    long long trgt = (long long)(target); // to handle overflow
    sort(nums.begin(), nums.end());

    for (int a = 0; a < nums.size(); a++)
    {
        for (int b = a + 1; b < nums.size(); b++)
        {
            if (a == b)
                continue;

            int c = b + 1;
            int d = nums.size() - 1;
            long long tar = trgt - (nums[a] + nums[b]);

            while (c < d)
            {
                long long sum = nums[c] + nums[d];

                if (sum == tar)
                {
                    ans.push_back({nums[a], nums[b], nums[c], nums[d]});
                    c++;
                    d--;

                    // Skip duplicate elements
                    while (c < d && nums[c] == nums[c - 1])
                        c++;
                    while (c < d && nums[d] == nums[d + 1])
                        d--;
                }
                else if (sum > tar)
                {
                    d--;
                }
                else
                {
                    c++;
                }
            }

            // Skip duplicate elements
            while (b + 1 < nums.size() && nums[b + 1] == nums[b])
                b++;
        }

        // Skip duplicate elements
        while (a + 1 < nums.size() && nums[a + 1] == nums[a])
            a++;
    }

    return ans;
}

/*
TIME COMPLEXITY: O(n^3), where n is the size of the input array nums.
SPACE COMPLEXITY: O(1), as we are using a constant amount of extra space.
*/
```

#### 05.Largest_subarray_with_0sum

```cpp
/*
QUESTION:
Given an array with both positive and negative integers, we need to compute the length of the largest subarray with a sum of 0.

Example:
Input:
N = 8
A[] = {15, -2, 2, -8, 1, 7, 10, 23}
Output: 5
Explanation: The largest subarray with a sum of 0 will be -2, 2, -8, 1, 7.

APPROACH:
To find the length of the largest subarray with a sum of 0, we can use a technique called prefix sum.
1. Create a prefix sum array of the same size as the input array.
2. Initialize a map to store the prefix sum and its corresponding index. Initialize it with an entry for prefix sum 0 and index -1.
3. Iterate through the input array and calculate the prefix sum by adding each element.
4. For each prefix sum encountered, check if it exists in the map. If it does, update the answer by taking the maximum of the current answer and the difference between the current index and the index stored in the map for that prefix sum.
5. If the prefix sum is not found in the map, add it to the map with its corresponding index.
6. Finally, return the answer as the length of the largest subarray with a sum of 0.

CODE:
*/

int maxLen(vector<int> &A, int n)
{
    unordered_map<int, int> mp;
    mp[0] = -1;
    int pref_sum = 0;
    int ans = 0;

    for (int i = 0; i < n; i++)
    {
        pref_sum += A[i];
        if (mp.find(pref_sum) != mp.end())
        {
            ans = max(ans, i - mp[pref_sum]);
        }
        else
        {
            mp[pref_sum] = i;
        }
    }

    return ans;
}

/*
TIME COMPLEXITY: O(n), where n is the size of the input array A.
SPACE COMPLEXITY: O(n), as we are using a map to store the prefix sums and their corresponding indices.
*/
```

#### 06.Subarrays_with_xor_k

```cpp
/*QUESTION:
Given an array 'A' consisting of 'N' integers and an integer 'B', find the number of subarrays of array 'A' whose bitwise XOR of all elements is equal to 'B'.

Example:
Input: 'N' = 4, 'B' = 2
'A' = [1, 2, 3, 2]
Output: 3
Explanation: Subarrays have bitwise xor equal to '2' are: [1, 2, 3, 2], [2], [2].

APPROACH:
To find the number of subarrays with bitwise XOR equal to B, we can use the technique of prefix XOR along with a hashmap.
1. Initialize a variable `prefixXOR` to keep track of the prefix XOR while iterating through the array.
2. Initialize a variable `count` to keep track of the count of subarrays with XOR equal to B.
3. Initialize a hashmap `xorCount` to store the frequency of prefix XOR values encountered so far.
4. Set the initial prefix XOR to 0 and set its count to 1 in the `xorCount` hashmap.
5. Iterate through the array and update the prefix XOR by XOR-ing each element.
6. Check if the current prefix XOR is equal to B. If it is, increment the `count` variable.
7. Check if the XOR of the current prefix XOR with B exists in the `xorCount` hashmap. If it does, add the count of that XOR value to the `count` variable.
8. Increment the count of the current prefix XOR in the `xorCount` hashmap.
9. Finally, return the `count` variable as the number of subarrays with XOR equal to B.

CODE:
*/

int subarraysWithSumK(vector<int> a, int b) {
    int pref_xr = 0;
    int ans = 0;
    unordered_map<int, int> mp;
    
    for(int i = 0; i < a.size(); i++){
        pref_xr = pref_xr ^ a[i];
        
        if(pref_xr == b)
            ans++;
        
        if(mp.find(pref_xr ^ b) != mp.end()){
            ans += mp[pref_xr ^ b];
        }
        
        mp[pref_xr]++;
    }
    
    return ans;
}

/*
TIME COMPLEXITY: O(n), where n is the size of the input array a.
SPACE COMPLEXITY: O(n), as we are using a hashmap to store the prefix XOR values and their corresponding counts.
*/

```

#### 07.Merge_overlapping_subinterval

```cpp
/*
QUESTION:
Given an array of intervals where intervals[i] = [starti, endi], merge all overlapping intervals and return an array of non-overlapping intervals that cover all the intervals in the input.

Example 1:
Input: intervals = [[1,3],[2,6],[8,10],[15,18]]
Output: [[1,6],[8,10],[15,18]]
Explanation: Since intervals [1,3] and [2,6] overlap, merge them into [1,6].

APPROACH:
To merge overlapping intervals, we can follow these steps:
1. Sort the intervals based on the start time.
2. Initialize a vector `ans` to store the merged intervals.
3. Add the first interval from the sorted intervals to the `ans` vector.
4. Iterate through the remaining intervals:
   - If the start time of the current interval is less than or equal to the end time of the last interval in the `ans` vector, it means they overlap. Update the end time of the last interval in the `ans` vector if necessary.
   - If the start time of the current interval is greater than the end time of the last interval in the `ans` vector, it means they don't overlap. Add the current interval to the `ans` vector.
5. Return the `ans` vector as the merged non-overlapping intervals.

CODE:
*/

vector<vector<int>> merge(vector<vector<int>>& intervals) {
    sort(intervals.begin(), intervals.end());
    vector<vector<int>> ans;
    ans.push_back(intervals[0]);
    
    for(int i = 1; i < intervals.size(); i++){
        if(ans.back()[1] >= intervals[i][0]){
            ans.back()[1] = max(ans.back()[1], intervals[i][1]);
        }
        else{
            ans.push_back(intervals[i]);
        }
    }
    
    return ans;
}

/*
TIME COMPLEXITY: O(nlogn), where n is the number of intervals in the input.
The sorting step takes O(nlogn) time, and the merging step takes O(n) time.
Overall, the time complexity is dominated by the sorting step.
SPACE COMPLEXITY: O(n), where n is the number of intervals in the input.
We are using additional space to store the merged intervals in the `ans` vector.
*/

```

#### 08.Merge_2_sorted_array_without_space

```cpp
/*
QUESTION:
You are given two integer arrays nums1 and nums2, sorted in non-decreasing order, and two integers m and n, representing the number of elements in nums1 and nums2 respectively.
Merge nums1 and nums2 into a single array sorted in non-decreasing order.
The final sorted array should not be returned by the function, but instead be stored inside the array nums1. To accommodate this, nums1 has a length of m + n, where the first m elements denote the elements that should be merged, and the last n elements are set to 0 and should be ignored. nums2 has a length of n.

Example 1:
Input: nums1 = [1,2,3,0,0,0], m = 3, nums2 = [2,5,6], n = 3
Output: [1,2,2,3,5,6]
Explanation: The arrays we are merging are [1,2,3] and [2,5,6].
The result of the merge is [1,2,2,3,5,6] with the underlined elements coming from nums1.

APPROACH:
To merge two sorted arrays, nums1 and nums2, into nums1, we can use a two-pointer approach.
1. Initialize three pointers: i, j, and k, where i points to the last valid element of nums1, j points to the last element of nums2, and k points to the last index of the merged array nums1.
2. Start from the end of the arrays and compare the elements at i and j.
3. If the element at nums1[i] is greater than the element at nums2[j], swap it with the element at nums1[k], decrement i and k.
4. Otherwise, swap the element at nums2[j] with the element at nums1[k], decrement j and k.
5. Repeat steps 3 and 4 until all elements in nums1 and nums2 have been merged.
6. If there are still elements remaining in nums2 after merging, copy them to the remaining positions in nums1.

CODE:
*/

void merge(vector<int>& nums1, int m, vector<int>& nums2, int n) {
    int i = m - 1; // Pointer for nums1
    int j = n - 1; // Pointer for nums2
    int k = m + n - 1; // Pointer for merged array nums1
    
    while (i >= 0 && j >= 0) {
        if (nums1[i] > nums2[j]) {
            swap(nums1[i], nums1[k]);
            i--;
            k--;
        } else {
            swap(nums2[j], nums1[k]);
            j--;
            k--;
        }
    }
    
    // Copy remaining elements from nums2 to nums1 if any
    while (j >= 0) {
        swap(nums2[j], nums1[k]);
        j--;
        k--;
    }
}

/*
TIME COMPLEXITY: O(m + n), where m and n are the lengths of nums1 and nums2 respectively.
The merging process requires iterating through both arrays once.
SPACE COMPLEXITY: O(1)
The merge is performed in-place without using any additional space.

*/

```

#### 09.Repeating_and_missing_numbers

```cpp
/*
QUESTION:
Given an unsorted array Arr of size N of positive integers. One number 'A' from set {1, 2,....,N} is missing and one number 'B' occurs twice in the array. Find these two numbers.

Example:
Input:
N = 2
Arr[] = {2, 2}
Output: 2 1
Explanation: Repeating number is 2 and the smallest positive missing number is 1.

APPROACH:
To find the missing and repeating numbers in the given unsorted array, we can utilize the properties of summation and sum of squares. Let's denote the missing number as 'x' and the repeating number as 'y'.

1. Calculate the optimal sum 'optSum' using the formula: optSum = N * (N + 1) / 2, where N is the size of the array.
2. Calculate the optimal sum of squares 'opt2Sum' using the formula: opt2Sum = N * (N + 1) * (2 * N + 1) / 6.
3. Calculate the actual sum 'actSum' and actual sum of squares 'act2Sum' of the given array.
4. Find the difference between the optimal sum and the actual sum: xMinusY = optSum - actSum.
5. Find the difference between the optimal sum of squares and the actual sum of squares: x2MinusY2 = opt2Sum - act2Sum.
6. Calculate the sum of 'x' and 'y': xPlusY = x2MinusY2 / xMinusY.
7. Calculate 'x' and 'y' using the equations: x = (xPlusY + xMinusY) / 2 and y = xPlusY - x.

CODE:
*/

vector<int> findTwoElement(vector<int> arr, int N) {
    long long n = N;
    long long optSum = n * (n + 1) / 2; // Sum if all elements are present once
    long long opt2Sum = n * (n + 1) * (2 * n + 1) / 6; // Optimum sum of squares
    long long actSum = 0; // Actual sum of the given array
    long long act2Sum = 0; // Actual sum of squares
    
    for (auto it : arr) {
        actSum += it;
        act2Sum += (long long)it * (long long)it;
    }
    
    long long xMinusY = optSum - actSum;
    long long x2MinusY2 = opt2Sum - act2Sum;
    long long xPlusY = x2MinusY2 / xMinusY;
    
    long long x = (xPlusY + xMinusY) / 2;
    long long y = xPlusY - x;
    
    return {(int)y, (int)x};
}

/*
TIME COMPLEXITY: O(N), where N is the size of the array.
SPACE COMPLEXITY: O(1).
*/
```

#### 10.Count_inversions

```cpp
/*
QUESTION:
Given an array of integers. Find the Inversion Count in the array.

Inversion Count: For an array, inversion count indicates how far (or close) the array is from being sorted. If the array is already sorted then the inversion count is 0. If an array is sorted in the reverse order then the inversion count is the maximum. 
Formally, two elements a[i] and a[j] form an inversion if a[i] > a[j] and i < j.

Example 1:
Input: N = 5, arr[] = {2, 4, 1, 3, 5}
Output: 3
Explanation: The sequence 2, 4, 1, 3, 5 has three inversions (2, 1), (4, 1), (4, 3).

Example 2:
Input: N = 5, arr[] = {2, 3, 4, 5, 6}
Output: 0
Explanation: As the sequence is already sorted, there is no inversion count.

APPROACH:
To find the inversion count in the array, we can utilize the merge sort algorithm. The idea is to divide the array into two halves, recursively count the inversions in each half, and then merge the two halves while counting the inversions across them.

CODE:
*/

long long int inv_cnt = 0;

long long int merge(long long start, long long mid, long long end, long long arr[]) {
    long long leftsize = mid - start + 1;
    long long rightsize = end - mid;
    long long left[leftsize], right[rightsize];
    
    for (long long i = 0; i < leftsize; i++) {
        left[i] = arr[start + i];
    }
    for (long long i = 0; i < rightsize; i++) {
        right[i] = arr[mid + 1 + i];
    }
    
    long long i = 0, j = 0, k = start;
    while (i < leftsize && j < rightsize) {
        if (left[i] > right[j]) {
            inv_cnt += leftsize - i;
            arr[k++] = right[j++];
        } else {
            arr[k++] = left[i++];
        }
    }
    while (i < leftsize) {
        arr[k++] = left[i++];
    }
    while (j < rightsize) {
        arr[k++] = right[j++];
    }
}

void mergesort(long long start, long long end, long long arr[]) {
    if (start >= end)
        return;
    long long mid = start + (end - start) / 2;
    mergesort(start, mid, arr);
    mergesort(mid + 1, end, arr);
    merge(start, mid, end, arr);
}

long long int inversionCount(long long arr[], long long N) {
    mergesort(0, N - 1, arr);
    return inv_cnt;
}

/*
TIME COMPLEXITY: O(N log N), where N is the size of the array.
SPACE COMPLEXITY: O(N).
*/
```

#### 11.Reverse_pairs

```cpp
/*
QUESTION:
Given an integer array nums, return the number of reverse pairs in the array.
A reverse pair is a pair (i, j) where:
0 <= i < j < nums.length and
nums[i] > 2 * nums[j].

Example:
Input: nums = [1,3,2,3,1]
Output: 2
Explanation: The reverse pairs are:
(1, 4) --> nums[1] = 3, nums[4] = 1, 3 > 2 * 1
(3, 4) --> nums[3] = 3, nums[4] = 1, 3 > 2 * 1

APPROACH:
To solve this problem, we can use the merge sort algorithm. While merging the two sorted subarrays, we can count the number of reverse pairs.

1. Define a variable 'rev_pair' to store the count of reverse pairs.
2. Implement the 'merge' function to merge two subarrays and count the reverse pairs.
3. Implement the 'mergesort' function to recursively divide the array into subarrays and perform merge sort.
4. Initialize 'rev_pair' to 0 and call the 'mergesort' function on the given array.
5. Return the 'rev_pair' as the result.

CODE:
*/

int rev_pair = 0;

void merge(int start, int mid, int end, vector<int>& nums){
    int left_size = mid - start + 1;
    int right_size = end - mid;
    vector<int> left(left_size);
    vector<int> right(right_size);

    for(int i = 0; i < left_size; i++){
        left[i] = nums[start + i];
    }
    for(int i = 0; i < right_size; i++){
        right[i] = nums[mid + 1 + i];
    }

    // main logic resides here
    int m = 0;
    for(int i = 0; i < left_size; i++){
        while(m < right_size && left[i] > (long long)2 * right[m]){
            m++;
        }
        rev_pair += m;
    }

    int i = 0, j = 0, k = start;
    while(i < left_size && j < right_size){
        if(left[i] > right[j]){
            nums[k++] = right[j++];
        }
        else{
            nums[k++] = left[i++];
        }
    }
    while(i < left_size){
        nums[k++] = left[i++];
    }
    while(j < right_size){
        nums[k++] = right[j++];
    }
}

void mergesort(int start, int end, vector<int>& nums){
    if(start >= end)
        return;
    int mid = start + (end - start) / 2;
    mergesort(start, mid, nums);
    mergesort(mid + 1, end, nums);
    merge(start, mid, end, nums);
}

int reversePairs(vector<int>& nums) {
    rev_pair = 0;
    mergesort(0, nums.size() - 1, nums);
    return rev_pair;
}

/*
TIME COMPLEXITY: O(n log n), where n is the size of the array.
SPACE COMPLEXITY: O(n), where n is the size of the array.
*/
```

#### 12.Maximum_product_subarray

```cpp
/*QUESTION:

Given an integer array nums, find a subarray that has the largest product, and return the product.

Example:

Input: nums = [2,3,-2,4]
Output: 6
Explanation: [2,3] has the largest product 6.

APPROACH:

To find the subarray with the largest product, we iterate through the array while keeping track of the current product. We maintain two variables: `ans` to store the maximum product found so far and `prdct` to store the current product. Since negative numbers can change the sign and potentially result in a larger product, we run the loop twice, once from left to right and once from right to left.

CODE:*/

int maxProduct(vector<int>& nums) {
    int ans = INT_MIN;
    int prdct = 1;

    // Iterate from left to right
    for (int i = 0; i < nums.size(); i++) {
        prdct = prdct * nums[i];
        ans = max(ans, prdct);
        if (prdct == 0)
            prdct = 1;
    }

    prdct = 1;

    // Iterate from right to left
    for (int i = nums.size() - 1; i >= 0; i--) {
        prdct = prdct * nums[i];
        ans = max(ans, prdct);
        if (prdct == 0)
            prdct = 1;
    }

    return ans;
}

/*
TIME COMPLEXITY: O(N), where N is the size of the input array.
SPACE COMPLEXITY: O(1).
*/
```

#### 13.Longest_subarray_with_sum_k_containg_+ves_and_-ves

```cpp
/*Question:
Given an array containing N integers and an integer K, find the length of the longest subarray with the sum of the elements equal to K.

Example:
Input:
A[] = {10, 5, 2, 7, 1, 9}
K = 15
Output:
4
Explanation:
The sub-array is {5, 2, 7, 1}.

Approach:
To solve this problem, we can use a prefix sum approach along with a hashmap to keep track of the prefix sums encountered so far. We iterate through the array and maintain a prefix sum variable. At each index, we check if the prefix sum equals K, in which case we update the maximum length of the subarray found so far. Additionally, we check if the current prefix sum minus K exists in the hashmap. If it does, it means there is a subarray between the previous occurrence of the prefix sum minus K and the current index that sums up to K. We update the maximum length accordingly. We store the prefix sums and their corresponding indices in the hashmap.

Code:
*/
int lenOfLongSubarr(int A[], int N, int K) {
    int pref_sum = 0;
    int ans = 0;
    unordered_map<int, int> mp;

    for (int i = 0; i < N; i++) {
        pref_sum += A[i];
        if (pref_sum == K)
            ans = max(ans, i + 1);
        if (mp.find(pref_sum - K) != mp.end())
            ans = max(ans, i - mp[pref_sum - K]);
        if (mp.find(pref_sum) == mp.end())
            mp[pref_sum] = i;
    }
    return ans;
}
/*
Time Complexity: The code iterates through the array once, resulting in a time complexity of O(N), where N is the size of the array.
Space Complexity: The code uses an unordered map to store the prefix sums and their corresponding indices. In the worst case, all elements of the array could be distinct, leading to a space complexity of O(N) to store the prefix sums in the map.
*/```


## 02.Binary Search

### 1D Arrays

#### 01.Find_x_in_sorted_array

```cpp
/*
QUESTION:-
Given an array of integers nums which is sorted in ascending order, and an integer target, write a function to search target in nums. If target exists, then return its index. Otherwise, return -1.

Example 1:
Input: nums = [-1,0,3,5,9,12], target = 9
Output: 4
Explanation: The target value 9 exists in the nums array, and its index is 4.

Example 2:
Input: nums = [-1,0,3,5,9,12], target = 2
Output: -1
Explanation: The target value 2 does not exist in the nums array, so return -1.
*/

/*
APPROACH:-
1. Initialize low as 0 and high as the last index of the array.
2. Iterate using a while loop until low is less than or equal to high.
3. Calculate the middle index using the formula mid = low + (high - low) / 2.
4. Compare the target value with the element at the middle index:
   - If they are equal, return the middle index.
   - If the target is less than the element, update high to mid - 1 and continue the search in the left half.
   - If the target is greater than the element, update low to mid + 1 and continue the search in the right half.
5. If the target is not found, return -1.
*/

//CODE:-
int search(vector<int>& nums, int target) {
    int low = 0, high = nums.size() - 1;
    while (low <= high) {
        int mid = low + (high - low) / 2;
        if (nums[mid] == target)
            return mid;
        else if (nums[mid] > target)
            high = mid - 1;
        else
            low = mid + 1;
    }
    return -1;
}


// TIME COMPLEXITY: O(log n)
// - The algorithm divides the search space in half at each step, resulting in a logarithmic time complexity.

// SPACE COMPLEXITY: O(1)
// - The algorithm uses a constant amount of extra space for the variables.
```

#### 02.Implement_lower_bound

```cpp
/*
QUESTION:
Given a sorted array arr[] of size N without duplicates, and given a value x. Floor of x is defined as the largest element K in arr[] such that K is smaller than or equal to x. Find the index of K (0-based indexing).

Example 1:
Input:
N = 7, x = 0
arr[] = {1,2,8,10,11,12,19}
Output: -1
Explanation: No element less than 0 is found. So the output is "-1".

Example 2:
Input:
N = 7, x = 5
arr[] = {1,2,8,10,11,12,19}
Output: 1
Explanation: Largest number less than 5 is 2 (i.e K = 2), whose index is 1 (0-based indexing).

APPROACH:
- Initialize low as 0 and high as N-1.
- Iterate using a while loop until low is less than or equal to high.
- Calculate the mid index using mid = low + (high - low) / 2.
- Check if the element at mid index is less than or equal to x.
  - If true, update the answer as mid and move the low pointer to mid+1 to search for a larger element.
  - If false, update the high pointer to mid-1 to search in the lower half of the array.
- Finally, return the answer.

CODE:
*/

int findFloor(vector<long long> v, long long n, long long x) {
    long long low = 0, high = n - 1;
    int ans = -1;
    while (low <= high) {
        long long mid = low + (high - low) / 2;
        if (v[mid] <= x) {
            ans = mid;
            low = mid + 1;
        } else {
            high = mid - 1;
        }
    }
    return ans;
}

// TIME COMPLEXITY: O(log N)
// SPACE COMPLEXITY: O(1)
```

#### 03.Implement_lower_upper_bound

```cpp
/*
QUESTION:
Given an unsorted array Arr[] of N integers and an integer X, find floor and ceiling of X in Arr[0..N-1].

Floor of X is the largest element which is smaller than or equal to X. Floor of X doesn’t exist if X is smaller than the smallest element of Arr[].

Ceil of X is the smallest element which is greater than or equal to X. Ceil of X doesn’t exist if X is greater than the greatest element of Arr[].

Example:

Input:
N = 8, X = 7
Arr[] = {5, 6, 8, 9, 6, 5, 5, 6}
Output: 6 8
Explanation:
Floor of 7 is 6 and ceil of 7 is 8.

APPROACH:
1. Sort the array in ascending order.
2. Use binary search to find the floor and ceil values.
3. The floor value is the largest element smaller than or equal to X, and the ceil value is the smallest element greater than or equal to X.
4. If the floor or ceil values are not found, set them to -1.

CODE:
*/

int lowerbound(int arr[], int n, int x){
    int low = 0, high = n-1;
    int ans = -1;
    while(low<=high){
        int mid = low+(high-low)/2;
        if(arr[mid]<=x){
            ans = mid;
            low = mid+1;
        }
        else{
            high = mid-1;
        }
    }
    if(ans!=-1) ans = arr[ans];
    return ans;
}

int upperbound(int arr[], int n, int x){
    int low = 0, high = n-1;
    int ans = -1;
    while(low<=high){
        int mid = low+(high-low)/2;
        if(arr[mid]>=x){
            ans = mid;
            high = mid-1;
        }
        else{
            low = mid+1;
        }
    }
    if(ans!=-1) ans = arr[ans];
    return ans;
}

pair<int, int> getFloorAndCeil(int arr[], int n, int x) {
    sort(arr,arr+n);
    int Floor = lowerbound(arr,n,x);
    int Ceil = upperbound(arr,n,x);
    return {Floor,Ceil};
}

// TIME COMPLEXITY: O(NlogN)
// SPACE COMPLEXITY: O(1)
```

#### 04.Search_insert_position

```cpp
/*
QUESTION:
Given a sorted array of distinct integers and a target value, return the index if the target is found. If not, return the index where it would be if it were inserted in order.

You must write an algorithm with O(log n) runtime complexity.

Example:

Input: nums = [1,3,5,6], target = 5
Output: 2
Example 2:

Input: nums = [1,3,5,6], target = 2
Output: 1
*/

/*
APPROACH:
We can use the lower_bound function from the C++ standard library to find the index where the target should be inserted. The lower_bound function returns an iterator pointing to the first element that is not less than the target. By subtracting the beginning iterator from the lower_bound iterator, we get the index where the target should be inserted.

CODE:
*/

int searchInsert(vector<int>& nums, int target) {
    auto ans = lower_bound(nums.begin(), nums.end(), target) - nums.begin();
    return ans;
}

// TIME COMPLEXITY: O(log n) due to the use of lower_bound function
// SPACE COMPLEXITY: O(1)
```

#### 05.Check_If_array_is_sorted

```cpp
/*
QUESTION:
Given an array arr[] of size N, check if it is sorted in non-decreasing order or not.

APPROACH:
- We can use a recursive approach to check if the array is sorted in non-decreasing order or not.
- The base case for recursion is when the subarray has only one element or when the subarray is empty, in which case we consider it to be sorted.
- For a non-empty subarray, we compare the middle element with its next element. If they are in non-decreasing order and both the left and right subarrays are also sorted, then we consider the entire array to be sorted.
- We recursively check the left and right subarrays using the same approach.
- If any of the recursive calls returns false, we return false. Otherwise, we return true.

Example:

Input:
N = 5
arr[] = {10, 20, 30, 40, 50}
Output: 1
Explanation: The given array is sorted.

CODE:
*/

bool solve(int arr[], int low, int high) {
    if (low >= high)
        return true;
    
    int mid = low + (high - low) / 2;
    if (arr[mid] <= arr[mid + 1] && solve(arr, low, mid) && solve(arr, mid + 1, high))
        return true;
    
    return false;
}

bool arraySortedOrNot(int arr[], int n) {
    return solve(arr, 0, n - 1);
}

// TIME COMPLEXITY: O(log N)
// SPACE COMPLEXITY: O(log N) (for recursion stack)
```

#### 06.First_and_last_position

```cpp
/*
QUESTION:
Given an array of integers nums sorted in non-decreasing order, find the starting and ending position of a given target value.

If target is not found in the array, return [-1, -1].

You must write an algorithm with O(log n) runtime complexity.

Example:

Input: nums = [5,7,7,8,8,10], target = 8
Output: [3,4]

APPROACH:
1. Use lower_bound to find the index of the first occurrence of the target in the array.
2. If the target is not found, return [-1, -1].
3. Use upper_bound to find the index of the last occurrence of the target in the array.
4. Return the range [first, last-1] as the starting and ending positions.

CODE:
*/

vector<int> searchRange(vector<int>& nums, int target) {
    int first = lower_bound(nums.begin(), nums.end(), target) - nums.begin();
    // if the target is not found, return [-1, -1]
    if (first == nums.size() || nums[first] != target)
        return {-1, -1};
    int last = upper_bound(nums.begin(), nums.end(), target) - nums.begin();
    return {first, last-1};
}

// TIME COMPLEXITY: O(log n)
// SPACE COMPLEXITY: O(1)
```

#### 07.Number_of_occurences

```cpp
/*
QUESTION:
Given a sorted array Arr of size N and a number X, you need to find the number of occurrences of X in Arr.

Example:

Input:
N = 7, X = 2
Arr[] = {1, 1, 2, 2, 2, 2, 3}
Output: 4
Explanation: 2 occurs 4 times in the given array.
Example 2:

Input:
N = 7, X = 4
Arr[] = {1, 1, 2, 2, 2, 2, 3}
Output: 0
Explanation: 4 is not present in the given array.
*/

/*
APPROACH:
1. Use binary search to find the first occurrence of the target element.
2. Use binary search to find the last occurrence of the target element.
3. Return the difference between the indices of the first and last occurrence + 1.

CODE:
*/

int countOccurrences(int arr[], int n, int x) {
    int first = lower_bound(arr, arr + n, x) - arr;
    if (first == n || arr[first] != x)
        return 0;
    int last = upper_bound(arr, arr + n, x) - arr;
    return last - first;
}

// TIME COMPLEXITY: O(log N), where N is the size of the array.
// SPACE COMPLEXITY: O(1).
```

#### 08.Find_peak_element

```cpp
/*
QUESTION:-
A peak element is an element that is strictly greater than its neighbors.

Given a 0-indexed integer array nums, find a peak element, and return its index. If the array contains multiple peaks, return the index to any of the peaks.

You may imagine that nums[-1] = nums[n] = -∞. In other words, an element is always considered to be strictly greater than a neighbor that is outside the array.

You must write an algorithm that runs in O(log n) time.

Example 1:
Input: nums = [1,2,3,1]
Output: 2
Explanation: 3 is a peak element and your function should return the index number 2.

Example 2:
Input: nums = [1,2,1,3,5,6,4]
Output: 5
Explanation: Your function can return either index number 1 where the peak element is 2, or index number 5 where the peak element is 6.
*/

/*
APPROACH:-
We can use the binary search approach to find the peak element.
1. Initialize low = 0 and high = n-1, where n is the size of the array.
2. While low < high, calculate mid = low + (high - low) / 2.
3. If nums[mid] < nums[mid+1], it means a peak element exists on the right side of mid, so update low = mid+1.
4. Otherwise, a peak element exists on the left side of mid or mid itself is a peak, so update high = mid.
5. After the loop ends, low will be pointing to the peak element index.
6. Return low as the result.

CODE:-
*/

int findPeakElement(vector<int>& nums) {
    int low = 0, high = nums.size()-1;
    while(low < high){
        int mid = low + (high - low) / 2;
        if(nums[mid] < nums[mid+1])
            low = mid+1;
        else
            high = mid;
    }
    return low;
}

// TIME COMPLEXITY: O(log n)
// SPACE COMPLEXITY: O(1)
```

#### 09.Search_in_rotated_sorted_array

```cpp
/*
QUESTION:
There is an integer array nums sorted in ascending order (with distinct values).

Prior to being passed to your function, nums is possibly rotated at an unknown pivot index k (1 <= k < nums.length) such that the resulting array is [nums[k], nums[k+1], ..., nums[n-1], nums[0], nums[1], ..., nums[k-1]] (0-indexed). For example, [0,1,2,4,5,6,7] might be rotated at pivot index 3 and become [4,5,6,7,0,1,2].

Given the array nums after the possible rotation and an integer target, return the index of target if it is in nums, or -1 if it is not in nums.

You must write an algorithm with O(log n) runtime complexity.

Example 1:
Input: nums = [4,5,6,7,0,1,2], target = 0
Output: 4

Example 2:
Input: nums = [4,5,6,7,0,1,2], target = 3
Output: -1
*/

/*
APPROACH:
We can use the binary search approach to find the target element in the rotated sorted array.
1. Initialize low = 0 and high = nums.size() - 1, where nums is the input array.
2. Perform binary search using the while loop until low <= high.
3. Calculate mid = low + (high - low) / 2.
4. If nums[mid] is equal to the target, return mid.
5. Check if the left part of the array (nums[low] to nums[mid]) is sorted or the right part (nums[mid] to nums[high]) is sorted.
   - If the left part is sorted:
     - If the target is within the range of nums[low] and nums[mid], update high = mid - 1.
     - Otherwise, update low = mid + 1.
   - If the right part is sorted:
     - If the target is within the range of nums[mid] and nums[high], update low = mid + 1.
     - Otherwise, update high = mid - 1.
6. If the target is not found after the while loop, return -1.

CODE:
*/

int search(vector<int>& nums, int target) {
    int low = 0, high = nums.size() - 1;
    while (low <= high) {
        int mid = low + (high - low) / 2;
        if (nums[mid] == target)
            return mid;
        if (nums[low] <= nums[mid]) {
            if (nums[low] <= target && target <= nums[mid])
                high = mid - 1;
            else
                low = mid + 1;
        } else {
            if (nums[mid] <= target && target <= nums[high])
                low = mid + 1;
            else
                high = mid - 1;
        }
    }
    return -1;
}

// TIME COMPLEXITY: O(log n)
// SPACE COMPLEXITY: O(1)
```

#### 10.Search_in_rotated_sorted_array_with_duplicates

```cpp
/*
QUESTION:
There is an integer array nums sorted in non-decreasing order (not necessarily with distinct values).

Before being passed to your function, nums is rotated at an unknown pivot index k (0 <= k < nums.length) such that the resulting array is [nums[k], nums[k+1], ..., nums[n-1], nums[0], nums[1], ..., nums[k-1]] (0-indexed). For example, [0,1,2,4,4,4,5,6,6,7] might be rotated at pivot index 5 and become [4,5,6,6,7,0,1,2,4,4].

Given the array nums after the rotation and an integer target, return true if target is in nums, or false if it is not in nums.

You must decrease the overall operation steps as much as possible.

Example 1:
Input: nums = [2,5,6,0,0,1,2], target = 0
Output: true

Example 2:
Input: nums = [2,5,6,0,0,1,2], target = 3
Output: false
*/

/*
APPROACH:
We can modify the standard binary search algorithm to search for the target element.
1. Initialize low = 0 and high = nums.size() - 1.
2. While low <= high, calculate mid = low + (high - low) / 2.
3. If nums[mid] equals the target, return true.
4. If nums[mid] is equal to nums[low], we are in a situation where we can't determine which part of the array is sorted.
   In this case, we increment low and decrement high to skip the duplicate elements.
5. If the left part of the array from low to mid is sorted, check if the target lies within this range.
   If so, update high = mid - 1. Otherwise, update low = mid + 1.
6. If the right part of the array from mid to high is sorted, check if the target lies within this range.
   If so, update low = mid + 1. Otherwise, update high = mid - 1.
7. If the target is not found, return false.

CODE:
*/

bool search(vector<int>& nums, int target) {
    int low = 0, high = nums.size() - 1;
    while (low <= high) {
        int mid = low + (high - low) / 2;
        if (nums[mid] == target)
            return true;
        if (nums[mid] == nums[low] && nums[mid] == nums[high]) {
            low++;
            high--;
            continue;
        }
        if (nums[low] <= nums[mid]) {
            if (nums[low] <= target && target <= nums[mid])
                high = mid - 1;
            else
                low = mid + 1;
        } else {
            if (nums[mid] <= target && target <= nums[high])
                low = mid + 1;
            else
                high = mid - 1;
        }
    }
    return false;
}

// TIME COMPLEXITY: O(log n)
// SPACE COMPLEXITY: O(1)
```

#### 11.Find_the_minimum_element_in_sorted_rotated_array

```cpp
/*
QUESTION:
Suppose an array of length n sorted in ascending order is rotated between 1 and n times. For example, the array nums = [0,1,2,4,5,6,7] might become:

[4,5,6,7,0,1,2] if it was rotated 4 times.
[0,1,2,4,5,6,7] if it was rotated 7 times.

Given the sorted rotated array nums of unique elements, return the minimum element of this array.

APPROACH:
We can use the binary search approach to find the minimum element.
1. Initialize low = 0 and high = n-1, where n is the size of the array.
2. While low < high, calculate mid = low + (high - low) / 2.
3. If nums[mid] > nums[high], it means the minimum element is on the right side of mid, so update low = mid+1.
4. Otherwise, the minimum element is on the left side of mid or mid itself, so update high = mid.
5. After the loop ends, low will be pointing to the minimum element index.
6. Return nums[low] as the result.

CODE:
*/

int findMin(vector<int>& nums) {
    int low = 0, high = nums.size()-1;
    while(low < high){
        int mid = low + (high - low) / 2;
        if(nums[mid] > nums[high])
            low = mid+1;
        else
            high = mid;
    }
    return nums[low];
}

// TIME COMPLEXITY: O(log n)
// SPACE COMPLEXITY: O(1)
```

#### 12.Find_single_element_in_sorted_array

```cpp
/*
QUESTION:
You are given a sorted array consisting of only integers where every element appears exactly twice, except for one element which appears exactly once.

Return the single element that appears only once.

APPROACH:
Since the array is sorted and every element appears exactly twice except for one element, we can use binary search to find the single element.
1. Initialize low = 0 and high = nums.size()-1, where nums is the input array.
2. While low < high, calculate mid = low + (high - low) / 2.
3. Check if mid is an even index (mid % 2 == 0).
    - If nums[mid] is equal to nums[mid + 1], it means the single element is on the right side, so update low = mid + 1.
    - Otherwise, the single element is on the left side, so update high = mid.
4. If mid is an odd index (mid % 2 == 1).
    - If nums[mid] is not equal to nums[mid + 1], it means the single element is on the right side, so update low = mid + 1.
    - Otherwise, the single element is on the left side, so update high = mid.
5. After the loop ends, low will be pointing to the single element.
6. Return nums[low] as the result.

CODE:
*/

int singleNonDuplicate(vector<int>& nums) {
    int low = 0, high = nums.size() - 1;
    while (low < high) {
        int mid = low + (high - low) / 2;
        if (mid % 2 == 0) {
            if (nums[mid] == nums[mid + 1])
                low = mid + 1;
            else
                high = mid;
        } else {
            if (nums[mid] != nums[mid + 1])
                low = mid + 1;
            else
                high = mid;
        }
    }
    return nums[low];
}

// TIME COMPLEXITY: O(log n)
// SPACE COMPLEXITY: O(1)
```

#### 13.Find_how_many_times_array_is_rotated

```cpp
/*
QUESTION:
Given an ascending sorted rotated array Arr of distinct integers of size N. The array is right rotated K times. Find the value of K.

Example 1:

Input:
N = 5
Arr[] = {5, 1, 2, 3, 4}
Output: 1
Explanation: The given array is 5 1 2 3 4. 
The original sorted array is 1 2 3 4 5. 
We can see that the array was rotated 
1 times to the right.

APPROACH:
To find the value of K, we can use binary search.
1. Initialize low = 0 and high = N-1, where N is the size of the array.
2. While low < high, calculate mid = low + (high - low) / 2.
3. Check if arr[mid] > arr[n-1].
    - If true, it means the rotation point lies on the right side of mid, so update low = mid + 1.
    - If false, it means the rotation point lies on the left side of mid or mid is the rotation point, so update high = mid.
4. After the loop ends, low will be pointing to the rotation point.
5. Return low as the value of K.

CODE:
*/

int findKRotation(int arr[], int n) {
    int low = 0, high = n - 1;
    while (low < high) {
        int mid = low + (high - low) / 2;
        if (arr[mid] > arr[n - 1])
            low = mid + 1;
        else
            high = mid;
    }
    return low;
}

// TIME COMPLEXITY: O(log n)
// SPACE COMPLEXITY: O(1)
```

### 2D Arrays

#### 1.Row_with_maximum_number_of_1's

```cpp
/*
QUESTION:-
Given a boolean 2D array of n x m dimensions where each row is sorted. Find the 0-based index of the first row that has the maximum number of 1's.

Example 1:

Input:
N = 4 , M = 4
Arr[][] = {{0, 1, 1, 1},
           {0, 0, 1, 1},
           {1, 1, 1, 1},
           {0, 0, 0, 0}}
Output: 2
Explanation: Row 2 contains 4 1's (0-based indexing).
*/

/*
APPROACH:-
-> We can use two pointer i and j which indicates current row and col
-> As we know the matrix is row-wise sorted we can intilaize j=m-1 i.e. last col and i=0 i.e. first row
-> Now, the idea is we will keep moving left j while we occur 1 and if 0 is found we will check in next row
-> The last row where we encountered 1 will be our ans

                {*0, *1, *1, *1}
                {*0,  0,  1,  1}
out of matrix  *{*1,  1,  1,  1} ---> ans
                {0,  0,  0,  0}



*/

// CODE:-
int rowWithMax1s(vector<vector<int>> arr, int n, int m)
{
    int j = m - 1;
    int i = 0;
    int ans = -1;
    while (j >= 0 && i < n)
    {
        while (arr[i][j] == 1)
        {
            ans = i;
            j--;
        }
        if (i < n)
            i++;
    }
    return ans;
}

// TIME COMPLEXITY = O(N+M)
// SPACE COMPLEXITY = O(0)```

#### 2.Search_in_sorted_matrix

```cpp
/*
QUESTION:-
You are given an m x n integer matrix matrix with the following two properties:

Each row is sorted in non-decreasing order.
The first integer of each row is greater than the last integer of the previous row.
Given an integer target, return true if target is in matrix or false otherwise.

You must write a solution in O(log(m * n)) time complexity.



Example 1:
Input:  matrix = [[1,3,5,7]
                [10,11,16,20]
                [23,30,34,60]]
        target = 3
Output: true
*/

/*
APPROACH:-
-> Since the array is sorted we can use binary search low = 0 and high = n*m-1 i.e. total number of elements
-> Value at mid position could be accessed by matrix[mid/m][mid%m]
-> Then, follow the traditional binary search
*/

// CODE:-
bool searchMatrix(vector<vector<int>> &matrix, int target)
{
    int n = matrix.size();
    int m = matrix[0].size();
    int low = 0;
    int high = n * m - 1;
    while (low <= high)
    {
        int mid = low + (high - low) / 2;
        int val = matrix[mid / m][mid % m];
        if (val == target)
            return true;
        else if (val > target)
            high = mid - 1;
        else
            low = mid + 1;
    }
    return false;
}

// TIME COMPLEXITY = O(log(M * N))
// SPACE COMPLEXITY = O(0)```

#### 3.Search_in_rowwise_sorted_matrix

```cpp
/*
QUESTION:
Write an efficient algorithm that searches for a value target in an m x n integer matrix matrix. This matrix has the following properties:
- Integers in each row are sorted in ascending order from left to right.
- Integers in each column are sorted in ascending order from top to bottom.

Example 1:
Input: matrix = [
  [1, 4, 7, 11, 15],
  [2, 5, 8, 12, 19],
  [3, 6, 9, 16, 22],
  [10, 13, 14, 17, 24],
  [18, 21, 23, 26, 30]
], target = 5
Output: true
Explanation: The element 5 is present in the matrix.

Example 2:
Input: matrix = [
  [1, 4, 7, 11, 15],
  [2, 5, 8, 12, 19],
  [3, 6, 9, 16, 22],
  [10, 13, 14, 17, 24],
  [18, 21, 23, 26, 30]
], target = 20
Output: false
Explanation: The element 20 is not present in the matrix.

APPROACH:
We can start the search from the top-right element or the bottom-left element and move towards the target element based on the properties of the matrix.

1. Initialize the current position to the top-right element (row = 0, col = n-1), where n is the number of columns in the matrix.
2. While the current position is within the matrix boundaries:
     - If the current element is equal to the target, return true.
     - If the current element is greater than the target, move left to the previous column.
     - If the current element is less than the target, move down to the next row.
3. If the loop exits without finding the target, return false.

CODE:
*/

bool searchMatrix(vector<vector<int>>& matrix, int target) {
    int row = 0, col = matrix[0].size() - 1;
    while (row < matrix.size() && col >= 0) {
        if (matrix[row][col] == target)
            return true;
        else if (matrix[row][col] > target)
            col--;
        else
            row++;
    }
    return false;
}

/*
Time Complexity: The time complexity of this algorithm is O(m + n), where m is the number of rows and n is the number of columns in the matrix.
                In the worst case, we may need to traverse through the entire row or column of the matrix.
Space Complexity: The space complexity is O(1) since we are using constant extra space.
*/```

#### 4.Peak_element_in_matrix

```cpp
/*
QUESTION:
A peak element in a 2D grid is an element that is strictly greater than all of its adjacent neighbors to the left, right, top, and bottom.

Given a 0-indexed m x n matrix mat where no two adjacent cells are equal, find any peak element mat[i][j] and return the length 2 array [i,j].

You may assume that the entire matrix is surrounded by an outer perimeter with the value -1 in each cell.

You must write an algorithm that runs in O(m log(n)) or O(n log(m)) time.

Example 1:
Input: mat = [[1,4],[3,2]]
Output: [0,1]
Explanation: Both 3 and 4 are peak elements so [1,0] and [0,1] are both acceptable answers.

Example 2:
Input: mat = [[10,20,15],[21,30,14],[7,16,32]]
Output: [1,1]
Explanation: Both 30 and 32 are peak elements so [1,1] and [2,2] are both acceptable answers.

APPROACH:
- Perform a binary search on the columns of the matrix.
- Find the maximum element in each column and check if it is a peak element by comparing it with its adjacent elements.
- If it is a peak element, return its position [i, j].

TIME COMPLEXITY: O(m log(n)) or O(n log(m)) - Binary search is performed on the columns of the matrix.
SPACE COMPLEXITY: O(1) - Constant space is used.

CODE:
*/

int max_finder(vector<int>& row) {
    int maxi = INT_MIN;
    int ans = -1;
    for (int i = 0; i < row.size(); i++) {
        if (row[i] > maxi) {
            maxi = row[i];
            ans = i;
        }
    }
    return ans;
}

vector<int> findPeakGrid(vector<vector<int>>& mat) {
    int n = mat.size();
    int low = 0, high = n - 1;
    while (low <= high) {
        int mid = low + (high - low) / 2;
        int col = max_finder(mat[mid]);
        if ((mid == 0 || mat[mid][col] > mat[mid - 1][col]) && 
            (mid == n - 1 || mat[mid][col] > mat[mid + 1][col]))
            return {mid, col};
        else {
            if (mid != 0 && mat[mid][col] < mat[mid - 1][col])
                high = mid - 1;
            else
                low = mid + 1;
        }
    }
    return {-1, -1};
}

/*
TIME COMPLEXITY: O(m log(n)) or O(n log(m)) - Binary search is performed on the columns of the matrix.
SPACE COMPLEXITY: O(1) - Constant space is used.
*/```

#### 5.Matrix_median

```cpp
/*QUESTION:

Given a row-wise sorted matrix of size R*C where R and C are always odd, find the median of the matrix.

Example:

Input:
R = 3, C = 3
M = [[1, 3, 5], 
     [2, 6, 9], 
     [3, 6, 9]]
Output: 5
Explanation: Sorting matrix elements gives us {1, 2, 3, 3, 5, 6, 6, 9, 9}. Hence, 5 is the median. 

APPROACH:

To find the median of a row-wise sorted matrix, we can follow these steps:

1. Initialize two variables, `low` and `high`, to keep track of the minimum and maximum elements in the matrix.
2. Iterate through each row and update `low` with the minimum value of the first element in each row and `high` with the maximum value of the last element in each row.
3. Perform binary search between `low` and `high`.
4. For each iteration of binary search, count the number of elements in the matrix that are less than or equal to the mid value.
   - If the count is less than the desired median position, update `low` to mid + 1.
   - If the count is greater than or equal to the desired median position, update the answer with the mid value and update `high` to mid - 1.
5. Repeat steps 3-4 until `low` becomes greater than `high`.
6. Return the final answer as the median of the matrix.

CODE:*/

int median(vector<vector<int>>& matrix, int R, int C) {
    int low = INT_MAX;
    int high = INT_MIN;
    int opt_cnt = (R * C + 1) / 2;
    int ans = -1;

    for (int i = 0; i < R; i++) {
        low = min(low, matrix[i][0]);
        high = max(high, matrix[i][C - 1]);
    }

    while (low <= high) {
        int mid = low + (high - low) / 2;
        int cnt = 0;
        for (int i = 0; i < R; i++) {
            cnt += upper_bound(matrix[i].begin(), matrix[i].end(), mid) - matrix[i].begin();
        }
        if (cnt < opt_cnt)
            low = mid + 1;
        else {
            ans = mid;
            high = mid - 1;
        }
    }

    return ans;
}

/*
TIME COMPLEXITY: O(R * log(C) * log(range)), where R is the number of rows, C is the number of columns, and range is the difference between the minimum and maximum elements in the matrix. 
                The algorithm performs binary search on each row, which takes O(log(C)) time, and the outer binary search iterates log(range) times.
SPACE COMPLEXITY: O(1) as the algorithm only uses a constant amount of additional space to store variables.
*/```

### In Search Space

#### 01.Square_root_of_number

```cpp
/*
QUESTION:
Given an integer x, find the square root of x. If x is not a perfect square, then return floor(√x).

Example:

Input:
x = 5
Output: 2
Explanation: Since 5 is not a perfect square, the floor of the square root of 5 is 2.

Input:
x = 4
Output: 2
Explanation: Since 4 is a perfect square, the square root of 4 is 2.

APPROACH:
We can use binary search to find the square root of x. 
1. Initialize the search space with low = 1 and high = x.
2. While low is less than or equal to high:
     - Calculate the mid of the search space.
     - If the square of mid is equal to x, return mid as the square root.
     - If the square of mid is less than x, update the answer to mid and set low = mid + 1 to search for a larger value.
     - If the square of mid is greater than x, set high = mid - 1 to search for a smaller value.
3. Return the answer, which represents the floor of the square root of x.

CODE:
*/

long long int floorSqrt(long long int x) 
{
    long long int low = 1, high = x;
    long long int ans = -1;
    while(low <= high){
        long long int mid = low + (high - low) / 2;
        if(x == mid * mid)
            return mid;
        else if(mid * mid < x){
            ans = mid;
            low = mid + 1;
        }
        else
            high = mid - 1;
    }
    return ans;
}

/*
Time Complexity: O(log(x))
Space Complexity: O(1)
*/```

#### 02.Nth_root_of_integer

```cpp
/*
QUESTION:
You are given 2 numbers (n, m); the task is to find n√m (nth root of m).

Example:

Input: n = 2, m = 9
Output: 3
Explanation: 3^2 = 9

Input: n = 3, m = 9
Output: -1
Explanation: 3rd root of 9 is not an integer.

APPROACH:
We can use a binary search algorithm to find the nth root of m.
1. Initialize the search range with low = 1 and high = m.
2. While low is less than or equal to high:
   - Calculate the mid value as the average of low and high.
   - If mid raised to the power of n is equal to m, return mid.
   - If mid raised to the power of n is less than m, update low to mid + 1.
   - If mid raised to the power of n is greater than m, update high to mid - 1.
3. If the loop exits without finding the nth root, return -1.


CODE:
*/

int NthRoot(int n, int m) {
    int low = 1, high = m;
    while (low <= high) {
        long long mid = low + (high - low) / 2;
        if (pow(mid, n) == m)
            return mid;
        else if (pow(mid, n) < m)
            low = mid + 1;
        else
            high = mid - 1;
    }
    return -1;
}

/*
TIME COMPLEXITY: O(log m)
The binary search algorithm runs in logarithmic time complexity as it reduces the search range by half at each step.

SPACE COMPLEXITY: O(1)
The algorithm uses a constant amount of space to store the variables and perform calculations.
*/```

#### 03.Koko_eating_banana

```cpp
/*
QUESTION:
Koko loves to eat bananas. There are n piles of bananas, the ith pile has piles[i] bananas. The guards have gone and will come back in h hours.

Koko can decide her bananas-per-hour eating speed of k. Each hour, she chooses some pile of bananas and eats k bananas from that pile. If the pile has less than k bananas, she eats all of them instead and will not eat any more bananas during this hour.

Koko likes to eat slowly but still wants to finish eating all the bananas before the guards return.

Return the minimum integer k such that she can eat all the bananas within h hours.

EXAMPLES:
Input: piles = [3,6,7,11], h = 8
Output: 4

Input: piles = [30,11,23,4,20], h = 5
Output: 30

APPROACH:
- We can apply binary search to find the minimum eating speed.
- The eating speed can range from 1 to the maximum number of bananas in a pile.
- For each eating speed, we check if it is possible to finish eating all the bananas within h hours.
- We calculate the required time based on the eating speed, considering the number of bananas in each pile.
- If the required time is less than or equal to h, it means it is possible to finish eating all the bananas within h hours.
- We update the answer accordingly and continue the binary search.


CODE:
*/

bool isPossible(int mid, vector<int>& piles, int h){
    long req = 0;
    for(auto it:piles){
        int time = it/mid;
        req += time;
        if(it%mid!=0) req++;
    }
    if(req<=h)
        return true;
    return false;
}

int minEatingSpeed(vector<int>& piles, int h) {
    int ans = -1;
    int low = 1, high = INT_MIN;
    for(auto it:piles){
        high = max(high,it);
    }
    while(low<=high){
        int mid = low+(high-low)/2;
        if(isPossible(mid,piles,h)){
            ans = mid;
            high = mid-1;
        }
        else{
            low = mid+1;
        }
    }
    return ans;
}

// TIME COMPLEXITY: O(N log M), where N is the number of piles and M is the maximum number of bananas in a pile.
// SPACE COMPLEXITY: O(1)```

#### 04.Minimum_days_to_make_boquets

```cpp
/*
Question:
You are given an integer array bloomDay, an integer m, and an integer k. You want to make m bouquets. To make a bouquet, you need to use k adjacent flowers from the garden.

The garden consists of n flowers, where the i-th flower will bloom on the bloomDay[i] day and can be used in exactly one bouquet.

Return the minimum number of days you need to wait to be able to make m bouquets from the garden. If it is impossible to make m bouquets, return -1.

Example:

Input:
bloomDay = [1,10,3,10,2]
m = 3
k = 1

Output:
3

Explanation:
Let us see what happened in the first three days. x means flower bloomed and _ means flower did not bloom in the garden.
We need 3 bouquets each should contain 1 flower.
After day 1: [x, _, _, _, _]   // we can only make one bouquet.
After day 2: [x, _, _, _, x]   // we can only make two bouquets.
After day 3: [x, _, x, _, x]   // we can make 3 bouquets. The answer is 3.
*/

/*
Approach:
- Use binary search to find the minimum number of days required to make m bouquets.
- The search space will be between the minimum and maximum bloom day.
- For each mid value, simulate the process of making bouquets.
- Count the number of bouquets that can be made using k adjacent flowers on or after the current day.
- If the count is equal to or greater than m, update the answer and search in the lower half of the search space.
- If the count is less than m, search in the upper half of the search space.
*/

bool isPossible(int mid, vector<int>& bloomDay, int m, int k) {
    int bqts = 0, temp = 0;
    for(auto it:bloomDay){
        if(it<=mid)
            temp++;
        else
            temp = 0;
        if(temp==k){
            bqts++;
            temp = 0;
        }
    }
    if(bqts>=m)
        return true;
    return false;
}

int minDays(vector<int>& bloomDay, int m, int k) {
    if((long)m*k > bloomDay.size())
        return -1;

    int ans = -1;
    int low = INT_MAX, high = INT_MIN;
    for(auto it:bloomDay){
        low = min(low,it);
        high = max(high,it);
    }

    while(low<=high){
        int mid = low+(high-low)/2;
        if(isPossible(mid,bloomDay,m,k)){
            ans = mid;
            high = mid-1;
        }
        else{
            low = mid+1;
        }
    }
    return ans;
}

// Time Complexity: The binary search approach takes O(log n), where n is the number of elements in the `bloomDay` array.
// Space Complexity: The space complexity is O(1) since we are using a constant amount of extra space.```

#### 05.Find_smallest_integer

```cpp
/*
Question:
You are given an array of integers nums and an integer threshold. We need to find the smallest divisor
such that the result of dividing each element of the array by the divisor and summing up the results
is less than or equal to the threshold.

Example:
Input: nums = [1,2,5,9], threshold = 6
Output: 5
Explanation: We can get a sum of 17 (1+2+5+9) if the divisor is 1.
If the divisor is 4, we can get a sum of 7 (1+1+2+3).
If the divisor is 5, the sum will be 5 (1+1+1+2).
The smallest divisor that gives a sum less than or equal to the threshold is 5.

Approach:
- Start with a range of possible divisors from 1 to the maximum value in the array.
- Use binary search to find the smallest divisor that satisfies the given condition.
- Check the midpoint of the range and calculate the sum of divisions using the current divisor.
- If the sum is less than or equal to the threshold, update the answer and continue searching in the lower half of the range.
- If the sum is greater than the threshold, search in the upper half of the range.
- Repeat this process until the range is narrowed down to a single value, which will be the smallest divisor.

Code:
*/

int smallestDivisor(vector<int>& nums, int threshold) {
    int ans = -1;
    int low = 1, high = INT_MIN;

    // Finding the maximum value in the array
    for (auto it : nums)
        high = max(high, it);

    // Binary search for the smallest divisor
    while (low <= high) {
        int mid = low + (high - low) / 2;
        int sum = 0;
        for (auto num : nums) {
            sum += (num + mid - 1) / mid;
        }
        if (sum <= threshold) {
            ans = mid;
            high = mid - 1;
        } else {
            low = mid + 1;
        }
    }
    return ans;
}

// Time Complexity: O(n log(max(nums)))
// Space Complexity: O(1)
```

#### 06.Capacity_to_ship_packages

```cpp
/*
Question:
A conveyor belt has packages that must be shipped from one port to another within days days.

The ith package on the conveyor belt has a weight of weights[i]. Each day, we load the ship with packages on the conveyor belt (in the order given by weights). We may not load more weight than the maximum weight capacity of the ship.

Return the least weight capacity of the ship that will result in all the packages on the conveyor belt being shipped within days days.

Example:

Input: weights = [1,2,3,4,5,6,7,8,9,10], days = 5
Output: 15
Explanation: A ship capacity of 15 is the minimum to ship all the packages in 5 days like this:
1st day: 1, 2, 3, 4, 5
2nd day: 6, 7
3rd day: 8
4th day: 9
5th day: 10

Approach:
To find the least weight capacity of the ship, we can use binary search. We set the low and high as the minimum and maximum weight from the weights array, respectively. Then, we iterate through the weights and check if it can be accommodated within the current capacity. If it can, we subtract the weight from the capacity. If it cannot, we increment the required number of days and update the capacity with the current weight. We continue this process until we find the minimum capacity that satisfies the given number of days.

Code:
*/

bool isPossible(int mid, vector<int>& weights, int days){
    int req_day = 1, temp = mid;
    for(auto it:weights){
        if(it <= temp){
            temp -= it;
        }
        else{
            req_day++;
            if(it > mid)
                return false;
            temp = mid - it;
        }
    }
    if(req_day <= days)
        return true;
    return false;
}

int shipWithinDays(vector<int>& weights, int days) {
    int ans = -1;
    int low = INT_MAX, high = 0;
    for(auto it:weights){
        low = min(low, it);
        high += it;
    }
    while(low <= high){
        int mid = low + (high - low) / 2;
        if(isPossible(mid, weights, days)){
            ans = mid;
            high = mid - 1;
        }
        else
            low = mid + 1;
    }
    return ans;
}

/*
- Time Complexity: O(N log M), where N is the size of the weights array and M is the sum of all the weights.
- Space Complexity: O(1) as we are using a constant amount of extra space.
*/

```

#### 08.Aggresive_cows

```cpp
/*
Question:
In the universe Earth C-137, Rick discovered a special form of magnetic force between two balls if they are put in his new invented basket. Rick has n empty baskets, the ith basket is at position[i], Morty has m balls and needs to distribute the balls into the baskets such that the minimum magnetic force between any two balls is maximum.

Rick stated that magnetic force between two different balls at positions x and y is |x - y|.

Given the integer array position and the integer m. Return the required force.

Example:

Input: position = [1,2,3,4,7], m = 3
Output: 3
Explanation: Distributing the 3 balls into baskets 1, 4 and 7 will make the magnetic force between ball pairs [3, 3, 6]. The minimum magnetic force is 3. We cannot achieve a larger minimum magnetic force than 3.

Approach:
- Sort the position array in ascending order to simplify the possibility check.
- Use binary search to find the maximum minimum magnetic force.
- Set the low and high values for the binary search.
- While the low value is less than or equal to the high value, calculate the mid value.
- Check if it is possible to distribute the balls with a minimum magnetic force of mid using the isPossible() function.
- If it is possible, update the answer and set the low value to mid + 1.
- If it is not possible, set the high value to mid - 1.
- Return the answer.

Code:
*/

bool isPossible(int mid, vector<int>& position, int m){
    int placeM = 1;
    int start = 0;
    for(int i=1; i<position.size(); i++){
        if(position[i]-position[start]>=mid){
            placeM++;
            start = i;
        }
    }
    if(placeM>=m)
        return true;
    return false;
}

int maxDistance(vector<int>& position, int m) {
    sort(position.begin(),position.end());
    int low = 1, high = position[position.size()-1]-position[0];
    int ans = -1; 
    while(low<=high){
        int mid = low+(high-low)/2;
        if(isPossible(mid,position,m)){
            ans = mid;
            low = mid+1;
        }
        else{
            high = mid-1;
        }
    }
    return ans;
}

/*
Time Complexity: O(n log n), where n is the size of the position array. Sorting the array takes O(n log n) time and the binary search takes O(log n) time.
Space Complexity: O(1), constant space is used.
*/
```

#### 09.Book_allocation

```cpp
/*
Question:
You have N books, each with Ai number of pages. M students need to be allocated contiguous books, with each student getting at least one book. Out of all the permutations, the goal is to find the permutation where the student with the most pages allocated to him gets the minimum number of pages, out of all possible permutations.

Note: Return -1 if a valid assignment is not possible, and allotment should be in contiguous order.

Example:

Input:
N = 4
A[] = {12,34,67,90}
M = 2
Output: 113
Explanation:
Allocation can be done in following ways:
{12} and {34, 67, 90} Maximum Pages = 191
{12, 34} and {67, 90} Maximum Pages = 157
{12, 34, 67} and {90} Maximum Pages = 113.
Therefore, the minimum of these cases is 113, which is selected as the output.

Approach:
- We can use binary search to find the minimum number of pages that can be allocated to the student with the most pages.
- The range for binary search will be from the minimum number of pages in the array to the sum of all the pages in the array.
- For each mid value, we will check if it is possible to allocate the books in a way that the maximum number of pages for a student is less than or equal to mid.
- To check this, we iterate through the array of pages and keep track of the number of students and the sum of pages allocated to the current student.
- If at any point, the sum exceeds the mid value, we increment the number of students and reset the sum to the current page value.
- If the number of students exceeds the given M, it means we need more students to allocate the pages, so we return false.
- If at the end, the number of students is less than or equal to M, it means it is possible to allocate the pages within the given constraints, so we return true.
- Finally, we perform binary search and find the minimum mid value that returns true in the isPossible function.

Code:
*/

bool isPossible(int mid, int A[], int N, int M) {
    int pos_m = 1;
    int temp = 0;
    for (int i = 0; i < N; i++) {
        if (temp + A[i] <= mid) {
            temp += A[i];
        } else {
            pos_m++;
            if (A[i] > mid)
                return false;
            temp = A[i];
        }
    }
    if (pos_m <= M)
        return true;
    return false;
}

int findPages(int A[], int N, int M) {
    if (M > N)
        return -1;
    int low = INT_MAX, high = 0;
    int ans = -1;
    for (int i = 0; i < N; i++) {
        low = min(low, A[i]);
        high += A[i];
    }
    while (low <= high) {
        int mid = low + (high - low) / 2;
        if (isPossible(mid, A, N, M)) {
            ans = mid;
            high = mid - 1;
        } else {
            low = mid + 1;
        }
    }
    return ans;
}

/*
Time Complexity: O(N log S), where N is the number of books and S is the sum of all the pages in the array. The binary search takes log S iterations, and for each iteration, we check the validity of allocation in O(N) time.
Space Complexity: O(1), as we are using a constant amount of extra space.
*/```

#### 10.Split_array_largest

```cpp
/*
Question: Given an integer array nums and an integer k, split nums into k non-empty subarrays such that the largest sum of any subarray is minimized. Return the minimized largest sum of the split.

Example:
Input: nums = [7,2,5,10,8], k = 2
Output: 18
Explanation: There are four ways to split nums into two subarrays. The best way is to split it into [7,2,5] and [10,8], where the largest sum among the two subarrays is only 18.

Approach:
- The problem can be solved using the binary search algorithm.
- We need to find the range of possible values for the minimized largest sum.
- The lower bound of the range is the maximum element in the array (as each subarray must contain at least one element).
- The upper bound of the range is the sum of all elements in the array (as the largest sum cannot exceed the total sum of the array).
- We perform binary search within this range to find the minimum largest sum that satisfies the given condition.
- In each iteration, we calculate the mid value of the range and check if it is a valid solution using a helper function.
- The helper function checks if it is possible to split the array into k subarrays with a maximum sum of mid.
- If it is possible, we update the answer and search the lower half of the range.
- If it is not possible, we search the upper half of the range.
- We continue this process until we find the optimal solution.

Time Complexity: O(n * log(sum of array))
Space Complexity: O(1)
*/

bool isPossible(int mid, vector<int>& nums, int k) {
    int pos_parts = 1, temp = 0;
    for (auto it : nums) {
        if (temp + it <= mid) {
            temp += it;
        } else {
            pos_parts++;
            if (it > mid)
                return false;
            temp = it;
        }
    }
    if (pos_parts <= k)
        return true;
    return false;
}

int splitArray(vector<int>& nums, int k) {
    int low = INT_MAX, high = 0;
    int ans = -1;
    for (auto it : nums) {
        low = min(low, it);
        high += it;
    }
    while (low <= high) {
        int mid = low + (high - low) / 2;
        if (isPossible(mid, nums, k)) {
            ans = mid;
            high = mid - 1;
        } else
            low = mid + 1;
    }
    return ans;
}
```

#### 11.Kth_missing_number

```cpp
/*
Question: Given a sorted array arr of positive integers and an integer k, find the kth positive integer that is missing from the array.

Example:
Input: arr = [2,3,4,7,11], k = 5
Output: 9
Explanation: The missing positive integers are [1,5,6,8,9,10,12,13,...]. The 5th missing positive integer is 9.

Approach:
- We can solve this problem by finding the position in the array where the count of missing positive integers becomes greater than or equal to k.
- Initialize a variable `low` to 0 to represent the start of the array.
- Initialize a variable `high` to the size of the array minus 1 to represent the end of the array.
- Initialize a variable `pos` to -1 to store the position of the missing integer.
- Perform a binary search on the array:
  - Calculate the middle index `mid` using the formula `low + (high - low) / 2`.
  - If the count of missing positive integers in the subarray from the start to `mid` is less than k, update `low` to `mid + 1`.
  - Otherwise, update `pos` to `mid` and update `high` to `mid - 1`.
- After the binary search, check if a missing integer was found:
  - If `pos` is still -1, it means that the missing integer should be after the last element in the array. Return the sum of the size of the array and k.
  - Otherwise, return `pos + k` as the kth missing positive integer.

Time Complexity: O(log n), where n is the size of the array.
Space Complexity: O(1)

*/

int findKthPositive(vector<int>& arr, int k) {
    int low = 0, high = arr.size() - 1;
    int pos = -1;

    while (low <= high) {
        int mid = low + (high - low) / 2;

        if ((arr[mid] - (mid + 1)) < k)
            low = mid + 1;
        else {
            pos = mid;
            high = mid - 1;
        }
    }

    if (pos == -1)
        return arr.size() + k;

    return pos + k;
}
```

#### 12.Gas_station

```cpp
/*
Questions:-
We have an horizontal number line. On that number line, we have gas stations at positions stations[0], stations[1], ..., stations[N-1], where N = size of the stations array. Now, we add K more gas stations so that D, the maximum distance between adjacent gas stations, is minimized. We have to find the smallest possible value of D. Find the answer exactly to 2 decimal places.

Example 1:

Input:
N = 10
stations = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
K = 9
Output: 0.50
Explanation: Each of the 9 stations can be added mid way between all the existing adjacent stations.
Example 2:

Input:
N = 10
stations = [3,6,12,19,33,44,67,72,89,95]
K = 2
Output: 14.00
Explanation: Construction of gas stations at 86 locations

Approach:
- To minimize the maximum distance between adjacent gas stations, we can perform binary search on the possible range of distances.
- Initialize `low` to 0 and `high` to the maximum distance between adjacent existing gas stations.
- While `high - low` is greater than a small threshold (e.g., 1e-6), calculate the mid-point `mid` between `low` and `high`.
- Check if it is possible to add `K` additional gas stations such that the maximum distance between adjacent gas stations is less than or equal to `mid`.
  - Iterate over the existing gas stations and check the distance between adjacent stations.
  - If the total number of additional stations required is less than or equal to `K`, it is possible to achieve the maximum distance `mid`.
- If it is possible, update `high` to `mid`, as we are looking for smaller distances.
- Otherwise, update `low` to `mid`.
- Finally, return the value of `low` plus a small value (e.g., 0.000001) to represent the answer to 2 decimal places.

Time Complexity: O(N log M), where N is the number of existing gas stations and M is the range of distances between adjacent gas stations.
Space Complexity: O(1), as we are using constant extra space.
*/

bool isPossible(double mid, vector<int>& stations, int K) {
    int req_stations = 0;
    for (int i = 1; i < stations.size(); i++) {
        req_stations += floor((stations[i] - stations[i - 1]) / mid);
    }
    return req_stations <= K;
}

double findSmallestMaxDist(vector<int>& stations, int K) {
    double low = 0, high = stations[stations.size() - 1] - stations[0];
    while (high - low > 1e-6) {
        double mid = low + (high - low) / 2;
        if (isPossible(mid, stations, K)) {
            high = mid;
        } else {
            low = mid;
        }
    }
    return low + 0.000001;
}
```

#### 13.Median_of_two_sorted_arrays

```cpp
/*QUESTION:
Given two sorted arrays nums1 and nums2 of sizes m and n respectively, you need to find the median of the two sorted arrays.

APPROACH:
To find the median of two sorted arrays, we can apply the concept of binary search. The overall time complexity of the solution should be O(log (m+n)).

1. First, we ensure that nums1 is the smaller sized array. If not, we swap nums1 and nums2.
2. Calculate the optimal count opt_cnt, which is (nums1.size() + nums2.size() + 1) / 2. This represents the median index in the merged array.
3. Initialize low to 0 and high to nums1.size() - 1.
4. Perform binary search until low is less than or equal to high:
     - Calculate the cut1 as low + (high - low) / 2, which represents the potential index to partition nums1.
     - Calculate cut2 as opt_cnt - cut1, which represents the corresponding index in nums2.
     - Calculate l1, l2, r1, and r2 as the left and right elements around the potential partition points.
     - If l1 is less than or equal to r2 and l2 is less than or equal to r1, it means we have found the correct partition points.
          - If the total number of elements is even, return the average of the maximum of l1 and l2 and the minimum of r1 and r2.
          - If the total number of elements is odd, return the maximum of l1 and l2.
     - If l1 is greater than r2, move the high pointer to cut1 - 1.
     - Otherwise, move the low pointer to cut1 + 1.
5. If no median is found, return 0.0.

CODE:*/
double findMedianSortedArrays(vector<int>& nums1, vector<int>& nums2) {
    if (nums1.size() > nums2.size())
        return findMedianSortedArrays(nums2, nums1);
        
    int opt_cnt = (nums1.size() + nums2.size() + 1) / 2;
    int low = 0, high = nums1.size();
    
    while (low <= high) {
        int cut1 = low + (high - low) / 2;
        int cut2 = opt_cnt - cut1;
        int l1, l2, r1, r2;

        (cut1 - 1 < 0) ? l1 = INT_MIN : l1 = nums1[cut1 - 1];
        (cut2 - 1 < 0) ? l2 = INT_MIN : l2 = nums2[cut2 - 1];
        (cut1 >= nums1.size()) ? r1 = INT_MAX : r1 = nums1[cut1];
        (cut2 >= nums2.size()) ? r2 = INT_MAX : r2 = nums2[cut2];

        if (l1 <= r2 && l2 <= r1) {
            if ((nums1.size() + nums2.size()) % 2 == 0)
                return (max(l1, l2) + min(r1, r2)) / 2.0;
            return max(l1, l2);
        } else if (l1 > r2) {
            high = cut1 - 1;
        } else {
            low = cut1 + 1;
        }
    }
    return 0.0;
}

/*
COMPLEXITY ANALYSIS:
- Time complexity: O(log(min(m, n))), where m and n are the sizes of the input arrays nums1 and nums2, respectively. We perform binary search on the smaller array.
- Space complexity: O(1), as we use constant extra space throughout the algorithm.
*/
```

#### 14.Kth_element_of_two_sorted_arrays

```cpp
/*
Question:-
Given two sorted arrays arr1 and arr2 of size N and M respectively and an element K.
Find the element that would be at the kth position of the final sorted array.

Example:- 

Input:
arr1[] = {2, 3, 6, 7, 9}
arr2[] = {1, 4, 8, 10}
k = 5
Output:
6
Explanation:
The final sorted array would be -
1, 2, 3, 4, 6, 7, 8, 9, 10
The 5th element of this array is 6.

Approach:
1. Compare the sizes of the two arrays, arr1 and arr2. If the size of arr1 is greater than arr2, swap the arrays to ensure arr1 is the smaller sized array.
2. Set the low and high variables for binary search.
   - If m < k, set low = k - m, otherwise set low = 0.
   - If k < n, set high = k, otherwise set high = n.
3. Perform binary search within the range [low, high] to find the kth element.
4. In each iteration of binary search:
   - Calculate the cut positions, cut1 and cut2, based on the mid position.
   - Determine the left and right elements of arr1 and arr2 based on the cut positions.
   - Compare the left and right elements and adjust the low and high pointers accordingly.
5. Return the maximum element among the left elements, as it would be the kth element in the final sorted array.

CODE
*/

int kthElement(int arr1[], int arr2[], int n, int m, int k)
{
    // assuming arr1 is the smaller sized array
    if (n > m)
        kthElement(arr2, arr1, m, n, k);

    int low, high;
    (m < k) ? low = k - m : low = 0;
    (k < n) ? high = k : high = n;

    while (low <= high) {
        int cut1 = low + (high - low) / 2;
        int cut2 = k - cut1;

        int l1, l2, r1, r2;

        (cut1 - 1 < 0) ? l1 = INT_MIN : l1 = arr1[cut1 - 1];
        (cut2 - 1 < 0) ? l2 = INT_MIN : l2 = arr2[cut2 - 1];
        (cut1 >= n) ? r1 = INT_MAX : r1 = arr1[cut1];
        (cut2 >= m) ? r2 = INT_MAX : r2 = arr2[cut2];

        if (l1 <= r2 && l2 <= r1) {
            return max(l1, l2);
        }
        else if (l1 > r2) {
            high = cut1 - 1;
        }
        else {
            low = cut1 + 1;
        }
    }
}

/*
Time Complexity: O(log(min(N, M)))
Space Complexity: O(1)
*/
```


## 03.Strings

### 1.Easy

#### 01.Remove_outer_parenthesis

```cpp
/*
Question:
Given a valid parentheses string `s`, remove the outermost parentheses of every primitive string in the primitive decomposition of `s`.

Approach:
- We can iterate through the characters of the string and keep track of the number of open parentheses encountered.
- Whenever we encounter an opening parenthesis, if the count of open parentheses is greater than 0, we append it to the result string.
- When we encounter a closing parenthesis, we decrement the count of open parentheses and append it to the result string only if the count is greater than 1.

Code:
*/
string removeOuterParentheses(string s) {
    string res;
    int opened = 0;

    for (auto c : s) {
        if (c == '(') {
            if (opened > 0)
                res += c;
            opened++;
        } else {
            if (opened > 1)
                res += c;
            opened--;
        }
    }

    return res;
}
/*
Time Complexity: O(N), where N is the length of the input string `s`.
Space Complexity: O(N), where N is the length of the input string `s`.
*/```

#### 02.Reverse_words_in_string

```cpp
/*
Question:
Given an input string s, reverse the order of the words.
A word is defined as a sequence of non-space characters. The words in s will be separated by at least one space.
Return a string of the words in reverse order concatenated by a single space.
Note that s may contain leading or trailing spaces or multiple spaces between two words. The returned string should only have a single space separating the words. Do not include any extra spaces.

Example:
Input: s = "the sky is blue"
Output: "blue is sky the"

Approach:
- Initialize an empty string 'ans' to store the reversed words.
- Initialize 'start' and 'end' variables to keep track of the start and end indices of each word.
- Iterate through the input string 's'.
- Ignore leading spaces by advancing the iterator 'i' until a non-space character is found.
- Set 'start' to the current index 'i'.
- Find the end index 'end' of the current word by advancing 'i' until a space or the end of the string is encountered.
- Extract the current word using the substr() function and store it in a temporary string 'temp'.
- Reverse the characters in 'temp'.
- Append 'temp' to 'ans' with a space delimiter.
- Reverse the characters in 'ans' to get the reversed order of words.
- Remove any leading or trailing spaces in 'ans'.
- Return the resulting string 'ans'.

Code:
*/

string reverseWords(string s) {
    string ans = "";
    int start = -1, end = -1;
    for(int i=0; i<s.size(); i++){
        while(s[i]==' ')
            i++;
        start = i;
        while(i<s.size() && s[i]!=' ')
            i++;
        end = i;
        string temp = s.substr(start,end-start);
        reverse(temp.begin(),temp.end());
        ans = ans+" "+temp;
    }
    reverse(ans.begin(),ans.end());
    int i=0, j=ans.size()-1;
    while(ans[i]==' ')
        i++;
    while(ans[j]==' ')
        j--;
    ans = ans.substr(i,j-i+1);
    return ans;
}

/*
Time Complexity: O(n), where n is the length of the input string 's'.
Space Complexity: O(n), where n is the length of the input string 's'.
*/
```

#### 03.Largest_odd_number_in_string

```cpp
/*
Question:
You are given a string num, representing a large integer. Return the largest-valued odd integer (as a string) that is a non-empty substring of num, or an empty string "" if no odd integer exists.
A substring is a contiguous sequence of characters within a string.

Approach:
1. Iterate through the string from the last character.
2. Check if the current character is odd.
3. If it is odd, return the substring from the beginning of the string to the current character index.
4. If no odd number is found, return an empty string.

Time Complexity: O(N), where N is the length of the input string num.
- We iterate through the string once to find the largest odd number.

Space Complexity: O(1)
- We use constant space to store the result and iterate through the string.

Code:
*/

string largestOddNumber(string num) {
    // Check the first odd number from last
    for (int i = num.size() - 1; i >= 0; i--) {
        if ((num[i] - '0') % 2 != 0)
            return num.substr(0, i + 1);
    }
    return "";
}
```

#### 04.Longest_common_prefix

```cpp
/*
Question:
Write a function to find the longest common prefix string amongst an array of strings.
If there is no common prefix, return an empty string "".

Approach:
1. Sort the array of strings lexicographically.
2. Take the first and last string from the sorted array.
3. Compare each character of the first and last string until they don't match or the end of either string is reached.
4. Return the common prefix.

Time Complexity: O(N*M*log(N)), where N is the number of strings and M is the maximum length of the strings.
- Sorting the array of strings takes O(N*log(N)) time.
- Comparing the first and last string takes O(M) time.

Space Complexity: O(1)
- We use constant space.

Code:
*/

using namespace std;

string longestCommonPrefix(vector<string>& strs) {
    if (strs.empty())
        return "";

    sort(strs.begin(), strs.end());

    int first = 0, last = strs.size() - 1;
    int i = 0, j = 0;
    int len = 0;

    while (i < strs[first].size() && j < strs[last].size() && strs[first][len] == strs[last][len]) {
        i++;
        j++;
        len++;
    }

    return strs[first].substr(0, len);
}
```

#### 05.Isomorphic_string

```cpp
/*
Question:
Given two strings s and t, determine if they are isomorphic.
Two strings s and t are isomorphic if the characters in s can be replaced to get t.
All occurrences of a character must be replaced with another character while preserving the order of characters.
No two characters may map to the same character, but a character may map to itself.

Approach:
1. Initialize two maps to store the mapping of characters from s to t and from t to s.
2. Iterate through each character in s and t simultaneously.
3. If the current characters in s and t are already mapped differently, return false.
4. If the current characters in s and t are not mapped yet, add them to the maps.
5. If the current characters in s and t are already mapped to each other, continue to the next characters.
6. If all characters have been iterated and no inconsistencies are found, return true.

Code:
*/

bool isIsomorphic(string s, string t) {
    unordered_map<char, char> mps;
    unordered_map<char, char> mpt;

    for (int i = 0; i < s.size(); i++) {
        if (mps.find(s[i]) == mps.end() && mpt.find(t[i]) == mpt.end()) {
            mps[s[i]] = t[i];
            mpt[t[i]] = s[i];
        } else if (mps[s[i]] != t[i] || mpt[t[i]] != s[i]) {
            return false;
        }
    }

    return true;
}

/*
Time Complexity: O(n), where n is the length of the input strings s and t.
- We iterate through each character of s and t once.

Space Complexity: O(m), where m is the number of unique characters in the input strings s and t.
- In the worst case, all characters in s and t are unique, and we need to store mappings for all of them.
- The space complexity can also be considered as O(1) since the maximum number of unique characters is limited (26 English alphabets).
*/

```

#### 06.Check_for_rotated_string

```cpp
/*
QUESTION: Rotate String
Given two strings s and goal, return true if and only if s can become goal after some number of shifts on s.

A shift on s consists of moving the leftmost character of s to the rightmost position.

Example:
Input: s = "abcde", goal = "cdeab"
Output: true

Input: s = "abcde", goal = "abced"
Output: false

Approach:
- First, we check if the lengths of the two strings `s` and `goal` are equal. If not, they cannot be rotated versions of each other, so we return `false`.
- Then, we concatenate `s` with itself to create a new string `concat`.
- We check if `goal` is a substring of `concat`. If it is, that means `s` can be transformed into `goal` by performing some number of left shifts, so we return `true`. Otherwise, we return `false`.

CODE:-
*/

bool rotateString(string s, string goal) {
    if (s.size() != goal.size())
        return false;
    if ((s + s).find(goal) == string::npos)
        return false;
    return true;
}

/*
Time Complexity: The time complexity of this approach is O(N^2), where N is the length of the input strings `s` and `goal`. This is because the `find` function is used to search for the substring `goal` within the concatenated string, which has a time complexity of O(N^2).
Space Complexity: The space complexity is O(N), where N is the length of the input string `s`. This is because we create a new string `concat` by concatenating `s` with itself.
*/
```

#### 07.Valid_anagram

```cpp
/*
QUESTION:-
Given two strings s and t, return true if t is an anagram of s, and false otherwise.
An Anagram is a word or phrase formed by rearranging the letters of a different word or phrase, typically using all the original letters exactly once.

Example 1:

Input: s = "anagram", t = "nagaram"
Output: true
Example 2:

Input: s = "rat", t = "car"
Output: false

Problem: Valid Anagram

Approach:
1. Create an unordered map to store the count of each character in string `s`.
2. Iterate over each character in `s` and increment its count in the map.
3. Iterate over each character in `t`.
   - If the character is not present in the map or its count is zero, return false.
   - Decrement the count of the character in the map.
   - If the count becomes zero, remove the character from the map.
4. After iterating through all characters in `t`, if the map is empty, return true; otherwise, return false.

Code:
*/

bool isAnagram(string s, string t) {
    unordered_map<char,int>mp;
    for(auto c:s)
        mp[c]++;
    for(auto c:t){
        if(mp.find(c)==mp.end())
            return false;
        mp[c]--;
        if(mp[c]==0)
            mp.erase(c);
    }
    return (mp.size()==0);
}

/* 
Time complexity: O(max(s.length(), t.length()))
Space complexity: O(s.length())
*/```

### 2.Medium

#### 01.Sort_characters_by_frequency

```cpp
/*
Question:
Given a string s, sort it in decreasing order based on the frequency of the characters.
The frequency of a character is the number of times it appears in the string.

Approach:
1. Create a frequency map to count the occurrences of each character in the string.
2. Use a priority queue to sort the characters based on their frequencies in decreasing order.
3. Iterate through the priority queue and append the characters to a new string according to their frequencies.

Code:
*/

string frequencySort(string s) {
    unordered_map<char, int> mp;
    for (auto c : s) {
        mp[c]++;
    }

    priority_queue<pair<int, char>> pq;
    for (auto it : mp) {
        pq.push({ it.second, it.first });
    }

    string ans = "";
    while (!pq.empty()) {
        auto curr = pq.top();
        pq.pop();
        ans.append(curr.first, curr.second);
    }

    return ans;
}

/*
Time Complexity: O(n log n), where n is the length of the string. Building the frequency map takes O(n) time, and the priority queue operations take O(n log n) time.
Space Complexity: O(n), where n is the length of the string. The space is used to store the frequency map and the priority queue.
*/```

#### 02.Max_nesting_depth_of_parenthesis

```cpp
/*
Question:
Given a VPS represented as a string s, return the nesting depth of s.

Approach:
1. Initialize `opened` as 0 and `ans` as 0 to keep track of the number of opened parentheses and the maximum nesting depth respectively.
2. Iterate through each character `c` in the string `s`.
    a. If `c` is an opening parenthesis '(', increment `opened` by 1 and update `ans` if it is greater than the current value of `ans`.
    b. If `c` is a closing parenthesis ')', decrement `opened` by 1.
3. Return `ans` as the maximum nesting depth.

CODE:-

*/

int maxDepth(string s) {
    int opened = 0, ans = 0;
    for (auto c : s) {
        if (c == '(') {
            opened++;
            ans = max(ans, opened);
        } else if (c == ')') {
            opened--;
        }
    }
    return ans;
}

/*
Time Complexity: O(n), where n is the length of the string `s`.
Space Complexity: O(1)
*/```

#### 03.Roman_to_Integer

```cpp
/*
Question:
Given a Roman numeral as a string, convert it to an integer.

Example 1:

Input: s = "III"
Output: 3
Explanation: III = 3.
Example 2:

Input: s = "LVIII"
Output: 58
Explanation: L = 50, V= 5, III = 3.


Approach:
1. Create a map to store the values of each Roman symbol.
2. Initialize `result` as the value of the first symbol in the input string.
3. Iterate through each character `c` in the input string `s`, starting from the second character.
    a. If the value of the current symbol is greater than the value of the previous symbol, subtract twice the value of the previous symbol from `result` and add the value of the current symbol.
    b. Otherwise, add the value of the current symbol to `result`.
4. Return `result` as the converted integer.

Time Complexity: O(n), where n is the length of the input string `s`.
Space Complexity: O(1)
*/

int romanToInt(string s) {
    unordered_map<char, int> symbolValues = {
        {'I', 1},
        {'V', 5},
        {'X', 10},
        {'L', 50},
        {'C', 100},
        {'D', 500},
        {'M', 1000}
    };

    int result = symbolValues[s[0]];
    for (int i = 1; i < s.size(); i++) {
        if (symbolValues[s[i]] > symbolValues[s[i - 1]]) {
            result -= 2 * symbolValues[s[i - 1]];
            result += symbolValues[s[i]];
        } else {
            result += symbolValues[s[i]];
        }
    }

    return result;
}
```

#### 04.Implement_atoi

```cpp
/*
QUESTION:-
Implement the myAtoi(string s) function, which converts a string to a 32-bit signed integer (similar to C/C++'s atoi function).

The algorithm for myAtoi(string s) is as follows:

Read in and ignore any leading whitespace.
Check if the next character (if not already at the end of the string) is '-' or '+'. Read this character in if it is either. This determines if the final result is negative or positive respectively. Assume the result is positive if neither is present.
Read in next the characters until the next non-digit character or the end of the input is reached. The rest of the string is ignored.
Convert these digits into an integer (i.e. "123" -> 123, "0032" -> 32). If no digits were read, then the integer is 0. Change the sign as necessary (from step 2).
If the integer is out of the 32-bit signed integer range [-231, 231 - 1], then clamp the integer so that it remains in the range. Specifically, integers less than -231 should be clamped to -231, and integers greater than 231 - 1 should be clamped to 231 - 1.
Return the integer as the final result.
Note:

Only the space character ' ' is considered a whitespace character.
Do not ignore any characters other than the leading whitespace or the rest of the string after the digits.
 

Example 1:

Input: s = "42"
Output: 42
Explanation: The underlined characters are what is read in, the caret is the current reader position.
Step 1: "42" (no characters read because there is no leading whitespace)
         ^
Step 2: "42" (no characters read because there is neither a '-' nor '+')
         ^
Step 3: "42" ("42" is read in)
           ^
The parsed integer is 42.
Since 42 is in the range [-231, 231 - 1], the final result is 42.
Example 2:

Input: s = "   -42"
Output: -42
Explanation:
Step 1: "   -42" (leading whitespace is read and ignored)
            ^
Step 2: "   -42" ('-' is read, so the result should be negative)
             ^
Step 3: "   -42" ("42" is read in)
               ^
The parsed integer is -42.
Since -42 is in the range [-231, 231 - 1], the final result is -42.

Approach:
1. Initialize an index `i` to track the current position in the string.
2. Skip any leading whitespace by incrementing `i` until a non-whitespace character is encountered.
3. Check if the next character (if not at the end of the string) is `'-'` or `'+'`. Set a `sign` flag accordingly to determine the final result's sign.
4. Read the consecutive digits until a non-digit character is encountered or the end of the input is reached. Convert these digits into an integer.
5. Apply the sign to the integer obtained from the digits.
6. If the integer is out of the 32-bit signed integer range, clamp it to the range [-231, 231 - 1].
7. Return the final integer.

Code:*/
int myAtoi(string s) {
    int i = 0;
    while (i < s.size() && s[i] == ' ')
        i++;
    if (i == s.size())
        return 0;
    bool sign = true; // indicates the number is positive

    if (s[i] == '-') {
        i++;
        sign = false;
    } else if (s[i] == '+')
        i++;

    long long ans = 0;
    while (i < s.size() && (0 <= s[i] - '0' && s[i] - '0' <= 9)) {
        long long digit = s[i] - '0';
        ans = (ans * 10) + digit;
        // handle overflow case
        if (ans > INT_MAX && sign)
            return INT_MAX;
        else if (ans > INT_MAX)
            return INT_MIN;
        i++;
    }
    ans = sign ? ans : -1 * ans;
    return (int) ans;
}

/*
- Time Complexity: The function scans the input string once, resulting in a linear time complexity of O(n), where n is the length of the input string.
- Space Complexity: The function uses a constant amount of extra space, resulting in constant space complexity, O(1).
*/```

#### 05.Count_the_number_of_substrings_with_k_unique_characters

```cpp
/*Given a string of lowercase alphabets, count all possible substrings (not necessarily distinct) that have exactly k distinct characters. 

Example 1:

Input:
S = "aba", K = 2
Output:
3
Explanation:
The substrings are:
"ab", "ba" and "aba".

Example 2:

Input: 
S = "abaaca", K = 1
Output:
7
Explanation:
The substrings are:
"a", "b", "a", "aa", "a", "c", "a". 

Approach:
1. We can solve this problem using the sliding window technique.
2. Initialize a variable ans to keep track of the count of substrings with exactly k distinct characters.
3. Create an unordered_map mp to store the count of characters in the current window.
4. Initialize two pointers i and j to mark the start and end of the window, both initially pointing to the start of the string.
5. Iterate j from the start to the end of the string:
   - Increment the count of the current character s[j] in mp.
   - If the number of distinct characters in mp exceeds k, move the start pointer i towards the right until the number of distinct characters becomes k again.
   - Update the ans by adding the length of the current window (j - i + 1) to it.
6. Return the value of ans.

Code:*/

long long int substrAtmostK(string s, int k) {
    long long int ans = 0;
    unordered_map<char, int> mp;
    int i = 0;
    for (int j = 0; j < s.size(); j++) {
        mp[s[j]]++;
        
        while (mp.size() > k) {
            mp[s[i]]--;
            if (mp[s[i]] == 0)
                mp.erase(s[i]);
            i++;
        }
        
        ans += j - i + 1;
    }
    return ans;
}

long long int substrCount(string s, int k) {
    long long int atmostk = substrAtmostK(s, k);
    long long int atmostk_1 = substrAtmostK(s, k - 1);
    return atmostk - atmostk_1;
}

/*Time Complexity: O(N), where N is the length of the input string.
Space Complexity: O(K), where K is the number of distinct characters.*/

```

#### 06.Longest_palindromic_substring

```cpp
/*
Question:-
Given a string `s`, the task is to find the longest palindromic substring in `s`.

Example 1:
Input: s = "babad"
Output: "bab"
Explanation: "aba" is also a valid answer.

Example 2:
Input: s = "cbbd"
Output: "bb"

Approach:
1. We define a helper function `expandFromCenter` that takes a string `s`, and two indices `start` and `end` as input.
2. The function expands from the center and checks if the substring from `start` to `end` is a palindrome.
3. If the length of the current palindrome is greater than the maximum length seen so far (`maxLen`), we update the maximum length and the corresponding start and end indices (`ans_start` and `ans_end`).
4. We iterate over each character of the string `s` and consider it as a potential center for the palindrome.
5. We call `expandFromCenter` twice for each character - once for considering odd-length palindromes and once for even-length palindromes.
6. Finally, we return the substring of `s` that corresponds to the longest palindromic substring.

Code:*/

void expandFromCenter(string s, int start, int end, int& ans_start, int& ans_end, int& maxLen) {
    while (start >= 0 && end < s.size() && s[start] == s[end]) {
        if (end - start + 1 > maxLen) {
            ans_start = start;
            ans_end = end;
            maxLen = end - start + 1;
        }
        start--;
        end++;
    }
}

string longestPalindrome(string s) {
    string ans = "";
    int maxLen = 0, ans_start = -1, ans_end = -1;
    for (int i = 0; i < s.size(); i++) {
        // For odd length palindromes
        expandFromCenter(s, i, i, ans_start, ans_end, maxLen);
        // For even length palindromes
        expandFromCenter(s, i - 1, i, ans_start, ans_end, maxLen);
    }
    return (maxLen == 0) ? "" : s.substr(ans_start, ans_end - ans_start + 1);
}

/*
Time Complexity: O(n^2), where n is the length of the input string `s`. The nested loops iterate over all possible pairs of indices.
Space Complexity: O(1), as we are using a constant amount of extra space.
*/
```

#### 07.Sum_of_beauty_of_all_substrings

```cpp
/*Question:

The beauty of a string is the difference in frequencies between the most frequent and least frequent characters.

Given a string `s`, you need to calculate the sum of beauty for all of its substrings. The beauty of a substring is defined as the difference between the highest and lowest frequency of any character in the substring.

Write a function `beautySum` that takes a string `s` as input and returns the sum of beauty for all substrings.

Example:

Input: s = "aabcb"
Output: 5
Explanation: The substrings with non-zero beauty are ["aab","aabc","aabcb","abcb","bcb"], each with beauty equal to 1.

Input: s = "aabcbaa"
Output: 17

Approach:

1. Initialize a variable `ans` to store the total beauty sum.
2. Iterate over the string `s` with the first loop, starting from index `i`.
   - Initialize a frequency array `freq` of size 26, initialized with zeros.
   - Iterate over the string `s` with the second loop, starting from index `j` equal to `i`.
      - Increment the frequency of the character `s[j]` in the `freq` array.
      - Calculate the difference between the highest and lowest frequencies in the `freq` array and add it to `ans`.
3. Return the value of `ans` as the final result.

CODE:-
*/
int get_maxmin(vector<int>& freq){
    int maxi = INT_MIN, mini = INT_MAX;
    for(auto it:freq){
        maxi = max(maxi,it);
        if(it!=0)
            mini = min(mini,it);
    }
    return (mini==INT_MAX)?0:maxi-mini;
}    

int beautySum(string s) {
    int ans = 0;
    // 2 loops to generate all substrings
    for(int i=0; i<s.size(); i++){
        vector<int>freq(26,0);
        for(int j=i; j<s.size(); j++){
            freq[s[j]-'a']++;
            int maxmin = get_maxmin(freq);
            ans += maxmin;
        }
    }
    return ans;
}

/*
Time complexity :- for generating all substrings is O(n^2), where n is the length of the string `s`. For each substring, we calculate the difference between the highest and lowest frequencies, which takes O(26) or O(1) time since there are 26 lowercase alphabets. Therefore, the overall time complexity is O(n^2).
Space complexity :- O(26) or O(1) since we use a constant-sized frequency array to store the counts of characters.
*/
```


## 04.Linked List

### 1. Single Linked List

#### 01.Intro_to_linked_list

```cpp
/*
QUESTION:- 
Construct the linked list from arr and return the head of the linked list.

Example 1:

Input:
n = 5
arr = [1,2,3,4,5]
Output:
1 2 3 4 5
Explanation: Linked list for the given array will be 1->2->3->4->5.
Example 2:

Input:
n = 2
arr = [2,4]
Output:
2 4
Explanation: Linked list for the given array will be 2->4.

APPROACH:- 
The approach to construct a linked list from an array is as follows:

1. Create the head node of the linked list using the first element of the array.
2. Initialize a current pointer to the head node.
3. Traverse the array starting from the second element.
4. For each element in the array, create a new node and assign the element as its data.
5. Set the `next` pointer of the current node to the newly created node.
6. Update the current pointer to the newly created node.
7. Repeat steps 4-6 until all elements in the array are processed.
8. Return the head node of the constructed linked list.

CODE:-
*/

Node* constructLL(vector<int>& arr) {
    Node* head = new Node(arr[0]);
    Node* curr = head;
    for(int i=1; i<arr.size(); i++){
        curr->next = new Node(arr[i]);
        curr = curr->next;
    }
    return head;
}

/*
TIME COMPLEXITY:- O(n)
SPACE COMPLEXITY:- O(n)
*/```

#### 02.Inserting_node_to_linked_list

```cpp
/*
QUESTION:- 
Create a link list of size N according to the given input literals. Each integer input is accompanied by an indicator which can either be 0 or 1. If it is 0, insert the integer in the beginning of the link list. If it is 1, insert the integer at the end of the link list. 
Hint: When inserting at the end, make sure that you handle NULL explicitly.

Example 1:

Input:
LinkedList: 9->0->5->1->6->1->2->0->5->0
Output: 5 2 9 5 6
Explanation:
Length of Link List = N = 5
9 0 indicated that 9 should be
inserted in the beginning. Modified
Link List = 9.
5 1 indicated that 5 should be
inserted in the end. Modified Link
List = 9,5.
6 1 indicated that 6 should be
inserted in the end. Modified Link
List = 9,5,6.
2 0 indicated that 2 should be
inserted in the beginning. Modified
Link List = 2,9,5,6.
5 0 indicated that 5 should be
inserted in the beginning. Modified
Link List = 5,2,9,5,6. 
Final linked list = 5, 2, 9, 5, 6.

Example 2:

Input:
LinkedList: 5->1->6->1->9->1
Output: 5 6 9

The approach to solving this problem is as follows:

1. Initialize an empty linked list by setting the `head` pointer to `NULL`.
2. Iterate through the given input literals.
3. If the indicator is 0, insert the integer at the beginning of the linked list by calling the `insertAtBeginning` function. This function creates a new node with the given integer value and inserts it at the beginning of the linked list.
4. If the indicator is 1, insert the integer at the end of the linked list by calling the `insertAtEnd` function. This function creates a new node with the given integer value and inserts it at the end of the linked list.
5. After iterating through all the input literals, the resulting linked list will be the desired output.

Time complexity of this approach is O(N), where N is the number of input literals, as we need to iterate through all the literals to construct the linked list.
Space complexity is O(1) as we are not using any extra space that grows with the input size. We only need a constant amount of space to store the pointers and temporary variables.

CODE:-
*/

Node *insertAtBegining(Node *head, int x) {
    if(head==NULL)
        return new Node(x);
    Node* temp = new Node(x);
    temp->next = head;
    return temp;    
}


//Function to insert a node at the end of the linked list.
Node *insertAtEnd(Node *head, int x)  {
    if(head==NULL)
        return new Node(x);
    Node* curr = head;
    while(curr->next){
        curr = curr->next;
    }
    curr->next = new Node(x);
    return head;
}```

#### 03.Deleting_node_in_linked_list

```cpp
/*
QUESTION:- 
Given a singly linked list and an integer x.Delete xth node from the singly linked list.

Example 1:

Input: 1 -> 3 -> 4 
       x = 3
Output: 1 -> 3
Explanation:
After deleting the node at 3rd
position (1-base indexing), the
linked list is as 1 -> 3. 
Example 2:

Input: 1 -> 5 -> 2 -> 9 
x = 2
Output: 1 -> 2 -> 9
Explanation: 
After deleting the node at 2nd
position (1-based indexing), the
linked list is as 1 -> 2 -> 9.

APPROACH:- 
1. If the given position is 1, it means the node to be deleted is the first node. In this case, we simply update the head pointer to the next node and return the new head.
2. Initialize a counter `cnt` to 1 and a pointer `curr` to the head of the linked list.
3. Traverse the linked list by moving the `curr` pointer to the next node until the counter `cnt` reaches the position just before the node to be deleted.
4. Once we reach the position just before the node to be deleted, we update the `next` pointer of the current node to skip the next node and point to the node after it.
5. Return the head pointer of the modified linked list.



Time complexity of this approach is O(N), where N is the number of nodes in the linked list. We may need to traverse the linked list until we reach the desired position.
Space complexity is O(1) as we are not using any extra space that grows with the input size. We only need a constant amount of space to store the counter variable and the temporary pointer.

CODE:-
*/

Node* deleteNode(Node *head,int x)
{
    if(x==1)
        return head->next;
    
    int cnt = 1;
    Node* curr = head;
    while(cnt<x-1){
        cnt++;
        curr = curr->next;
    }
    curr->next = curr->next->next;
    return head;
}```

#### 04.Count_the_number_of_nodes_linked_list

```cpp
/*
QUESTION:-
Given a singly linked list. The task is to find the length of the linked list, where length is defined as the number of nodes in the linked list.

Example 1:

Input:
LinkedList: 1->2->3->4->5
Output: 5
Explanation: Count of nodes in the 
linked list is 5, which is its length.
Example 2:

Input:
LinkedList: 2->4->6->7->5->1->0
Output: 7
Explanation: Count of nodes in the
linked list is 7. Hence, the output
is 7.

APPROACH:-

1. Initialize a variable `cnt` to 0 to keep track of the count.
2. Start with the `curr` pointer pointing to the head of the linked list.
3. Iterate through the linked list by moving the `curr` pointer to the next node in each iteration.
4. Increment the count `cnt` by 1 for each node encountered.
5. Continue the iteration until the `curr` pointer becomes NULL, indicating the end of the linked list.
6. Return the final count `cnt` as the result.

Time complexity of this approach is O(N), where N is the number of nodes in the linked list. We need to visit each node once to count them.
Space complexity is O(1) as we are not using any extra space that grows with the input size. We only need a constant amount of space to store the count variable and the temporary pointer.

CODE:-
*/

int getCount(struct Node* head){
    int cnt = 0;
    Node* curr = head;
    while(curr){
        cnt++;
        curr = curr->next;
    }
    return cnt;
}```

#### 05.Search_element_in_linked_list

```cpp
/*
QUESTION:-
Given a linked list of n nodes and a key , the task is to check if the key is present in the linked list or not.

Example:

Input:
n = 4
1->2->3->4
Key = 3
Output:
True
Explanation:
3 is present in Linked List, so the function returns true.

APPROCACH:-
Just traverse the entire Linked List and if node's data matches with the target return true else return false.

TIME COMPLEXITY:- O(N)
SPACE COMPLEXITY:- O(1)

CODE:-
*/
bool searchKey(int n, struct Node* head, int key) {
    struct Node* curr = head;
    while(curr){
        if(curr->data == key)
            return true;
        curr = curr->next;
    }
    return false;
}```

### 2.Doubly Linked List

#### 01.Introduction_to_Double_LL

```cpp
/*
QUESTION:-
Given a doubly linked list of n elements. The task is to reverse the doubly linked list.

Example 1:

Input:
LinkedList: 3 <--> 4 <--> 5
Output: 5 4 3
Example 2:

Input:
LinkedList: 75 <--> 122 <--> 59 <--> 196
Output: 196 59 122 75

APPROACH:-
1. Initialize two pointers `curr` and `nxt` to traverse the linked list. Set `curr` to the head of the linked list.
2. In each iteration, store the next node in the `nxt` pointer to avoid losing the reference to the next node.
3. Swap the `next` and `prev` pointers of the current node (`curr`).
4. Check if the `prev` pointer of the current node (`curr->prev`) is `NULL`, which indicates that `curr` is the last node of the original linked list. If so, update the `ans` pointer to point to `curr` (the new head of the reversed linked list).
5. Move the `curr` pointer to the previous node (`curr = curr->prev`) using the stored `nxt` pointer.
6. Repeat steps 2-5 until `curr` becomes `NULL`, indicating that we have reached the end of the original linked list.
7. Return the `ans` pointer, which now points to the head of the reversed linked list.

Time complexity of this approach is O(N), where N is the number of nodes in the doubly linked list. We need to traverse the entire list once to reverse the links.
Space complexity is O(1) as we are using a constant amount of extra space to store temporary pointers during the reversal process.
*/

Node* reverseDLL(Node * head)
{
    Node* curr = head;
    Node* ans = NULL;
    while(curr){
        Node* nxt = curr->next;
        curr->next = curr->prev;
        curr->prev = nxt;
        // this is to get the last node
        if(curr->prev==NULL)
            ans = curr;
        curr = curr->prev;
    }
    return ans;
}```

#### 02.Insert_node_in_DLL

```cpp
/*
QUESTION:-
Given a doubly-linked list, a position p, and an integer x. The task is to add a new node with value x at the position just after pth node in the doubly linked list.

Example 1:

Input:
LinkedList: 2<->4<->5
p = 2, x = 6 
Output: 2 4 5 6
Explanation: p = 2, and x = 6. So, 6 is
inserted after p, i.e, at position 3
(0-based indexing).
Example 2:

Input:
LinkedList: 1<->2<->3<->4
p = 0, x = 44
Output: 1 44 2 3 4
Explanation: p = 0, and x = 44 . So, 44
is inserted after p, i.e, at position 1
(0-based indexing).

APPROACH:-
The approach to adding a node at a specific position in a doubly linked list is as follows:

1. Initialize a counter `cnt` to 0 and a pointer `curr` to the head of the linked list.
2. Traverse the linked list using the `curr` pointer until the `cnt` is less than the specified position.
3. Increment the `cnt` by 1 and move the `curr` pointer to the next node in each iteration.
4. Once the `cnt` reaches the desired position, create a new node with the given data.
5. Set the `next` pointer of the new node to the next node of the current node (`curr->next`) and the `prev` pointer of the new node to the current node (`curr`).
6. Update the `next` pointer of the current node (`curr->next`) to point to the new node.
7. If the new node is inserted in the middle of the list, update the `prev` pointer of the next node (`nxt`) to point to the new node.
8. The new node is successfully inserted into the linked list.

Time complexity of this approach is O(N), where N is the number of nodes in the doubly linked list. In the worst case, we may need to traverse the entire list to reach the desired position.
Space complexity is O(1) as we are using a constant amount of extra space to store temporary pointers during the insertion process.

CODE:-
*/

void addNode(Node *head, int pos, int data)
{
   int cnt = 0;
   Node* curr = head;
   while(cnt<pos){
       curr = curr->next;
       cnt++;
   }
   Node* nxt = curr->next;
   curr->next = new Node(data);
   curr->next->prev = curr;
   curr->next->next = nxt;
}```

#### 03.Delete_node_in_DLL

```cpp
/*Given a doubly linked list and a position. The task is to delete a node from given position in a doubly linked list.

Example 1:

Input:
LinkedList = 1 <--> 3 <--> 4 
x = 3
Output: 1 3  
Explanation: After deleting the node at
position 3 (position starts from 1),
the linked list will be now as 1->3.
Example 2:

Input:
LinkedList = 1 <--> 5 <--> 2 <--> 9  
x = 1
Output: 5 2 9

APPROACH:-
1. The function `deleteNode` takes in two parameters: `head_ref`, which is a pointer to the head of the doubly linked list, and `x`, which represents the position of the node to be deleted.
2. The variable `temp` is initialized as the `head_ref`, which is a pointer to the head node of the linked list.
3. If `x` is equal to 1, it means the node to be deleted is the head node. In this case, the `temp` pointer is moved to the next node, and the new `temp` pointer is returned as the new head of the linked list. This effectively deletes the original head node.
4. If `x` is greater than 1, the code enters a loop that iterates `x-1` times. This loop moves the `temp` pointer to the node just before the position to be deleted.
5. After the loop, the variable `previous` is assigned the value of `temp`, which represents the node just before the position to be deleted.
6. The `previous->next` pointer is adjusted to skip over the node to be deleted by assigning it the value of `temp->next->next`.
7. The `temp->prev` pointer is adjusted to point to the `previous` node, updating the backward link.
8. Finally, the updated `head_ref` is returned.

CODE:-
*/
Node* deleteNode(Node *head_ref, int x) {
  Node* temp = head_ref;
  
  // If the node to be deleted is the head node
  if (x == 1) {
    temp = temp->next;
    return temp;
  }
  
  // Traverse to the node just before the position to be deleted
  for (int i = 1; i < (x - 1); i++) {
    temp = temp->next;
  }
  
  // Store the previous and next nodes of the node to be deleted
  Node* previous = temp;
  previous->next = temp->next->next;
  temp->prev = previous;
  
  return head_ref;
}

/*
Time Complexity:
- If the node to be deleted is the head node (position 1), the code performs a constant number of operations, resulting in a time complexity of O(1).
- If the node to be deleted is at any other position, the code traverses the linked list until it reaches the node just before the position to be deleted. This traversal requires visiting at most (x-1) nodes, where x is the position of the node to be deleted. Therefore, the time complexity in this case is O(x).
Space Complexity:
- The code uses a constant amount of extra space for variables (`temp`, `previous`). Hence, the space complexity is O(1).
In summary, the time complexity of the provided code is O(1) when deleting the head node and O(x) when deleting any other node, where x is the position of the node to be deleted. The space complexity is O(1).
*/```

#### 04.Reverse_DLL

```cpp
/*
Given a doubly linked list of n elements. The task is to reverse the doubly linked list.

Example 1:

Input:
LinkedList: 3 <--> 4 <--> 5
Output: 5 4 3
Example 2:

Input:
LinkedList: 75 <--> 122 <--> 59 <--> 196
Output: 196 59 122 75

APPROACH:-
1. The function `reverseDLL` takes in one parameter: `head`, which is a pointer to the head of the doubly linked list.
2. The variable `curr` is initialized with the `head` pointer, which represents the current node being processed.
3. The variable `ans` is initialized as `NULL`. It will store the new head of the reversed linked list.
4. The code enters a `while` loop, which continues until `curr` becomes `NULL`, indicating that all nodes have been processed.
5. Inside the loop, the variable `nxt` is assigned the value of `curr->next`, which represents the next node in the original list.
6. The next and previous pointers of the current node (`curr->next` and `curr->prev`) are swapped to reverse the links.
7. The `if` condition checks if `curr->prev` is `NULL`, indicating that `curr` is the last node in the original list (now the first node in the reversed list). In this case, the `ans` pointer is updated to store the new head of the reversed list.
8. The `curr` pointer is updated to `curr->prev`, which moves it to the previous node in the original list.
9. After the loop, the `ans` pointer now holds the new head of the reversed list. It is returned as the result.

CODE:-
*/
Node* reverseDLL(Node *head) {
    Node* curr = head;
    Node* ans = NULL;
    while(curr) {
        Node* nxt = curr->next;
        curr->next = curr->prev;
        curr->prev = nxt;
        if(curr->prev == NULL)
            ans = curr;
        curr = curr->prev;
    }
    return ans;
}

/*
Time Complexity:
- The code iterates over each node of the doubly linked list exactly once, performing a constant number of operations for each node. Therefore, the time complexity is O(n), where n is the number of nodes in the linked list.
Space Complexity:
- The code uses a constant amount of extra space for variables (`curr`, `nxt`, `ans`). Hence, the space complexity is O(1).
*/```

### 3.Medium Problems of LL

#### 01.Find_mid_of_LL

```cpp
/*
QUESTION:-
Given the head of a singly linked list, return the middle node of the linked list.
If there are two middle nodes, return the second middle node.

Example 1:
Input: head = [1,2,3,4,5]
Output: [3,4,5]
Explanation: The middle node of the list is node 3.

Example 2:
Input: head = [1,2,3,4,5,6]
Output: [4,5,6]
Explanation: Since the list has two middle nodes with values 3 and 4, we return the second one.
*/

/*
APPROACH:
-> To find the middle node of a linked list, we can use the two-pointer technique.
-> Initialize two pointers, slow and fast, to the head of the linked list.
-> Move the slow pointer one step at a time and the fast pointer two steps at a time.
-> When the fast pointer reaches the end of the list, the slow pointer will be at the middle node.
-> If the total number of nodes in the list is even, there will be two middle nodes, and the slow pointer will be at the first middle node.
-> To return the second middle node, we need to move the slow pointer one more step.
-> Finally, return the node pointed to by the slow pointer.
*/

// CODE:-
ListNode* middleNode(ListNode* head) {
    ListNode* slow = head;
    ListNode* fast = head;
    
    while (fast && fast->next) {
        slow = slow->next;
        fast = fast->next->next;
    }
    
    return slow;
}

// TIME COMPLEXITY: O(N)
// SPACE COMPLEXITY: O(1)
```

#### 02.Reverse_LL

```cpp
/*
QUESTION:-
Given the head of a singly linked list, reverse the list, and return the reversed list.

Example 1:
Input: head = [1,2,3,4,5]
Output: [5,4,3,2,1]

Example 2:
Input: head = [1,2]
Output: [2,1]
*/

/*
APPROACH:
To reverse a singly linked list, we can use an iterative approach.
Initialize three pointers: prev as NULL, curr as head, and frwd as NULL.
Iterate through the linked list until curr becomes NULL:
    - Store the next node of curr in frwd.
    - Set the next of curr to prev, reversing the link.
    - Move prev and curr one step forward.
    - Move curr to the next node (frwd) to continue the iteration.
Return prev, which will be the new head of the reversed list.
*/

// CODE:-
ListNode* reverseList(ListNode* head) {
    ListNode* prev = NULL;
    ListNode* curr = head;
    while (curr) {
        ListNode* frwd = curr->next;
        curr->next = prev;
        prev = curr;
        curr = frwd;
    }
    return prev;
}

// TIME COMPLEXITY: O(N)
// SPACE COMPLEXITY: O(1)
```

#### 03.Detect_loop_in_LL

```cpp
/*
QUESTION:-
Given head, the head of a linked list, determine if the linked list has a cycle in it.

There is a cycle in a linked list if there is some node in the list that can be reached again by continuously following the next pointer. Internally, pos is used to denote the index of the node that tail's next pointer is connected to. Note that pos is not passed as a parameter.

Return true if there is a cycle in the linked list. Otherwise, return false.

Example 1:
Input: head = [3,2,0,-4], pos = 1
Output: true
Explanation: There is a cycle in the linked list, where the tail connects to the 1st node (0-indexed).

Example 2:
Input: head = [1,2], pos = 0
Output: true
Explanation: There is a cycle in the linked list, where the tail connects to the 0th node.
*/

/*
APPROACH:
To determine if a linked list has a cycle, we can use the two-pointer technique.
Initialize two pointers, slow and fast, to the head of the linked list.
Move the slow pointer one step at a time and the fast pointer two steps at a time.
If the linked list has a cycle, the fast pointer will eventually catch up to the slow pointer.
In other words, if there is a cycle, the two pointers will meet at some point.
If the fast pointer reaches the end of the list (i.e., it becomes NULL or reaches a node with a NULL next pointer), then there is no cycle in the linked list.
Return true if the two pointers meet (indicating a cycle), and false otherwise.
*/

// CODE:-
bool hasCycle(ListNode *head) {
    ListNode* slow = head;
    ListNode* fast = head;

    while (fast && fast->next) {
        slow = slow->next;
        fast = fast->next->next;
        if (slow == fast)
            return true;
    }
    return false;
}

// TIME COMPLEXITY: O(N)
// SPACE COMPLEXITY: O(1)
```

#### 04.Start_of_cycle_in_LL

```cpp
/*
QUESTION:-
Given the head of a linked list, return the node where the cycle begins. If there is no cycle, return null.

There is a cycle in a linked list if there is some node in the list that can be reached again by continuously following the next pointer. Internally, pos is used to denote the index of the node that tail's next pointer is connected to (0-indexed). It is -1 if there is no cycle. Note that pos is not passed as a parameter.

Do not modify the linked list.

Example 1:
Input: head = [3,2,0,-4], pos = 1
Output: tail connects to node index 1
Explanation: There is a cycle in the linked list, where tail connects to the second node.

Example 2:
Input: head = [1,2], pos = 0
Output: tail connects to node index 0
Explanation: There is a cycle in the linked list, where tail connects to the first node.
*/

/*
APPROACH:
To find the node where the cycle begins in a linked list, we can use the Floyd's cycle-finding algorithm, also known as the "tortoise and hare" algorithm.
Initialize two pointers, slow and fast, to the head of the linked list.
Move the slow pointer one step at a time and the fast pointer two steps at a time.
If the linked list has a cycle, the fast pointer will eventually catch up to the slow pointer.
In other words, if there is a cycle, the two pointers will meet at some point.
Once the two pointers meet, move one of the pointers back to the head of the linked list.
Then, move both pointers one step at a time until they meet again.
The point at which they meet is the node where the cycle begins.
Return this node.
If the fast pointer reaches the end of the list (i.e., it becomes NULL or reaches a node with a NULL next pointer), then there is no cycle in the linked list, and we can return NULL.
*/

ListNode* startOfCycle(ListNode* slow, ListNode* fast) {
    while (slow != fast) {
        slow = slow->next;
        fast = fast->next;
    }
    return slow;
}

ListNode* detectCycle(ListNode* head) {
    ListNode* slow = head;
    ListNode* fast = head;
    while (fast && fast->next) {
        slow = slow->next;
        fast = fast->next->next;
        if (slow == fast) {
            fast = head;
            return startOfCycle(slow, fast);
        }
    }
    return NULL;
}

// TIME COMPLEXITY: O(N)
// SPACE COMPLEXITY: O(1)
```

#### 05.Count_nodes_in_loop

```cpp
/*
QUESTION:-
Given a linked list of size N. The task is to complete the function countNodesinLoop() that checks whether a given Linked List contains a loop or not and if the loop is present then return the count of nodes in a loop or else return 0. C is the position of the node to which the last node is connected. If it is 0 then no loop.

Example 1:
Input: N = 10
value[]={25,14,19,33,10,21,39,90,58,45}
C = 4
Output: 7
Explanation: The loop is 45->33. So
length of loop is 33->10->21->39->
90->58->45 = 7. The number 33 is
connected to the last node to form the
loop because according to the input the
4th node from the beginning(1 based
index) will be connected to the last
node for the loop.

Example 2:
Input: N = 2
value[] = {1,0}
C = 1
Output: 2
Explanation: The length of the loop
is 2.
*/

/*
APPROACH:
To detect a loop in a linked list, we can use the Floyd's cycle-finding algorithm, also known as the "tortoise and hare" algorithm.
Initialize two pointers, slow and fast, to the head of the linked list.
Move the slow pointer one step at a time and the fast pointer two steps at a time.
If the linked list has a loop, the fast pointer will eventually catch up to the slow pointer.
In other words, if there is a loop, the two pointers will meet at some point.
Once the two pointers meet, move one of the pointers back to the meeting point and start counting the number of nodes in the loop.
Continue moving the pointer until it reaches the meeting point again, counting the nodes along the way.
Return the count of nodes in the loop.
If the fast pointer reaches the end of the list (i.e., it becomes NULL or reaches a node with a NULL next pointer), then there is no loop in the linked list, and we can return 0.
*/

int countNode(struct Node* slow, struct Node* fast) {
    int cnt = 1;
    slow = slow->next;
    while (fast != slow) {
        slow = slow->next;
        cnt++;
    }
    return cnt;
}

int countNodesinLoop(struct Node* head) {
    struct Node* slow = head;
    struct Node* fast = head;
    while (fast && fast->next) {
        slow = slow->next;
        fast = fast->next->next;
        if (fast == slow)
            return countNode(slow, fast);
    }
    return 0;
}

// TIME COMPLEXITY: O(N)
// SPACE COMPLEXITY: O(1)


```

#### 06.Check_for_palindrome_LL

```cpp
/*
QUESTION:-
Given the head of a singly linked list, return true if it is a palindrome or false otherwise.

Example 1:
Input: head = [1,2,2,1]
Output: true

Example 2:
Input: head = [1,2]
Output: false
*/

/*
APPROACH:
To determine if a linked list is a palindrome, we can follow these steps:
1. Find the middle node of the linked list using the slow and fast pointer technique.
2. Reverse the second half of the linked list.
3. Compare the first half of the original linked list with the reversed second half.
4. If all nodes match, the linked list is a palindrome.
5. If any node does not match, the linked list is not a palindrome.
*/

ListNode* reverseLL(ListNode* start) {
    ListNode* prev = NULL;
    ListNode* curr = start;
    while (curr) {
        ListNode* frwd = curr->next;
        curr->next = prev;
        prev = curr;
        curr = frwd;
    }
    return prev;
}

bool isPalindrome(ListNode* head) {
    ListNode* slow = head;
    ListNode* fast = head;
    
    // Find the middle node using the slow and fast pointer technique
    while (fast && fast->next) {
        slow = slow->next;
        fast = fast->next->next;
    }
    
    // Reverse the second half of the linked list
    ListNode* reversedHalf = reverseLL(slow);
    
    // Compare the first half with the reversed second half
    while (reversedHalf) {
        if (head->val != reversedHalf->val)
            return false;
        head = head->next;
        reversedHalf = reversedHalf->next;
    }
    
    return true;
}

// TIME COMPLEXITY: O(N)
// SPACE COMPLEXITY: O(1)


```

#### 07.Odd_even_LL

```cpp
/*
QUESTION:-
Given the head of a singly linked list, group all the nodes with odd indices together followed by the nodes with even indices, and return the reordered list.

Example 1:
Input: head = [1,2,3,4,5]
Output: [1,3,5,2,4]

Example 2:
Input: head = [2,1,3,5,6,4,7]
Output: [2,3,6,7,1,5,4]
*/

/*
APPROACH:
To group nodes with odd indices together followed by nodes with even indices, we can follow these steps:
1. Initialize two pointers, `odd` and `even`, to the first and second nodes respectively.
2. Save the starting node of the even list as `evenHead`.
3. Iterate while `odd->next` and `even` are not NULL.
4. Connect the odd list with the next odd node (`odd->next = even->next`).
5. Move the `odd` pointer to the next odd node (`odd = odd->next`).
6. Connect the even list with the next even node (`even->next = odd->next`).
7. Move the `even` pointer to the next even node (`even = even->next`).
8. Connect the end of the odd list with the starting node of the even list (`odd->next = evenHead`).
9. Return the head of the modified list.

This approach reorders the linked list in place without using any extra space.

TIME COMPLEXITY: O(N)
SPACE COMPLEXITY: O(1)
*/

ListNode* oddEvenList(ListNode* head) {
    if (!head || !head->next)
        return head;
    
    ListNode* odd = head;
    ListNode* even = head->next;
    ListNode* evenHead = even;  // save the starting node of the even list
    
    while (odd->next && even) {
        odd->next = even->next;  // connect the odd list with the next odd node
        if (odd->next){
            even->next = odd->next->next;  // connect the even list with the next even node
            odd = odd->next;  // move the odd pointer to the next odd node
        }
        even = even->next;  // move the even pointer to the next even node
    }
    
    odd->next = evenHead;  // connect the end of the odd list with the starting node of the even list
    
    return head;
}
```

#### 08.Delete_nth_node_from_back

```cpp
/*
QUESTION:-
Given the head of a linked list, remove the nth node from the end of the list and return its head.

Example 1:
Input: head = [1,2,3,4,5], n = 2
Output: [1,2,3,5]

Example 2:
Input: head = [1], n = 1
Output: []

Example 3:
Input: head = [1,2], n = 1
Output: [1]
*/

/*
APPROACH:
To remove the nth node from the end of the linked list, we can follow these steps:
1. Initialize two pointers, `left` and `right`, to the head of the linked list.
2. Move the `right` pointer n nodes ahead.
3. If `right` becomes NULL, it means the first node needs to be removed. Return head->next.
4. Iterate until `right->next` becomes NULL.
5. Move both `left` and `right` pointers one node ahead in each iteration.
6. Once `right->next` becomes NULL, `left` will be pointing to the (n-1)th node from the end.
7. Update `left->next` to skip the nth node from the end.
8. Return the head of the modified linked list.

TIME COMPLEXITY: O(N)
SPACE COMPLEXITY: O(1)
*/

ListNode* removeNthFromEnd(ListNode* head, int n) {
    ListNode* left = head;
    ListNode* right = head;
    
    // Move the right pointer n nodes ahead
    for (int i = 0; i < n; i++) {
        right = right->next;
    }
    
    // If right becomes NULL, remove the first node
    if (!right)
        return head->next;
    
    // Iterate until right->next becomes NULL
    while (right->next) {
        left = left->next;
        right = right->next;
    }
    
    // Update left->next to skip the nth node from the end
    left->next = left->next->next;
    
    return head;
}
```

#### 09.Delete_mid_of_LL

```cpp
/*
QUESTION:-
You are given the head of a linked list. Delete the middle node, and return the head of the modified linked list.

Example:
Input: head = [1,3,4,7,1,2,6]
Output: [1,3,4,1,2,6]
Explanation:
The above figure represents the given linked list. The indices of the nodes are written below.
Since n = 7, node 3 with value 7 is the middle node, which is marked in red.
We return the new list after removing this node.

APPROACH:
To delete the middle node of a linked list, we can use the slow and fast pointer technique.
1. Initialize three pointers: slow, fast, and prev.
2. Move the slow pointer one step at a time and the fast pointer two steps at a time.
3. Keep track of the previous node using the prev pointer.
4. When the fast pointer reaches the end of the linked list, the slow pointer will be at the middle node.
5. Update the next pointer of the previous node to skip the middle node.
6. Return the head of the modified linked list.

TIME COMPLEXITY: O(N)
SPACE COMPLEXITY: O(1)
*/

ListNode* deleteMiddle(ListNode* head) {
    ListNode* slow = head;
    ListNode* fast = head;
    ListNode* prev = NULL;
    
    // Move the slow and fast pointers
    while (fast && fast->next) {
        prev = slow;
        slow = slow->next;
        fast = fast->next->next;
    }
    
    // Update the next pointer of the previous node
    prev->next = slow->next;
    
    return head;
}
```

#### 10.Sort_LL

```cpp
/*
QUESTION:-
Given the head of a linked list, return the list after sorting it in ascending order.

Example:
Input: head = [4,2,1,3]
Output: [1,2,3,4]

APPROACH:
To sort a linked list, we can use the merge sort algorithm.
1. Implement a function to merge two sorted linked lists.
2. Implement a function to recursively divide the linked list into two halves.
3. Apply merge sort on each half.
4. Merge the sorted halves using the merge function.
5. Return the head of the sorted linked list.

TIME COMPLEXITY: O(NlogN)
SPACE COMPLEXITY: O(logN) - Recursive stack space

*/

ListNode* merge(ListNode* left, ListNode* right) {
    if (left == NULL)
        return right;
    if (right == NULL)
        return left;
    
    if (left->val < right->val) {
        left->next = merge(left->next, right);
        return left;
    } else {
        right->next = merge(left, right->next);
        return right;
    }
}

ListNode* mergeSort(ListNode* start) {
    if (start == NULL || start->next == NULL)
        return start;
    
    ListNode* slow = start;
    ListNode* fast = start->next;
    
    // Find the middle of the linked list
    while (fast && fast->next) {
        slow = slow->next;
        fast = fast->next->next;
    }
    
    ListNode* a = mergeSort(slow->next); // Sort the right half
    slow->next = NULL; // Break the linked list into two halves
    ListNode* b = mergeSort(start); // Sort the left half
    
    return merge(a, b); // Merge the sorted halves
}

ListNode* sortList(ListNode* head) {
    return mergeSort(head);
}
```

#### 11.Sort_0_1_2_in_LL

```cpp
/*
QUESTION:-
Given a linked list of N nodes where nodes can contain values 0s, 1s, and 2s only. 
The task is to segregate 0s, 1s, and 2s in the linked list such that all zeros segregate to the head side, 2s at the end of the linked list, and 1s in the middle of 0s and 2s.

Example:
Input:
N = 8
value[] = {1,2,2,1,2,0,2,2}
Output: 0 1 1 2 2 2 2 2
Explanation: All the 0s are segregated to the left end of the linked list, 2s to the right end of the list, and 1s in between.

APPROACH:
Count the number of 0s, 1s, and 2s in the linked list.
Traverse the linked list and overwrite the nodes with 0s, 1s, and 2s based on their counts.

TIME COMPLEXITY: O(N)
SPACE COMPLEXITY: O(1)

*/

Node* segregate(Node* head) {
    int zeroCnt = 0, oneCnt = 0, twoCnt = 0;
    Node* curr = head;
    
    // Count the number of 0s, 1s, and 2s in the linked list
    while (curr) {
        if (curr->data == 0) zeroCnt++;
        if (curr->data == 1) oneCnt++;
        if (curr->data == 2) twoCnt++;
        curr = curr->next;
    }
    
    curr = head;
    
    // Overwrite the nodes with 0s, 1s, and 2s based on their counts
    while (zeroCnt) {
        curr->data = 0;
        zeroCnt--;
        curr = curr->next;
    }
    while (oneCnt) {
        curr->data = 1;
        oneCnt--;
        curr = curr->next;
    }
    while (twoCnt) {
        curr->data = 2;
        twoCnt--;
        curr = curr->next;
    }
    
    return head;
}
```

#### 12.Add_1_to_LL

```cpp
/*
QUESTION:-
A number N is represented in a linked list such that each digit corresponds to a node in the linked list. 
You need to add 1 to the number represented by the linked list.

APPROACH:
To add 1 to the number represented by the linked list, we can reverse the linked list, perform the addition, and then reverse it back.
First, reverse the linked list.
Traverse the reversed linked list while keeping track of the carry.
Add 1 to the least significant digit (head) and update the carry if necessary.
Continue traversing the linked list, adding the carry to each digit and updating the carry.
If there is still a remaining carry after traversing the linked list, create a new node with the carry as its value and append it to the end of the linked list.
Reverse the linked list again to restore its original order.

TIME COMPLEXITY: O(N), where N is the length of the linked list.
SPACE COMPLEXITY: O(1)

*/

Node* reverseLL(Node* head) {
    Node* prev = NULL;
    Node* curr = head;
    while (curr) {
        Node* frwd = curr->next;
        curr->next = prev;
        prev = curr;
        curr = frwd;
    }
    return prev;
}

Node* addOne(Node* head) {
    head = reverseLL(head);
    Node* curr = head;
    int carry = 1;
    Node* last;
    while (curr) {
        long sum = curr->data + carry;
        curr->data = sum % 10;
        carry = sum / 10;
        if (curr && !curr->next)
            last = curr;
        curr = curr->next;
    }
    while (carry) {
        last->next = new Node(carry % 10);
        carry = carry / 10;
        last = last->next;
    }
    head = reverseLL(head);
    return head;
}
```

#### 13.Add_two_LL

```cpp
/*
QUESTION:-
You are given two non-empty linked lists representing two non-negative integers. 
The digits are stored in reverse order, and each of their nodes contains a single digit. 
Add the two numbers and return the sum as a linked list.

APPROACH:
Traverse both linked lists simultaneously, starting from the heads.
At each step, add the corresponding digits from both linked lists along with the carry (initialized as 0).
Create a new node with the sum%10 and update the carry as sum/10.
Move to the next nodes in both linked lists.
Continue this process until both linked lists are traversed completely and there is no carry left.
If one linked list is shorter than the other, consider its remaining digits as 0.
If there is still a remaining carry, create a new node with the carry and append it to the result linked list.
Return the head of the result linked list.

TIME COMPLEXITY: O(max(N, M)), where N and M are the lengths of the two input linked lists.
SPACE COMPLEXITY: O(max(N, M)), as the length of the result linked list can be at most max(N, M)+1.

*/

ListNode* addTwoNumbers(ListNode* l1, ListNode* l2) {
    ListNode* p1 = l1;
    ListNode* p2 = l2;
    ListNode* dummy = new ListNode(); // Dummy node to simplify the logic
    ListNode* ans = dummy;
    int sum = 0, carry = 0;
    while (p1 || p2) {
        sum += carry; // Add the carry from the previous step
        if (p1) {
            sum += p1->val;
            p1 = p1->next;
        }
        if (p2) {
            sum += p2->val;
            p2 = p2->next;
        }
        ans->next = new ListNode(sum % 10); // Create a new node with the current digit
        carry = sum / 10; // Update the carry for the next step
        sum = 0;
        ans = ans->next; // Move to the next node in the result linked list
    }
    if (carry) {
        ans->next = new ListNode(carry); // Append the remaining carry as a new node
    }
    return dummy->next; // Return the head of the result linked list (excluding the dummy node)
}
```

### 4.Medium Problems of DLL

#### 01.Delete_nodes_from_dll

```cpp
/**QUESTION:**

You are given the head of a doubly Linked List and a key. Your task is to delete all occurrences of the given key and return the new doubly Linked List.

**Example:**

Input: 
2 <-> 2 <-> 10 <-> 8 <-> 4 <-> 2 <-> 5 <-> 2
Key: 2
Output: 
10 <-> 8 <-> 4 <-> 5
Explanation: 
All occurrences of 2 have been deleted.

**APPROACH:**

To delete all occurrences of the given key from a doubly linked list, we can traverse the list and check each node's data. If the data matches the key, we handle three cases: deleting the first node, deleting the last node, and deleting a middle node. We update the pointers accordingly to remove the node from the list.

**TIME COMPLEXITY:** The time complexity is O(N), where N is the number of nodes in the doubly linked list.

**SPACE COMPLEXITY:** The space complexity is O(1) since we are modifying the given linked list in-place without using any extra space.

**CODE:**/

void deleteAllOccurOfX(struct Node** head_ref, int x) {
    Node* curr = *head_ref;
    while (curr) {
        if (curr->data == x) {
            // First node
            if (!curr->prev) {
                *head_ref = curr->next;
                curr->next->prev = NULL
            }
            // Last node
            else if (!curr->next) {
                curr->prev->next = curr->next;
            }
            // Middle node
            else {
                curr->next->prev = curr->prev;
                curr->prev->next = curr->next;
            }
        }
        curr = curr->next;
    }
}
```

#### 02.Pair_sum_in_dll

```cpp
/*
Given a sorted doubly linked list of positive distinct elements, the task is to find pairs in the doubly linked list whose sum is equal to a given value `target`.

Example 1:
Input:  
1 <-> 2 <-> 4 <-> 5 <-> 6 <-> 8 <-> 9
Target: 7
Output: (1, 6), (2, 5)
Explanation: We can see that there are two pairs (1, 6) and (2, 5) with a sum of 7.

Example 2:
Input: 
1 <-> 5 <-> 6
Target: 6
Output: (1, 5)
Explanation: We can see that there is one pair (1, 5) with a sum of 6.

Approach:
1. Initialize two pointers, `start` and `end`, pointing to the beginning and end of the doubly linked list, respectively.
2. While the `start` pointer's data is less than the `end` pointer's data:
   - Calculate the sum of the data at the `start` and `end` pointers.
   - If the sum is equal to the target value, add the pair (start->data, end->data) to the result vector and move both the `start` and `end` pointers.
   - If the sum is less than the target value, move the `start` pointer to the next node.
   - If the sum is greater than the target value, move the `end` pointer to the previous node.
3. Return the result vector containing all the pairs whose sum is equal to the target.

Time Complexity: O(N), where N is the number of nodes in the doubly linked list.
Space Complexity: O(1).

CODE:
*/
vector<pair<int, int>> findPairsWithGivenSum(Node *head, int target)
{
    vector<pair<int, int>> ans;
    Node* start = head;
    Node* end = head;
    while (end->next) {
        end = end->next;
    }
    while (start->data < end->data) {
        int sum = start->data + end->data;
        if (sum == target) {
            ans.push_back({ start->data, end->data });
            start = start->next;
            end = end->prev;
        }
        else if (sum < target) {
            start = start->next;
        }
        else {
            end = end->prev;
        }
    }
    return ans;
}
```

#### 03.Remove_duplicates_from_dll

```cpp
/*Given a doubly linked list of n nodes sorted by values, the task is to remove duplicate nodes present in the linked list.

Example 1:
Input:
n = 6
1<->1<->1<->2<->3<->4
Output:
1<->2<->3<->4
Explanation:
Only the first occurrence of the node with value 1 is retained, and the rest of the nodes with value 1 are deleted.

Example 2:
Input:
n = 7
1<->2<->2<->3<->3<->4<->4
Output:
1<->2<->3<->4
Explanation:
Only the first occurrence of nodes with values 2, 3, and 4 are retained, and the rest of the repeating nodes are deleted.

Approach:
1. Initialize a variable `dupli` with the value of the head node.
2. Start from the next node, `curr`, and iterate until the end of the linked list.
3. For each node, check if its data is equal to `dupli`.
   - If it is equal, remove the node by updating the `next` and `prev` pointers of its neighboring nodes.
   - Continue removing all consecutive nodes with the same value.
4. If `curr` is not null, update `dupli` with the data of `curr`.
5. Repeat steps 3-4 until the end of the linked list is reached.
6. Return the head of the modified linked list.

Time Complexity: O(N), where N is the number of nodes in the linked list.
Space Complexity: O(1).

CODE:
*/
Node* removeDuplicates(Node* head)
{
    int dupli = head->data;
    Node* curr = head->next;

    while (curr) {
        while (curr && curr->data == dupli) {
            if (curr->next)
                curr->next->prev = curr->prev;
            curr->prev->next = curr->next;
            curr = curr->next;
        }
        if (curr) {
            dupli = curr->data;
            curr = curr->next;
        }
    }
    return head;
}
```

### 5.Hard Promblems of LL

#### 01.Reverse_k_node_in_groups

```cpp
/*
QUESTION:-
Given the head of a linked list, reverse the nodes of the list k at a time, and return the modified list.

APPROACH:
The idea is to reverse the nodes of the linked list in groups of size k.
First, we need to check if there are at least k nodes remaining in the linked list. If not, we return the head as it is.
Next, we reverse the first k nodes of the linked list. To do this, we maintain three pointers: prev, curr, and frwd.
We iterate through the first k nodes and at each step, we reverse the links between the nodes.
After reversing the first k nodes, prev becomes the new head, and curr becomes the new tail of the reversed group.
We recursively call the function on the remaining linked list starting from frwd (which points to the (k+1)-th node).
Finally, we update the next pointer of the original head to point to the reversed group obtained from the recursive call.

TIME COMPLEXITY: O(N), where N is the number of nodes in the linked list.
SPACE COMPLEXITY: O(1).

*/

ListNode* reverseKGroup(ListNode* head, int k) {
    ListNode* ptr = head;
    for (int i = 0; i < k; i++) {
        if (!ptr)
            return head; // Return head if there are less than k nodes remaining
        ptr = ptr->next;
    }
    int count = k;
    ListNode* prev = NULL;
    ListNode* curr = head;
    ListNode* frwd = NULL;
    while (count && curr) {
        frwd = curr->next;
        curr->next = prev;
        prev = curr;
        curr = frwd;
        count--;
    }
    if (frwd)
        head->next = reverseKGroup(frwd, k); // Recursive call for the remaining linked list
    return prev; // Return the new head of the reversed group
}
```

#### 02.Rotate_LL_k_times

```cpp
/*
QUESTION:-
Given the head of a linked list, rotate the list to the right by k places.

APPROACH:
To rotate the linked list to the right by k places, we need to perform the following steps:
1. Find the length of the linked list and connect the last node to the head to form a circular linked list.
2. Calculate the actual number of rotations by taking the modulus of k with the length of the linked list.
3. Traverse to the (length - k - 1)th node, which will be the new tail of the rotated list.
4. Set the new head as the next node of the (length - k - 1)th node and disconnect it from the rest of the list.
5. Return the new head.

TIME COMPLEXITY: O(N), where N is the number of nodes in the linked list.
SPACE COMPLEXITY: O(1).

*/

int find_len(ListNode* head) {
    ListNode* curr = head;
    int cnt = 1;
    while (curr->next) {
        curr = curr->next;
        cnt++;
    }
    curr->next = head; // Connect the last node to the head to form a circular linked list
    return cnt;
}

ListNode* rotateRight(ListNode* head, int k) {
    if (head == NULL || k == 0)
        return head;
    int len = find_len(head); // Find the length of the linked list and form a circular linked list
    k = k % len; // Calculate the actual number of rotations
    ListNode* curr = head;
    // Traverse to the (length - k - 1)th node
    for (int i = 0; i < len - k - 1; i++) {
        curr = curr->next;
    }
    ListNode* newHead = curr->next; // The next node will be the new head
    curr->next = NULL; // Disconnect the new tail from the rest of the list
    return newHead;
}
```

#### 03.Copy_LL_with_random_pointers

```cpp
/*
QUESTION:
A linked list of length n is given such that each node contains an additional random pointer, which could point to any node in the list, or null.

Construct a deep copy of the list. The deep copy should consist of exactly n brand new nodes, where each new node has its value set to the value of its corresponding original node. Both the next and random pointer of the new nodes should point to new nodes in the copied list such that the pointers in the original list and copied list represent the same list state. None of the pointers in the new list should point to nodes in the original list.

For example, if there are two nodes X and Y in the original list, where X.random --> Y, then for the corresponding two nodes x and y in the copied list, x.random --> y.

Return the head of the copied linked list.

The linked list is represented in the input/output as a list of n nodes. Each node is represented as a pair of [val, random_index] where:

val: an integer representing Node.val
random_index: the index of the node (range from 0 to n-1) that the random pointer points to, or null if it does not point to any node.
Your code will only be given the head of the original linked list.

Example 1:
Input: head = [[7,null],[13,0],[11,4],[10,2],[1,0]]
Output: [[7,null],[13,0],[11,4],[10,2],[1,0]]

Example 2:
Input: head = [[1,1],[2,1]]
Output: [[1,1],[2,1]]

APPROACH:
To create a deep copy of a linked list with random pointers, we can follow these steps:
1. Traverse the original linked list and create a new node for each node in the original list. Insert the new node between the original node and its next node.
2. Set the random pointer of the new node by mapping it to the corresponding random node in the original list.
3. Separate the original list and the copied list by updating the next pointers of nodes in both lists.
4. Return the head of the copied list.

TIME COMPLEXITY:
The time complexity of this approach is O(n) since we traverse the original list once to create the copied list.

SPACE COMPLEXITY:
The space complexity is also O(n) because we create a new node for each node in the original list.

CODE:
*/
Node* copyRandomList(Node* head) {
    if (head == NULL)
        return head;

    // inserting dupli node in between
    Node* orig = head;
    while (orig) {
        Node* temp = orig->next;
        orig->next = new Node(orig->val);
        orig->next->next = temp;
        orig = orig->next->next;
    }
    // setting random pointers
    orig = head;
    while (orig) {
        if (orig->random && orig->next)
            orig->next->random = orig->random->next;
        orig = orig->next->next;
    }
    // setting next pointers and dettaching duplicate nodes from the original list
    orig = head;
    Node* ans = orig->next;
    while (orig && orig->next) {
        Node* temp = orig->next->next;
        if (orig->next->next)
            orig->next->next = orig->next->next->next;
        orig->next = temp;
        orig = orig->next;
    }
    return ans;
}
```

#### 04.Flatten_LL

```cpp
/**QUESTION:**

Given a Linked List of size N, where every node represents a sub-linked-list and contains two pointers:
(i) a next pointer to the next node,
(ii) a bottom pointer to a linked list where this node is the head.
Each of the sub-linked lists is in sorted order.
Flatten the Link List such that all the nodes appear in a single level while maintaining the sorted order.

Note: The flattened list will be printed using the bottom pointer instead of the next pointer.

**APPROACH:**

To flatten the linked list, we can use a recursive approach. The idea is to flatten the list from right to left. Starting from the last node, we recursively flatten the sublist pointed by the bottom pointer and merge it with the current node. We continue this process until we reach the head of the original linked list. Finally, we return the flattened list.

**TIME COMPLEXITY:** The time complexity is O(N), where N is the total number of nodes in the linked list.

**SPACE COMPLEXITY:** The space complexity is O(1) since we are modifying the given linked list in-place without using any extra space.

**CODE:**/

Node* merge(Node* head1, Node* head2)  
{  
    if (head1 == NULL)
        return head2;
    if (head2 == NULL)
        return head1;
    if (head1->data < head2->data) {
        head1->bottom = merge(head1->bottom, head2);
        return head1;
    }
    else {
        head2->bottom = merge(head1, head2->bottom);
        return head2;
    }
}

Node* flatten(Node* root)
{
    if (root == NULL)
        return root;

    Node* left = root;
    Node* right = flatten(root->next);
    root->next = NULL;
    left = merge(left, right);
    return left;
}```


## 05.Recursion

### 1.Get Strong Hold

#### 01.Implement_atoi_via_recursion

```cpp
/*Your task is to implement the function atoi. The function takes a string (str) as an argument and converts it to an integer and returns it.

Note: You are not allowed to use inbuilt functions.

Example 1:
Input:
str = "123"
Output: 123

Example 2:
Input:
str = "21a"
Output: -1
Explanation: Output is -1 as not all characters are digits.

Approach:
1. We start from the last character of the string and recursively convert each digit to an integer.
2. We use a helper function `getnum` that takes the index `i` and the string `str` as arguments.
3. The base case is when `i` becomes negative, in which case we return 0.
4. For each digit, we convert it to an integer by subtracting the ASCII value of '0'.
5. We check if the digit is within the range of 0 to 9. If it is, we recursively call `getnum` for the previous index `i-1`.
   - If the recursive call returns a valid number (`prev != 1e9`), we multiply it by 10 and add the current digit.
   - Otherwise, we return a large value `1e9` to indicate an invalid conversion.
6. In the main `atoi` function, we initialize `i` to the index of the last character in the string (`str.size()-1`).
7. We call the `getnum` function with `i` and `str`.
8. If the result (`ans`) is equal to `1e9`, it means the conversion was invalid, so we return -1.
9. If the first character of the string is '-', we return the negative value of `ans`.
10. Otherwise, we return `ans`.

Time Complexity: O(N), where N is the length of the string.
Space Complexity: O(N), where N is the length of the string (due to the recursive calls).

CODE:*/
int getnum(int i, string& str)
{
    if (i < 0)
        return 0;

    if (i == 0) {
        if (str[i] == '-')
            return 0;

        int digit = str[i] - '0';
        if (0 <= digit && digit <= 9) {
            int prev = getnum(i - 1, str);
            if (prev != 1e9)
                return (prev * 10) + digit;
        }
        return 1e9;
    }

    int digit = str[i] - '0';
    if (0 <= digit && digit <= 9) {
        int prev = getnum(i - 1, str);
        if (prev != 1e9)
            return (prev * 10) + digit;
    }
    return 1e9;
}

int atoi(string str)
{
    int i = str.size() - 1;
    int ans = getnum(i, str);
    if (ans == 1e9)
        return -1;
    if (str[0] == '-')
        return -1 * ans;
    return ans;
}
```

#### 02.Count_good_numbers

```cpp
/*QUESTION:
A digit string is good if the digits (0-indexed) at even indices are even and the digits at odd indices are prime (2, 3, 5, or 7).
Given an integer n, return the total number of good digit strings of length n. Since the answer may be large, return it modulo 109 + 7.
A digit string is a string consisting of digits 0 through 9 that may contain leading zeros.

Example 1:
Input: n = 1
Output: 5
Explanation: The good numbers of length 1 are "0", "2", "4", "6", "8".

Example 2:
Input: n = 4
Output: 400

Example 3:
Input: n = 50
Output: 564908303

Approach:
- We can observe that for a good digit string of length n, each digit can be either even or a prime number (2, 3, 5, or 7).
- For odd indices, there are 4 choices (2, 3, 5, or 7) since they must be prime.
- For even indices, there are 5 choices (0, 2, 4, 6, or 8) since they must be even.
- We can use a recursive approach to count the number of good digit strings.
- The base case is when n = 1, in which case there are 5 possible digit strings (0, 2, 4, 6, or 8).
- For even lengths (n % 2 == 0), we multiply the count of good digit strings of length n-1 by 4 (since there are 4 choices for odd indices).
- For odd lengths (n % 2 != 0), we multiply the count of good digit strings of length n-1 by 5 (since there are 5 choices for even indices).
- We return the result modulo 10^9 + 7 to handle large outputs.

Time Complexity: O(n) (due to the recursive calls)
Space Complexity: O(n) (due to the recursive calls)

CODE:*/

const long long mod = 1e9 + 7;

int countGoodNumbers(long long n) {
    // Base case
    if (n == 1)
        return 5;

    if (n % 2 == 0)
        return (countGoodNumbers(n - 1) % mod * 4 % mod);
    else
        return (countGoodNumbers(n - 1) % mod * 5 % mod);
}
```

#### 03.Reverse_stack_using_recursion

```cpp
/*QUESTION:
Reverse a given stack of 'N' integers using recursion.
Note: You are not allowed to use any extra space other than the internal stack space used due to recursion.

Example:
Input: [1,2,3,4,5]
Output: [5,4,3,2,1]

Approach:
To reverse a stack using recursion without using any extra space, we can follow the following steps:
1. Create a helper function called 'insertAtBottom' that takes an element and a stack as parameters.
2. The 'insertAtBottom' function inserts the given element at the bottom of the stack using recursion.
   - If the stack is empty, push the element to the stack and return.
   - Otherwise, pop the top element from the stack and recursively call 'insertAtBottom' with the element and the modified stack.
     After the recursive call, push the popped element back to the stack.
3. Create the main function called 'reverseStack' that reverses the given stack using recursion.
   - Base case: If the stack is empty, return.
   - Otherwise, pop the top element from the stack and recursively call 'reverseStack' on the modified stack.
     After the recursive call, call the 'insertAtBottom' function with the popped element and the modified stack.
4. The 'reverseStack' function will reverse the stack in place using recursion and the 'insertAtBottom' function.

Time Complexity: O(N^2) (due to multiple recursive calls)
Space Complexity: O(N) (due to the internal stack space used for recursion)

CODE:*/
void insertAtBottom(int ele, stack<int>& stack) {
    if (stack.empty()) {
        stack.push(ele);
        return;
    }

    int temp = stack.top();
    stack.pop();
    insertAtBottom(ele, stack);
    stack.push(temp);
}

void reverseStack(stack<int>& stack) {
    if (stack.empty())
        return;

    int first = stack.top();
    stack.pop();
    reverseStack(stack);
    insertAtBottom(first, stack);
}
```

#### 04.Sort_stack_using_recursion

```cpp
/*QUESTION:
Given a stack, the task is to sort it such that the top of the stack has the greatest element.

Example 1:
Input:
Stack: 3 2 1
Output: 3 2 1

Example 2:
Input:
Stack: 11 2 32 3 41
Output: 41 32 11 3 2

Approach:
To sort a stack in descending order, we can follow the following steps:
1. Create a helper function called 'placeAtCorrectPos' that takes an element and a stack as parameters.
2. The 'placeAtCorrectPos' function places the given element at the correct position in the stack using recursion.
   - If the stack is empty or the top element of the stack is less than the given element, push the element to the stack and return.
   - Otherwise, pop the top element from the stack and recursively call 'placeAtCorrectPos' with the element and the modified stack.
     After the recursive call, push the popped element back to the stack.
3. Create the main function called 'sortSt' that sorts the stack in descending order using recursion.
   - Base case: If the stack is empty, return.
   - Otherwise, pop the top element from the stack and recursively call 'sortSt' on the modified stack.
     After the recursive call, call the 'placeAtCorrectPos' function with the popped element and the modified stack.
4. The 'sortSt' function will sort the stack in descending order using recursion and the 'placeAtCorrectPos' function.

Time Complexity: O(N^2) (due to multiple recursive calls)
Space Complexity: O(N) (due to the internal stack space used for recursion)

CODE:*/
void placeAtCorrectPos(int ele, stack<int>& st) {
	if (st.empty() || st.top() < ele) {
		st.push(ele);
		return;
	}

	int first = st.top();
	st.pop();
	placeAtCorrectPos(ele, st);
	st.push(first);
}

void sortSt(stack<int>& st) {
	if (st.empty())
		return;

	int first = st.top();
	st.pop();
	sortSt(st);
	placeAtCorrectPos(first, st);
}
```

### 2.Subsequences Pattern

#### 01.Genereate all valid parenthesis

```cpp
/*QUESTION:
Given n pairs of parentheses, write a function to generate all combinations of well-formed parentheses.

Example 1:
Input: n = 3
Output: ["((()))","(()())","(())()","()(())","()()()"]

Example 2:
Input: n = 1
Output: ["()"]

Approach:
To generate all combinations of well-formed parentheses, we can use a recursive approach. We can start with an empty string and keep track of the number of open parentheses and close parentheses used so far.
1. Create a helper function called 'solve' that takes a vector of strings, a string representing the current combination, the count of open parentheses, the count of close parentheses, and the total number of pairs of parentheses as parameters.
2. In the 'solve' function:
   - If both the counts of open parentheses and close parentheses are equal to the total number of pairs of parentheses, add the current combination to the vector of strings.
   - If the count of open parentheses is less than or equal to the total number of pairs of parentheses, recursively call 'solve' by appending an open parenthesis to the current combination and incrementing the count of open parentheses.
   - If the count of open parentheses is greater than the count of close parentheses, recursively call 'solve' by appending a close parenthesis to the current combination and incrementing the count of close parentheses.
3. Create the main function called 'generateParenthesis' that generates all combinations of well-formed parentheses using the 'solve' function.
   - Create an empty vector of strings to store the combinations.
   - Call the 'solve' function with an empty string, count of open parentheses as 0, count of close parentheses as 0, and the total number of pairs of parentheses as 'n'.
   - Return the vector of strings containing all the combinations.

Time Complexity: O(2^N * N), where N is the given number of pairs of parentheses.
Space Complexity: O(N), where N is the given number of pairs of parentheses (for the recursion stack and storing combinations).

CODE:*/

void solve(vector<string>& ans, string s, int open, int close, int n) {
	if (open == n && close == n){
		ans.push_back(s);
        return;
    }

	if (open <= n)
		solve(ans, s + '(', open + 1, close, n);
	if (open > close)
		solve(ans, s + ')', open, close + 1, n);
}

vector<string> generateParenthesis(int n) {
	vector<string> ans;
	solve(ans, "", 0, 0, n);
	return ans;
}
```

#### 02.Power set

```cpp
/*QUESTION:
Given an integer array nums of unique elements, return all possible subsets (the power set).

Example 1:
Input: nums = [1,2,3]
Output: [[],[1],[2],[1,2],[3],[1,3],[2,3],[1,2,3]]

Example 2:
Input: nums = [0]
Output: [[],[0]]

Approach:
To generate all possible subsets, we can use a recursive backtracking approach.
1. Create a helper function called 'solve' that takes a vector of vectors to store the subsets, a vector to store the current subset, the input array 'nums', and the current index as parameters.
2. In the 'solve' function:
   - If the current index is equal to the size of the input array 'nums', add the current subset to the vector of vectors.
   - Otherwise, do the following:
     - Include the element at the current index in the current subset by pushing it into the vector.
     - Recursively call the 'solve' function with the updated current subset and increment the current index.
     - Exclude the element at the current index from the current subset by popping it from the vector.
     - Recursively call the 'solve' function with the updated current subset and increment the current index.
3. Create the main function called 'subsets' that generates all possible subsets using the 'solve' function.
   - Create an empty vector of vectors to store the subsets.
   - Create an empty vector to store the current subset.
   - Call the 'solve' function with the empty vector of vectors, empty current subset, input array 'nums', and index 0.
   - Return the vector of vectors containing all the subsets.

Time Complexity: O(2^N), where N is the size of the input array 'nums'.
Space Complexity: O(N), where N is the size of the input array 'nums' (for the recursion stack and storing subsets).

CODE:*/
void solve(vector<vector<int>>& ans, vector<int>& temp, vector<int>& nums, int index) {
	if (index == nums.size()) {
		ans.push_back(temp);
		return;
	}

	// Include the element at the current index
	temp.push_back(nums[index]);
	solve(ans, temp, nums, index + 1);

	// Exclude the element at the current index
	temp.pop_back();
	solve(ans, temp, nums, index + 1);
}

vector<vector<int>> subsets(vector<int>& nums) {
	vector<vector<int>> ans;
	vector<int> temp;
	solve(ans, temp, nums, 0);
	return ans;
}
```

#### 03.Count distinct substrings

```cpp
/*QUESTION:
Given a string consisting of lowercase English alphabets, the task is to find the number of distinct subsequences of the string. Note that the answer can be very large, so the output will be the answer modulo 10^9 + 7.

Example:
Input: s = "gfg"
Output: 7
Explanation: The seven distinct subsequences are "", "g", "f", "gf", "fg", "gg", and "gfg".

Approach:
To find the number of distinct subsequences, we can use a recursive approach with backtracking.
1. Create a set to store the distinct subsequences.
2. Create a helper function called 'solve' that takes the input string 's', the current index, and a temporary string as parameters.
3. In the 'solve' function:
   - If the current index is equal to the size of the input string 's', insert the temporary string into the set of distinct subsequences.
   - Otherwise, do the following:
     - Include the character at the current index in the temporary string by appending it.
     - Recursively call the 'solve' function with the updated temporary string and the next index.
     - Exclude the character at the current index from the temporary string.
     - Recursively call the 'solve' function with the updated temporary string and the next index.
4. Create the main function called 'distinctSubsequences' that calculates the number of distinct subsequences.
   - Initialize an empty string as the temporary string.
   - Call the 'solve' function with the input string 's', index 0, and the empty temporary string.
   - Return the size of the set of distinct subsequences modulo 10^9 + 7.

Time Complexity: O(2^N), where N is the length of the input string 's'.
Space Complexity: O(2^N), where N is the length of the input string 's' (for storing the distinct subsequences in the set).

CODE:*/
unordered_set<string> st;

void solve(string& s, int index, string& temp) {
	if (index == s.size()) {
		st.insert(temp);
		return;
	}

	// Include the character at the current index
	temp.push_back(s[index]);
	solve(s, index + 1, temp);

	// Exclude the character at the current index
	temp.pop_back();
	solve(s, index + 1, temp);
}

int distinctSubsequences(string s) {
	string temp = "";
	solve(s, 0, temp);
	return st.size() % (int)(1e9 + 7);
}
```

#### 04.Count subsets with sum equal to k

```cpp
/*QUESTION:
Given an array arr[] of non-negative integers and an integer sum, the task is to count all subsets of the given array with a sum equal to the given sum. The answer can be very large, so the output will be the answer modulo 10^9 + 7.

Example:
Input: N = 6, arr[] = {2, 3, 5, 6, 8, 10}, sum = 10
Output: 3
Explanation: The subsets with a sum equal to 10 are {2, 3, 5}, {2, 8}, and {10}.

Approach:
To count the subsets with a given sum, we can use a recursive approach with backtracking.
1. Create a helper function called 'solve' that takes the current index, the remaining sum, and the array as parameters.
2. In the 'solve' function:
   - If the remaining sum is 0, return 1 (found a subset with the given sum).
   - If the index becomes 0 and the remaining sum is not 0, return 0 (no subset found with the given sum).
   - Otherwise, do the following:
     - Count the subsets that include the element at the current index by recursively calling the 'solve' function with the updated index and the remaining sum minus the element value.
     - Count the subsets that exclude the element at the current index by recursively calling the 'solve' function with the updated index and the remaining sum.
     - Return the sum of the counts from the include and exclude steps.
3. Create the main function called 'perfectSum' that calculates the count of subsets with the given sum.
   - Call the 'solve' function with the last index of the array, the given sum, and the array.
   - Return the count modulo 10^9 + 7.

Time Complexity: O(N * sum), where N is the size of the array and sum is the given sum.
Space Complexity: O(N * sum), where N is the size of the array and sum is the given sum (for recursion stack).

CODE:*/
int solve(int index, int sum, int arr[]) {
	if (sum == 0) {
		return 1;
	}
	if (index == 0) {
		return (arr[0] == sum) ? 1 : 0;
	}

	int include = 0;
	if (arr[index] <= sum)
		include = solve(index - 1, sum - arr[index], arr); // include

	int exclude = solve(index - 1, sum, arr); // exclude

	return (include + exclude) % (int)(1e9 + 7);
}

int perfectSum(int arr[], int n, int sum) {
	int cnt = solve(n - 1, sum, arr);
	return cnt % (int)(1e9 + 7);
}
```

#### 05.Subset 1

```cpp
/*QUESTION:
Given a list arr of N integers, print the sums of all subsets in it.

Example:
Input:
N = 2
arr[] = {2, 3}
Output:
0 2 3 5
Explanation:
When no element is taken, the sum is 0.
When only 2 is taken, the sum is 2.
When only 3 is taken, the sum is 3.
When elements 2 and 3 are taken, the sum is 2 + 3 = 5.

Approach:
To print the sums of all subsets, we can use a recursive approach with backtracking.
1. Create a helper function called 'solve' that takes the current index, the current sum, the array, and a vector to store the sums as parameters.
2. In the 'solve' function:
   - If the current index is equal to the size of the array, add the current sum to the vector of sums and return.
   - Otherwise, do the following:
     - Include the element at the current index in the sum by recursively calling the 'solve' function with the updated index and the current sum plus the element value.
     - Exclude the element at the current index from the sum by recursively calling the 'solve' function with the updated index and the current sum.
3. Create the main function called 'subsetSums' that calculates and returns the vector of subset sums.
   - Initialize an empty vector to store the subset sums.
   - Call the 'solve' function with the initial index as 0, the initial sum as 0, the array, and the vector of subset sums.
   - Sort the vector of subset sums in ascending order.
   - Return the vector of subset sums.

Time Complexity: O(2^N), where N is the size of the array.
Space Complexity: O(N), where N is the size of the array (for recursion stack and storing subset sums).

CODE:*/
void solve(int index, int sum, vector<int>& arr, vector<int>& ans) {
	if (index == arr.size()) {
		ans.push_back(sum);
		return;
	}

	solve(index + 1, sum + arr[index], arr, ans);
	solve(index + 1, sum, arr, ans);
}

vector<int> subsetSums(vector<int> arr, int N) {
	vector<int> ans;
	int sum = 0;
	solve(0, sum, arr, ans);
	sort(ans.begin(), ans.end());
	return ans;
}
```

#### 06.Subset 2

```cpp
/*QUESTION:
Given an integer array nums that may contain duplicates, return all possible subsets (the power set). The solution set must not contain duplicate subsets. Return the solution in any order.

Example:
Input: nums = [1,2,2]
Output: [[],[1],[1,2],[1,2,2],[2],[2,2]]
Example:
Input: nums = [0]
Output: [[],[0]]

Approach:
To find all possible subsets without duplicates, we can use a recursive backtracking approach.
1. Sort the input array nums in non-decreasing order to handle duplicates.
2. Create a helper function called 'solve' that takes the current index, the array nums, a temporary vector to store the current subset, and a vector of vector to store all subsets as parameters.
3. In the 'solve' function:
   - Add the current subset to the vector of subsets.
   - Iterate from the current index to the end of the array:
     - If the current index is greater than the starting index and the current element is the same as the previous element, skip the iteration to avoid duplicates.
     - Add the current element to the current subset.
     - Recursively call the 'solve' function with the updated index, the array nums, the current subset, and the vector of subsets.
     - Remove the last added element from the current subset (backtracking).
4. Create the main function called 'subsetsWithDup' that calculates and returns the vector of subsets without duplicates.
   - Sort the input array nums.
   - Initialize an empty vector to store the subsets.
   - Call the 'solve' function with the initial index as 0, the array nums, an empty temporary vector, and the vector of subsets.
   - Return the vector of subsets.

Time Complexity: O(2^N), where N is the size of the input array nums. This is because there are 2^N possible subsets.
Space Complexity: O(N), where N is the size of the input array nums. This is the space required to store the subsets.

CODE:*/

void solve(int index, vector<int>& nums, vector<int>& temp, vector<vector<int>>& ans){
    if(index==nums.size()){
        ans.push_back(temp);
        return;
    }
    // to include
    temp.push_back(nums[index]);
    solve(index+1,nums,temp,ans);
    temp.pop_back();

    // to remove duplicates
    while(index+1<nums.size() && nums[index]==nums[index+1])
        index++;

    // to exclude
    solve(index+1,nums,temp,ans);
}

vector<vector<int>> subsetsWithDup(vector<int>& nums) {
	sort(nums.begin(), nums.end());
	vector<vector<int>> ans;
	vector<int> temp;
	solve(0, nums, temp, ans);
	return ans;
}
```

#### 07.Combination Sum 1

```cpp
/*QUESTION:
Given an array of distinct integers candidates and a target integer target, return a list of all unique combinations of candidates where the chosen numbers sum to target. The same number may be chosen from candidates an unlimited number of times. Two combinations are unique if the frequency of at least one of the chosen numbers is different.

Example:
Input: candidates = [2,3,6,7], target = 7
Output: [[2,2,3],[7]]
Explanation: 2 and 3 are candidates, and 2 + 2 + 3 = 7. Note that 2 can be used multiple times. 7 is a candidate, and 7 = 7. These are the only two combinations.

Approach:
To find all unique combinations that sum up to the target, we can use a recursive backtracking approach.
1. Create a helper function called 'solve' that takes the current index, the array of candidates, the target sum, a temporary vector to store the current combination, and a vector of vector to store all combinations as parameters.
2. In the 'solve' function:
   - If the target sum is equal to 0, add the current combination to the vector of combinations.
   - If the current index is equal to the size of the array, return.
   - If the current candidate value is less than or equal to the target sum:
     - Add the current candidate to the current combination.
     - Recursively call the 'solve' function with the updated index, the same array of candidates, the reduced target sum by subtracting the current candidate value, the current combination, and the vector of combinations.
     - Remove the last added candidate from the current combination (backtracking).
   - Recursively call the 'solve' function with the updated index by incrementing it, the same array of candidates, the same target sum, the current combination, and the vector of combinations.
3. Create the main function called 'combinationSum' that calculates and returns the vector of combinations.
   - Initialize an empty vector to store the combinations.
   - Sort the array of candidates in non-decreasing order to handle duplicates.
   - Call the 'solve' function with the initial index as 0, the array of candidates, the target sum, an empty temporary vector, and the vector of combinations.
   - Return the vector of combinations.

Time Complexity: O(N^target), where N is the size of the array of candidates and target is the target sum. In the worst case, we may have to explore all possible combinations, which is exponential.
Space Complexity: O(target), as the maximum depth of the recursion tree is determined by the target sum.

CODE:*/
void solve(int index, vector<int>& candidates, int target, vector<int>& temp, vector<vector<int>>& ans) {
    if (target == 0) {
        ans.push_back(temp);
        return;
    }

    if (index == candidates.size() || target < 0)
        return;

    if (candidates[index] <= target) {
        temp.push_back(candidates[index]);
        solve(index, candidates, target - candidates[index], temp, ans);
        temp.pop_back();
    }

    solve(index + 1, candidates, target, temp, ans);
}

vector<vector<int>> combinationSum(vector<int>& candidates, int target) {
    vector<vector<int>> ans;
    sort(candidates.begin(), candidates.end());
    vector<int> temp;
    solve(0, candidates, target, temp, ans);
    return ans;
}
```

#### 08.Combination Sum 2

```cpp
/*QUESTION:
Given a collection of candidate numbers (candidates) and a target number (target), find all unique combinations in candidates where the candidate numbers sum to target. Each number in candidates may only be used once in the combination. Note: The solution set must not contain duplicate combinations.

Example:
Input: candidates = [10,1,2,7,6,1,5], target = 8
Output: [[1,1,6],[1,2,5],[1,7],[2,6]]
Explanation: The sum of the combinations [1,1,6], [1,2,5], [1,7], and [2,6] is equal to the target 8.

Approach:
To find all unique combinations that sum up to the target, we can use a recursive backtracking approach.
1. Create a helper function called 'solve' that takes the current index, the target sum, the array of candidates, a temporary vector to store the current combination, and a vector of vector to store all combinations as parameters.
2. Sort the array of candidates in non-decreasing order to handle duplicates.
3. In the 'solve' function:
   - If the target sum is equal to 0, add the current combination to the vector of combinations.
   - If the current index is equal to the size of the array, return.
   - If the current candidate value is less than or equal to the target sum:
     - Add the current candidate to the current combination.
     - Recursively call the 'solve' function with the updated index by incrementing it, the reduced target sum by subtracting the current candidate value, the same array of candidates, the current combination, and the vector of combinations.
     - Remove the last added candidate from the current combination (backtracking).
   - To handle duplicates, skip the candidates with the same value as the current candidate by incrementing the index until a different candidate is found.
   - Recursively call the 'solve' function with the updated index by incrementing it, the same target sum, the same array of candidates, the current combination, and the vector of combinations.
4. Create the main function called 'combinationSum2' that calculates and returns the vector of combinations.
   - Initialize an empty vector to store the combinations.
   - Call the 'solve' function with the initial index as 0, the target sum, the sorted array of candidates, an empty temporary vector, and the vector of combinations.
   - Return the vector of combinations.

Time Complexity: O(N * 2^N), where N is the size of the array of candidates. In the worst case, we may have to explore all possible combinations, which is exponential.
Space Complexity: O(target), as the maximum depth of the recursion tree is determined by the target sum.

CODE:*/
void solve(int index, int target, vector<int>& candidates, vector<int>& temp, vector<vector<int>>& ans) {
    if (target == 0) {
        ans.push_back(temp);
        return;
    }

    if (index == candidates.size() || target < 0)
        return;

    if (candidates[index] <= target) {
        temp.push_back(candidates[index]);
        solve(index + 1, target - candidates[index], candidates, temp, ans);
        temp.pop_back();
    }

    while (index + 1 < candidates.size() && candidates[index] == candidates[index + 1])
        index++;

    solve(index + 1, target, candidates, temp, ans);
}

vector<vector<int>> combinationSum2(vector<int>& candidates, int target) {
    vector<vector<int>> ans;
    vector<int> temp;
    sort(candidates.begin(), candidates.end());
    solve(0, target, candidates, temp, ans);
    return ans;
}
```

#### 09.Combination Sum 3

```cpp
/*QUESTION:
Find all valid combinations of k numbers that sum up to n such that the following conditions are true:
- Only numbers 1 through 9 are used.
- Each number is used at most once.
Return a list of all possible valid combinations. The list must not contain the same combination twice, and the combinations may be returned in any order.

Example:
Input: k = 3, n = 7
Output: [[1,2,4]]
Explanation: 1 + 2 + 4 = 7. There are no other valid combinations.

Approach:
To find all valid combinations of k numbers that sum up to n, we can use a recursive backtracking approach.
1. Create a helper function called 'solve' that takes the current index, the number of elements to choose (k), the target sum (tar), the array of available numbers (nums), a temporary vector to store the current combination, and a vector of vector to store all combinations as parameters.
2. In the 'solve' function:
   - If the target sum is equal to 0 and the size of the current combination is equal to k, add the current combination to the vector of combinations.
   - If the current index is equal to the size of the array or the target sum is less than 0, return.
   - If the current number is less than or equal to the target sum:
     - Add the current number to the current combination.
     - Recursively call the 'solve' function with the updated index by incrementing it, the same number of elements to choose (k), the reduced target sum by subtracting the current number, the same array of available numbers (nums), the current combination, and the vector of combinations.
     - Remove the last added number from the current combination (backtracking).
   - Recursively call the 'solve' function with the updated index by incrementing it, the same number of elements to choose (k), the same target sum, the same array of available numbers (nums), the current combination, and the vector of combinations.
3. Create the main function called 'combinationSum3' that calculates and returns the vector of combinations.
   - Initialize an array of available numbers containing numbers from 1 to 9.
   - Initialize an empty vector to store the combinations.
   - Call the 'solve' function with the initial index as 0, the number of elements to choose (k), the target sum (n), the array of available numbers, an empty temporary vector, and the vector of combinations.
   - Return the vector of combinations.

Time Complexity: O(2^9), as there are 9 available numbers and we have to explore all possible combinations.
Space Complexity: O(k), as the maximum depth of the recursion tree is determined by the number of elements to choose (k).

CODE:*/
void solve(int i, int k, int tar, vector<int>& nums, vector<int>& temp, vector<vector<int>>& ans) {
    if (tar == 0 && temp.size() == k) {
        ans.push_back(temp);
        return;
    }

    if (i == nums.size() || tar < 0)
        return;

    if (nums[i] <= tar) {
        temp.push_back(nums[i]);
        solve(i + 1, k, tar - nums[i], nums, temp, ans);
        temp.pop_back();
    }

    solve(i + 1, k, tar, nums, temp, ans);
}

vector<vector<int>> combinationSum3(int k, int n) {
    vector<int> nums;
    for (int i = 1; i <= 9; i++) {
        nums.push_back(i);
    }

    vector<vector<int>> ans;
    vector<int> temp;
    solve(0, k, n, nums, temp, ans);
    return ans;
}
```

#### 10.Letter combinations of phone

```cpp
/*QUESTION:
Given a string containing digits from 2-9 inclusive, return all possible letter combinations that the number could represent. Return the answer in any order.

Example:
Input: digits = "23"
Output: ["ad","ae","af","bd","be","bf","cd","ce","cf"]

Approach:
We can use a recursive backtracking approach to generate all possible letter combinations.
1. Create a helper function called 'solve' that takes the current index, the input string of digits, a temporary string to store the current combination, the vector to store all combinations, and a mapping vector that maps each digit to its corresponding letters.
2. In the 'solve' function:
   - If the current index is equal to the size of the input string, add the current combination to the vector of combinations and return.
   - Get the corresponding digit at the current index from the input string.
   - Iterate through the letters associated with the current digit:
     - Append the current letter to the temporary string.
     - Recursively call the 'solve' function with the updated index by incrementing it, the same input string of digits, the updated temporary string, the vector of combinations, and the mapping vector.
     - Remove the last added letter from the temporary string (backtracking).
3. Create the main function called 'letterCombinations' that calculates and returns the vector of combinations.
   - Check if the input string is empty. If so, return an empty vector.
   - Initialize a mapping vector that maps each digit to its corresponding letters.
   - Initialize an empty temporary string.
   - Initialize an empty vector to store the combinations.
   - Call the 'solve' function with the initial index as 0, the input string of digits, the temporary string, the vector of combinations, and the mapping vector.
   - Return the vector of combinations.

Time Complexity: O(3^N * 4^M), where N is the number of digits that map to 3 letters and M is the number of digits that map to 4 letters.
Space Complexity: O(N + M), where N is the number of digits that map to 3 letters and M is the number of digits that map to 4 letters.

CODE:*/
void solve(int index, string digits, string& temp, vector<string>& ans, vector<string>& mp) {
    if (index == digits.size()) {
        ans.push_back(temp);
        return;
    }

    int num = digits[index] - '0';
    for (int i = 0; i < mp[num].size(); i++) {
        temp.push_back(mp[num][i]);
        solve(index + 1, digits, temp, ans, mp);
        temp.pop_back();
    }
}

vector<string> letterCombinations(string digits) {
    if (digits.empty())
        return {};

    vector<string> mp{"", "", "abc", "def", "ghi", "jkl", "mno", "pqrs", "tuv", "wxyz"};
    string temp = "";
    vector<string> ans;
    solve(0, digits, temp, ans, mp);
    return ans;
}
```

### 3.Try Out All Combos

#### 01.Palindrome partioning

```cpp
/*QUESTION:
Given a string s, partition s such that every substring of the partition is a palindrome. Return all possible palindrome partitioning of s.

Example:
Input: s = "aab"
Output: [["a","a","b"],["aa","b"]]

Approach:
We can use a recursive backtracking approach to generate all possible palindrome partitioning.
1. Create a helper function called 'solve' that takes the current index, the input string 's', a temporary vector to store the current partition, and the vector to store all partitions.
2. In the 'solve' function:
   - If the current index is greater than or equal to the size of the input string 's', add the current partition to the vector of partitions and return.
   - Iterate through all possible substrings starting from the current index to the end of the string.
   - Check if the current substring is a palindrome by using a helper function 'isPalindrome'.
   - If the current substring is a palindrome:
     - Add the current substring to the temporary partition vector.
     - Recursively call the 'solve' function with the updated index by incrementing it, the same input string 's', the updated temporary partition vector, and the vector of partitions.
     - Remove the last added substring from the temporary partition vector (backtracking).
3. Create the main function called 'partition' that calculates and returns the vector of partitions.
   - Initialize an empty vector to store the partitions.
   - Initialize an empty temporary vector to store the current partition.
   - Call the 'solve' function with the initial index as 0, the input string 's', the temporary partition vector, and the vector of partitions.
   - Return the vector of partitions.

Time Complexity: O(N * 2^N), where N is the length of the input string 's'. In the worst case, we can have 2^N possible partitions, and for each partition, we need to check if each substring is a palindrome, which takes O(N) time.
Space Complexity: O(N), where N is the length of the input string 's'. The space is used for storing the temporary partition vector and the vector of partitions.

CODE:*/
bool isPalindrome(string& palin){
    int i = 0, j = palin.size() - 1;
    while (i < j) {
        if (palin[i] != palin[j])
            return false;
        i++;
        j--;
    }
    return true;
}

void solve(int i, string& s, vector<string>& temp, vector<vector<string>>& ans) {
    if (i >= s.size()) {
        ans.push_back(temp);
        return;
    }

    for (int p = i; p < s.size(); p++) {
        string palin = s.substr(i, p - i + 1);
        if (isPalindrome(palin)) {
            temp.push_back(palin);
            solve(p + 1, s, temp, ans);
            temp.pop_back();
        }
    }
}

vector<vector<string>> partition(string s) {
    vector<vector<string>> ans;
    vector<string> temp;
    solve(0, s, temp, ans);
    return ans;
}
```

#### 02.Word search in grid

```cpp
/*QUESTION:
Given an m x n grid of characters board and a string word, return true if word exists in the grid.

Example 1:

Input: board = [["A","B","C","E"],["S","F","C","S"],["A","D","E","E"]], word = "ABCCED"
Output: true

Example 2:

Input: board = [["A","B","C","E"],["S","F","C","S"],["A","D","E","E"]], word = "SEE"
Output: true

Example 3:

Input: board = [["A","B","C","E"],["S","F","C","S"],["A","D","E","E"]], word = "ABCB"
Output: false


Approach:
We can use a backtracking approach to solve this problem.
1. Create a helper function called 'solve' that takes the current row index, column index, letter index, the target word, and the board.
2. In the 'solve' function:
   - If the letter index is equal to the length of the target word, set the flag to true and return.
   - Check if the current cell value is equal to the target letter.
   - If it is, mark the current cell as visited (by changing its value to '!') and recursively call the 'solve' function for its neighboring cells (up, down, left, and right).
   - After the recursive call, restore the original value of the current cell.
3. Create the main function called 'exist' that calculates and returns true if the word exists in the grid, false otherwise.
   - Initialize a flag variable to false.
   - Iterate through each cell in the grid.
   - If the current cell value is equal to the first letter of the target word, mark the current cell as visited (by changing its value to '!') and call the 'solve' function with the current cell's coordinates, letter index as 1, the target word, and the board.
   - If the flag is true, return true (word exists in the grid).
   - If the loop completes without finding the word, return false.
   
Time Complexity: O(M * N * 4^L), where M is the number of rows, N is the number of columns in the grid, and L is the length of the target word. In the worst case, we traverse the entire grid for each letter in the target word, and we have 4 choices (up, down, left, right) at each step.
Space Complexity: O(L), where L is the length of the target word. The space is used for the recursive call stack.

CODE:*/

// Note:- I'm making recursive call only for the potential grids rather than making call for the all four to reduce unwanted calls,
// this makes code quite big but if you want to make it compact you could make call for all four cases and after call check if it's valid
// just check the code of rat in maze for shorter code

bool flag = false;

void solve(int i, int j, int ltr, string& word, vector<vector<char>>& board) {
    if (ltr == word.size()) {
        flag = true;
        return;
    }

    // left
    if (j - 1 >= 0 && board[i][j - 1] == word[ltr]) {
        board[i][j - 1] = '!';
        solve(i, j - 1, ltr + 1, word, board);
        board[i][j - 1] = word[ltr];
    }
    // right
    if (j + 1 < board[0].size() && board[i][j + 1] == word[ltr]) {
        board[i][j + 1] = '!';
        solve(i, j + 1, ltr + 1, word, board);
        board[i][j + 1] = word[ltr];
    }
    // top
    if (i - 1 >= 0 && board[i - 1][j] == word[ltr]) {
        board[i - 1][j] = '!';
        solve(i - 1, j, ltr + 1, word, board);
        board[i - 1][j] = word[ltr];
    }
    // bottom
    if (i + 1 < board.size() && board[i + 1][j] == word[ltr]) {
        board[i + 1][j] = '!';
        solve(i + 1, j, ltr + 1, word, board);
        board[i + 1][j] = word[ltr];
    }
}

bool exist(vector<vector<char>>& board, string word) {
    flag = false;

    for (int i = 0; i < board.size(); i++) {
        for (int j = 0; j < board[0].size(); j++) {
            if (board[i][j] == word[0]) {
                board[i][j] = '!';
                solve(i, j, 1, word, board);
                board[i][j] = word[0];
                if (flag)
                    return true;
            }
        }
    }
    return false;
}
```

#### 03.Rat in maze

```cpp
/*QUESTION:
Consider a rat placed at (0, 0) in a square matrix of order N * N. It has to reach the destination at (N - 1, N - 1). Find all possible paths that the rat can take to reach from source to destination. The directions in which the rat can move are 'U'(up), 'D'(down), 'L' (left), 'R' (right). Value 0 at a cell in the matrix represents that it is blocked and rat cannot move to it while value 1 at a cell in the matrix represents that rat can be travel through it.

Example 1:

Input:
N = 4
m[][] = {{1, 0, 0, 0},
         {1, 1, 0, 1}, 
         {1, 1, 0, 0},
         {0, 1, 1, 1}}
Output:
DDRDRR DRDDRR
Explanation:
The rat can reach the destination at 
(3, 3) from (0, 0) by two paths - DRDDRR 
and DDRDRR, when printed in sorted order 
we get DDRDRR DRDDRR.

Approach:
We can use a backtracking approach to find all possible paths.
1. Create a helper function called 'solve' that takes the current row index, column index, a string representing the current path, a vector of strings to store the paths, the matrix, and the size of the matrix.
2. In the 'solve' function:
   - If the current position is the destination (N-1, N-1), add the current path to the vector of paths and return.
   - Check if the current position is valid and not a blocked cell.
   - Mark the current position as visited (by setting its value to 0) to avoid revisiting it.
   - Recursively call the 'solve' function for the neighboring cells (left, right, up, down) with the updated path.
   - After the recursive calls, restore the original value of the current position to allow other paths to visit it.
3. Create the main function called 'findPath' that calculates and returns all possible paths from (0, 0) to (N-1, N-1).
   - If the source cell or the destination cell is blocked, return an empty vector.
   - Initialize an empty vector of strings to store the paths.
   - Call the 'solve' function with the initial position (0, 0), an empty path string, the vector of paths, the matrix, and the size of the matrix.
   - Return the vector of paths.
   
Time Complexity: O(3^(N^2)), where N is the size of the matrix. In the worst case, each cell can have three possible neighboring cells to explore.
Space Complexity: O(N^2), as we are using a vector of strings to store the paths.

CODE:*/
bool isValid(int i, int j, vector<vector<int>>& m, int n) {
    if (i < 0 || i >= n || j < 0 || j >= n || m[i][j] == 0)
        return false;
    return true;
}

void solve(int i, int j, string temp, vector<string>& ans, vector<vector<int>>& m, int n) {
    if (i == n - 1 && j == n - 1) {
        ans.push_back(temp);
        return;
    }

    if (!isValid(i, j, m, n))
        return;

    m[i][j] = 0;

    solve(i, j - 1, temp + 'L', ans, m, n);
    solve(i, j + 1, temp + 'R', ans, m, n);
    solve(i - 1, j, temp + 'U', ans, m, n);
    solve(i + 1, j, temp + 'D', ans, m, n);

    m[i][j] = 1;
}

vector<string> findPath(vector<vector<int>>& m, int n) {
    if (m[0][0] == 0 || m[n - 1][n - 1] == 0)
        return {};

    vector<string> ans;
    string temp = "";
    solve(0, 0, temp, ans, m, n);
    return ans;
}
```

#### 04.M coloring problem

```cpp
/*QUESTION:
Given an undirected graph and an integer M. The task is to determine if the graph can be colored with at most M colors such that no two adjacent vertices of the graph are colored with the same color. Here coloring of a graph means the assignment of colors to all vertices. Print 1 if it is possible to colour vertices and 0 otherwise.

Approach:
We can solve this problem using backtracking.
1. Create a helper function called 'isPossible' that takes the graph, an array of colors assigned to vertices, the number of vertices, the color to be assigned, and the current vertex.
   - Iterate through all the adjacent vertices of the current vertex.
   - If an adjacent vertex is already colored with the same color, return false.
   - If there is no conflict, continue checking other adjacent vertices.
   - If all adjacent vertices have different colors or are uncolored, return true.
2. Create another helper function called 'solve' that takes the graph, the number of colors, the number of vertices, an array of colors assigned to vertices, and the current vertex.
   - If all vertices have been assigned colors, return true.
   - Iterate through all possible colors from 1 to M.
   - If it is possible to assign the current color to the current vertex without any conflict, assign the color and recursively call the 'solve' function for the next vertex.
   - If the 'solve' function returns true, return true.
   - If the 'solve' function returns false, try the next color.
   - If no color can be assigned to the current vertex without any conflict, return false.
3. Create the main function called 'graphColoring' that initializes an array of colors and calls the 'solve' function to check if it is possible to color the graph.
   - If the 'solve' function returns true, return true.
   - Otherwise, return false.

Time Complexity: O(M^N), where M is the number of colors and N is the number of vertices in the graph. In the worst case, we have to try all possible color combinations for all vertices.
Space Complexity: O(N), as we are using an array of colors to store the assigned colors for each vertex.

CODE:*/
bool isPossible(bool graph[101][101], int color[], int N, int col, int node) {
    for (int k = 0; k < N; k++) {
        if (k != node && graph[node][k] == 1 && color[k] == col)
            return false;
    }
    return true;
}

bool solve(bool graph[101][101], int m, int N, int color[], int node) {
    if (node == N)
        return true;

    for (int i = 1; i <= m; i++) {
        if (isPossible(graph, color, N, i, node)) {
            color[node] = i;
            if (solve(graph, m, N, color, node + 1))
                return true;
            color[node] = 0;
        }
    }
    return false;
}

bool graphColoring(bool graph[101][101], int m, int N) {
    int color[N];
    memset(color, 0, sizeof color);
    if (solve(graph, m, N, color, 0))
        return true;
    return false;
}
```

#### 05.N queens

```cpp
/**
 * Question: The n-queens puzzle is the problem of placing n queens on an n x n chessboard such that no two queens attack each other.
 * Given an integer n, return all distinct solutions to the n-queens puzzle.
 *
Example 1:


Input: n = 4
Output: [[".Q..","...Q","Q...","..Q."],["..Q.","Q...","...Q",".Q.."]]
Explanation: There exist two distinct solutions to the 4-queens puzzle as shown above

 * Approach:
 * 1. Use backtracking to solve the n-queens puzzle.
 * 2. Start with an empty chessboard and try placing queens in each row, ensuring that no two queens threaten each other.
 * 3. Use row, column, and diagonal constraints to validate the queen placements.
 * 4. If a valid configuration is found, add it to the list of solutions.
 *
 * Time Complexity: O(N!), where N is the input parameter representing the size of the chessboard.
 *   - In the worst case, there can be N! possible configurations to check.
 *   - However, with the pruning technique used in backtracking, the actual runtime is much less than N! in most cases.
 *
 * Space Complexity: O(N^2), where N is the input parameter representing the size of the chessboard.
 *   - The space is used to store the chessboard configuration and the auxiliary arrays for tracking the used columns and diagonals.
 */

unordered_map<int,bool>rowMap ;
unordered_map<int,bool>left_downMap;
unordered_map<int,bool>left_upMap;

vector<vector<string>> solveNQueens(int n) {
    vector<vector<string>> ans;
    vector<string> board (n,string(n,'.'));
    solve(0,n,board,ans);
    return ans;
}

void solve(int col, int n, vector<string>& board, vector<vector<string>>& ans){

    if(col==n){
        ans.push_back(board);
        return;
    }

    for(int row = 0; row < n; row++){
        if(isValid(row,col,n)){
            // setting in maps
            rowMap[row] = true;
            left_downMap[row+col+n] = true;
            left_upMap[row-col+n] = true;

            // making recursive calls
            board[row][col] = 'Q';
            solve(col+1,n,board,ans);
            board[row][col] = '.';

            // unsetting in maps
            rowMap[row] = false;
            left_downMap[row+col+n] = false;
            left_upMap[row-col+n] = false;
        }
    }
}

bool isValid(int row, int col, int n){
    
    bool cnd1 = rowMap[row];
    bool cnd2 = left_upMap[row-col+n];
    bool cnd3 = left_downMap[row+col+n];

    return (cnd1 || cnd2 || cnd3)? false:true;
}
```

#### 06.Word Break

```cpp
/**
 * QUESTION: Given a string s and a dictionary of strings wordDict, return true if s can be segmented into a space-separated sequence of one or more dictionary words.
 * 
 * Example:
 * Input: s = "leetcode", wordDict = ["leet","code"]
 * Output: true
 * Explanation: Return true because "leetcode" can be segmented as "leet code".
 *
 * Approach:
 * We can solve this problem using a recursive approach with backtracking.
 * 1. Start from the beginning of the string and try to find a word from the dictionary that matches a substring starting at the current index.
 * 2. If we find a match, recursively call the function on the remaining substring.
 * 3. Repeat this process until we reach the end of the string.
 * 4. If we can successfully break the string into words, we return true. Otherwise, we return false.
 *
 * Time Complexity: O(2^N), where N is the length of the string. In the worst case, we can have 2^N recursive calls.
 * Space Complexity: O(N), where N is the length of the string. The recursion stack can go up to N in the worst case.
 */

bool solve(int index, string& s, unordered_set<string>& dict) {
    if (index >= s.size()) {
        return true;
    }

    for (int i = index; i < s.size(); i++) {
        string temp = s.substr(index, i - index + 1);

        if (dict.find(temp) != dict.end() && solve(i + 1, s, dict)) {
            return true;
        }
    }

    return false;
}

bool wordBreak(string s, vector<string>& wordDict) {
    unordered_set<string> dict;
    for (int i = 0; i < wordDict.size(); i++) {
        dict.insert(wordDict[i]);
    }
    return solve(0, s, dict);
}
```

#### 07.Sudoku solver

```cpp
/*QUESTION:-
Write a program to solve a Sudoku puzzle by filling the empty cells.

A sudoku solution must satisfy all of the following rules:
- Each of the digits 1-9 must occur exactly once in each row.
- Each of the digits 1-9 must occur exactly once in each column.
- Each of the digits 1-9 must occur exactly once in each of the 9 3x3 sub-boxes of the grid.
- The '.' character indicates empty cells.

Example:
Input:
[
  ["5","3",".",".","7",".",".",".","."],
  ["6",".",".","1","9","5",".",".","."],
  [".","9","8",".",".",".",".","6","."],
  ["8",".",".",".","6",".",".",".","3"],
  ["4",".",".","8",".","3",".",".","1"],
  ["7",".",".",".","2",".",".",".","6"],
  [".","6",".",".",".",".","2","8","."],
  [".",".",".","4","1","9",".",".","5"],
  [".",".",".",".","8",".",".","7","9"]
]

Output:
[
  ["5","3","4","6","7","8","9","1","2"],
  ["6","7","2","1","9","5","3","4","8"],
  ["1","9","8","3","4","2","5","6","7"],
  ["8","5","9","7","6","1","4","2","3"],
  ["4","2","6","8","5","3","7","9","1"],
  ["7","1","3","9","2","4","8","5","6"],
  ["9","6","1","5","3","7","2","8","4"],
  ["2","8","7","4","1","9","6","3","5"],
  ["3","4","5","2","8","6","1","7","9"]
]

Approach:
We can solve the Sudoku puzzle using a backtracking approach.
1. Iterate over each cell in the board.
2. If the cell is empty (denoted by '.'), try placing a digit from 1 to 9.
3. Check if the placement is valid by verifying that the digit does not already exist in the same row, column, or 3x3 sub-box.
4. If the placement is valid, update the cell with the digit and move to the next cell recursively.
5. If the placement is not valid or we have reached the end of the board, backtrack by undoing the placement and trying the next digit.
6. Repeat this process until we have filled all the cells or found a valid solution.

Time Complexity: The time complexity of the backtracking algorithm for solving a Sudoku puzzle is O(9^(m*n)), where m and n are the number of rows and columns in the board. In the worst case, we have to try all possible combinations.
Space Complexity: The space complexity is O(1) as we are using a constant amount of space for the board and temporary variables.

CODE:-*/

bool isValid(int row, int col, char digit, vector<vector<char>>& board) {
    for (int i = 0; i < 9; i++) {
        if (board[row][i] == digit)
            return false;
        if (board[i][col] == digit)
            return false;
        if (board[3 * (row / 3) + (i / 3)][3 * (col / 3) + (i % 3)] == digit)
            return false;
    }
    return true;
}

bool solve(vector<vector<char>>& board) {
    for (int i = 0; i < board.size(); i++) {
        for (int j = 0; j < board[0].size(); j++) {
            if (board[i][j] == '.') {
                for (char digit = '1'; digit <= '9'; digit++) {
                    if (isValid(i, j, digit, board)) {
                        board[i][j] = digit;
                        if (solve(board))
                            return true;
                        board[i][j] = '.';
                    }
                }
                return false;
            }
        }
    }
    return true;
}
```


## 06.Bit Manipulation

### 1. Learn Bit Manipulation

#### 01.Bit Manipulation

```cpp
/*QUESTION:-
Given a 32-bit unsigned integer num and an integer i, perform the following operations on the number:
1. Get the ith bit.
2. Set the ith bit.
3. Clear the ith bit.

Note: The bits are indexed from 1 instead of 0 (1-based indexing).

Example:
Input: 70, 3
Output: 1 70 66
Explanation:
- The bit at the 3rd position from the least significant bit (LSB) is 1. (1 0 0 0 1 1 0)
- The value of the given number after setting the 3rd bit is 70.
- The value of the given number after clearing the 3rd bit is 66. (1 0 0 0 0 1 0)

Approach:
1. Subtract 1 from i to adjust the index to 0-based.
2. To get the ith bit, perform a bitwise AND operation between num and (1 << i). If the result is non-zero, the ith bit is set; otherwise, it is cleared.
3. To set the ith bit, perform a bitwise OR operation between num and (1 << i).
4. To clear the ith bit, perform a bitwise AND operation between num and the complement of (1 << i).

CODE:*/
void bitManipulation(int num, int i) {
    i = i - 1; // Adjusting index to 0-based
    
    // Get the ith bit
    if (num & (1 << i))
        cout << 1 << " ";
    else
        cout << 0 << " ";
    
    // Set the ith bit
    int set = num | (1 << i);
    cout << set << " ";
    
    // Clear the ith bit
    int clear = num & (~(1 << i));
    cout << clear;
}
```

#### 02.Check for the ith bit

```cpp
/*QUESTION:
Given a number N and a bit number K, check if the Kth index bit of N is set or not. A bit is called set if it is 1. The position of the set bit '1' should be indexed starting with 0 from the least significant bit (LSB) side in the binary representation of the number.

Example:
Input: N = 4, K = 0
Output: No
Explanation: The binary representation of 4 is 100, in which the 0th index bit from the LSB is not set. So, return false.

Approach:
1. Perform a bitwise AND operation between N and (1 << K).
2. If the result is non-zero, it means the Kth index bit is set (1); otherwise, it is not set (0).

CODE:*/
bool checkKthBit(int n, int k) {
    if (n & (1 << k))
        return true;
    return false;
}
```

#### 03.Check for odd even

```cpp
/*
QUESTION:-
Given a positive integer N, determine whether it is odd or even.

Example 1:

Input:
N = 1
Output:
odd
Explanation:
The number 1 is odd.

APPROACH:
To determine whether a positive integer N is odd or even, we can check the least significant bit (LSB) of N. 
If the LSB is 1, the number is odd. If the LSB is 0, the number is even.
We can use the bitwise AND operation with 1 (N & 1) to check the LSB.
If the result is 1, we return "odd". If the result is 0, we return "even".


CODE*/

string oddEven(int N){
    if(N&1)
        return "odd";
    return "even";
}

// Time Complexity: O(1)
// Space Complexity: O(1)
```

#### 04.Check for the power of 2

```cpp
/*
QUESTION:-
Given an integer n, return true if it is a power of two. Otherwise, return false.

Example 1:
Input: n = 1
Output: true
Explanation: 2^0 = 1

Example 2:
Input: n = 16
Output: true
Explanation: 2^4 = 16
*/

/*
APPROACH:
An integer n is a power of two if it has only one bit set (i.e., it is a power of 2).
To check if a number has only one bit set, we can use the bitwise AND operation with (n-1).
If the result is 0, then it is a power of two; otherwise, it is not.

1. If n is less than or equal to 0, return false.
2. Perform the bitwise AND operation between n and (n-1).
3. If the result is 0, return true; otherwise, return false.
*/

bool isPowerOfTwo(int n) {
    if(n <= 0)
        return false;
    if(n & (n-1))
        return false;
    return true;
}

// Time Complexity: O(1)
// Space Complexity: O(1)
```

#### 05.Set the righmost unset bit

```cpp
/*
QUESTION:
Given a non-negative number N, set the rightmost unset bit in its binary representation. If there are no unset bits, leave the number as it is.

Example:
Input: N = 6
Output: 7
Explanation:
The binary representation of 6 is 110.
After setting the rightmost unset bit, it becomes 111 which is 7.

Input: N = 15
Output: 15
Explanation:
The binary representation of 15 is 1111.
Since there are no unset bits, it remains the same.

APPROACH:
To set the rightmost unset bit in the binary representation of N, we can follow these steps:
1. Check if N+1 is a power of 2. If it is, then N already has all bits set, so return N.
2. Otherwise, perform the bitwise OR operation between N and (N+1). This will set the rightmost unset bit.
3. Return the result.

1. Check if N+1 is a power of 2 by using the isPowerOfTwo function.
2. If it is, return N as it already has all bits set.
3. Otherwise, perform the bitwise OR operation between N and (N+1) and return the result.

CODE:*/
bool isPowerOfTwo(int n) {
    if(n <= 0)
        return false;
    if(n & (n-1))
        return false;
    return true;
}

int setBit(int N)
{
    if(isPowerOfTwo(N+1))
        return N;

    int ans = (N | (N+1));
    return ans;
}

// Time Complexity: O(1)
// Space Complexity: O(1)
```

#### 06.Swap two numbers without temporary variable

```cpp
/*
QUESTION:
Given two numbers a and b, swap their values without using a temporary variable and return them.

Example:
Input: a = 13, b = 9
Output: 9 13
Explanation: After swapping, the values become 9 and 13.

APPROACH:
To swap two numbers a and b without using a temporary variable, we can use the XOR (^) operation.
1. Set a = a XOR b, which XORs the binary representations of a and b and stores the result in a.
2. Set b = a XOR b, which XORs the new value of a (after step 1) with the original value of b, and stores the result in b.
3. Set a = a XOR b, which XORs the new value of a (after step 1) with the new value of b (after step 2), and stores the result in a.
4. The values of a and b are swapped.

CODE:*/
pair<int, int> get(int a, int b){
    a = a^b;
    b = a^b; 
    a = a^b;
    return {a, b};
}

// Time Complexity: O(1)
// Space Complexity: O(1)

```

#### 07.Divide two numbers using bit maipulation

```cpp
/*
QUESTION:
Given two integers dividend and divisor, find the quotient after dividing dividend by divisor without using multiplication, division, and mod operator.

Example:
Input: dividend = 10, divisor = 3
Output: 3
Explanation: 10/3 gives a quotient of 3 and remainder of 1.

APPROACH:
To divide two integers without using multiplication, division, and mod operator, we can use a bitwise shifting approach.
1. Initialize a variable ans as 0 to store the quotient.
2. Check if the dividend and divisor have different signs to determine the sign of the quotient.
3. Take the absolute values of the dividend and divisor to work with positive numbers.
4. Iterate while the absolute value of the dividend is greater than or equal to the absolute value of the divisor:
    a. Initialize a variable q as 1 to represent the current quotient digit.
    b. Iterate while the absolute value of the dividend is greater than the absolute value of the divisor left-shifted by q:
        i. Increment q.
    c. Add (1 << (q - 1)) to the quotient ans.
    d. Subtract the absolute value of the divisor left-shifted by (q - 1) from the absolute value of the dividend.
5. Return the quotient ans, considering the sign based on the step 2.

CODE:*/

int divideTwoInteger(int dividend, int divisor) {
    if (dividend == divisor)
        return 1;

    bool isNegative = ((dividend < 0 && divisor >= 0) || (dividend >= 0 && divisor < 0));

    int ans = 0;
    int a = abs(dividend);
    int b = abs(divisor);

    while (a >= b) {
        // at each stage we will find the greatest power of 2 which is smaller than the dividend
        int q = 1;
        while (a > (b << q))
            q++;
        ans += (1 << (q - 1));
        a -= (b << (q - 1));
    }

    return (isNegative) ? -ans : ans;
}

// Time Complexity: O(log n), where n is the absolute value of the dividend
// Space Complexity: O(1)


```

#### 08.Count set bit from numbers 1 to n

```cpp
/*
QUESTION:
You are given a number N. Find the total count of set bits for all numbers from 1 to N (both inclusive).

Example:
Input: N = 4
Output: 5
Explanation:
For numbers from 1 to 4:
- For 1: 0 0 1 = 1 set bit
- For 2: 0 1 0 = 1 set bit
- For 3: 0 1 1 = 2 set bits
- For 4: 1 0 0 = 1 set bit
Therefore, the total set bits is 5.

APPROACH:
The approach to solve this problem is based on the observation that the count of set bits in the binary representation of a number `n` can be determined by the following formula:
countSetBits(n) = countSetBits(pow(2, x - 1) * x) + (n - pow(2, x) + 1) + countSetBits(n - pow(2, x))

CODE:*/
int countSetBits(int n) {
    if (n <= 1)
        return n;
    int x = log2(n); // Find the greatest power of 2 less than n
    return (pow(2, x - 1) * x) + (n - pow(2, x) + 1) + countSetBits(n - pow(2, x));
}

// Time Complexity: O(log(n))
// Space Complexity: O(log(n))


```

### 2. Interview Problems

#### 01. Minimum bit flips

```cpp
/*
QUESTION:
A bit flip of a number x is choosing a bit in the binary representation of x and flipping it from either 0 to 1 or 1 to 0. Given two integers start and goal, return the minimum number of bit flips required to convert start to goal.

Example:
Input: start = 10, goal = 7
Output: 3
Explanation: The binary representation of 10 and 7 are 1010 and 0111 respectively. We can convert 10 to 7 in 3 steps:
- Flip the first bit from the right: 1010 -> 1011.
- Flip the third bit from the right: 1011 -> 1111.
- Flip the fourth bit from the right: 1111 -> 0111.
It can be shown that we cannot convert 10 to 7 in less than 3 steps. Hence, we return 3.

APPROACH:
To find the minimum number of bit flips required to convert start to goal, we can iterate over each bit position from right to left and compare the corresponding bits in start and goal. If they are different, we increment a counter. Finally, we return the counter.

CODE:*/
int minBitFlips(int start, int goal) {
    int i = 0;
    int cnt = 0;
    while (i < 32) {
        int startbit = (start >> i) & 1;
        int goalbit = (goal >> i) & 1;
        if (startbit != goalbit)
            cnt++;
        i++;
    }
    return cnt;
}

// Time Complexity: O(log n), where n is the maximum value between start and goal
// Space Complexity: O(1)


```

#### 02. Exceptionally odd

```cpp
/*
QUESTION:
Given an array of N positive integers where all numbers occur an even number of times except one number which occurs an odd number of times. Find the exceptional number.

Example:
Input: N = 7, Arr[] = {1, 2, 3, 2, 3, 1, 3}
Output: 3
Explanation: Number 3 occurs three times, which is an odd number of times, while all other numbers occur an even number of times.

APPROACH:
To find the exceptional number, we can use the bitwise XOR operation. XORing a number with itself results in 0, so XORing all the numbers in the array will cancel out the even occurrences, leaving only the exceptional number in the result.

CODE:*/
int getOddOccurrence(int arr[], int n) {
    int xr = 0;
    for (int i = 0; i < n; i++) {
        xr = xr ^ arr[i];
    }
    return xr;
}

// Time Complexity: O(n), where n is the number of elements in the array
// Space Complexity: O(1)


```

#### 03. XOR of numbers from L to R

```cpp
/*
Question:
You are given two integers L and R, your task is to find the XOR of elements of the range [L, R].

Example:

Input:
L = 4, R = 8
Output:
8
Explanation:
4 ^ 5 ^ 6 ^ 7 ^ 8 = 8
*/

/*
Approach:
The XOR of a range [L, R] can be calculated by XORing the XORs of the individual numbers in the range [1, L-1] and [1, R].
We can observe a pattern in the XOR values based on the remainders of the numbers divided by 4.
Using this pattern, we can calculate the XOR of a given number n by applying some conditions.

1. If n % 4 == 0, the XOR value is n.
2. If n % 4 == 1, the XOR value is 1.
3. If n % 4 == 2, the XOR value is n+1.
4. If n % 4 == 3, the XOR value is 0.

By calculating the XOR values for L-1 and R separately using the above pattern, we can XOR them to get the final result.

Code:
*/

int calculateXOR(int n) {
    if (n % 4 == 0)
        return n;
    if (n % 4 == 1)
        return 1;
    if (n % 4 == 2)
        return n + 1;
    if (n % 4 == 3)
        return 0;
}

int findXOR(int L, int R) {
    int uptol = calculateXOR(L - 1);
    int uptor = calculateXOR(R);
    return uptor ^ uptol;
}

/*
Complexity Analysis:
- The time complexity is O(1) as the calculations are based on simple arithmetic operations.
- The space complexity is O(1) as no extra space is required.
*/

```

### 3. Advanced Maths

#### 01. Prime factors of number

```cpp
/*
QUESTION:
Given a number N, find its unique prime factors in increasing order.

Example:
Input: N = 100
Output: 2 5
Explanation: 2 and 5 are the unique prime factors of 100.

APPROACH:
To find the unique prime factors of a number N, we can iterate from 2 to sqrt(N) and check if each number divides N.
1. Initialize an empty vector `ans` to store the prime factors.
2. Iterate from 2 to sqrt(N):
   - If `i` divides `N` (i.e., N % i == 0):
     - Add `i` to `ans`.
     - Divide `N` by `i` until it is no longer divisible by `i`.
3. If `N` is still greater than 1, it means that `N` itself is a prime factor. Add it to `ans`.
4. Return `ans`.

CODE:*/
vector<int> AllPrimeFactors(int n) {
    vector<int> ans;
    for (int i = 2; i * i <= n; i++) {
        if (n % i == 0) {
            ans.push_back(i);
            while (n % i == 0)
                n /= i;
        }
    }
    if (n > 1)
        ans.push_back(n);
    return ans;
}

// Time Complexity: O(sqrt(N))
// Space Complexity: O(1) (excluding the space required for the output vector)


```

#### 02. All divisors of number

```cpp
/*
QUESTION:
Given an integer N, print all the divisors of N in ascending order.

Example:
Input: 20
Output: 1 2 4 5 10 20
Explanation: 20 is completely divisible by 1, 2, 4, 5, 10, and 20.

APPROACH:
To print all the divisors of a number N, we can iterate from 1 to sqrt(N) and check if each number divides N.
1. Initialize an empty vector `temp` to store the divisors greater than sqrt(N).
2. Iterate from 1 to sqrt(N):
   - If `i` divides `N` (i.e., N % i == 0):
     - Print `i`.
     - If N/i != i, it means N/i is a divisor. Add it to `temp`.(we are checking N/i != i because 6*6 = 36 so our divisor should be 1 time 6)
3. Reverse the elements in `temp` vector.
4. Print all the elements in `temp`.
5. The divisors of N will be printed in ascending order.

CODE:*/
void print_divisors(int n) {
    vector<int> temp;
    for (int i = 1; i * i <= n; i++) {
        if (n % i == 0) {
            cout << i << " ";
            if (n / i != i)
                temp.push_back(n / i);
        }
    }
    reverse(temp.begin(), temp.end());
    for (auto it : temp)
        cout << it << " ";
}

// Time Complexity: O(sqrt(N))
// Space Complexity: O(sqrt(N)) (excluding the space required for the output vector)
```

#### 03. Sieve of Eratosthenes

```cpp
/*
QUESTION:
Given an integer n, return the number of prime numbers that are strictly less than n.

Example:
Input: n = 10
Output: 4
Explanation: There are 4 prime numbers less than 10, which are 2, 3, 5, and 7.

APPROACH:
To count the number of prime numbers less than a given number n, we can use the Sieve of Eratosthenes algorithm.
1. Create a boolean vector `primes` of size n+1 and initialize all elements to true. This vector will be used to mark numbers as prime or not.
2. Initialize a variable `cnt` to count the number of primes.
3. Iterate from 2 to n-1:
   - If primes[i] is true (i.e., i is a prime number), increment `cnt`.
   - Mark all multiples of i as false in the `primes` vector, as they are not prime.
4. Return `cnt`, which will be the count of prime numbers less than n.

CODE:*/
int countPrimes(int n) {
    vector<bool> primes(n + 1, true);
    int cnt = 0;
    for (long long i = 2; i < n; i++) {
        if (primes[i]) {
            cnt++;
            for (long long j = i * i; j <= n; j += i) {
                primes[j] = false;
            }
        }
    }
    return cnt;
}

// Time Complexity: O(n log log n)
// Space Complexity: O(n)


```

#### 04. Prime factorization using Sieve

```cpp
/*
QUESTION:
Given a positive number N, compute its prime factorization using the concept of Sieve.

Example:
Input: N = 12246
Output: 2 3 13 157
Explanation: The prime factorization of 12246 is 2 * 3 * 13 * 157.

APPROACH:
To compute the prime factorization of a number N, we can use the concept of Sieve.
1. Create a boolean vector `prime` of size N+1 and initialize all elements to true. This vector will be used to mark numbers as prime or not.
2. Create an empty vector `ans` to store the prime factors of N.
3. Iterate from 2 to sqrt(N):
   - If prime[i] is true (i.e., i is a prime number):
     - While N is divisible by i, add i to the `ans` vector and divide N by i.
     - Mark all multiples of i as false in the `prime` vector, as they are not prime.
4. If N is greater than 1, it means N is a prime number itself, so add N to the `ans` vector.
5. Return the `ans` vector, which will contain the prime factors of N.

CODE:*/
vector<int> findPrimeFactors(int n) {
    vector<bool> prime(n + 1, true);
    vector<int> ans;

    for (int i = 2; i * i <= n; i++) {
        if (prime[i]) {
            while (n % i == 0) {
                ans.push_back(i);
                n /= i;
            }
            for (long long j = (long long)i * i; j <= n; j += i) {
                prime[j] = false;
            }
        }
    }
    if (n > 1)
        ans.push_back(n);
    return ans;
}

// Time Complexity: O(N log(log N))
// Space Complexity: O(N)


```

#### 05. Fast Power

```cpp
/*
QUESTION:
Implement pow(x, n), which calculates x raised to the power n (i.e., x^n).

Example:
Input: x = 2.00000, n = 10
Output: 1024.00000

APPROACH:
To calculate x raised to the power n, we can use the concept of binary exponentiation.
1. If n is 0, return 1, as any number raised to the power 0 is 1.
2. Initialize a variable res to 1 to store the result.
3. If n is negative, set isNegative flag to true and make n positive.
4. Iterate until n becomes 0:
   - If the least significant bit of n is 1 (i.e., n is odd), multiply res by x.
   - Update x to x^2 by multiplying it with itself.
   - Right-shift n by 1 to remove the least significant bit.
5. If isNegative is true, return 1/res; otherwise, return res.

CODE:*/
double myPow(double x, int n) {
    if (n == 0)
        return 1;
    double res = 1;
    bool isNegative = (n < 0);
    n = abs(n);
    while (n > 0) {
        if (n & 1) { // Check if n is odd
            res = res * x;
        }
        x = x * x; // Update x to x^2
        n = n >> 1; // Right-shift n by 1
    }
    return (isNegative) ? 1 / res : res;
}

// Time Complexity: O(log(n))
// Space Complexity: O(1)


```


## 07.Stack and Queues

### 1. Learning

#### 01. Implement stack using array

```cpp
/*
Question:
Write a program to implement a Stack using Array. Your task is to use the class as shown in the comments in the code editor and complete the functions push() and pop() to implement a stack.

Approach:
- We use a class `MyStack` to represent the stack.
- The stack is implemented using an array `arr` and a top variable to keep track of the top element.
- The class provides two member functions: `push(int)` to push an element onto the stack and `pop()` to pop an element from the stack.
- The `push(int)` function increments the top and adds the element to the array at the current top index.
- The `pop()` function checks if the stack is empty (top = -1), in which case it returns -1. Otherwise, it retrieves the element at the top index, decrements the top, and returns the element.

Code:
*/

class MyStack
{
private:
    int arr[1000];
    int top;

public:
    MyStack() { top = -1; }
    int pop();
    void push(int);
};

void MyStack::push(int x)
{
    top++;
    arr[top] = x;
}

int MyStack::pop()
{
    if (top == -1) {
        return -1;
    }
    int ans = arr[top];
    top--;
    return ans;
}

/*
Complexity Analysis:
- The time complexity of both `push()` and `pop()` operations is O(1) since they involve constant-time operations like incrementing/decrementing the top and accessing/modifying the array elements.
- The space complexity is O(1) since the array has a fixed size and does not depend on the number of elements pushed into the stack.
*/

```

#### 02. Implement queue using array

```cpp
/*
Question:
Implement a Queue using an Array. Queries in the Queue are of the following type:
(i) 1 x   (a query of this type means pushing 'x' into the queue)
(ii) 2     (a query of this type means to pop an element from the queue and print the popped element)

Approach:
- We use a class `MyQueue` to represent the queue.
- The queue is implemented using an array `arr`, a front variable to keep track of the front element, and a rear variable to keep track of the next available position to insert an element.
- The class provides two member functions: `push(int)` to push an element into the queue and `pop()` to pop an element from the front of the queue.
- The `push(int)` function inserts the element at the rear index and increments the rear.
- The `pop()` function checks if the queue is empty (rear == front), in which case it returns -1. Otherwise, it retrieves the element at the front index, increments the front, and returns the element.

Code:
*/

class MyQueue {
private:
    int arr[100005];
    int front;
    int rear;

public:
    MyQueue() { front = 0; rear = 0; }
    void push(int);
    int pop();
};

void MyQueue::push(int x)
{
    arr[rear] = x;
    rear++;
}

int MyQueue::pop()
{
    if (rear == front)
        return -1;
    int ans = arr[front];
    front++;
    return ans;
}

/*
Complexity Analysis:
- The time complexity of both `push()` and `pop()` operations is O(1) since they involve constant-time operations like accessing/modifying array elements and incrementing/decrementing front/rear indices.
- The space complexity is O(N) where N is the maximum number of elements that can be stored in the queue (in this case, 100005) since we use an array to store the queue elements.
*/

```

#### 03. Implement stack using queue

```cpp
/*
Question:
Implement a Stack using one queue.

Approach:
- We use the class `QueueStack` to represent the stack.
- The stack is implemented using one queue `q`.
- The `push(int)` function inserts an element into `q`.
- The `pop()` function transfers `n-1` elements from front of `q` to it's back and returns the last element from `q` as the popped element.


Code:
*/

class QueueStack {
private:
    std::queue<int> q;

public:
    void push(int x);
    int pop();
};

void QueueStack::push(int x)
{
    q.push(x);
}

int QueueStack::pop()
{
    if (q.empty())
        return -1;

    for(int i=0; i<q.size()-1; i++){
        int temp = q.front();
        q.pop();
        q.push(temp);
    }

    int popped = q.front();
    q.pop();

    return popped;
}


/*
Complexity Analysis:
- The `push()` operation has a time complexity of O(1) since we only need to enqueue an element into `q`.
- The `pop()` operation has a time complexity of O(N) in the worst case, where N is the number of elements in `q`.
- The space complexity is O(N), where N is the total number of elements stored in the queue.
*/

```

#### 04. Implement queue using stacks

```cpp
/*
Question:
Implement a Queue using two stacks s1 and s2.

Approach:
- We use the class `Queue` to represent the queue.
- The queue is implemented using two stacks `input` and `output`.
- The `enqueue(int)` function inserts an element into `input` stack.
- The `dequeue()` function transfers elements from `input` stack to `output` stack if `output` is empty, and returns the top element from `output` stack as the dequeued element.
- To transfer elements from `input` to `output`, we pop each element from the top of `input` and push it into `output`.
- After transferring elements, we pop the top element from `output` as the dequeued element.

Code:
*/

class Queue {
private:
    std::stack<int> input;
    std::stack<int> output;

public:
    void enqueue(int x);
    int dequeue();
};

void Queue::enqueue(int x) {
    input.push(x);
}

int Queue::dequeue() {
    if (input.empty() && output.empty())
        return -1;

    if (output.empty()) {
        while (!input.empty()) {
            int temp = input.top();
            input.pop();
            output.push(temp);
        }
    }

    int dequeued = output.top();
    output.pop();

    return dequeued;
}

/*
Complexity Analysis:
- The `enqueue()` operation has a time complexity of O(1) since we only need to push an element into the `input` stack.
- The `dequeue()` operation has a time complexity of O(1) by amortized analysis.
- The space complexity is O(N), where N is the total number of elements stored in the two stacks.
*/

```

#### 05. Implement stack using linked list

```cpp
/*
Question:
You have a linked list and you have to implement the functionalities push and pop of stack using this given linked list. Your task is to use the class as shown in the comments in the code editor and complete the functions push() and pop() to implement a stack.

Approach:
- We use the class `MyStack` to represent the stack implemented using a linked list.
- The stack is implemented using a singly linked list where each node represents an element in the stack.
- The `push(int)` function inserts an element at the top of the stack by creating a new node and updating the `next` pointer to point to the current top.
- The `pop()` function removes the top element from the stack by updating the `top` pointer to the next node and returning the data of the removed node.

Code:
*/

class MyStack {
private:
    struct StackNode {
        int data;
        StackNode* next;

        StackNode(int x) : data(x), next(NULL) {}
    };

    StackNode* top;

public:
    MyStack() : top(NULL) {}
    void push(int x);
    int pop();
};

void MyStack::push(int x) {
    StackNode* temp = new StackNode(x);
    temp->next = top;
    top = temp;
}

int MyStack::pop() {
    if (!top)
        return -1;

    int popped = top->data;
    StackNode* temp = top;
    top = top->next;

    return popped;
}

/*
Complexity Analysis:
- The `push()` operation has a time complexity of O(1) since we only need to create a new node and update the `top` pointer.
- The `pop()` operation has a time complexity of O(1) since we only need to update the `top` pointer and delete the node.
- The space complexity is O(N), where N is the total number of elements stored in the stack (linked list).
*/

```

#### 06. Valid Parenthesis

```cpp
/*
QUESTION:
Given a string s containing just the characters '(', ')', '{', '}', '[' and ']', determine if the input string is valid.

An input string is valid if:
- Open brackets must be closed by the same type of brackets.
- Open brackets must be closed in the correct order.
- Every close bracket has a corresponding open bracket of the same type.

Example:
Input: s = "()"
Output: true

APPROACH:
- We can use a stack to keep track of the opening brackets.
- Whenever we encounter an opening bracket, we push it onto the stack.
- If we encounter a closing bracket, we check if it matches the top of the stack.
- If the closing bracket matches the top of the stack, we pop the top element from the stack.
- If at any point the closing bracket does not match the top of the stack or the stack is empty, the string is not valid.
- Finally, if the stack is empty after processing all characters, the string is valid.

CODE:
*/

bool isValid(string& s) {
    stack<char> st;
    
    for (char c : s) {
        if (c == '(' || c == '[' || c == '{') {
            st.push(c);
        } 
        else {
            if (st.empty())
                return false;
            
            char open = st.top();
            if ((open == '(' && c == ')') || (open == '[' && c == ']') || (open == '{' && c == '}')) {
                st.pop();
            } else {
                return false;
            }
        }
    }
    
    return st.empty();
}

/*
COMPLEXITY ANALYSIS:
- The code iterates through the input string once, so the time complexity is O(n), where n is the length of the input string.
- The space complexity is O(n) as we use a stack to store the opening brackets.
*/

```

#### 07. Implement min stack

```cpp
/*
QUESTION:
Design a stack that supports push, pop, top, and retrieving the minimum element in constant time.
Implement the MinStack class.
MinStack() initializes the stack object.
void push(int val) pushes the element val onto the stack.
void pop() removes the element on the top of the stack.
int top() gets the top element of the stack.
int getMin() retrieves the minimum element in the stack.
You must implement a solution with O(1) time complexity for each function.

Example:
Input:
["MinStack","push","push","push","getMin","pop","top","getMin"]
[[],[-2],[0],[-3],[],[],[],[]]
Output:
[null,null,null,null,-3,null,0,-2]
Explanation:
MinStack minStack = new MinStack();
minStack.push(-2);
minStack.push(0);
minStack.push(-3);
minStack.getMin(); // return -3
minStack.pop();
minStack.top();    // return 0
minStack.getMin(); // return -2

APPROACH:
- We can use an auxiliary stack to keep track of the difference of an element from the minimum element at each step.
- When pushing an element, we push the difference of an element from the minimum element at that time.
- When popping an element, we check stack top if it's -ve it means that this element is the minimum so we update the mini as we popping the current minimum.
- To get the top element, we add the current minimum to the top element of the main stack.
- To get the minimum element, we simply return the current minimum.

CODE:
*/

class MinStack {
private:
    stack<long long> st;
    int mini;
public:
    MinStack() {
        mini = -1;
    }
    
    void push(int val) {
        if (st.empty()) {
            st.push(0);
            mini = val;
        } else {
            st.push((long long)val - mini);// to handle overflow case
            mini = min(val, mini);
        }
    }
    
    void pop() {
        if (st.top() < 0)
            mini = mini - st.top();
        st.pop();
    }
    
    int top() {
        int ans = -1;
        if (st.top() < 0)
            ans = mini;
        else
            ans = mini + st.top();
        return ans;
    }
    
    int getMin() {
        return mini;
    }
};

/*
COMPLEXITY ANALYSIS:
- All the operations (push, pop, top, getMin) have O(1) time complexity as we are performing constant-time operations on the stack.
- The space complexity is O(n) as we use an auxiliary stack to store the minimum elements.
*/
```

### 2. Infix, Postfix, and Prefix

#### 01. Infix to postfix

```cpp
/*
QUESTION:
Given an infix expression in the form of string str, convert it to a postfix expression.

Infix expression: The expression of the form a op b. When an operator is in-between every pair of operands.
Postfix expression: The expression of the form a b op. When an operator is followed for every pair of operands.
Note: The order of precedence is: ^ greater than * equals to / greater than + equals to -.

Example:
Input: str = "a+b*(c^d-e)^(f+g*h)-i"
Output: abcd^e-fgh*+^*+i-
Explanation:
After converting the infix expression into postfix expression, the resultant expression will be abcd^e-fgh*+^*+i-

APPROACH:
- We can use a stack to convert the infix expression to postfix.
- We iterate through each character of the input string.
- If the character is an operand (letter or digit), we append it to the output string.
- If the character is an opening parenthesis '(', we push it onto the stack.
- If the character is a closing parenthesis ')', we pop elements from the stack and append them to the output string until we encounter an opening parenthesis. We also discard the opening parenthesis from the stack.
- If the character is an operator, we compare its precedence with the top element of the stack. If the top element has higher precedence, we pop it and append it to the output string. We repeat this process until we find an operator with lower precedence or an opening parenthesis. Then we push the current operator onto the stack.
- After iterating through all characters, we pop any remaining elements from the stack and append them to the output string.

CODE:
*/

string infixToPostfix(string s) {
    string ans = "";
    unordered_map<char, int> precedence;
    precedence['^'] = 3;
    precedence['*'] = 2;
    precedence['/'] = 2;
    precedence['+'] = 1;
    precedence['-'] = 1;
    
    stack<char> st;
    
    for (int i = 0; i < s.size(); i++) {
        if (('a' <= s[i] && s[i] <= 'z') || ('A' <= s[i] && s[i] <= 'Z') || ('0' <= s[i] && s[i] <= '9')) {
            ans.push_back(s[i]);
        } else if (s[i] == '(') {
            st.push(s[i]);
        } else if (s[i] == ')') {
            while (!st.empty() && st.top() != '(') {
                ans.push_back(st.top());
                st.pop();
            }
            st.pop();
        } else {
            while (!st.empty() && st.top() != '(' && precedence[st.top()] >= precedence[s[i]]) {
                ans.push_back(st.top());
                st.pop();
            }
            st.push(s[i]);
        }
    }
    
    while (!st.empty()) {
        ans.push_back(st.top());
        st.pop();
    }
    
    return ans;
}

/*
COMPLEXITY ANALYSIS:
- The time complexity of the infixToPostfix function is O(N), where N is the length of the input string.
- We iterate through each character once, and the operations performed inside the loop are all constant time.
- The space complexity is O(N) as we use a stack to store operators.
*/
```

#### 02. Infix to prefix

```cpp
/*
QUESTION:
Given an infix expression in the form of string str. Convert this infix expression to postfix expression.

Infix expression: The expression of the form a op b. When an operator is in-between every pair of operands.
Postfix expression: The expression of the form a b op. When an operator is followed for every pair of operands.
Note: The order of precedence is: ^ greater than * equals to / greater than + equals to -.

Example:
Input: str = "((A-(B/C))*((A/K)-L))"
Output: "*-A/BC-/AKL"
Explanation:
After converting the infix expression into prefix expression, the resultant expression will be *-A/BC-/AKL.

APPROACH:
- We can use a stack to convert the infix expression to postfix.
- We iterate through each character of the input string from right to left.
- If the character is an alphanumeric character, we append it to the output string.
- If the character is an closing parenthesis '(', we push it onto the stack.
- If the character is a opening parenthesis ')', we pop operators from the stack and append them to the output string until we encounter an closing parenthesis '('.
- If the character is an operator, we compare its precedence with the top of the stack and pop operators with higher or equal precedence and append them to the output string. Then we push the current operator onto the stack.
- After iterating through all characters, we pop any remaining operators from the stack and append them to the output string.

CODE:
*/

string infixToPostfix(string s) {
    string ans = "";
    unordered_map<char, int> precedence;
    precedence['^'] = 3;
    precedence['*'] = 2;
    precedence['/'] = 2;
    precedence['+'] = 1;
    precedence['-'] = 1;

    stack<char> st;

    for (int i = s.size() - 1; i >= 0; i--) {
        if (('a' <= s[i] && s[i] <= 'z') || ('A' <= s[i] && s[i] <= 'Z') || ('0' <= s[i] && s[i] <= '9')) {
            ans.push_back(s[i]);
        } else if (s[i] == ')') {
            st.push(s[i]);
        } else if (s[i] == '(') {
            while (!st.empty() && st.top() != ')') {
                ans.push_back(st.top());
                st.pop();
            }
            st.pop(); // Pop the closing parenthesis ')'
        } else {
            while (!st.empty() && st.top() != ')' && precedence[st.top()] >= precedence[s[i]]) {
                ans.push_back(st.top());
                st.pop();
            }
            st.push(s[i]);
        }
    }

    while (!st.empty()) {
        ans.push_back(st.top());
        st.pop();
    }

    reverse(ans.begin(), ans.end());
    return ans;
}

/*
COMPLEXITY ANALYSIS:
- The time complexity of the infixToPostfix function is O(N), where N is the length of the input string.
- We iterate through each character once, and the operations performed inside the loop are all constant time.
- The space complexity is O(N) as we use a stack to store operators.
*/
```

#### 03. Prefix to infix

```cpp
/*
QUESTION:
You are given a string S of size N that represents the prefix form of a valid mathematical expression. Convert it to its infix form.

Example:
Input: 
*-A/BC-/AKL
Output: 
((A-(B/C))*((A/K)-L))
Explanation: 
The above output is its valid infix form.

APPROACH:
- We can use a stack to convert the prefix expression to infix.
- We iterate through each character of the input string in reverse order.
- If the character is an operand (letter or digit), we push it onto the stack.
- If the character is an operator, we pop two operands from the stack, concatenate them with the operator and enclosing parentheses, and push the result back onto the stack.
- After iterating through all characters, the top of the stack will contain the final infix expression.

CODE:
*/

string preToInfix(string pre_exp) {
    stack<string> st;
    
    for (int i = pre_exp.size() - 1; i >= 0; i--) {
        char ch = pre_exp[i];
        
        if (('A' <= ch && ch <= 'Z') || ('a' <= ch && ch <= 'z') || ('0' <= ch && ch <= '9')) {
            string temp = "";
            temp += ch;
            st.push(temp);
        } else {
            string a = st.top();
            st.pop();
            string b = st.top();
            st.pop();
            
            string temp = "(" + a + ch + b + ")";
            st.push(temp);
        }
    }
    
    return st.top();
}

/*
COMPLEXITY ANALYSIS:
- The time complexity of the preToInfix function is O(N), where N is the length of the input string.
- We iterate through each character once, and the operations performed inside the loop are all constant time.
- The space complexity is O(N) as we use a stack to store operands.
*/
```

#### 04. Prefix to postfix

```cpp
/*
QUESTION:
You are given a string that represents the prefix form of a valid mathematical expression. Convert it to its postfix form.

Example:
Input: 
*-A/BC-/AKL
Output: 
ABC/-AK/L-*
Explanation: 
The above output is its valid postfix form.

APPROACH:
- We can use a stack to convert the prefix expression to postfix.
- We iterate through each character of the input string in reverse order.
- If the character is an alphanumeric character, we push it onto the stack.
- If the character is an operator, we pop two operands from the stack, concatenate them with the operator, and push the result back onto the stack.
- After iterating through all characters, the top of the stack will contain the final postfix expression.

CODE:
*/

bool isAlphaNumeric(char ch) {
    return ('A' <= ch && ch <= 'Z') || ('a' <= ch && ch <= 'z') || ('0' <= ch && ch <= '9');
}

string preToPost(string pre_exp) {
    stack<string> st;
    
    for (int i = pre_exp.size() - 1; i >= 0; i--) {
        char ch = pre_exp[i];
        
        if (isAlphaNumeric(ch)) {
            string temp = "";
            temp += ch;
            st.push(temp);
        } else {
            string a = st.top();
            st.pop();
            string b = st.top();
            st.pop();
            
            string temp = a + b + ch;
            st.push(temp);
        }
    }
    
    return st.top();
}

/*
COMPLEXITY ANALYSIS:
- The time complexity of the preToPost function is O(N), where N is the length of the input string.
- We iterate through each character once, and the operations performed inside the loop are all constant time.
- The space complexity is O(N) as we use a stack to store operands.
*/
```

#### 05. Postfix to infix

```cpp
/*
QUESTION:
You are given a string that represents the postfix form of a valid mathematical expression. Convert it to its infix form.

Example:
Input:
ab*c+ 
Output: 
((a*b)+c)
Explanation: 
The above output is its valid infix form.

APPROACH:
- We can use a stack to convert the postfix expression to infix.
- We iterate through each character of the input string.
- If the character is an alphanumeric character, we push it onto the stack.
- If the character is an operator, we pop two operands from the stack, concatenate them with the operator in the proper order (operand1 + operator + operand2), and push the result back onto the stack.
- After iterating through all characters, the top of the stack will contain the final infix expression.

CODE:
*/

bool isAlphaNumeric(char ch) {
    return ('A' <= ch && ch <= 'Z') || ('a' <= ch && ch <= 'z') || ('0' <= ch && ch <= '9');
}

string postToInfix(string exp) {
    stack<string> st;
    
    for (int i = 0; i < exp.size(); i++) {
        char ch = exp[i];
        
        if (isAlphaNumeric(ch)) {
            string temp = "";
            temp += ch;
            st.push(temp);
        } else {
            string a = st.top();
            st.pop();
            string b = st.top();
            st.pop();
            
            st.push("(" + b + ch + a + ")");
        }
    }
    
    return st.top();
}

/*
COMPLEXITY ANALYSIS:
- The time complexity of the postToInfix function is O(N), where N is the length of the input string.
- We iterate through each character once, and the operations performed inside the loop are all constant time.
- The space complexity is O(N) as we use a stack to store operands.
*/
```

#### 06. Postfix to prefix

```cpp
/*
QUESTION:
You are given a string that represents the postfix form of a valid mathematical expression. Convert it to its prefix form.

Example:
Input: 
ABC/-AK/L-*
Output: 
*-A/BC-/AKL
Explanation: 
The above output is its valid prefix form.

APPROACH:
- We can use a stack to convert the postfix expression to prefix.
- We iterate through each character of the input string.
- If the character is an alphanumeric character, we push it onto the stack.
- If the character is an operator, we pop two operands from the stack, concatenate them with the operator in the proper order (operator + operand2 + operand1), and push the result back onto the stack.
- After iterating through all characters, the top of the stack will contain the final prefix expression.

CODE:
*/

bool isAlphaNumeric(char ch) {
    return ('A' <= ch && ch <= 'Z') || ('a' <= ch && ch <= 'z') || ('0' <= ch && ch <= '9');
}

string postToPre(string post_exp) {
    stack<string> st;
    
    for (int i = 0; i < post_exp.size(); i++) {
        char ch = post_exp[i];
        
        if (isAlphaNumeric(ch)) {
            string temp = "";
            temp += ch;
            st.push(temp);
        } else {
            string a = st.top();
            st.pop();
            string b = st.top();
            st.pop();
            
            string temp = ch + b + a;
            st.push(temp);
        }
    }
    
    return st.top();
}

/*
COMPLEXITY ANALYSIS:
- The time complexity of the postToPre function is O(N), where N is the length of the input string.
- We iterate through each character once, and the operations performed inside the loop are all constant time.
- The space complexity is O(N) as we use a stack to store operands.
*/
```

### 3. Monotonic Stack and Queue

#### 01. Next Greater Element

```cpp
/*
Question:
The next greater element of some element x in an array is the first greater element that is to the right of x in the same array.
You are given two distinct 0-indexed integer arrays nums1 and nums2, where nums1 is a subset of nums2.
For each 0 <= i < nums1.length, find the index j such that nums1[i] == nums2[j] and determine the next greater element of nums2[j] in nums2. If there is no next greater element, then the answer for this query is -1.
Return an array ans of length nums1.length such that ans[i] is the next greater element as described above.

Example:
Input: nums1 = [4,1,2], nums2 = [1,3,4,2]
Output: [-1,3,-1]
Explanation: The next greater element for each value of nums1 is as follows:
- 4 is underlined in nums2 = [1,3,4,2]. There is no next greater element, so the answer is -1.
- 1 is underlined in nums2 = [1,3,4,2]. The next greater element is 3.
- 2 is underlined in nums2 = [1,3,4,2]. There is no next greater element, so the answer is -1.

Approach:
- We can solve this problem using a stack and a hashmap.
- First, we iterate through the `nums2` array from right to left.
- For each element, we pop elements from the stack that are smaller than or equal to the current element and store the next greater element for each popped element in the hashmap.
- Finally, we iterate through the `nums1` array and retrieve the next greater element from the hashmap if it exists, otherwise assign -1.

Code:
*/

void nextGstack(vector<int>& nums, unordered_map<int, int>& mp) {
    stack<int> st;
    for (int i = nums.size() - 1; i >= 0; i--) {
        while (!st.empty() && st.top() <= nums[i]) {
            st.pop();
        }
        if (!st.empty())
            mp[nums[i]] = st.top();

        st.push(nums[i]);
    }
}

vector<int> nextGreaterElement(vector<int>& nums1, vector<int>& nums2) {
    unordered_map<int, int> mp;
    nextGstack(nums2, mp);

    vector<int> ans(nums1.size(), -1);

    for (int i = 0; i < nums1.size(); i++) {
        if (mp.find(nums1[i]) != mp.end())
            ans[i] = mp[nums1[i]];
    }
    return ans;
}

/*
Complexity Analysis:
- The time complexity of the `nextGreaterElement` function is O(N + M), where N is the size of `nums1` and M is the size of `nums2`.
- The `nextGstack` function has a time complexity of O(M), where M is the size of `nums2`.
- The space complexity is O(N), where N is the size of `nums1`, to store the result in the `ans` vector and the `mp` hashmap.
*/```

#### 02. Next Greater Element 2

```cpp
/*QUESTION:
Given a circular integer array `nums` (i.e., the next element of `nums[nums.length - 1]` is `nums[0]`), return the next greater number for every element in `nums`.

The next greater number of a number `x` is the first greater number to its traversing-order next in the array, which means you could search circularly to find its next greater number. If it doesn't exist, return -1 for this number.

Example:

Input: `nums = [1,2,1]`
Output: `[2,-1,2]`
Explanation: The first 1's next greater number is 2. The number 2 doesn't have a next greater number. The second 1's next greater number needs to be searched circularly, which is also 2.

APPROACH:
To find the next greater number for each element in a circular array, we can utilize a stack. 
We iterate through the array in reverse order to handle the circular nature of the array. 
For each element, we compare it with the elements in the stack. 
If an element in the stack is smaller than or equal to the current element, we pop it from the stack since it cannot be the next greater number.
The top of the stack at each iteration will hold the next greater element for the corresponding element in the array.

CODE:*/

// NOTE:- we could also implement this via two for loops from n-1 to 0, instead of a single loop of 2*n to 0; cause the complexity remains the same

vector<int> nextGreaterElements(vector<int>& nums) {
    vector<int> ans(nums.size(), -1);
    stack<int> st;

    for (int i = 2 * nums.size() - 1; i >= 0; i--) {
        while (!st.empty() && nums[st.top()] <= nums[i % nums.size()])
            st.pop();
        
        if (!st.empty())
            ans[i % nums.size()] = nums[st.top()];
        
        st.push(i % nums.size());
    }

    return ans;
}

/*
COMPLEXITY ANALYSIS:
- The time complexity of this approach is O(N), where N is the size of the input array `nums`. We iterate through the array twice: once to find the next greater element in the first pass and once to handle the circular nature of the array in the second pass.
- The space complexity is O(N) as we use a stack to store the indices of elements.
*/

```

#### 03. Previous Smaller Element

```cpp
/*QUESTION:
Given an array `a` of integers of length `n`, find the nearest smaller number for every element such that the smaller element is on the left side. If no smaller element is present on the left, print -1.

Example:

Input: n = 3
a = {1, 6, 2}
Output: -1 1 1
Explanation: There is no number at the left of 1. The smaller number than 6 and 2 is 1.

APPROACH:
To find the nearest smaller number on the left for each element, we can utilize a stack. 
We iterate through the array from left to right. For each element, we compare it with the elements in the stack. 
If an element in the stack is greater than or equal to the current element, we pop it from the stack since it cannot be the nearest smaller number on the left. 
The top of the stack at each iteration will hold the nearest smaller number on the left for the corresponding element in the array.

CODE:*/

vector<int> leftSmaller(int n, int arr[]) {
    stack<int> st;
    vector<int> ans(n, -1);

    for (int i = 0; i < n; i++) {
        while (!st.empty() && st.top() >= arr[i])
            st.pop();

        if (!st.empty())
            ans[i] = st.top();

        st.push(arr[i]);
    }

    return ans;
}

/*
COMPLEXITY ANALYSIS:
- The time complexity of this approach is O(N), where N is the length of the input array `a`. We iterate through the array once.
- The space complexity is O(N) as we use a stack to store the elements.
*/

```

#### 04. Trapping Rainwater

```cpp
/*QUESTION:
Given n non-negative integers representing an elevation map where the width of each bar is 1, compute how much water it can trap after raining.

APPROACH:
To calculate the trapped water, we can use the two-pointer approach. We initialize two pointers, one at the beginning of the array (`left`) and another at the end of the array (`right`). We also maintain two variables, `leftMax` and `rightMax`, to keep track of the maximum bar height encountered from the left and right side, respectively.

1. Initialize `left` to 0 and `right` to the last index of the array.
2. Initialize `leftMax` and `rightMax` to the minimum integer value (`INT_MIN`).
3. Initialize `ans` (trapped water) to 0.
4. Iterate while `left` is less than or equal to `right`:
    a. If `height[left]` is less than `height[right]`:
        - Update `leftMax` if `height[left]` is greater than the current `leftMax`.
        - Calculate the amount of water trapped at the current `left` index by subtracting `height[left]` from `leftMax` and add it to `ans`.
        - Increment `left` by 1.
    b. Else:
        - Update `rightMax` if `height[right]` is greater than the current `rightMax`.
        - Calculate the amount of water trapped at the current `right` index by subtracting `height[right]` from `rightMax` and add it to `ans`.
        - Decrement `right` by 1.
5. Return the final value of `ans`.

CODE:*/
int trap(vector<int>& height) {
    int leftMax = INT_MIN;
    int rightMax = INT_MIN;
    int left = 0, right = height.size()-1;
    int ans = 0;

    while(left <= right) {
        if(height[left] < height[right]) {
            if(height[left] > leftMax)
                leftMax = height[left];
            else
                ans += leftMax - height[left];
            left++;
        } else {
            if(height[right] > rightMax)
                rightMax = height[right];
            else
                ans += rightMax - height[right];
            right--;
        }
    }

    return ans;
}
/*
COMPLEXITY ANALYSIS:
- The time complexity of this approach is O(N), where N is the number of elements in the `height` array. We iterate through the array once.
- The space complexity is O(1) as we only use a constant amount of extra space to store variables.
*/


```

#### 05. Sum of subarray minimum

```cpp
/*QUESTION:
Given an array of integers arr, find the sum of min(b), where b ranges over every (contiguous) subarray of arr. Since the answer may be large, return the answer modulo 109 + 7.

APPROACH:
To find the sum of the minimums of all subarrays, we can use the concept of previous smaller and next smaller elements for each element in the array.
1. Define two helper functions:
   - `prevSmaller(arr)`: Returns an array that contains the index of the previous smaller element for each element in `arr`. If no smaller element exists, the index is set to -1.
   - `nextSmaller(arr)`: Returns an array that contains the index of the next smaller element for each element in `arr`. If no smaller element exists, the index is set to the length of the array.
2. Initialize a variable `ans` to 0 to store the final sum.
3. Iterate over each element `arr[i]` in the array:
   a. Calculate the number of subarrays in which `arr[i]` is the minimum element.
      - The number of subarrays with `arr[i]` as the minimum element on the left side is `i - prevS[i]`.
      - The number of subarrays with `arr[i]` as the minimum element on the right side is `nextS[i] - i`.
   b. Add `(leftElements * rightElements * arr[i]) % mod` to `ans`, where `mod` is `1e9 + 7`.
4. Return the final value of `ans` as the sum of minimums of all subarrays modulo `1e9 + 7`.

CODE:*/
vector<int> prevSmaller(vector<int>& arr){
    stack<int> st;
    vector<int> ans(arr.size(), -1);
    for(int i = 0; i < arr.size(); i++){
        while(!st.empty() && arr[st.top()] > arr[i])
            st.pop();
        if(!st.empty())
            ans[i] = st.top();
        st.push(i);
    }
    return ans;
}

vector<int> nextSmaller(vector<int>& arr){
    stack<int> st;
    vector<int> ans(arr.size(), arr.size());
    for(int i = arr.size()-1; i >= 0; i--){
        while(!st.empty() && arr[st.top()] >= arr[i])
            st.pop();
        if(!st.empty())
            ans[i] = st.top();
        st.push(i);
    }
    return ans;
}

int sumSubarrayMins(vector<int>& arr) {
    vector<int> prevS = prevSmaller(arr);
    vector<int> nextS = nextSmaller(arr);
    long long ans = 0;
    int mod = 1e9 + 7;

    for(int i = 0; i < arr.size(); i++){
        long long leftElements = i - prevS[i];
        long long rightElements = nextS[i] - i;
        // this formula is arrived by mathematical calculation
        ans += ((leftElements % mod) * (rightElements % mod) * (arr[i] % mod)) % mod;
    }

    return (int)ans;
}

/*
COMPLEXITY ANALYSIS:
- The time complexity of this approach is O(N), where N is the number of elements in the array `arr`. We iterate through the array twice to calculate the previous smaller and next smaller elements.
- The space complexity is O(N) as we use additional space to store the previous smaller and next smaller elements.
*/
```

#### 06. Sum of range of all subarray

```cpp
/*QUESTION:
You are given an integer array nums. The range of a subarray of nums is the difference between the largest and smallest element in the subarray. Return the sum of all subarray ranges of nums.

APPROACH:
To find the sum of all subarray ranges, we can use the concept of previous smaller, next smaller, previous greater, and next greater elements for each element in the array.
1. Define four helper functions:
   - `prevSmaller(arr)`: Returns an array that contains the index of the previous smaller element for each element in `arr`. If no smaller element exists, the index is set to -1.
   - `nextSmaller(arr)`: Returns an array that contains the index of the next smaller element for each element in `arr`. If no smaller element exists, the index is set to the length of the array.
   - `prevGreater(arr)`: Returns an array that contains the index of the previous greater element for each element in `arr`. If no greater element exists, the index is set to -1.
   - `nextGreater(arr)`: Returns an array that contains the index of the next greater element for each element in `arr`. If no greater element exists, the index is set to the length of the array.
2. Initialize a variable `ans` to 0 to store the final sum.
3. Iterate over each element `arr[i]` in the array:
   a. Calculate the number of subarrays where `arr[i]` is the minimum element:
      - The number of subarrays with `arr[i]` as the minimum element on the left side is `i - prevS[i]`.
      - The number of subarrays with `arr[i]` as the minimum element on the right side is `nextS[i] - i`.
   b. Calculate the number of subarrays where `arr[i]` is the maximum element:
      - The number of subarrays with `arr[i]` as the maximum element on the left side is `i - prevG[i]`.
      - The number of subarrays with `arr[i]` as the maximum element on the right side is `nextG[i] - i`.
   c. Update `ans` by adding `(maxleftElements * maxrightElements * arr[i]) - (minleftElements * minrightElements * arr[i])`.
4. Return the final value of `ans` as the sum of all subarray ranges.

CODE:*/

// NOTE:- The code could be more concise if done in double traversal but I find this more intuitive
vector<int> prevSmaller(vector<int>& arr){
    stack<int> st;
    vector<int> ans(arr.size(), -1);
    for(int i = 0; i < arr.size(); i++){
        while(!st.empty() && arr[st.top()] > arr[i])
            st.pop();
        if(!st.empty())
            ans[i] = st.top();
        st.push(i);
    }
    return ans;
}

vector<int> nextSmaller(vector<int>& arr){
    stack<int> st;
    vector<int> ans(arr.size(), arr.size());
    for(int i = arr.size()-1; i >= 0; i--){
        while(!st.empty() && arr[st.top()] >= arr[i])
            st.pop();
        if(!st.empty())
            ans[i] = st.top();
        st.push(i);
    }
    return ans;
}

vector<int> prevGreater(vector<int>& arr){
    stack<int> st;
    vector<int> ans(arr.size(), -1);
    for(int i = 0; i < arr.size(); i++){
        while(!st.empty() && arr[st.top()] < arr[i])
            st.pop();
        if(!st.empty())
            ans[i] = st.top();
        st.push(i);
    }
    return ans;
}

vector<int> nextGreater(vector<int>& arr){
    stack<int> st;
    vector<int> ans(arr.size(), arr.size());
    for(int i = arr.size()-1; i >= 0; i--){
        while(!st.empty() && arr[st.top()] <= arr[i])
            st.pop();
        if(!st.empty())
            ans[i] = st.top();
        st.push(i);
    }
    return ans;
}

long long subArrayRanges(vector<int>& arr) {
    vector<int> prevS = prevSmaller(arr);
    vector<int> nextS = nextSmaller(arr);
    vector<int> prevG = prevGreater(arr);
    vector<int> nextG = nextGreater(arr);
    long long ans = 0;

    for(int i = 0; i < arr.size(); i++){
        long long minleftElements = i - prevS[i];
        long long minrightElements = nextS[i] - i;
        long long maxleftElements = i - prevG[i];
        long long maxrightElements = nextG[i] - i;
        ans += (maxleftElements * maxrightElements * arr[i]) - (minleftElements * minrightElements * arr[i]);
    }
    return ans;
}

/*
COMPLEXITY ANALYSIS:
- The time complexity of this approach is O(N), where N is the number of elements in the array `arr`. We iterate through the array multiple times to calculate the previous smaller, next smaller, previous greater, and next greater elements.
- The space complexity is O(N) as we use additional space to store the previous smaller, next smaller, previous greater, and next greater elements.
*/

```

#### 07. Remove K elements

```cpp
/*
QUESTION:
Given string num representing a non-negative integer num, and an integer k,
return the smallest possible integer after removing k digits from num.

Example:
Input: num = "1432219", k = 3
Output: "1219"
Explanation: Remove the three digits 4, 3, and 2 to form the new number 1219 which is the smallest.
*/

/*
APPROACH:
The idea is to use a stack to build the smallest number by removing larger digits.
We iterate through each digit in num and compare it with the digits in the stack.
If the current digit is smaller than the top of the stack, we pop elements from the stack
until either the stack is empty or the top of the stack is smaller than or equal to the current digit.
After processing all the digits, we remove any remaining digits from the stack to satisfy the required k digits to remove.
Finally, we construct the result by popping elements from the stack and reverse it to get the correct order.
*/

string removeKdigits(string num, int k) {
    stack<char> st;
    
    for (char c : num) {
        while (!st.empty() && k > 0 && st.top() > c) {
            st.pop();
            k--;
        }
        st.push(c);
    }
    
    // Remove remaining digits from the back if k is still greater than 0
    while (!st.empty() && k > 0) {
        st.pop();
        k--;
    }
    
    // Construct the result by popping elements from the stack
    string ans;
    while (!st.empty()) {
        ans.push_back(st.top());
        st.pop();
    }
    
    // Remove leading zeros
    reverse(ans.begin(), ans.end());
    while (!ans.empty() && ans.back() == '0') {
        ans.pop_back();
    }
    
    return ans.empty() ? "0" : ans;
}

/*
Complexity Analysis:
- The code iterates through each digit in the input string, so the time complexity is O(n),
  where n is the length of the input string.
- The space complexity is O(n) as well since the stack can potentially store all the digits in the input string.
*/
```

#### 08. Largest Rectangle in Histogram

```cpp
/*
QUESTION:
Given an array of integers heights representing the histogram's bar height where the width of each bar is 1,
return the area of the largest rectangle in the histogram.

Example:
Input: heights = [2,1,5,6,2,3]
Output: 10
Explanation: The above is a histogram where the width of each bar is 1.
The largest rectangle is shown in the red area, which has an area = 10 units.
*/

/*
APPROACH:
To find the largest rectangle area, we can use the concept of a stack.
The idea is to maintain a stack of indices of the heights in non-decreasing order.
For each height, we compare it with the top of the stack.
If the current height is greater than the top of the stack, we push its index onto the stack.
Otherwise, we keep popping elements from the stack and calculate the area using the popped index as the right boundary.
The left boundary can be obtained from the new top of the stack.
By doing this, we ensure that the heights in the stack are always in non-decreasing order.
Finally, we calculate the area for each popped element and update the maximum area found so far.

CODE:
*/


vector<int> prevSmaller(vector<int>& arr) {
    stack<int> st;
    vector<int> ans(arr.size(), -1);
    for (int i = 0; i < arr.size(); i++) {
        while (!st.empty() && arr[st.top()] > arr[i])
            st.pop();
        if (!st.empty())
            ans[i] = st.top();
        st.push(i);
    }
    return ans;
}

vector<int> nextSmaller(vector<int>& arr) {
    stack<int> st;
    vector<int> ans(arr.size(), arr.size());
    for (int i = arr.size() - 1; i >= 0; i--) {
        while (!st.empty() && arr[st.top()] >= arr[i])
            st.pop();
        if (!st.empty())
            ans[i] = st.top();
        st.push(i);
    }
    return ans;
}

int largestRectangleArea(vector<int>& heights) {
    vector<int> prev = prevSmaller(heights);
    vector<int> next = nextSmaller(heights);

    int ans = INT_MIN;
    for (int i = 0; i < heights.size(); i++) {
        ans = max(ans, (next[i] - prev[i] - 1) * heights[i]);
    }
    return ans;
}

/*
COMPLEXITY ANALYSIS:
- The time complexity of the solution is O(n), where n is the number of elements in the heights array.
  This is because we iterate through the array once to calculate the previous and next smaller elements.
- The space complexity is O(n) as well since we use two additional arrays to store the previous and next smaller elements.
*/

```

#### 09. Maximal Rectangle in binary matrix

```cpp
/*
QUESTION:
Given a binary matrix filled with 0's and 1's, find the largest rectangle containing only 1's and return its area.

APPROACH:
To solve this problem, we can use a variation of the Largest Rectangle in Histogram problem.
1. First, we will calculate the heights of the histogram for each row in the matrix.
   - If the current element is '1', we increment the height of the histogram at that column by 1.
   - If the current element is '0', we reset the height of the histogram at that column to 0.
2. For each row, we calculate the largest rectangle area using the heights calculated in step 1.
   - We use the largestRectangleArea function, which calculates the largest rectangle area in a histogram.
   - The histogram heights are the heights of the current row up to that column.
3. Finally, we return the maximum area obtained from step 2.

Example:
Input: matrix = [["1","0","1","0","0"],["1","0","1","1","1"],["1","1","1","1","1"],["1","0","0","1","0"]]
Output: 6
Explanation: The maximal rectangle is shown in the above picture.

CODE:
*/

// Helper function to calculate the previous smaller element index for each element in an array
vector<int> prevSmaller(vector<int>& arr) {
    stack<int> st;
    vector<int> ans(arr.size(), -1);
    for (int i = 0; i < arr.size(); i++) {
        while (!st.empty() && arr[st.top()] > arr[i])
            st.pop();
        if (!st.empty())
            ans[i] = st.top();
        st.push(i);
    }
    return ans;
}

// Helper function to calculate the next smaller element index for each element in an array
vector<int> nextSmaller(vector<int>& arr) {
    stack<int> st;
    vector<int> ans(arr.size(), arr.size());
    for (int i = arr.size() - 1; i >= 0; i--) {
        while (!st.empty() && arr[st.top()] >= arr[i])
            st.pop();
        if (!st.empty())
            ans[i] = st.top();
        st.push(i);
    }
    return ans;
}

// Function to calculate the largest rectangle area in a histogram represented by heights
int largestRectangleArea(vector<int>& heights) {
    vector<int> prev = prevSmaller(heights);
    vector<int> next = nextSmaller(heights);

    int ans = INT_MIN;
    for (int i = 0; i < heights.size(); i++) {
        ans = max(ans, (next[i] - prev[i] - 1) * heights[i]);
    }
    return ans;
}

// Function to find the largest rectangle area in a binary matrix
int maximalRectangle(vector<vector<char>>& matrix) {
    if (matrix.empty() || matrix[0].empty())
        return 0;

    int rows = matrix.size();
    int cols = matrix[0].size();
    vector<int> prev(cols, 0);
    int maxArea = 0;

    for (int i = 0; i < rows; i++) {
        vector<int> curr(cols, 0);
        for (int j = 0; j < cols; j++) {
            if (matrix[i][j] == '1')
                curr[j] = prev[j] + 1;
        }

        int rowArea = largestRectangleArea(curr);
        maxArea = max(maxArea, rowArea);

        prev = curr;
    }

    return maxArea;
}

/*
COMPLEXITY ANALYSIS:
- Let n be the total number of elements in the matrix, and m be the number of columns.
- The time complexity of the solution is O(n*m) because we iterate through each element of the matrix once.
- The space complexity is O(m) since we use additional arrays to store the heights and indices during the calculation.
  However, the space complexity can be considered O(1) if we modify the input matrix directly.
*/

```

#### 10. Asteroids Collision

```cpp
/*
QUESTION:
We are given an array of integers representing asteroids in a row. Each asteroid moves at the same speed.
If two asteroids meet, the smaller one will explode. If both are the same size, both will explode.
Find out the state of the asteroids after all collisions.

APPROACH:
To solve this problem, we can use a stack to simulate the asteroid collisions.
1. We iterate through each asteroid in the given array.
2. For each asteroid, we check if it will collide with the asteroids in the stack.
   - If the current asteroid is moving to the right (positive direction), we simply push it onto the stack.
   - If the current asteroid is moving to the left (negative direction), we compare its size with the asteroids in the stack.
     - If the stack is empty or the top asteroid in the stack is also moving to the left, we push the current asteroid onto the stack.
     - If the top asteroid in the stack is moving to the right and its size is smaller than the current asteroid, we pop the top asteroid from the stack and continue the comparison.
     - If the top asteroid in the stack is moving to the right and its size is equal to or greater than the current asteroid, we do not push the current asteroid onto the stack and continue to the next asteroid.
3. After processing all the asteroids, the remaining asteroids in the stack represent the final state after collisions.

Example:
Input: asteroids = [5,10,-5]
Output: [5,10]
Explanation: The 10 and -5 collide resulting in 10. The 5 and 10 never collide.

CODE:
*/

vector<int> asteroidCollision(vector<int>& asteroids) {
    stack<int> st;
    for (int i = 0; i < asteroids.size(); i++) {
        int siz = abs(asteroids[i]);
        while (!st.empty() && (st.top() > 0 && asteroids[i] < 0) && (st.top() < siz)) {
            st.pop();
        }
        // Check if same size asteroids collide
        if (!st.empty() && (st.top() > 0 && asteroids[i] < 0) && st.top() == siz) {
            st.pop();
        }
        else if (st.empty() || !(st.top() > 0 && asteroids[i] < 0)) {
            st.push(asteroids[i]);
        }
    }
    vector<int> ans;
    while (!st.empty()) {
        ans.push_back(st.top());
        st.pop();
    }
    reverse(ans.begin(), ans.end());
    return ans;
}

/*
COMPLEXITY ANALYSIS:
- Let n be the number of asteroids in the given array.
- The time complexity of the solution is O(n) because we iterate through each asteroid once.
- The space complexity is O(n) because in the worst case, all asteroids can be stored in the stack.
*/
```

### 4. Implementation

#### 01. Sliding window maximum

```cpp
/*
QUESTION:
Given an array of integers nums and a sliding window of size k, we need to find the maximum element in each sliding window as it moves from left to right.

APPROACH:
To solve this problem, we can use a deque (double-ended queue) to store the indices of elements in the current sliding window.
1. We iterate through the first k elements and keep track of the maximum element by maintaining the following property:
   - The deque stores the indices of elements in non-increasing order of their corresponding values in the nums array.
   - If the current element is greater than or equal to the element at the back of the deque, we remove elements from the back until this condition is satisfied.
   - This ensures that the front element of the deque is always the maximum element in the sliding window.
2. After processing the first k elements, we start from the (k+1)th element and continue the following steps:
   - If the index at the front of the deque is less than or equal to i-k, it means the maximum element in the previous sliding window is no longer valid. So, we remove it from the deque.
   - Similar to step 1, we remove elements from the back of the deque until the current element is greater than or equal to the element at the back.
   - Add the index of the current element to the deque.
   - Add the maximum element (front of the deque) to the result for the current sliding window.
3. Repeat step 2 until we process all elements in the nums array.

Example:
Input: nums = [1,3,-1,-3,5,3,6,7], k = 3
Output: [3,3,5,5,6,7]

CODE:
*/

vector<int> maxSlidingWindow(vector<int>& nums, int k) {
    deque<int> dq;
    vector<int> ans;
    
    for (int i = 0; i < k; i++) {
        while (!dq.empty() && nums[dq.back()] <= nums[i])
            dq.pop_back();
        dq.push_back(i);
    }
    
    ans.push_back(nums[dq.front()]);
    
    for (int i = k; i < nums.size(); i++) {
        if (dq.front() <= i - k)
            dq.pop_front();
        
        while (!dq.empty() && nums[dq.back()] <= nums[i])
            dq.pop_back();
        
        dq.push_back(i);
        ans.push_back(nums[dq.front()]);
    }
    
    return ans;
}

/*
COMPLEXITY ANALYSIS:
- Let n be the number of elements in the nums array.
- The time complexity of the solution is O(n) because we iterate through each element once.
- The space complexity is O(k) because the deque stores at most k elements at any given time.
*/
```

#### 02. Stock span problem

```cpp
/*
QUESTION:
Design an algorithm to calculate the span of a stock's price for the current day based on the price history.

APPROACH:
To solve this problem, we can use a stack to store the prices along with their corresponding spans.
1. Initialize an empty stack and a variable to keep track of the current day (let's call it 'cnt').
2. For each price, do the following:
   - While the stack is not empty and the price at the top of the stack is less than or equal to the current price, pop elements from the stack.
   - Calculate the span for the current price using the following formula:
     - If the stack is empty, the span is cnt + 1.
     - Otherwise, the span is cnt - stack.top().second, where stack.top().second represents the day corresponding to the price at the top of the stack.
   - Push the current price along with its span (pair<int, int>) onto the stack.
   - Increment the 'cnt' variable.
3. Return the calculated spans.

Example:
Input: [100, 80, 60, 70, 60, 75, 85]
Output: [1, 1, 1, 2, 1, 4, 6]

CODE:
*/

class StockSpanner {
public:
    stack<pair<int, int>> st;
    int cnt;

    StockSpanner() {
        cnt = 0;
    }
    
    int next(int price) {
        while (!st.empty() && st.top().first <= price)
            st.pop();
        
        int ans = 1;
        
        if (!st.empty())
            ans = cnt - st.top().second;
        else
            ans = cnt + 1;
        
        st.push({price, cnt});
        cnt++;
        
        return ans;
    }
};

/*
COMPLEXITY ANALYSIS:
- The time complexity for each 'next' operation is O(1) on average because each price is pushed and popped from the stack at most once.
- The space complexity is O(n), where n is the number of prices, because the stack can store at most n elements.
*/

```

#### 03. Celebrity Problem

```cpp
/*
QUESTION:
Given a square NxN matrix representing people at a party, determine if there is a celebrity in the party. A celebrity is defined as a person who is known to all but does not know anyone at the party.

APPROACH:
To solve this problem, we can use a stack to keep track of potential celebrity candidates.
1. Initially, push all the people (indices) onto the stack.
2. While the stack size is greater than 1, do the following:
   - Pop two people 'a' and 'b' from the stack.
   - Check if 'a' knows 'b' and 'b' does not know 'a'. If true, push 'b' back onto the stack.
   - Check if 'b' knows 'a' and 'a' does not know 'b'. If true, push 'a' back onto the stack.
3. After the above loop, if the stack is empty, there is no celebrity, so return -1.
4. Otherwise, get the potential celebrity from the top of the stack.
5. Check if the potential celebrity is known by everyone else and does not know anyone else.
   - If true, return the potential celebrity index.
   - If false, return -1.

Example:
Input: N = 3, M[][] = {{0, 1, 0}, {0, 0, 0}, {0, 1, 0}}
Output: 1
Explanation: Both person 0 and person 2 know person 1. Therefore, person 1 is the celebrity.

CODE:
*/

bool knows(int a, int b, vector<vector<int>>& M) {
    return M[a][b];
}

int celebrity(vector<vector<int>>& M, int n) {
    stack<int> st;
    for (int i = 0; i < n; i++) {
        st.push(i);
    }

    while (st.size() > 1) {
        int a = st.top();
        st.pop();
        int b = st.top();
        st.pop();

        if (knows(a, b, M) && !knows(b, a, M))
            st.push(b);
        else if (knows(b, a, M) && !knows(a, b, M))
            st.push(a);
    }

    if (st.empty())
        return -1;

    int potentialCeleb = st.top();

    // Check if the potential celebrity is known by everyone else and does not know anyone else
    for (int i = 0; i < n; i++) {
        if (i != potentialCeleb && (M[i][potentialCeleb] == 0 || M[potentialCeleb][i] == 1))
            return -1;
    }

    return potentialCeleb;
}

/*
COMPLEXITY ANALYSIS:
- The time complexity is O(N) because each person is pushed onto and popped from the stack at most once.
- The space complexity is O(N) because the stack can store at most N elements.
*/
```

#### 04. LRU Cache

```cpp
/*
QUESTION:
Design a data structure that follows the constraints of a Least Recently Used (LRU) cache.


Example:
LRUCache lRUCache = new LRUCache(2);
lRUCache.put(1, 1); // cache is {1=1}
lRUCache.put(2, 2); // cache is {1=1, 2=2}
lRUCache.get(1);    // return 1
lRUCache.put(3, 3); // LRU key was 2, evicts key 2, cache is {1=1, 3=3}
lRUCache.get(2);    // returns -1 (not found)
lRUCache.put(4, 4); // LRU key was 1, evicts key 1, cache is {4=4, 3=3}
lRUCache.get(1);    // return -1 (not found)
lRUCache.get(3);    // return 3
lRUCache.get(4);    // return 4


APPROACH:
To implement the LRU cache, we can use a combination of a hash map and a doubly linked list.
- The hash map will store the key-value pairs, where the key is the cache key and the value is a pointer to the corresponding node in the linked list.
- The doubly linked list will maintain the order of the recently used keys, where the front of the list represents the most recently used key and the back of the list represents the least recently used key.

IMPLEMENTATION:
1. Initialize the LRU cache with the given capacity.
2. Implement the get(key) function:
   - If the key exists in the cache, move the corresponding node to the front of the list (indicating it is the most recently used).
   - Return the value of the key if it exists, otherwise return -1.
3. Implement the put(key, value) function:
   - If the key already exists in the cache, update its value and move the corresponding node to the front of the list.
   - If the key does not exist:
     - If the cache is full, remove the least recently used key (from the back of the list) and remove its entry from the hash map.
     - Add the new key-value pair to the front of the list and insert its entry into the hash map.

CODE:
*/

class LRUCache {
private:
    int capacity;
    unordered_map<int, list<pair<int, int>>::iterator> addr;
    list<pair<int, int>> lru;

public:
    LRUCache(int capacity) {
        this->capacity = capacity;
    }

    int get(int key) {
        if (addr.find(key) == addr.end())
            return -1; // Key not found

        auto keyPos = addr[key];
        lru.splice(lru.begin(), lru, keyPos);
        return lru.front().second;
    }

    void put(int key, int value) {
        // If the key already exists, update its value and move it to the front
        if (addr.find(key) != addr.end()) {
            auto keyPos = addr[key];
            lru.splice(lru.begin(), lru, keyPos);
            lru.front().second = value;
            return;
        }

        // If the capacity is full, remove the least recently used key
        if (addr.size() == capacity) {
            int backKey = lru.back().first;
            lru.pop_back();
            addr.erase(backKey);
        }

        lru.push_front({key, value});
        addr[key] = lru.begin();
    }
};

/*
COMPLEXITY ANALYSIS:
- The time complexity of both the get() and put() operations is O(1) since we use a hash map to achieve constant time access and update.
- The space complexity is O(capacity) since the cache can store at most 'capacity' key-value pairs.
*/
```


## 08. Sliding Window

### 1. Medium Problems

#### 01. Longest Substring Without Repeating Characters

```cpp
/*
Question:
Given a string s, find the length of the longest substring without repeating characters.

Approach:
- We can use a sliding window approach to solve this problem.
- We maintain a window that contains only unique characters.
- We use a hash map to store the frequency of characters in the current window.
- We iterate through the string and expand the window by adding one character at a time.
- If we encounter a repeating character, we shrink the window from the left until the character is no longer in the window.
- We keep track of the maximum window size encountered so far and return it as the result.

Example:
Input: s = "abcabcbb"
Output: 3
Explanation: The answer is "abc", with the length of 3.

CODE:-
*/

int lengthOfLongestSubstring(const string& s) {
    int ans = 0;
    unordered_map<char, int> mp;
    int start = 0;
    
    for (int i = 0; i < s.size(); i++) {
        mp[s[i]]++;
        
        while (mp.size() < i - start + 1) {
            mp[s[start]]--;
            if (mp[s[start]] == 0)
                mp.erase(s[start]);
            start++;
        }
        
        if (mp.size() == i - start + 1)
            ans = max(ans, i - start + 1);
    }
    
    return ans;
}

// Complexity Analysis:
// - The time complexity of this algorithm is O(N), where N is the length of the input string `s`. We iterate through each character of the string once.
// - The space complexity is O(M), where M is the number of unique characters in the string `s`. The unordered map `mp` can store up to M key-value pairs.
```

#### 02. Max Consecutive 1's

```cpp
/*QUESTION:
Given a binary array nums and an integer k, return the maximum number of consecutive 1's in the array if you can flip at most k 0's.

Example 1:
Input: nums = [1,1,1,0,0,0,1,1,1,1,0], k = 2
Output: 6
Explanation: [1,1,1,0,0,1,1,1,1,1,1]
Bolded numbers were flipped from 0 to 1. The longest subarray is underlined.

APPROACH:
1. Initialize variables zeroCnt, start, and ans.
2. Iterate through the array nums:
   - If the current element is 0, increment zeroCnt.
   - Enter a while loop to adjust the start index until zeroCnt becomes less than or equal to k.
   - During the adjustment, decrement zeroCnt if the element at the start index is 0.
   - Update ans by taking the maximum of the current ans and the length of the current subarray if zeroCnt is less than or equal to k.
3. Return the maximum length of consecutive 1's (ans).

CODE:*/

int longestOnes(vector<int>& nums, int k) {
    int zeroCnt = 0, start = 0, ans = 0;
    for(int i = 0; i < nums.size(); i++) {
        if(nums[i] == 0)
            zeroCnt++;
        while(zeroCnt > k) {
            if(nums[start] == 0)
                zeroCnt--;
            start++;
        }
        if(zeroCnt <= k)
            ans = max(ans, i - start + 1);
    }
    return ans;
}

/*
COMPLEXITY ANALYSIS:
- Time complexity: O(N), where N is the length of the input array nums. We iterate through the array once.
- Space complexity: O(1), as we are using a constant amount of additional space to store variables.
*/
```

#### 03. Fruit into Baskets

```cpp
/*QUESTION:
You are visiting a farm that has a single row of fruit trees arranged from left to right. The trees are represented by an integer array fruits of size N, where fruits[i] is the type of fruit the ith tree produces.
You want to collect as much fruit as possible. However, the owner has some strict rules that you must follow:
1. You only have two baskets, and each basket can only hold a single type of fruit. There is no limit on the amount of fruit each basket can hold.
2. Starting from any tree of your choice, you must pick exactly one fruit from every tree (including the start tree) while moving to the right. The picked fruits must fit in one of the baskets.
3. Once you reach a tree with fruit that cannot fit in your baskets, you must stop.

Given the integer array fruits, return the maximum number of fruits you can pick.

Example 1:
Input: N = 3, fruits[] = {2, 1, 2}
Output: 3
Explanation: We can pick fruits from all three trees.

APPROACH:
1. Initialize an unordered_map mp to track the frequency of fruit types.
2. Initialize variables ans and start to keep track of the maximum number of fruits and the start index of the subarray.
3. Iterate through the fruit trees using a sliding window approach:
   - Increment the frequency of the current fruit type in the map.
   - Enter a while loop to adjust the start index until the number of fruit types in the map becomes more than 2.
   - During the adjustment, decrement the frequency of the fruit type at the start index and remove it from the map if the frequency becomes 0.
   - Update the ans by taking the maximum of the current ans and the length of the current subarray if the number of fruit types in the map is at most 2.
4. Return the maximum number of fruits (ans).

CODE:*/

int totalFruits(int N, vector<int>& fruits) {
    unordered_map<int, int> mp;
    int ans = 0, start = 0;
    for(int i = 0; i < fruits.size(); i++) {
        mp[fruits[i]]++;
        while(mp.size() > 2) {
            mp[fruits[start]]--;
            if(mp[fruits[start]] == 0)
                mp.erase(fruits[start]);
            start++;
        }
        if(mp.size() <= 2)
            ans = max(ans, i - start + 1);
    }
    return ans;
}

/*
COMPLEXITY ANALYSIS:
- Time complexity: O(N), where N is the number of fruit trees. We iterate through the fruit trees once using the sliding window approach.
- Space complexity: O(1) or O(2), as the size of the map can be at most 2 since we only have two baskets.
*/
```

#### 04. Longest Repeating Character

```cpp
/*QUESTION:
You are given a string s and an integer k. You can choose any character of the string and change it to any other uppercase English character. You can perform this operation at most k times.
Return the length of the longest substring containing the same letter you can get after performing the above operations.

Example 1:
Input: s = "ABAB", k = 2
Output: 4
Explanation: Replace the two 'A's with two 'B's or vice versa.

APPROACH:
1. Create an unordered_set ltrs to store all unique letters in the given string s.
2. Initialize a variable ans to keep track of the maximum length of the substring.
3. Iterate through each letter ltr in the set ltrs:
   - Initialize variables start and ltrCnt to track the starting index of the current substring and the count of ltr in the substring.
   - Iterate through each character in the string s:
     - If the character is equal to ltr, increment ltrCnt.
     - Enter a while loop to adjust the start index until the number of characters in the substring that are different from ltr is more than k.
     - During the adjustment, if the character at the start index is equal to ltr, decrement ltrCnt.
     - Increment the start index.
     - If the length of the current substring minus ltrCnt is at most k, update ans by taking the maximum of ans and the length of the current substring.
4. Return the maximum length of the substring (ans).

CODE:*/
int characterReplacement(string s, int k) {
    unordered_set<char> ltrs;
    for(auto it : s)
        ltrs.insert(it);
    int ans = 0;
    for(auto ltr : ltrs) {
        int start = 0, ltrCnt = 0;
        for(int i = 0; i < s.size(); i++) {
            if(s[i] == ltr)
                ltrCnt++;
            while((i - start + 1) - ltrCnt > k) {
                if(s[start] == ltr)
                    ltrCnt--;
                start++;
            }
            if((i - start + 1) - ltrCnt <= k)
                ans = max(ans, i - start + 1);
        }
    }
    return ans;
}
/*
COMPLEXITY ANALYSIS:
- Time complexity: O(N * L), where N is the length of the string s and L is the number of unique letters in the string. We iterate through the string and perform the sliding window operation for each unique letter.
    - L can have the max value of 26, so we can say the complexity would be O(N * 26) i.e O(N).
- Space complexity: O(L), as we store the unique letters in the set ltrs.
*/
```

#### 05. Binary Subarrays with Sum

```cpp
/*QUESTION:
Given a binary array nums and an integer goal, return the number of non-empty subarrays with a sum equal to the goal.

Example 1:
Input: nums = [1,0,1,0,1], goal = 2
Output: 4
Explanation: The 4 subarrays are bolded and underlined below:
[1,0,1,0,1]
[1,0,1,0,1]
[1,0,1,0,1]
[1,0,1,0,1]

APPROACH:
1. Create an unordered_map mp to store the prefix sum and its frequency.
2. Initialize a variable prefSum to keep track of the prefix sum.
3. Initialize a variable cnt to keep track of the count of subarrays with a sum equal to the goal.
4. Iterate through each element nums[i] in the array:
   - Update prefSum by adding nums[i].
   - Check if prefSum is equal to the goal, if so, increment cnt.
   - Check if the difference between prefSum and goal (prefSum - goal) exists in the map.
     - If it exists, increment cnt by the frequency of (prefSum - goal) in the map, as this would mean we have found subarrays with a sum equal to the goal.
   - Increment the frequency of prefSum in the map.
5. Return cnt, which represents the number of non-empty subarrays with a sum equal to the goal.

CODE:*/


int numSubarraysWithSum(vector<int>& nums, int goal) {
    unordered_map<int, int> mp;
    int prefSum = 0, cnt = 0;
    for(int i = 0; i < nums.size(); i++) {
        prefSum += nums[i];
        if(prefSum == goal)
            cnt++;
        if(mp.find(prefSum - goal) != mp.end())
            cnt += mp[prefSum - goal];
        mp[prefSum]++;
    }
    return cnt;
}
/*
COMPLEXITY ANALYSIS:
- Time complexity: O(N), where N is the size of the input array nums. We traverse the array once and perform constant time operations in the loop.
- Space complexity: O(N), as the worst-case scenario would be that all prefix sums are distinct, so the map mp would store N prefix sums.
    - we can reduce the space complexity to O(1) if we use this countOfSubarrays with atmost sum = k - atmost sum = k-1 
    - which will return in countofSubarrays with sum exactly K, but this won't work if array has -ve elements
*/
```

#### 06. Count the number of nice subarrays

```cpp
QUESTION:
/*Given an array of integers nums and an integer k, a continuous subarray is called nice if there are k odd numbers in it. Return the number of nice subarrays.

Example 1:
Input: nums = [1,1,2,1,1], k = 3
Output: 2
Explanation: The only subarrays with 3 odd numbers are [1,1,2,1] and [1,2,1,1].

APPROACH:
1. Define a helper function called atMostK, which calculates the number of subarrays with at most k odd numbers.
2. Initialize variables start to 0, oddCnt to 0, and ans to 0.
3. Iterate through each element nums[i] in the array:
   - If nums[i] is odd, increment oddCnt by 1.
   - While oddCnt is greater than k, move the start pointer and decrement oddCnt if the element at nums[start] is odd. This ensures that we maintain at most k odd numbers in the subarray.
   - Add the count of subarrays from start to i (i - start + 1) to ans.
4. Return ans, which represents the number of subarrays with at most k odd numbers.
5. In the numberOfSubarrays function, return the difference between atMostK(nums, k) and atMostK(nums, k - 1) to get the number of nice subarrays.

CODE:*/
int atMostK(vector<int>& nums, int k) {
    int start = 0, oddCnt = 0, ans = 0;
    for(int i = 0; i < nums.size(); i++) {
        if(nums[i] % 2 != 0)
            oddCnt++;
        while(oddCnt > k) {
            if(nums[start] % 2 != 0)
                oddCnt--;
            start++;
        }
        ans += i - start + 1;
    }
    return ans;
}

int numberOfSubarrays(vector<int>& nums, int k) {
    return atMostK(nums, k) - atMostK(nums, k - 1);
}

/*
COMPLEXITY ANALYSIS:
- Time complexity: O(N), where N is the size of the input array nums. We traverse the array once in both the atMostK function and the numberOfSubarrays function.
- Space complexity: O(1), as we use constant extra space throughout the algorithm.
*/
```

#### 07. Number of Substrings Containing all 3 characters

```cpp
/*
QUESTION:
Given a string s consisting only of characters 'a', 'b', and 'c', you need to count the number of substrings that contain at least one occurrence of all these characters.

APPROACH:
To count the number of substrings with at least one occurrence of 'a', 'b', and 'c', we can use a sliding window approach.

1. Create a helper function, countOfUnvalidSubstrings, which counts the number of substrings that do not contain all three characters.
   - Initialize an unordered_map, mp, to keep track of the counts of characters in the current window.
   - Initialize start to 0 and ans to 0.
   - Iterate over the string from left to right:
     - Increment the count of the current character in mp.
     - If the number of unique characters in mp exceeds 2, it means we have found an invalid substring.
       - Decrement the count of the character at the start of the window in mp.
       - If the count becomes zero, remove the character from mp.
       - Move the start of the window to the next position.
     - Add the length of the current window to ans.
   - Return ans.

2. In the main function, numberOfSubstrings:
   - Calculate the total number of substrings, cntOfTotalSubstrings, using the formula (n * (n + 1)) / 2, where n is the length of the string.
   - Subtract the count of invalid substrings obtained from countOfUnvalidSubstrings from cntOfTotalSubstrings.
   - Return the resulting count.
*/

int countOfUnvalidSubstrings(string& s) {
    unordered_map<char, int> mp;
    int start = 0, ans = 0;
    
    for (int i = 0; i < s.size(); i++) {
        mp[s[i]]++;
        
        while (mp.size() > 2) {
            mp[s[start]]--;
            
            if (mp[s[start]] == 0)
                mp.erase(s[start]);
            
            start++;
        }
        
        ans += i - start + 1;
    }
    
    return ans;
}

int numberOfSubstrings(string s) {
    long long n = s.size();
    int cntOfTotalSubstrings = (n * (n + 1)) / 2;
    return cntOfTotalSubstrings - countOfUnvalidSubstrings(s);
}

/*
COMPLEXITY ANALYSIS:
- Time complexity: O(n), where n is the length of the string s. We iterate over the string once.
- Space complexity: O(1), as the extra space used is constant throughout the algorithm.
*/
```

#### 08. Maximum Points you can obtaln form the card

```cpp
/*
QUESTION:
You are given an array of cards, each with an associated number of points. You can take exactly k cards, either from the beginning or from the end of the row. Your goal is to maximize the sum of the points of the cards you have taken. Return the maximum score you can obtain.

APPROACH:
To maximize the score, we need to minimize the sum of the discarded cards. We can find the minimum sum of a subarray of size (n - k) using a sliding window approach.

1. Create a helper function, minimumSumOfSizeK, which finds the minimum sum of a subarray of size k.
   - Initialize ans to INT_MAX, currsum to 0, and start to 0.
   - Iterate over the array from left to right:
     - Add the current element to currsum.
     - If the size of the current window (i - start + 1) exceeds k, remove the element at the start of the window from currsum and move the start to the next position.
     - If the size of the current window is k, update ans with the minimum of ans and currsum.
   - Return ans.

2. In the main function, maxScore:
   - Calculate the total sum of all the cards, totalSum.
   - Calculate the size of the discarded cards, windowSize, which is (n - k).
   - Find the minimum sum of a subarray of size windowSize using the minimumSumOfSizeK function and store it in discardedSum.
   - Return the maximum score, which is (totalSum - discardedSum).

COMPLEXITY ANALYSIS:
- Time complexity: O(n), where n is the size of the cardPoints array. We iterate over the array once to calculate the total sum and find the minimum sum of a subarray.
- Space complexity: O(1), as the extra space used is constant throughout the algorithm.
*/

int minimumSumOfSizeK(vector<int>& arr, int k) {
    int ans = INT_MAX, currsum = 0, start = 0;
    
    for (int i = 0; i < arr.size(); i++) {
        currsum += arr[i];
        
        while ((i - start + 1) > k) {
            currsum -= arr[start];
            start++;
        }
        
        if ((i - start + 1) == k)
            ans = min(ans, currsum);
    }
    
    return ans;
}

int maxScore(vector<int>& cardPoints, int k) {
    int totalSum = 0;
    
    for (auto it : cardPoints) {
        totalSum += it;
    }
    
    int windowSize = cardPoints.size() - k;
    int discardedSum = minimumSumOfSizeK(cardPoints, windowSize);
    
    return totalSum - discardedSum;
}
```

### 2. Hard Problems

#### 01. Longest Substring with at most K unique characters

```cpp
/*
QUESTION:
Given a string 'str' and an integer 'K', find the length of the largest substring with at most 'K' distinct characters.

EXAMPLE:
For example, if we are given 'str' = "abbbbbbc" and 'K' = 2, the substrings that can be formed are ["abbbbbb", "bbbbbbc"]. Hence, the answer is 7.

APPROACH:
We can use a sliding window approach to solve this problem.

1. Create a function, kDistinctChars, that takes 'k' and the input string 's' as parameters.
   - Initialize an unordered_map, mp, to store the frequency of characters.
   - Initialize 'start' to 0 and 'ans' to 0.
   - Iterate over the string from left to right:
     - Increment the frequency of the current character in the map.
     - If the number of distinct characters in the map exceeds 'k', move the 'start' pointer to the right and remove characters from the map until the number of distinct characters becomes equal to 'k'.
     - Update 'ans' with the maximum length of the substring (i - start + 1).
   - Return 'ans', which represents the length of the largest substring with at most 'k' distinct characters.

COMPLEXITY ANALYSIS:
- Time complexity: O(n), where n is the length of the string 's'. We iterate over the string once using the sliding window approach.
- Space complexity: O(k), as the space used by the unordered_map is proportional to the number of distinct characters, which can be at most 'k'.
*/

int kDistinctChars(int k, string &s) {
    unordered_map<char, int> mp;
    int start = 0, ans = 0;
    
    for (int i = 0; i < s.size(); i++) {
        mp[s[i]]++;
        
        while (mp.size() > k) {
            mp[s[start]]--;
            
            if (mp[s[start]] == 0)
                mp.erase(s[start]);
            
            start++;
        }
        
        ans = max(ans, i - start + 1);
    }
    
    return ans;
}
```

#### 02. Count the number of substrings with exactly K unique characters

```cpp
/*
QUESTION:
Given an integer array 'nums' and an integer 'k', find the number of good subarrays of 'nums'.

A good array is an array where the number of different integers in that array is exactly 'k'.

For example, [1,2,3,1,2] has 3 different integers: 1, 2, and 3.
A subarray is a contiguous part of an array.

EXAMPLE:
Input: nums = [1,2,1,2,3], k = 2
Output: 7
Explanation: Subarrays formed with exactly 2 different integers: [1,2], [2,1], [1,2], [2,3], [1,2,1], [2,1,2], [1,2,1,2]

APPROACH:
We can solve this problem using a sliding window approach.

1. Create a function, kDistinctIntegers, that takes 'k' and the input vector 's' as parameters.
   - Initialize an unordered_map, mp, to store the frequency of elements.
   - Initialize 'start' to 0 and 'ans' to 0.
   - Iterate over the vector from left to right:
     - Increment the frequency of the current element in the map.
     - If the number of distinct elements in the map exceeds 'k', move the 'start' pointer to the right and remove elements from the map until the number of distinct elements becomes equal to 'k'.
     - Update 'ans' by adding the number of subarrays that can be formed with exactly 'k' distinct integers, which is equal to (i - start + 1).
   - Return 'ans', which represents the total number of good subarrays.

2. Create a function, subarraysWithKDistinct, that takes 'nums' and 'k' as parameters.
   - Return the difference between the number of good subarrays with 'k' distinct integers and the number of good subarrays with 'k-1' distinct integers, which can be calculated using the kDistinctIntegers function.

COMPLEXITY ANALYSIS:
- Time complexity: O(n), where n is the length of the input vector 'nums'. We iterate over the vector once using the sliding window approach.
- Space complexity: O(k), as the space used by the unordered_map is proportional to the number of distinct elements, which can be at most 'k'.
*/

int kDistinctIntegers(int k, vector<int> &s) {
    unordered_map<int, int> mp;
    int start = 0, ans = 0;
    
    for (int i = 0; i < s.size(); i++) {
        mp[s[i]]++;
        
        while (mp.size() > k) {
            mp[s[start]]--;
            
            if (mp[s[start]] == 0)
                mp.erase(s[start]);
            
            start++;
        }
        
        ans += i - start + 1;
    }
    
    return ans;
}

int subarraysWithKDistinct(vector<int>& nums, int k) {
    return kDistinctIntegers(k, nums) - kDistinctIntegers(k - 1, nums);
}
```

#### 03. Minimum Window Substring

```cpp
/*
QUESTION:
Given two strings 's' and 't' of lengths 'm' and 'n' respectively, find the minimum window substring of 's' that contains all the characters of 't' (including duplicates). If there is no such substring, return an empty string.

EXAMPLE:
Input: s = "ADOBECODEBANC", t = "ABC"
Output: "BANC"
Explanation: The minimum window substring "BANC" includes 'A', 'B', and 'C' from string 't'.

APPROACH:
We can solve this problem using a sliding window approach.

1. Create a function, minWindow, that takes 's' and 't' as parameters.
   - Initialize an unordered_map, mp, to store the frequency of characters in 't'.
   - Iterate over 't' and update the frequencies in the map.
   - Initialize 'count' to the number of unique characters in 't'.
   - Initialize 'start' to 0 and 'minlen' to INT_MAX.
   - Initialize 'substrBegin' to 0, which represents the starting index of the minimum window substring.
   - Iterate over 's' from left to right:
     - Decrement the frequency of the current character in the map.
     - If the frequency becomes 0, decrement 'count'.
     - Check if 'count' becomes 0, indicating that we have found a window containing all characters of 't'.
       - If the current window length is smaller than 'minlen', update 'minlen' and 'substrBegin' to the current window length and starting index respectively.
       - Move the 'start' pointer to the right, increment the frequency of the character at 'start' in the map, and increment 'count' if the frequency becomes greater than 0.
   - Return the minimum window substring by using the substr function on 's' with 'substrBegin' and 'minlen' as parameters.
   - If 'minlen' is still INT_MAX, return an empty string.

COMPLEXITY ANALYSIS:
- Time complexity: O(m + n), where m is the length of 's' and n is the length of 't'. We iterate over both strings once using the sliding window approach.
- Space complexity: O(n), as the space used by the unordered_map is proportional to the number of unique characters in 't', which can be at most 'n'.
*/

string minWindow(string s, string t) {
    unordered_map<char, int> mp;

    for (auto it : t) {
        mp[it]++;
    }
    
    int count = mp.size();
    int start = 0, minlen = INT_MAX;
    int substrBegin = 0;

    for (int i = 0; i < s.size(); i++) {
        mp[s[i]]--;
        
        if (mp[s[i]] == 0)
            count--;
        
        while (count == 0) {
            if (i - start + 1 < minlen) {
                substrBegin = start;
                minlen = i - start + 1;
            }
            
            mp[s[start]]++;
            
            if (mp[s[start]] > 0) {
                count++;
            }
            
            start++;
        }
    }
    
    return (minlen == INT_MAX) ? "" : s.substr(substrBegin, minlen);
}
```


## 09. Heaps

### 1. Learning

#### 01. Implement min heap

```cpp
/*
QUESTION:
Implement a min heap with all the required methods.

APPROACH:
A min heap is a binary tree-based data structure where the value of each parent node is less than or equal to the values of its children. The heapify operation is used to maintain the heap property, where a node is compared with its children and swapped if necessary.

In the given code, the minHeap class is implemented using a vector to store the elements. The heapify function is used to maintain the heap property by comparing the node with its left and right children and swapping if necessary. The bottomUpHeapify function is used to fix the heap property from a child node to its parent node.

The insert function adds an element to the heap by appending it to the vector and performing bottom-up heapification. The removeMin function removes the minimum element from the heap by replacing it with the last element, removing the last element, and then performing heapify. The minElement function returns the minimum element of the heap.

COMPLEXITY ANALYSIS:
- The heapify operation takes O(log n) time complexity, where n is the number of elements in the heap.
- The bottomUpHeapify operation also takes O(log n) time complexity.
- The insert operation takes O(log n) time complexity.
- The removeMin operation takes O(log n) time complexity.
- The minElement operation takes O(1) time complexity.

Overall, the time complexity of the minHeap class methods is O(log n), where n is the number of elements in the heap.

CODE:-
*/


class minHeap {
public:
    vector<int> pq;

    // Function to heapify the heap.
    void heapify(int node) {
        int leftChild = (2 * node) + 1;
        int rightChild = (2 * node) + 2;
        int smallest = node;

        if (leftChild < pq.size() && pq[leftChild] < pq[smallest])
            smallest = leftChild;

        if (rightChild < pq.size() && pq[rightChild] < pq[smallest])
            smallest = rightChild;

        if (smallest != node) {
            swap(pq[node], pq[smallest]);
            heapify(smallest);
        }
    }

    void bottomUpHeapify(int node) {
        int parent = (node - 1) / 2;
        if (parent >= 0 && pq[parent] > pq[node]) {
            swap(pq[parent], pq[node]);
            bottomUpHeapify(parent);
        }
    }

    // Function to insert 'val' in the heap.
    void insert(int val) {
        pq.push_back(val);
        bottomUpHeapify(pq.size() - 1);
    }

    // Function to remove the minimum element.
    void removeMin() {
        pq[0] = pq.back();
        pq.pop_back();
        heapify(0);
    }

    // Function to return the minimum element.
    int minElement() {
        return (pq.empty()) ? -1 : pq[0];
    }
};
```

#### 02. Check if array is heap

```cpp
/*
QUESTION:
Given an array A of size N, the task is to check if the given array represents a Binary Max Heap.

APPROACH:
1. Start from the root node and recursively check if the current node satisfies the max-heap property.
2. The max-heap property states that every node should be greater than all of its descendants.
3. Check if the current node is greater than its left and right children.
4. Recursively check the max-heap property for the left and right subtrees.
5. If the current node is greater and the left and right subtrees also satisfy the max-heap property, then the array represents a binary max heap.

The solve function is implemented to recursively check the max-heap property for each node. It checks if the current node is greater than its left and right children. If the current node is greater and the left and right subtrees also satisfy the max-heap property, then the array represents a binary max heap.

The isMaxHeap function is the main function that calls the solve function with the root node (index 0) and the size of the array. It returns true if the array represents a binary max heap, and false otherwise.

TIME COMPLEXITY:
The time complexity of the isMaxHeap function is O(N), where N is the size of the array. This is because we need to check the max-heap property for each node in the array.

SPACE COMPLEXITY:
The space complexity is O(N) due to the recursive calls in the solve function.
*/

bool solve(int a[], int node, int n) {
    if (node >= n)
        return true;

    int left = (2 * node) + 1;
    int right = (2 * node) + 2;

    return (solve(a, left, n) && solve(a, right, n) && (a[node] > a[left] && a[node] > a[right]));
}

bool isMaxHeap(int a[], int n) {
    return solve(a, 0, n);
}
```

#### 03. Convert min heap to max heap

```cpp
/*
QUESTION:
You are given an array arr of N integers representing a min Heap. The task is to convert it to a max Heap.

A max-heap is a complete binary tree in which the value in each internal node is greater than or equal to the values in the children of that node.

APPROACH:
To convert a min-heap to a max-heap, we need to rearrange the elements of the array in such a way that the max-heap property is satisfied.
1. Start from the last internal node of the heap (N/2 - 1) and perform heapify on each internal node.
2. Heapify a node by comparing it with its left and right children and swapping if necessary.
3. Continue this process for all internal nodes until the entire heap is converted to a max-heap.

The heapify function is implemented to compare a node with its left and right children and swap if necessary to satisfy the max-heap property.

The convertMinToMaxHeap function is the main function that converts the given min-heap to a max-heap. It starts from the last internal node (N/2 - 1) and performs heapify on each internal node.

TIME COMPLEXITY:
The time complexity of the convertMinToMaxHeap function is O(N), where N is the size of the array. This is because we need to perform heapify on each internal node of the heap.

SPACE COMPLEXITY:
The space complexity is O(1) as no extra space is used in the conversion process.
*/

void heapify(vector<int>& arr, int node) {
    int left = (2 * node) + 1;
    int right = (2 * node) + 2;
    int largest = node;
    int n = arr.size();

    if (left < n && arr[left] > arr[largest])
        largest = left;

    if (right < n && arr[right] > arr[largest])
        largest = right;

    if (largest != node) {
        swap(arr[node], arr[largest]);
        heapify(arr, largest);
    }
}

void convertMinToMaxHeap(vector<int>& arr, int N) {
    for (int i = (N / 2) - 1; i >= 0; i--) {
        heapify(arr, i);
    }
}
```

### 2. Medium Problems

#### 01. Kth largest element

```cpp
/*
QUESTION:
Given an integer array nums and an integer k, return the kth largest element in the array.

APPROACH:
To find the kth largest element in the array, we can use a min-heap of size k.
1. Initialize a min-heap (priority queue) of size k.
2. Insert the first k elements of the array into the min-heap.
3. For the remaining elements in the array, if an element is larger than the top element of the min-heap, replace the top element with the current element and heapify to maintain the min-heap property.
4. After processing all the elements, the top element of the min-heap will be the kth largest element in the array.

The findKthLargest function implements this approach. It uses a min-heap (priority queue) to find the kth largest element in the array without sorting the entire array.

TIME COMPLEXITY:
The time complexity of the findKthLargest function is O(N log k), where N is the size of the array. Inserting elements into the min-heap and heapifying take O(log k) time, and we do this for N-k elements. The overall time complexity is dominated by the heap operations.

SPACE COMPLEXITY:
The space complexity is O(k) as we need to store k elements in the min-heap.
*/

int findKthLargest(vector<int>& nums, int k) {
    priority_queue<int, vector<int>, greater<int>> pq;
    for (int i = 0; i < k; i++) {
        pq.push(nums[i]);
    }
    for (int i = k; i < nums.size(); i++) {
        if (nums[i] > pq.top()) {
            pq.pop();
            pq.push(nums[i]);
        }
    }
    return pq.top();
}
```

#### 02. Kth smallest element

```cpp
/*
QUESTION:
Given an array arr[] and an integer K, where K is smaller than the size of the array, the task is to find the Kth smallest element in the given array. It is given that all array elements are distinct.

APPROACH:
To find the Kth smallest element in the array, we can use a max-heap of size K.
1. Initialize a max-heap (priority queue) of size K.
2. Insert the first K elements of the array into the max-heap.
3. For the remaining elements in the array, if an element is smaller than the top element of the max-heap, replace the top element with the current element and heapify to maintain the max-heap property.
4. After processing all the elements, the top element of the max-heap will be the Kth smallest element in the array.

The findKthLargest function implements this approach. It uses a max-heap (priority queue) to find the Kth smallest element in the array without sorting the entire array.

TIME COMPLEXITY:
The time complexity of the findKthLargest function is O(N log K), where N is the size of the array. Inserting elements into the max-heap and heapifying take O(log K) time, and we do this for N-K elements. The overall time complexity is dominated by the heap operations.

SPACE COMPLEXITY:
The space complexity is O(K) as we need to store K elements in the max-heap.
*/

int findKthSmallest(vector<int>& arr, int K) {
    priority_queue<int> pq;
    for (int i = 0; i < K; i++) {
        pq.push(arr[i]);
    }
    for (int i = K; i < arr.size(); i++) {
        if (arr[i] < pq.top()) {
            pq.pop();
            pq.push(arr[i]);
        }
    }
    return pq.top();
}
```

#### 03. Merge K sorted arrays

```cpp
/*
QUESTION:
Given K sorted arrays arranged in the form of a matrix of size K*K, the task is to merge them into one sorted array.

APPROACH:
To merge K sorted arrays, we can use a min-heap (priority queue) to store the smallest elements from each array.
1. Create a min-heap of size K to store the current smallest elements from each array.
2. Initialize the min-heap with the first element from each array.
3. While the min-heap is not empty, extract the smallest element from the min-heap, add it to the merged array, and replace it with the next element from the same array.
4. Repeat step 3 until all elements from all arrays are processed.

The mergeKArrays function implements this approach. It uses a min-heap (priority queue) to merge K sorted arrays into one sorted array.

TIME COMPLEXITY:
The time complexity of the mergeKArrays function is O(K^2 log K), where K is the size of each array. Inserting elements into the min-heap and extracting the minimum element take O(log K) time, and we do this for K^2 elements. The overall time complexity is dominated by the heap operations.

SPACE COMPLEXITY:
The space complexity is O(K) as we need to store K elements in the min-heap.
*/

typedef pair<int, pair<int, int>> triplet;

vector<int> mergeKArrays(vector<vector<int>>& arr, int K) {
    priority_queue<triplet, vector<triplet>, greater<triplet>> pq;
    
    for (int i = 0; i < K; i++) {
        pq.push({arr[i][0], {i, 0}});
    }
    
    vector<int> mergedArray;
    
    while (!pq.empty()) {
        triplet mini = pq.top();
        pq.pop();
        
        mergedArray.push_back(mini.first);
        
        int row = mini.second.first;
        int col = mini.second.second;
        
        if (col + 1 < K) {
            pq.push({arr[row][col + 1], {row, col + 1}});
        }
    }
    
    return mergedArray;
}
```

#### 04. Merge K sorted Lists

```cpp
/*
QUESTION:
You are given an array of k linked-lists lists, each linked-list is sorted in ascending order. Merge all the linked-lists into one sorted linked-list and return it.

APPROACH:
To merge K sorted linked lists, we can use a min-heap (priority queue) to store the smallest nodes from each list.
1. Create a min-heap of size K to store the current smallest nodes from each list.
2. Initialize the min-heap with the head node from each list.
3. While the min-heap is not empty, extract the smallest node from the min-heap, add it to the merged linked list, and replace it with the next node from the same list.
4. Repeat step 3 until all nodes from all lists are processed.

The mergeKLists function implements this approach. It uses a min-heap (priority queue) to merge K sorted linked lists into one sorted linked list.

TIME COMPLEXITY:
The time complexity of the mergeKLists function is O(N log K), where N is the total number of nodes across all lists and K is the number of linked lists. Inserting nodes into the min-heap and extracting the minimum node take O(log K) time, and we do this for N nodes. The overall time complexity is dominated by the heap operations.

SPACE COMPLEXITY:
The space complexity is O(K) as we need to store K nodes in the min-heap.
*/

ListNode* mergeKLists(vector<ListNode*>& lists) {
    priority_queue<pair<int, ListNode*>, vector<pair<int, ListNode*>>, greater<pair<int, ListNode*>>> pq;

    for (int i = 0; i < lists.size(); i++) {
        if (lists[i]) {
            pq.push({lists[i]->val, lists[i]});
        }
    }

    ListNode* dummy = new ListNode();
    ListNode* ans = dummy;

    while (!pq.empty()) {
        auto top = pq.top();
        pq.pop();
        dummy->next = new ListNode(top.first);
        dummy = dummy->next;
        ListNode* nxt = top.second->next;
        if (nxt) {
            pq.push({nxt->val, nxt});
        }
    }

    return ans->next;
}
```

#### 05. Arrange by rank

```cpp
/*
QUESTION:
Given an array of integers arr, replace each element with its rank.

APPROACH:
To assign ranks to the elements in the array, we can use a min-heap (priority queue) to sort the elements in ascending order along with their indices.
1. Create a min-heap to store pairs of (element, index) in ascending order.
2. Push each element along with its index into the min-heap.
3. Initialize the rank as 0 and the previous element as INT_MIN (an arbitrary value that never matches any element).
4. While the min-heap is not empty, extract the minimum element from the min-heap.
5. If the current element is different from the previous element, increment the rank.
6. Assign the rank to the element at its corresponding index in the result array.
7. Repeat steps 4-6 until all elements are processed.

The arrayRankTransform function implements this approach. It uses a min-heap to assign ranks to the elements in the array.

TIME COMPLEXITY:
The time complexity of the arrayRankTransform function is O(N log N), where N is the size of the array. Inserting elements into the min-heap and extracting the minimum element take O(log N) time, and we do this for N elements. The overall time complexity is dominated by the heap operations.

SPACE COMPLEXITY:
The space complexity is O(N) as we need to store N elements in the min-heap and the result array.
*/

vector<int> arrayRankTransform(vector<int>& arr) {
    priority_queue<pair<int, int>, vector<pair<int, int>>, greater<pair<int, int>>> pq;
    for (int i = 0; i < arr.size(); i++) {
        pq.push({arr[i], i});
    }
    vector<int> ans(arr.size());
    int rank = 0;
    int prev = INT_MIN; // an arbitrary value which never matches
    while (!pq.empty()) {
        auto top = pq.top();
        pq.pop();
        if (top.first != prev) {
            rank++;
        }
        ans[top.second] = rank;
        prev = top.first;
    }
    return ans;
}
```

#### 06. Task Scheduler

```cpp
/*
QUESTION:
Given a characters array tasks, representing the tasks a CPU needs to do, where each letter represents a different task. Tasks could be done in any order. Each task is done in one unit of time. For each unit of time, the CPU could complete either one task or just be idle.

APPROACH:
To minimize the total time, we need to consider the task with the maximum frequency. Let's assume the maximum frequency is maxfreq. The CPU will need at least (maxfreq - 1) intervals of cooldown time between the executions of the tasks with the maximum frequency.

1. Create a frequency map to count the occurrences of each task.
2. Find the maximum frequency maxfreq.
3. Calculate the total number of intervals required by multiplying (maxfreq - 1) with the cooldown period n.
4. Iterate through the frequency map and count the number of tasks with the maximum frequency. Add this count to the total number of intervals.
5. Return the maximum of the total number of intervals and the total number of tasks.

The leastInterval function implements this approach.

TIME COMPLEXITY:
The time complexity of the leastInterval function is O(N), where N is the number of tasks. We iterate through the tasks twice: once to calculate the frequencies and find the maximum frequency, and once to count the number of tasks with the maximum frequency. Both iterations take O(N) time.

SPACE COMPLEXITY:
The space complexity is O(1) because the frequency map has a fixed number of unique tasks (26 lowercase letters).
*/

int leastInterval(vector<char>& tasks, int n) {
    int siz = tasks.size();
    unordered_map<char, int> mp;
    for (auto it : tasks)
        mp[it]++;
    int maxfreq = INT_MIN;
    for (auto it : mp)
        maxfreq = max(maxfreq, it.second);
    int ans = (maxfreq - 1) * (n + 1);
    // number of elements having maxfreq
    for (auto it : mp) {
        if (it.second == maxfreq)
            ans++;
    }
    return max(ans, siz);
}
```

#### 07. Divide array into sets of K consecutive number

```cpp
/*
QUESTION:
Given an array of integers nums and a positive integer k, check whether it is possible to divide this array into sets of k consecutive numbers.

Return true if it is possible. Otherwise, return false.

Example:

Input: nums = [1,2,3,3,4,4,5,6], k = 4
Output: true
Explanation: Array can be divided into [1,2,3,4] and [3,4,5,6].
*/

/*
APPROACH:
1. First, we check if the array size is divisible by k. If not, it is not possible to divide the array into sets of k consecutive numbers.
2. We use a frequency map mp to count the occurrences of each element in the array.
3. We sort the array nums in ascending order.
4. For each number num in nums, we check if it is still available (mp[num] > 0).
5. If num is available, we iterate from num + 1 to num + k - 1 and check if each number is available in mp as well. If any number is not available, we return false.
6. If all numbers are available, we decrement the counts in mp accordingly.
7. If we reach the end of the loop, it means it is possible to divide the array into sets of k consecutive numbers, and we return true.
*/

/*
COMPLEXITY ANALYSIS:
- Time complexity: O(n log n), where n is the size of the input array nums. The complexity is dominated by the sorting step.
- Space complexity: O(n), to store the frequency map mp.
*/

bool isPossibleDivide(vector<int>& nums, int k) {
    if (nums.size() % k != 0) {
        return false;
    }
    unordered_map<int, int> mp;
    for (auto it : nums)
        mp[it]++;
    sort(nums.begin(), nums.end());

    for (auto num : nums) {
        if (mp[num] > 0) {
            for (int i = num + 1; i < num + k; i++) {
                if (mp[i] == 0)
                    return false;
                mp[i]--;
            }
            mp[num]--;
        }
    }
    return true;
}

```

### 3. Hard Problems

#### 01. Design Twitter

```cpp
/*
QUESTION:
Design a simplified version of Twitter where users can post tweets, follow/unfollow another user, and is able to see the 10 most recent tweets in the user's news feed.

APPROACH:
To design the Twitter class, we can use the following data structures:

1. unordered_map<int, vector<int>> following: This map stores the users and the list of users they are following. Each user follows themselves initially.
2. unordered_map<int, deque<pair<int, int>>> posts: This map stores the tweets of each user. Each tweet is represented by a pair of (timestamp, tweetId). We use a deque to maintain the most recent 10 tweets for each user.
3. int time: This variable keeps track of the timestamp for tweets.

The Twitter class provides the following methods:

1. Twitter(): Initializes the Twitter object.
2. void postTweet(int userId, int tweetId): Composes a new tweet with ID tweetId by the user userId. The tweet is added to the posts map with the current timestamp. If the size of the user's tweets exceeds 10, the oldest tweet is removed.
3. vector<int> getNewsFeed(int userId): Retrieves the 10 most recent tweet IDs in the user's news feed. It iterates through the users that the given user follows and adds their tweets to a set. The set is sorted in descending order of timestamps. The first 10 tweets are returned.
4. void follow(int followerId, int followeeId): The user with ID followerId starts following the user with ID followeeId. The followeeId is added to the followerId's following list.
5. void unfollow(int followerId, int followeeId): The user with ID followerId stops following the user with ID followeeId. The followeeId is removed from the followerId's following list.

The code provided implements the Twitter class with the above approach.

TIME COMPLEXITY:
The time complexity of the postTweet method is O(1) for adding a tweet to the user's posts.
The time complexity of the getNewsFeed method is O(F * P * log(P)) where F is the number of users the given user follows and P is the maximum number of posts by any user. The method iterates through the posts of each followed user, which takes O(F * P) time, and sorts the tweets, which takes O(P * log(P)) time.
The time complexity of the follow and unfollow methods is O(1) for adding or removing a user from the following list.

SPACE COMPLEXITY:
The space complexity is O(U + P) where U is the number of users and P is the total number of posts. The posts map stores the tweets of each user, and the size of the posts map is bounded by the number of users. The maximum size of the posts deque for each user is 10.
*/

unordered_map<int, vector<int>> following; // key = userId, value = followeeIds
unordered_map<int, deque<pair<int, int>>> posts; // key = userId, value = posts corresponding to that userId
int time;

Twitter() {
    time = 0;
}

void postTweet(int userId, int tweetId) {
    following[userId].push_back(userId); // each user will follow themselves

    if (posts.find(userId) != posts.end() && posts[userId].size() > 10)
        posts[userId].pop_back();

    posts[userId].push_front({time, tweetId});
    time++;
}

vector<int> getNewsFeed(int userId) {
    vector<int> ans;
    set<pair<int, int>, greater<pair<int, int>>> allposts;
    for (int i = 0; i < following[userId].size(); i++) {
        int followe = following[userId][i];
        for (int i = 0; i < posts[followe].size(); i++) {
            allposts.insert(posts[followe][i]);
        }
    }
    int siz = allposts.size();
    int n = min(10, siz);
    for (auto it = allposts.begin(); it != allposts.end() && n; it++) {
        ans.push_back(it->second);
        n--;
    }
    return ans;
}

void follow(int followerId, int followeeId) {
    following[followerId].push_back(followeeId);
}

void unfollow(int followerId, int followeeId) {
    for (int i = 0; i < following[followerId].size(); i++) {
        if (following[followerId][i] == followeeId) {
            following[followerId].erase(following[followerId].begin() + i);
            return;
        }
    }
}
```

#### 02. Minimum Cost to join n ropes

```cpp
/*
Question:
There are given N ropes of different lengths, we need to connect these ropes into one rope. The cost to connect two ropes is equal to the sum of their lengths. The task is to connect the ropes with the minimum cost. Given an array arr[] containing the lengths of the ropes.

Example:
Input: arr[] = {4, 3, 2, 6}
Output: 29
Explanation: The minimum cost is obtained by connecting ropes in the following order:
1. Connect ropes of length 2 and 3, cost = 2 + 3 = 5, resulting array = {4, 5, 6}
2. Connect ropes of length 4 and 5, cost = 4 + 5 = 9, resulting array = {9, 6}
3. Connect ropes of length 6 and 9, cost = 6 + 9 = 15, resulting array = {15}
Total cost = 5 + 9 + 15 = 29

Approach:
1. Use a priority queue (min heap) to store the lengths of the ropes.
2. Push all the rope lengths into the priority queue.
3. While the priority queue has more than one element:
   - Extract the two smallest ropes from the priority queue.
   - Add their lengths together to get the cost.
   - Push the sum back into the priority queue.
   - Update the total cost.
4. Return the total cost as the minimum cost of connecting the ropes.

Complexity Analysis:
- Time complexity: O(n log n), where n is the number of ropes. Inserting and extracting elements from the priority queue take O(log n) time, and the loop runs for (n-1) iterations.
- Space complexity: O(n) to store the rope lengths in the priority queue.

Code:
*/

long long connectRopes(int* arr, int n)
{
    long long ans = 0;
    priority_queue<int, vector<int>, greater<int>> pq;
    
    // Push all rope lengths into the priority queue
    for (int i = 0; i < n; i++) {
        pq.push(arr[i]);
    }
    
    // Connect ropes until only one rope remains
    while (pq.size() > 1) {
        int a = pq.top(); pq.pop();
        int b = pq.top(); pq.pop();
        int sum = a + b;
        ans += sum;
        
        // Push the sum back into the priority queue if there are more than one rope remaining
        if (!pq.empty()) {
            pq.push(sum);
        }
    }
    
    return ans;
}
```

#### 03. Kth largest element in stream

```cpp
/*
Question:
Design a class to find the kth largest element in a stream. Note that it is the kth largest element in the sorted order, not the kth distinct element.

Implement KthLargest class:
- KthLargest(int k, int[] nums): Initializes the object with the integer k and the stream of integers nums.
- int add(int val): Appends the integer val to the stream and returns the element representing the kth largest element in the stream.

Example:
Input:
["KthLargest", "add", "add", "add", "add", "add"]
[[3, [4, 5, 8, 2]], [3], [5], [10], [9], [4]]
Output:
[null, 4, 5, 5, 8, 8]

Explanation:
KthLargest kthLargest = new KthLargest(3, [4, 5, 8, 2]);
kthLargest.add(3);   // return 4
kthLargest.add(5);   // return 5
kthLargest.add(10);  // return 5
kthLargest.add(9);   // return 8
kthLargest.add(4);   // return 8

Approach:
- Use a min heap (priority queue) to store the k largest elements.
- Initialize the min heap with the first k elements from the stream (nums) in the constructor.
- For each subsequent element in the stream, add it to the min heap.
- If the size of the min heap exceeds k, remove the smallest element.
- The top element of the min heap represents the kth largest element.

Complexity Analysis:
- The time complexity of adding an element is O(log k) due to the insertion and removal operations in the min heap.
- The space complexity is O(k) to store the k largest elements in the min heap.

Code:
*/

class KthLargest {
private:
    priority_queue<int, vector<int>, greater<int>> pq;
    int k;
    
public:
    KthLargest(int k, vector<int>& nums) {
        this->k = k;
        for (int i = 0; i < nums.size(); i++) {
            pq.push(nums[i]);
            if (pq.size() > k) {
                pq.pop();
            }
        }
    }
    
    int add(int val) {
        pq.push(val);//* this is amazing to use
        if (pq.size() > k) {
            pq.pop();
        }
        return pq.top();
    }
};

```

#### 04. Maximum K sum combinations

```cpp
/*
Question:
Given two integer arrays A and B of size N each. A sum combination is made by adding one element from array A and another element from array B. Return the maximum K valid distinct sum combinations from all the possible sum combinations. Output array must be sorted in non-increasing order.

Example:
Input:
N = 2
K = 2
A[] = {3, 2}
B[] = {1, 4}
Output: {7, 6}
Explanation: 
7 -> (A: 3) + (B: 4)
6 -> (A: 2) + (B: 4)
*/

/*
Approach:
1. Sort arrays A and B in non-increasing order.
2. Initialize a min-heap (priority_queue) to store the sum combinations.
3. Iterate over each element in array A.
4. For each element in A, iterate over each element in array B.
5. Calculate the sum of the current pair (A[i] + B[j]).
6. If the heap size is less than K, push the sum into the heap.
7. If the heap size is already K and the current sum is greater than the smallest element in the heap, pop the smallest element and push the current sum into the heap.
8. After iterating over all elements, the heap will contain the K maximum valid sum combinations in non-increasing order.
9. Store the elements of the heap in a vector and return it as the result.

COMPLEXITY ANALYSIS:-
TIME COMPLEXITY - 
Sorting the arrays A and B takes O(N log N) time.
Building the max heap takes O(N) time.
Extracting the maximum sum K times takes O(K log N) time.
Overall, the time complexity of the solution is O(N log N + K log N).
CODE:-
*/

vector<int> maxCombinations(int N, int K, vector<int> &A, vector<int> &B) {
    priority_queue<pair<int,pair<int,int>>> pq;
    sort(A.begin(),A.end());
    sort(B.begin(),B.end());
    for(int i=0;i<N;i++){
        pq.push({A[i]+B[N-1],{i,N-1}});
    }
    vector<int> ans;
    while(!pq.empty() && K--)
    {
        auto it=pq.top();
        pq.pop();
        int data=it.first;
        int x=it.second.first;
        int y=it.second.second;
        ans.push_back(data);
        if(y!=0){
            pq.push({A[x]+B[y-1],{x,y-1}});
        }
    }
    return ans;
}```

#### 05. Median in a stream

```cpp
/*
Question:
The median is the middle value in an ordered integer list. If the size of the list is even, there is no middle value, and the median is the mean of the two middle values.

Implement the MedianFinder class:

MedianFinder() initializes the MedianFinder object.
void addNum(int num) adds the integer num from the data stream to the data structure.
double findMedian() returns the median of all elements so far. Answers within 10-5 of the actual answer will be accepted.
*/

/*
Approach:
1. Use two priority queues: a max heap to store the smaller half of the numbers and a min heap to store the larger half of the numbers.
2. When adding a new number:
   - If the max heap is empty or the number is smaller than the top element of the max heap, push it into the max heap.
   - Otherwise, push it into the min heap.
   - Balance the heaps by transferring the top element of the larger heap to the smaller heap if the size difference between the heaps exceeds 1.
3. When finding the median:
   - If the sizes of the heaps are equal, calculate the average of the top elements of both heaps.
   - Otherwise, return the top element of the heap with a larger size.
Complexity Analysis:

The time complexity for adding a number to the MedianFinder is O(log N), where N is the total number of elements added so far. This is because we need to maintain the two heaps and balance them if necessary, which takes logarithmic time.
The time complexity for finding the median using the findMedian() function is O(1). This is because we directly access the top elements of the heaps, which takes constant time.
The space complexity is O(N), where N is the total number of elements added. This is because we need to store the elements in the two priority queues.

CODE:-

*/
    
public:
    MedianFinder() {}
    
    void addNum(int num) {
        if (maxpq.empty() || num < maxpq.top())
            maxpq.push(num);
        else
            minpq.push(num);
        
        // Balancing the heaps
        int a = maxpq.size();
        int b = minpq.size();
        if (abs(a - b) > 1) {
            if (a > b) {
                int temp = maxpq.top();
                maxpq.pop();
                minpq.push(temp);
            }
            else {
                int temp = minpq.top();
                minpq.pop();
                maxpq.push(temp);
            }
        }
    }
    
    double findMedian() {
        int a = maxpq.size();
        int b = minpq.size();
        if (a == b)
            return (static_cast<double>(maxpq.top() + minpq.top()) / 2);
        if (a > b)
            return maxpq.top();
        return minpq.top();
    }
};

```

#### 06. Top K frequent elements

```cpp
/*
Question:
Given an integer array nums and an integer k, return the k most frequent elements. You may return the answer in any order.
*/

/*
Approach:
1. Create a frequency map to count the occurrences of each element in the array.
2. Use a min heap to store the k most frequent elements based on their frequencies.
3. Iterate through the frequency map and push elements into the min heap.
4. If the size of the min heap exceeds k, remove the element with the lowest frequency.
5. Finally, extract the elements from the min heap and return them in reverse order to get the k most frequent elements.
*/

/*
Complexity Analysis:
- The time complexity is O(N log K), where N is the size of the input array nums. Building the frequency map takes O(N) time, and inserting and removing elements from the min heap take O(log K) time, which is done for each element in nums.
- The space complexity is O(N) to store the frequency map and O(K) for the min heap, resulting in a total of O(N + K) space.

CODE:-
*/

vector<int> topKFrequent(vector<int>& nums, int k) {
    unordered_map<int, int> mp;
    for (auto it : nums)
        mp[it]++;
    
    priority_queue<pair<int, int>, vector<pair<int, int>>, greater<pair<int, int>>> pq;
    for (auto it : mp) {
        pq.push({ it.second, it.first });
        if (pq.size() > k)
            pq.pop();
    }
    
    vector<int> ans;
    while (!pq.empty()) {
        ans.push_back(pq.top().second);
        pq.pop();
    }
    
    reverse(ans.begin(), ans.end());
    return ans;
}

```


## 10. Greedy Approach

### 1. Easy

#### 01. Assign Cookies

```cpp
/*
Question:
Assume you are an awesome parent and want to give your children some cookies. But, you should give each child at most one cookie.

Each child i has a greed factor g[i], which is the minimum size of a cookie that the child will be content with; and each cookie j has a size s[j]. If s[j] >= g[i], we can assign the cookie j to the child i, and the child i will be content. Your goal is to maximize the number of your content children and output the maximum number.

Example:
Input: g = [1,2,3], s = [1,1]
Output: 1
Explanation: You have 3 children and 2 cookies. The greed factors of 3 children are 1, 2, 3. 
And even though you have 2 cookies, since their size is both 1, you could only make the child whose greed factor is 1 content.
You need to output 1.

Approach:
1. Sort the greed factor array g and the cookie size array s in ascending order.
2. Initialize a counter variable child to track the number of content children.
3. Iterate over the cookie size array s and check if the current cookie size is greater than or equal to the greed factor of the current child.
4. If it is, increment the child counter and move to the next child.
5. Finally, return the total number of content children.

Complexity Analysis:
- Sorting the arrays takes O(n log n) time, where n is the size of the arrays.
- The iteration over the arrays takes O(n) time.
- Therefore, the overall time complexity is O(n log n).

Code:
*/

int findContentChildren(vector<int>& g, vector<int>& s) {
    sort(g.begin(), g.end());
    sort(s.begin(), s.end());
    int child = 0;
    for (int i = 0; i < s.size() && child < g.size(); i++) {
        if (s[i] >= g[child])
            child++;
    }
    return child;
}
```

#### 02. Fractional Knapsack

```cpp
/*
Question:
Given weights and values of N items, we need to put these items in a knapsack of capacity W to get the maximum total value in the knapsack.
Note: Unlike 0/1 knapsack, you are allowed to break the item.

Example:
Input:
N = 3, W = 50
values[] = {60, 100, 120}
weight[] = {10, 20, 30}
Output:
240.00
Explanation: Total maximum value of items
we can have is 240.00 from the given
capacity of the sack.

Approach:
1. We will define a comparator function that compares items based on their value/weight ratio in descending order.
2. We will sort the items array based on the comparator function.
3. Initialize a variable loot to keep track of the total value in the knapsack.
4. Iterate over the items array, starting from the item with the highest value/weight ratio.
5. If the weight of the current item is greater than the remaining capacity W, we take a fraction of the item to fill the remaining capacity.
   The fraction is determined by the remaining capacity divided by the weight of the current item.
6. Add the fraction of the item's value to the loot.
7. Reduce the remaining capacity by the weight of the item.
8. Repeat steps 5-7 until the remaining capacity becomes zero or all items are considered.
9. Finally, return the loot, which represents the maximum total value in the knapsack.

Complexity Analysis:
- The sorting step takes O(n log n) time, where n is the number of items.
- The iteration over the items takes O(n) time.
- Therefore, the overall time complexity is O(n log n).

Code:
*/

static bool comp(Item a, Item b) {
    return a.value / (a.weight * 1.0) > b.value / (b.weight * 1.0);
}

double fractionalKnapsack(int W, Item arr[], int n) {
    sort(arr, arr + n, comp);
    double loot = 0;
    for (int i = 0; i < n && W; i++) {
        if (arr[i].weight > W) {
            loot += (W * (arr[i].value / (arr[i].weight * 1.0)));
            W = 0;
        } else {
            loot += arr[i].value;
            W -= arr[i].weight;
        }
    }
    return loot;
}
```

#### 03. Lemonade Exchange

```cpp
/*
Question:
At a lemonade stand, each lemonade costs $5. Customers are standing in a queue to buy from you and order one at a time (in the order specified by bills).
Each customer will only buy one lemonade and pay with either a $5, $10, or $20 bill. You must provide the correct change to each customer so that the net transaction is that the customer pays $5.
Note that you do not have any change in hand at first.
Given an integer array bills where bills[i] is the bill the ith customer pays, return true if you can provide every customer with the correct change, or false otherwise.

Example:
Input: bills = [5, 5, 5, 10, 20]
Output: true
Explanation:
From the first 3 customers, we collect three $5 bills in order.
From the fourth customer, we collect a $10 bill and give back a $5.
From the fifth customer, we give a $10 bill and a $5 bill.
Since all customers got correct change, we output true.

Approach:
- We maintain two counters: `fiveCnt` to count the number of $5 bills and `tenCnt` to count the number of $10 bills we have.
- We iterate over the bills array.
- For each bill, we check if it is $5, $10, or $20.
  - If it is $5, we increment the `fiveCnt`.
  - If it is $10, we increment the `tenCnt` and decrement the `fiveCnt` since we need to give back a $5 bill as change.
  - If it is $20, we try to give back a $10 bill and a $5 bill as change if we have them. Otherwise, we try to give back three $5 bills.
- After each transaction, we check if the `fiveCnt` is negative, which means we have given a $5 bill that we actually don't have. In this case, we return false.
- If we successfully process all the bills without any negative `fiveCnt`, we return true.

Complexity Analysis:
- The time complexity of this approach is O(N), where N is the length of the bills array.
- We iterate over the bills array once to process each bill.
- The space complexity is O(1) as we are using only a constant amount of extra space.

Code:
*/

bool lemonadeChange(vector<int>& bills) {
    int fiveCnt = 0, tenCnt = 0;
    for (auto bill : bills) {
        if (bill == 5)
            fiveCnt++;
        else if (bill == 10) {
            tenCnt++;
            fiveCnt--;
        } else {
            if (tenCnt) {
                tenCnt--;
                fiveCnt--;
            } else
                fiveCnt -= 3;
        }
        // this means we have given $5 which we actually don't have
        if (fiveCnt < 0)
            return false;
    }
    return true;
}```

#### 04. Valid Parenthesis String

```cpp
/*
Question:
Given a string s containing only three types of characters: '(', ')' and '*', return true if s is valid.
The following rules define a valid string:
- Any left parenthesis '(' must have a corresponding right parenthesis ')'.
- Any right parenthesis ')' must have a corresponding left parenthesis '('.
- Left parenthesis '(' must go before the corresponding right parenthesis ')'.
- '*' could be treated as a single right parenthesis ')' or a single left parenthesis '(' or an empty string "".

Example:
Input: s = "(*))"
Output: true

Approach:
- We maintain two counters `cmin` and `cmax` to keep track of the minimum and maximum possible number of open parentheses.
- We iterate over the characters in the string.
- For each character:
  - If it is '(', we increment both `cmin` and `cmax`.
  - If it is ')', we decrement `cmax` and update `cmin` to the maximum of `cmin - 1` and 0 (to handle cases where '*' is treated as '(').
  - If it is '*', we increment `cmax` (considering '*' as '(') and update `cmin` to the maximum of `cmin - 1` and 0 (to handle cases where '*' is treated as ')').
  - If `cmax` becomes negative at any point, it means even after treating all '*' as '(' we can't maintain balance, so we return false.
- Finally, we check if `cmin` is 0, which means we have balanced parentheses.

Complexity Analysis:
- The time complexity of this approach is O(N), where N is the length of the string s.
- We iterate over each character once.
- The space complexity is O(1) as we are using only a constant amount of extra space.

Code:
*/

// NOTE- this approach is not intuitive but the most optimal however we can use recursion to solve this problem and optimize it using dp.
// We can also solve this using recursion where in the case of '*' we will make 3 recursion calls,
//  1-> where opencnt++,
//  2-> where opencnt
//  3-> where opencnt--
//  The base case would be at end if opencnt == 0 return true else false.

bool checkValidString(string s) {
    int cmin = 0, cmax = 0;
    for (auto c : s) {
        if (c == '(') {
            cmax++;
            cmin++;
        } else if (c == ')') {
            cmax--;
            cmin = max(cmin - 1, 0);
        } else { // this is the case of '*'
            cmax++; // if we treat '*' as '('
            cmin = max(cmin - 1, 0); // if we treat '*' as ')'
        }
        if (cmax < 0) // this means even after treating all '*' as '(' we can't maintain balance
            return false;
    }
    return (cmin == 0);
}
```

### 2. Medium

#### 01. N Meetings in one room

```cpp
/*
Question:
There is one meeting room in a firm. There are N meetings in the form of (start[i], end[i]) where start[i] is the start time of meeting i and end[i] is the finish time of meeting i.
What is the maximum number of meetings that can be accommodated in the meeting room when only one meeting can be held in the meeting room at a particular time?
Note: Start time of one chosen meeting can't be equal to the end time of the other chosen meeting.

Example:
Input:
N = 6
start[] = {1,3,0,5,8,5}
end[] = {2,4,6,7,9,9}
Output: 4
Explanation: Maximum four meetings can be held with the given start and end timings.
The meetings are - (1, 2), (3, 4), (5, 7), and (8, 9)

Approach:
- We store the meetings as pairs of (end[i], start[i]) in a vector.
- We sort the vector in non-decreasing order based on the end time of meetings.
- We initialize the answer as 1 and the previous meeting end time as the end time of the first meeting in the sorted vector.
- We iterate over the meetings starting from the second meeting.
  - If the start time of the current meeting is greater than the previous meeting end time, we increment the answer and update the previous meeting end time.
- Finally, we return the answer.

Complexity Analysis:
- The time complexity of this approach is O(NlogN), where N is the number of meetings.
- Sorting the meetings based on the end time takes O(NlogN) time.
- The space complexity is O(N) as we store the meetings in a vector.

Code:
*/

int maxMeetings(int start[], int end[], int n)
{
    vector<pair<int, int>> meet;
    for (int i = 0; i < n; i++) {
        meet.push_back({end[i], start[i]});
    }
    sort(meet.begin(), meet.end());
    int ans = 1, prev = meet[0].first;
    for (int i = 1; i < n; i++) {
        if (meet[i].second > prev) {
            ans++;
            prev = meet[i].first;
        }
    }
    return ans;
}
```

#### 02. Jump Game

```cpp
/*
Question:
You are given an integer array nums. You are initially positioned at the array's first index, and each element in the array represents your maximum jump length at that position.
Return true if you can reach the last index, or false otherwise.

Example:
Input: nums = [2,3,1,1,4]
Output: true
Explanation: Jump 1 step from index 0 to 1, then 3 steps to the last index.

Approach:
- We maintain a variable 'farthest' to keep track of the farthest position we can reach.
- We iterate over the array from left to right.
- At each position, we check if the current position is reachable from the previous farthest position.
- If the current position is beyond the farthest position, it means we cannot reach the end, so we return false.
- Otherwise, we update the farthest position by taking the maximum of the current farthest and the current position plus the maximum jump length at that position.
- Finally, if we reach the end of the array or beyond it, we return true.

Complexity Analysis:
- The time complexity of this approach is O(N), where N is the length of the array nums.
- We iterate over the array once to update the farthest position.
- The space complexity is O(1) as we use only a constant amount of extra space.

Code:
*/

bool canJump(vector<int>& nums) {
    int farthest = 0;
    for (int i = 0; i < nums.size(); i++) {
        if (farthest < i)
            return false;
        farthest = max(farthest, nums[i] + i);
    }
    return true;
}
```

#### 03. Jump Game 2

```cpp
/*
Question:
You are given a 0-indexed array of integers nums of length n. You are initially positioned at nums[0].
Each element nums[i] represents the maximum length of a forward jump from index i.
Return the minimum number of jumps to reach nums[n - 1].

Example:
Input: nums = [2,3,1,1,4]
Output: 2
Explanation: The minimum number of jumps to reach the last index is 2. Jump 1 step from index 0 to 1, then 3 steps to the last index.

Approach:
- We maintain three variables: 'steps', 'end', and 'farthest'.
- 'steps' keeps track of the minimum number of jumps required.
- 'end' represents the current farthest position that we can reach.
- 'farthest' stores the farthest position we can reach by taking a jump from the current position.
- We iterate over the array from left to right, except for the last element.
- At each position, we update the 'farthest' by taking the maximum of the current farthest and the current position plus the maximum jump length at that position.
- If the 'farthest' position is greater than or equal to the last index, it means we can reach the end, so we return 'steps + 1'.
- When we reach the 'end' position, it means we have taken the maximum number of jumps from the previous step.
- So, we increment 'steps' by 1 and update the 'end' to the 'farthest' position.
- Finally, we return the 'steps' as the minimum number of jumps required.

Complexity Analysis:
- The time complexity of this approach is O(N), where N is the length of the input array 'nums'.
- We iterate over the array once.
- The space complexity is O(1) as we use only a constant amount of extra space.

Code:
*/

int jump(vector<int>& nums) {
    int steps = 0, end = 0, farthest = 0;
    for (int i = 0; i < nums.size() - 1; i++) {
        farthest = max(farthest, nums[i] + i);
        if (farthest >= nums.size() - 1)
            return steps + 1;
        if (i == end) {
            steps++;
            end = farthest;
        }
    }
    return steps;
}
```

#### 04. Minimum Platforms

```cpp
/*
Question:
Given arrival and departure times of all trains that reach a railway station, find the minimum number of platforms required for the railway station so that no train is kept waiting.
Consider that all the trains arrive on the same day and leave on the same day. Arrival and departure time can never be the same for a train, but we can have the arrival time of one train equal to the departure time of another. At any given instance of time, the same platform cannot be used for both the departure of a train and the arrival of another train. In such cases, we need different platforms.

Example:
Input: n = 6
arr[] = {0900, 0940, 0950, 1100, 1500, 1800}
dep[] = {0910, 1200, 1120, 1130, 1900, 2000}
Output: 3
Explanation:
Minimum 3 platforms are required to safely arrive and depart all trains.

Approach:
- We sort the arrival and departure arrays in non-decreasing order.
- We initialize variables 'i', 'j', 'plat', and 'ans' to 0.
- We iterate over the arrival array using 'i' and departure array using 'j'.
- If the arrival time at index 'i' is less than or equal to the departure time at index 'j', it means a train is arriving and we need an additional platform.
  - So, we increment 'i' and 'plat'.
  - We update 'ans' with the maximum value of 'ans' and 'plat'.
- If the arrival time is greater than the departure time, it means a train has departed and we can free up a platform.
  - So, we increment 'j' and decrement 'plat'.
- Finally, we return 'ans' as the minimum number of platforms required.

Complexity Analysis:
- The time complexity of this approach is O(NlogN), where N is the number of trains.
- We sort the arrival and departure arrays, which takes O(NlogN) time.
- The space complexity is O(1) as we use only a constant amount of extra space.

Code:
*/

int findPlatform(int arr[], int dep[], int n)
{
    sort(arr, arr + n);
    sort(dep, dep + n);
    int i = 0, j = 0, plat = 0, ans = 0;
    while (i < n) {
        if (arr[i] <= dep[j]) {
            i++;
            plat++;
            ans = max(ans, plat);
        }
        else {
            j++;
            plat--;
        }
    }
    return ans;
}
```

#### 05. Job Sequencing Problem

```cpp
/*
Question:
Given a set of N jobs where each job 'i' has a deadline and profit associated with it. Each job takes 1 unit of time to complete, and only one job can be scheduled at a time. We earn the profit associated with a job if and only if the job is completed by its deadline. Find the number of jobs done and the maximum profit.

Example:
Input:
N = 4
Jobs = {(1,4,20),(2,1,10),(3,1,40),(4,1,30)}
Output:
2 60
Explanation:
Job1 and Job3 can be done with a maximum profit of 60 (20+40).

Approach:
- We create a vector of pairs 'jobs' to store the profit and deadline of each job.
- We sort the 'jobs' vector in non-increasing order of profits.
- We initialize a vector 'deadline' of size 'n+1' and set all elements to -1.
- We also initialize variables 'ans' and 'cnt' to 0.
- We iterate over the 'jobs' vector.
  - For each job, we get the deadline and profit.
  - We check from the deadline to 1 (in reverse order) if there is any slot available to schedule the job.
  - If we find an available slot, we mark it as scheduled by setting 'deadline[dead]' to 1, increment 'cnt' and add the profit to 'ans'.
- Finally, we return a vector containing 'cnt' and 'ans' as the number of jobs done and the maximum profit.

Complexity Analysis:
- The time complexity of this approach is O(NlogN), where N is the number of jobs.
- This is due to the sorting operation on the 'jobs' vector based on profits.
- The space complexity is O(N) as we use additional vectors to store the jobs and deadlines.

Code:
*/

static bool comp(pair<int,int> a, pair<int,int> b) {
    return a.first > b.first;
}

vector<int> JobScheduling(Job arr[], int n) {
    vector<pair<int,int>> jobs;
    for(int i = 0; i < n; i++) {
        jobs.push_back({arr[i].profit, arr[i].dead});
    }
    sort(jobs.begin(), jobs.end(), comp);
    vector<int> deadline(n+1, -1);
    int ans = 0, cnt = 0;
    for(int i = 0; i < n; i++) {
        int dead = jobs[i].second;
        int profit = jobs[i].first;
        while(dead >= 1 && deadline[dead] != -1) {
            dead--;
        }
        if(dead >= 1) {
            deadline[dead] = 1;
            cnt++;
            ans += profit;
        }
    }
    return {cnt, ans};
}
```

#### 06. Candy

```cpp
/*
Question:
There are n children standing in a line. Each child is assigned a rating value given in the integer array ratings.
You are giving candies to these children subjected to the following requirements:
- Each child must have at least one candy.
- Children with a higher rating get more candies than their neighbors.
Return the minimum number of candies you need to have to distribute the candies to the children.

Example:
Input: ratings = [1,0,2]
Output: 5
Explanation: You can allocate to the first, second, and third child with 2, 1, 2 candies respectively.

Approach:
- We start by assigning 1 candy to each child as the minimum requirement.
- Then, we iterate from left to right and check if the current child has a higher rating than the previous child.
- If yes, we increment the number of candies for the current child by 1 compared to the previous child.
- Next, we iterate from right to left and check if the current child has a higher rating than the next child.
- If yes, we take the maximum of the current child's candies and the next child's candies plus 1.
- Finally, we sum up all the candies assigned to get the minimum number of candies required.

Complexity Analysis:
- The time complexity of this approach is O(N), where N is the number of children.
- We iterate over the ratings twice to assign the candies.
- The space complexity is O(N) as we use an additional vector to store the number of candies assigned to each child.

Code:
*/

int candy(vector<int>& ratings) {
    int n = ratings.size();
    if(n == 1) return 1;
    vector<int> num(n, 1);
    for(int i = 1; i < n; i++) {
        if(ratings[i] > ratings[i-1]) {
            num[i] = num[i-1] + 1;
        }
    }
    for(int i = n-2; i >= 0; i--) {
        if(ratings[i] > ratings[i+1]) {
            num[i] = max(num[i], num[i+1] + 1);
        }
    }
    int sum = 0;
    for(auto it : num) {
        sum += it;
    }
    return sum;
}
```

#### 07. Insert Interval

```cpp
/*
Question:
You are given an array of non-overlapping intervals intervals where intervals[i] = [starti, endi] represent the start and the end of the ith interval and intervals is sorted in ascending order by starti. You are also given an interval newInterval = [start, end] that represents the start and end of another interval.

Insert newInterval into intervals such that intervals is still sorted in ascending order by starti and intervals still does not have any overlapping intervals (merge overlapping intervals if necessary).

Return intervals after the insertion.

Example:
Input: intervals = [[1,2],[3,5],[6,7],[8,10],[12,16]], newInterval = [4,8]
Output: [[1,2],[3,10],[12,16]]
Explanation: Because the new interval [4,8] overlaps with [3,5],[6,7],[8,10].

Approach:
- We iterate through the intervals and compare them with the newInterval.
- There are three possible cases:
  1. The newInterval is before the current interval: We add the newInterval and update the newInterval to the current interval.
  2. The newInterval is after the current interval: We add the current interval to the result.
  3. The newInterval overlaps with the current interval: We update the newInterval to cover the merged interval.

Complexity Analysis:
- The time complexity of this approach is O(N), where N is the number of intervals.
- We iterate through the intervals once.
- The space complexity is O(1) as we are using a constant amount of additional space.

Code:
*/

vector<vector<int>> insert(vector<vector<int>>& intervals, vector<int>& newInterval) {
    vector<vector<int>> ans;
    int n = intervals.size();

    for(int i = 0; i < n; i++) {
        // newInterval is after the current interval
        if(intervals[i][1] < newInterval[0]) {
            ans.push_back(intervals[i]);
        }
        // newInterval is before the current interval
        else if(newInterval[1] < intervals[i][0]) {
            ans.push_back(newInterval);
            newInterval = intervals[i];
        }
        // newInterval overlaps with the current interval
        else {
            newInterval[0] = min(intervals[i][0], newInterval[0]);
            newInterval[1] = max(intervals[i][1], newInterval[1]);
        }
    }
    ans.push_back(newInterval);
    return ans;
}
```

#### 08. Non Overlapping Intervals

```cpp
/*
Question:
Given an array of intervals intervals where intervals[i] = [starti, endi], return the minimum number of intervals you need to remove to make the rest of the intervals non-overlapping.

Example:
Input: intervals = [[1,2],[2,3],[3,4],[1,3]]
Output: 1
Explanation: [1,3] can be removed and the rest of the intervals are non-overlapping.

Approach:
- We sort the intervals based on the end time in ascending order.
- We initialize a count variable to keep track of the number of intervals that need to be removed.
- We initialize the end variable to store the end time of the first interval.
- Then, we iterate through the intervals starting from the second interval.
- If the start time of the current interval is less than the end time of the previous interval, it means there is an overlap.
- In that case, we increment the count variable since we need to remove this interval to make the rest non-overlapping.
- Otherwise, if there is no overlap, we update the end variable to the end time of the current interval.
- Finally, we return the count variable, which represents the minimum number of intervals to remove.

Complexity Analysis:
- The time complexity of this approach is O(NlogN), where N is the number of intervals.
- Sorting the intervals takes O(NlogN) time, and iterating through the intervals takes O(N) time.
- The space complexity is O(1) as we are not using any additional data structures.

Code:
*/

bool comp(vector<int>& a, vector<int>& b) {
    return a[1] < b[1];
}

int eraseOverlapIntervals(vector<vector<int>>& intervals) {
    if(intervals.size() < 2) return 0;
    sort(intervals.begin(), intervals.end(), comp);
    int cnt = 0, end = intervals[0][1];
    for(int i = 1; i < intervals.size(); i++) {
        if(intervals[i][0] < end) {
            cnt++;
        }
        else {
            end = intervals[i][1];
        }
    }
    return cnt;
}
```


## 11. Binary Trees

### 1. Traversals

#### 01. Introduction to trees

```cpp
/*
Question:
Given an integer 'N', determine the maximum number of nodes present on 'Nth' level in a binary tree.

Approach:
- The number of nodes on each level of a binary tree follows a pattern.
- The number of nodes on the Nth level is equal to 2^(N-1).
- We can use the pow function from the cmath library to calculate the power of 2.

Complexity Analysis:
- The time complexity of this approach is O(1) as we are using a simple mathematical formula.
- The space complexity is also O(1) as we are not using any additional space.

Code:
*/

int numberOfNodes(int N) {
    if(N <= 1) {
        return 1;
    }
    return pow(2, N - 1);
}
```

#### 02. Binary Tree representation

```cpp
/*
Question:
You are given an array nodes. It contains 7 integers, which represents the value of nodes of the binary tree in level order traversal. You are also given a root of the tree which has a value equal to nodes[0].
Your task to construct a binary tree by creating nodes for the remaining 6 nodes.

Approach:
- We can solve this problem recursively by performing a level-order traversal of the tree.
- Starting from the root node, we can recursively create the left and right child nodes using the given array of values.
- The position of each child node in the array can be calculated based on the index of its parent node.

Complexity Analysis:
- Since we are visiting each node once, the time complexity of this approach is O(N), where N is the number of nodes in the binary tree.
- The space complexity is O(N) as we are using the call stack for recursion.

Code:
*/

struct node {
    int data;
    node* left;
    node* right;
};

node* newNode(int data) {
    node* newNode = new node();
    newNode->data = data;
    newNode->left = NULL;
    newNode->right = NULL;
    return newNode;
}

node* solve(vector<int>& vec, int i) {
    if(i >= 7) {
        return NULL;
    }
    
    node* root = newNode(vec[i]);
    i = 2 * i;
    root->left = solve(vec, i + 1);
    root->right = solve(vec, i + 2);
    
    return root;
}

void create_tree(node*& root0, vector<int>& vec) {
    root0 = solve(vec, 0);
}
```

#### 03. Preorder Traversal

```cpp
/*
Question:
Given the root of a binary tree, return the preorder traversal of its nodes' values.

Approach:
- Preorder traversal visits the root node first, followed by the left subtree, and then the right subtree.
- We can solve this problem recursively by following the preorder traversal order.
- Starting from the root node, we can add the node's value to the result vector, then recursively traverse the left subtree and right subtree.

Complexity Analysis:
- Since we are visiting each node once, the time complexity of this approach is O(N), where N is the number of nodes in the binary tree.
- The space complexity is O(N) as we are using the call stack for recursion.

Code:
*/

vector<int> preorderTraversal(TreeNode* root) {
    vector<int> ans;
    solve(root, ans);
    return ans;
}

void solve(TreeNode* root, vector<int>& ans) {
    if (!root) {
        return;
    }
    ans.push_back(root->val);
    solve(root->left, ans);
    solve(root->right, ans);
}
```

#### 04. Inorder Traversal

```cpp
/*
Question:
Given the root of a binary tree, return the inorder traversal of its nodes' values.

Approach:
- inorder traversal visits the left subtree first, followed by the root node, and then the right subtree.
- We can solve this problem recursively by following the inorder traversal order.

Complexity Analysis:
- Since we are visiting each node once, the time complexity of this approach is O(N), where N is the number of nodes in the binary tree.
- The space complexity is O(N) as we are using the call stack for recursion.

Code:
*/

vector<int> inorderTraversal(TreeNode* root) {
    vector<int> ans;
    solve(root, ans);
    return ans;
}

void solve(TreeNode* root, vector<int>& ans) {
    if (!root) {
        return;
    }
    solve(root->left, ans);
    ans.push_back(root->val);
    solve(root->right, ans);
}
```

#### 05. Postorder Traversal

```cpp
/*
Question:
Given the root of a binary tree, return the postorder traversal of its nodes' values.

Approach:
- postorder traversal visits the left subtree first, followed by the right subtree, and then the root node.
- We can solve this problem recursively by following the postorder traversal order.

Complexity Analysis:
- Since we are visiting each node once, the time complexity of this approach is O(N), where N is the number of nodes in the binary tree.
- The space complexity is O(N) as we are using the call stack for recursion.

Code:
*/

vector<int> postorderTraversal(TreeNode* root) {
    vector<int> ans;
    solve(root, ans);
    return ans;
}

void solve(TreeNode* root, vector<int>& ans) {
    if (!root) {
        return;
    }
    solve(root->left, ans);
    ans.push_back(root->val);
    solve(root->right, ans);
}
```

#### 06. Level Order Traversal

```cpp
/*
Question:
Given the root of a binary tree, return the level order traversal of its nodes' values. (i.e., from left to right, level by level).

Approach:
- We can perform a level order traversal using a queue.
- We start by pushing the root node into the queue.
- Then, while the queue is not empty, we process each level by taking the size of the queue and iterating over the nodes at that level.
- For each node, we add its value to the current level's vector and push its left and right child nodes into the queue if they exist.
- After processing each level, we add the level's vector to the result vector.

Complexity Analysis:
- Since we visit each node once and perform constant time operations for each node, the time complexity of this approach is O(N), where N is the number of nodes in the binary tree.
- The space complexity is O(N) as we store the node values in the result vector.

Code:
*/

vector<vector<int>> levelOrder(TreeNode* root) {
    vector<vector<int>> ans;
    if (!root) {
        return ans;
    }
    queue<TreeNode*> q;
    q.push(root);

    while (!q.empty()) {
        vector<int> level;
        int n = q.size();
        for (int i = 0; i < n; i++) {
            TreeNode* curr = q.front();
            q.pop();
            level.push_back(curr->val);
            if (curr->left) {
                q.push(curr->left);
            }
            if (curr->right) {
                q.push(curr->right);
            }
        }
        ans.push_back(level);
    }

    return ans;
}
```

#### 07. Iterative Preorder Traversal

```cpp
/*
Question:
Given the root of a binary tree, return the preorder traversal of its nodes' values.

Approach:
- We can perform a preorder traversal iteratively using a stack.
- We start by pushing the root node into the stack.
- Then, while the stack is not empty, we pop a node from the stack, add its value to the result vector, and push its right child (if it exists) followed by its left child (if it exists) into the stack.
- By pushing the right child before the left child, we ensure that the left child is processed first during the traversal.

Complexity Analysis:
- Since we visit each node once and perform constant time operations for each node, the time complexity of this approach is O(N), where N is the number of nodes in the binary tree.
- The space complexity is O(N) as we store the node values in the result vector.

Code:
*/

vector<int> preorderTraversal(TreeNode* root) {
    if (!root) {
        return {};
    }
    stack<TreeNode*> st;
    st.push(root);
    vector<int> ans;
    while (!st.empty()) {
        TreeNode* curr = st.top();
        st.pop();
        ans.push_back(curr->val);
        if (curr->right) {
            st.push(curr->right);
        }
        if (curr->left) {
            st.push(curr->left);
        }
    }
    return ans;
}
```

#### 08. Iterative Inorder Traversal

```cpp
/*
Question:
Given the root of a binary tree, return the inorder traversal of its nodes' values.

Approach:
- We can perform an inorder traversal iteratively using a stack.
- The idea is to push all the left children of a node into the stack until we reach a node with no left child.
- Then, we pop a node from the stack, add its value to the result vector, and move to its right child (if it exists).
- We repeat this process until the stack is empty and all nodes are traversed.

Complexity Analysis:
- Since we visit each node once and perform constant time operations for each node, the time complexity of this approach is O(N), where N is the number of nodes in the binary tree.
- The space complexity is O(N) as we store the node values in the result vector and use a stack to keep track of the nodes.

Code:
*/

void pushLeft(TreeNode* curr, stack<TreeNode*>& st) {
    while (curr) {
        st.push(curr);
        curr = curr->left;
    }
}

vector<int> inorderTraversal(TreeNode* root) {
    if (!root) {
        return {};
    }
    stack<TreeNode*> st;
    TreeNode* curr = root;
    pushLeft(curr, st);
    vector<int> ans;
    while (!st.empty()) {
        curr = st.top();
        st.pop();
        ans.push_back(curr->val);
        curr = curr->right;
        if (curr) {
            pushLeft(curr, st);
        }
    }
    return ans;
}
```

#### 09. Iterative Postorder

```cpp
/*
Question:
Given the root of a binary tree, return the postorder traversal of its nodes' values.

Approach:
- We can perform a postorder traversal iteratively using a stack and a map.
- The idea is to push all the left children of a node into the stack until we reach a node with no left child.
- Then, we check if the right child of the node exists or has already been visited (using the map).
    - If it does not exist or has been visited, we add the node's value to the result vector and pop the node from the stack.
    - Otherwise, we push the right child into the stack and mark it as visited in the map.
- We repeat this process until the stack is empty and all nodes are traversed.

Complexity Analysis:
- Since we visit each node once and perform constant time operations for each node, the time complexity of this approach is O(N), where N is the number of nodes in the binary tree.
- The space complexity is also O(N) as we store the node values in the result vector and use a stack and a map to keep track of the nodes.

Code:
*/

void pushLeft(TreeNode* curr, stack<TreeNode*>& st, unordered_map<TreeNode*, bool>& mp) {
    while (curr) {
        mp[curr] = true;
        st.push(curr);
        curr = curr->left;
    }
}

vector<int> postorderTraversal(TreeNode* root) {
    if (!root) {
        return {};
    }
    vector<int> ans;
    stack<TreeNode*> st;
    TreeNode* curr = root;
    unordered_map<TreeNode*, bool> mp;
    pushLeft(curr, st, mp);
    while (!st.empty()) {
        curr = st.top();
        if (!curr->right || mp[curr->right]) {
            ans.push_back(curr->val);
            st.pop();
        }
        else {
            pushLeft(curr->right, st, mp);
        }
    }
    return ans;
}
```

#### 10. All in one traversal

```cpp
/*
Question:
You have been given a Binary Tree of 'N' nodes, where the nodes have integer values.
Your task is to find the In-Order, Pre-Order, and Post-Order traversals of the given binary tree.

Approach:
- We can perform the tree traversals recursively using three functions:
    - In-Order Traversal: Visit the left subtree, visit the current node, visit the right subtree.
    - Pre-Order Traversal: Visit the current node, visit the left subtree, visit the right subtree.
    - Post-Order Traversal: Visit the left subtree, visit the right subtree, visit the current node.
- For each traversal, we can maintain a vector to store the values of the visited nodes in the respective order.

Complexity Analysis:
- Since we visit each node once and perform constant time operations for each node, the time complexity of this approach is O(N), where N is the number of nodes in the binary tree.
- The space complexity is O(N) as we store the values of the nodes in vectors for each traversal.

Code:
*/

void traversal(BinaryTreeNode<int>* root, vector<int>& pre, vector<int>& ino, vector<int>& pos) {
    if (root == NULL) {
        return;
    }

    // Pre-Order Traversal
    pre.push_back(root->data);
    traversal(root->left, pre, ino, pos);
    // In-Order Traversal
    ino.push_back(root->data);
    traversal(root->right, pre, ino, pos);
    // Post-Order Traversal
    pos.push_back(root->data);
}

vector<vector<int>> getTreeTraversal(BinaryTreeNode<int>* root) {
    vector<vector<int>> ans;
    vector<int> pre;
    vector<int> ino;
    vector<int> pos;

    traversal(root, pre, ino, pos);

    ans.push_back(ino);
    ans.push_back(pre);
    ans.push_back(pos);

    return ans;
}
```

### 2. Medium Problems

#### 01. Height of binary tree

```cpp
/*
Question:
Given the root of a binary tree, return its maximum depth.
A binary tree's maximum depth is the number of nodes along the longest path from the root node down to the farthest leaf node.

Approach:
- We can calculate the maximum depth of a binary tree recursively by traversing its left and right subtrees.
- The maximum depth of a tree is equal to the maximum of the maximum depths of its left and right subtrees, plus 1 for the root node.

Complexity Analysis:
- Since we visit each node once and perform constant time operations for each node, the time complexity of this approach is O(N), where N is the number of nodes in the binary tree.
- The space complexity is O(H), where H is the height of the binary tree. In the worst case, the tree can be skewed and have a height of N, resulting in O(N) space complexity. In the best case, the tree is balanced and has a height of log(N), resulting in O(log(N)) space complexity.

Code:
*/

int maxDepth(TreeNode* root) {
    if (!root) {
        return 0;
    }
    return max(maxDepth(root->left), maxDepth(root->right)) + 1;
}
```

#### 02. Balanced Binary Tree

```cpp
/*
Question:
Given a binary tree, determine if it is height-balanced.

Approach:
- We can solve this problem recursively by checking if the left and right subtrees of each node are height-balanced.
- For each node, we calculate the height of its left and right subtrees, and check if the absolute difference of their heights is at most 1.
- If both subtrees are height-balanced, and the absolute difference of their heights is at most 1, then the current node and its subtree are height-balanced.
- We can use a pair of values to represent the result of the recursion: the first value indicates if the subtree is height-balanced, and the second value represents the height of the subtree.

Complexity Analysis:
- Since we visit each node once and perform constant time operations for each node, the time complexity of this approach is O(N), where N is the number of nodes in the binary tree.
- The space complexity is O(H), where H is the height of the binary tree. In the worst case, the tree can be skewed and have a height of N, resulting in O(N) space complexity. In the best case, the tree is balanced and has a height of log(N), resulting in O(log(N)) space complexity.

Code:
*/

pair<bool, int> solve(TreeNode* root) {
    if (!root) {
        return {true, 0};
    }
    auto left = solve(root->left);
    auto right = solve(root->right);
    int height = max(left.second, right.second) + 1;
    bool balanced = left.first && right.first && abs(left.second - right.second) <= 1;
    return {balanced, height};
}

bool isBalanced(TreeNode* root) {
    auto result = solve(root);
    return result.first;
}
```

#### 03. Diameter of Binary Tree

```cpp
/*
Question:
Given the root of a binary tree, return the length of the diameter of the tree.

Approach:
- The diameter of a binary tree is the length of the longest path between any two nodes in the tree.
- This path may or may not pass through the root.
- To find the diameter of the tree, we can recursively calculate the height of each node's left and right subtrees.
- At each node, we calculate the diameter as the maximum of the following three values:
  - The diameter of the left subtree.
  - The diameter of the right subtree.
  - The sum of the heights of the left and right subtrees plus one (for the current node).
- We update the diameter variable with the maximum diameter encountered during the traversal.

Complexity Analysis:
- Since we visit each node once and perform constant time operations for each node, the time complexity of this approach is O(N), where N is the number of nodes in the binary tree.
- The space complexity is O(H), where H is the height of the binary tree. In the worst case, the tree can be skewed and have a height of N, resulting in O(N) space complexity. In the best case, the tree is balanced and has a height of log(N), resulting in O(log(N)) space complexity.

Code:
*/

int maxDepth(TreeNode* root, int& diameter) {
    if (!root) {
        return 0;
    }
    int left = maxDepth(root->left, diameter);
    int right = maxDepth(root->right, diameter);
    diameter = max(diameter, left + right);
    return max(left, right) + 1;
}

int diameterOfBinaryTree(TreeNode* root) {
    int diameter = 0;
    maxDepth(root, diameter);
    return diameter;
}
```

#### 04. Maximum Path Sum

```cpp
/*
Question:
A path in a binary tree is a sequence of nodes where each pair of adjacent nodes in the sequence has an edge connecting them.
A node can only appear in the sequence at most once. Note that the path does not need to pass through the root.
The path sum of a path is the sum of the node's values in the path.
Given the root of a binary tree, return the maximum path sum of any non-empty path.

Approach:
- The maximum path sum can be calculated using a recursive approach.
- For each node, we calculate the maximum path sum that includes the node as the root.
- The maximum path sum that includes the current node is the maximum of the following values:
  - The value of the current node.
  - The maximum path sum of the left subtree plus the value of the current node.
  - The maximum path sum of the right subtree plus the value of the current node.
  - The maximum path sum of the left subtree plus the maximum path sum of the right subtree plus the value of the current node.
- During the calculation, we keep track of the maximum path sum encountered so far and update it if necessary.
- We return the maximum path sum encountered overall.

Complexity Analysis:
- Since we visit each node once and perform constant time operations for each node, the time complexity of this approach is O(N), where N is the number of nodes in the binary tree.
- The space complexity is O(H), where H is the height of the binary tree. In the worst case, the tree can be skewed and have a height of N, resulting in O(N) space complexity. In the best case, the tree is balanced and has a height of log(N), resulting in O(log(N)) space complexity.

Code:
*/

int solve(TreeNode* root, int& maxSum) {
    if (!root) {
        return 0;
    }
    int leftSum = max(0, solve(root->left, maxSum));
    int rightSum = max(0, solve(root->right, maxSum));
    int currentSum = root->val + leftSum + rightSum;
    maxSum = max(maxSum, currentSum);
    return root->val + max(leftSum, rightSum);
}

int maxPathSum(TreeNode* root) {
    int maxSum = INT_MIN;
    solve(root, maxSum);
    return maxSum;
}
```

#### 05. Same Tree

```cpp
/*
Question:
Given the roots of two binary trees p and q, write a function to check if they are the same or not.
Two binary trees are considered the same if they are structurally identical, and the nodes have the same value.

Approach:
- The trees are considered the same if they have the same structure (i.e., same nodes in the same arrangement) and the corresponding nodes have the same values.
- We can use a recursive approach to check if the trees are the same.
- The trees are the same if both trees are empty (reached the end of the tree) or both trees are non-empty and the current nodes have the same value, and the left subtrees and right subtrees are the same.
- We can check if the trees are the same by comparing the values of the current nodes and recursively checking the left subtrees and right subtrees.

Complexity Analysis:
- Since we visit each node once and perform constant time operations for each node, the time complexity of this approach is O(N), where N is the number of nodes in the binary tree.
- The space complexity is O(H), where H is the height of the binary tree. In the worst case, the tree can be skewed and have a height of N, resulting in O(N) space complexity. In the best case, the tree is balanced and has a height of log(N), resulting in O(log(N)) space complexity.

Code:
*/

bool isSameTree(TreeNode* p, TreeNode* q) {
    if (!p && !q) {
        return true; // Both trees are empty, they are the same
    }
    if (!p || !q) {
        return false; // One tree is empty and the other is not, they are different
    }
    return (p->val == q->val) && isSameTree(p->left, q->left) && isSameTree(p->right, q->right);
}
```

#### 06. Zig-Zag Traversal

```cpp
/*
Question:
Given the root of a binary tree, return the zigzag level order traversal of its nodes' values. (i.e., from left to right, then right to left for the next level and alternate between).

Approach:
- We can use a queue to perform a level order traversal of the binary tree.
- To achieve the zigzag order, we can use a flag variable to keep track of the current direction (left to right or right to left) for each level.
- Initialize a boolean variable `ltor` to true, where true represents the left to right direction.
- While traversing each level, we store the values of the nodes in a temporary vector.
- If `ltor` is true, we push the left child first and then the right child into the queue for the next level.
- If `ltor` is false, we push the right child first and then the left child into the queue for the next level.
- After processing all the nodes in the current level, if `ltor` is false, we reverse the temporary vector to achieve the right to left direction for the next level.
- We alternate the value of `ltor` after processing each level to switch between left to right and right to left directions.
- Finally, we return the vector containing the zigzag level order traversal.

Complexity Analysis:
- Since we visit each node once and perform constant time operations for each node, the time complexity of this approach is O(N), where N is the number of nodes in the binary tree.
- The space complexity is O(M), where M is the maximum number of nodes at any level in the binary tree. In the worst case, the maximum number of nodes at any level can be N/2 (in a complete binary tree), resulting in O(N) space complexity.

Code:
*/

vector<vector<int>> zigzagLevelOrder(TreeNode* root) {
    if (!root) return {}; // Empty tree, return an empty vector

    vector<vector<int>> ans; // Vector to store the zigzag level order traversal
    queue<TreeNode*> q; // Queue for level order traversal
    q.push(root);
    bool ltor = true; // Flag variable to track the current direction (left to right or right to left)

    while (!q.empty()) {
        int n = q.size(); // Number of nodes at the current level
        vector<int> levelValues; // Temporary vector to store the values of nodes at the current level

        for (int i = 0; i < n; i++) {
            TreeNode* curr = q.front();
            q.pop();

            levelValues.push_back(curr->val);

            if (curr->left) q.push(curr->left);
            if (curr->right) q.push(curr->right);
        }

        if (!ltor) {
            reverse(levelValues.begin(), levelValues.end()); // Reverse the values to achieve right to left direction
        }

        ans.push_back(levelValues);

        ltor = !ltor; // Alternate the direction for the next level
    }

    return ans;
}
```

#### 07. Boundary Traversal

```cpp
/*
Question:
Given a Binary Tree, find its Boundary Traversal. The traversal should be in the following order:

Left boundary nodes: defined as the path from the root to the left-most node, i.e., the leaf node you could reach when you always travel preferring the left subtree over the right subtree.
Leaf nodes: All the leaf nodes except for the ones that are part of the left or right boundary.
Reverse right boundary nodes: defined as the path from the right-most node to the root. The right-most node is the leaf node you could reach when you always travel preferring the right subtree over the left subtree. Exclude the root from this as it was already included in the traversal of left boundary nodes.
Note: If the root doesn't have a left subtree or right subtree, then the root itself is the left or right boundary.

Approach:
- We can divide the boundary traversal into three parts: left boundary nodes, leaf nodes, and reverse right boundary nodes.
- To find the left boundary nodes, we can traverse the left subtree from the root to the leftmost leaf node. We add the values of the nodes to the answer vector during this traversal.
- To find the leaf nodes, we can perform a separate recursive traversal of the binary tree and add the values of the leaf nodes (excluding the ones already included in the left boundary or right boundary) to the answer vector.
- To find the reverse right boundary nodes, we can traverse the right subtree from the root to the rightmost leaf node (excluding the root). We add the values of the nodes to the answer vector during this traversal.
- Finally, we return the answer vector containing the boundary traversal.

Complexity Analysis:
- Since we visit each node once and perform constant time operations for each node, the time complexity of this approach is O(N), where N is the number of nodes in the binary tree.
- The space complexity is O(H), where H is the height of the binary tree. In the worst case, the height of the binary tree can be N, resulting in O(N) space complexity.

Code:
*/

void leftTraversal(TreeNode<int>* root, vector<int>& ans) {
    if (!root) return;
    if (!root->left && !root->right) return;

    ans.push_back(root->val);

    if (root->left)
        leftTraversal(root->left, ans);
    else
        leftTraversal(root->right, ans);
}

void leafTraversal(TreeNode<int>* root, vector<int>& ans) {
    if (!root) return;
    if (!root->left && !root->right) {
        ans.push_back(root->val);
    }
    leafTraversal(root->left, ans);
    leafTraversal(root->right, ans);
}

void rightTraversal(TreeNode<int>* root, vector<int>& ans) {
    if (!root) return;
    if (!root->left && !root->right) return;

    int temp = root->val;

    if (root->right)
        rightTraversal(root->right, ans);
    else
        rightTraversal(root->left, ans);

    ans.push_back(temp);
}

vector<int> boundaryTraversal(TreeNode<int>* root) {
    if (!root) return {};
    vector<int> ans;

    ans.push_back(root->val);
    leftTraversal(root->left, ans);
    leafTraversal(root->left, ans);
    leafTraversal(root->right, ans);
    rightTraversal(root->right, ans);

    return ans;
}
```

#### 08. Vertical Order Traversal

```cpp
/*
Question:
Given the root of a binary tree, calculate the vertical order traversal of the binary tree.
There may be multiple nodes in the same row and same column. In such a case, sort these nodes by their values.

Approach:
- We can perform a level order traversal of the binary tree while keeping track of the horizontal distance (hd) of each node from the root.
- For each node at position (row, col), its left and right children will be at positions (row + 1, col - 1) and (row + 1, col + 1) respectively.
- We can use a queue to perform the level order traversal. The queue will store pairs of (hd, node), where hd represents the horizontal distance and node represents the current node being processed.
- During the traversal, we maintain an unordered_map to store the nodes at each horizontal distance. The key in the map is the horizontal distance (hd), and the value is a vector of pairs representing the level and value of the nodes at that horizontal distance.
- After the traversal, we iterate over the keys in the map in ascending order and sort the nodes within each horizontal distance based on their levels. We then extract the values and add them to the result vector.
- Finally, we return the result vector containing the vertical order traversal.

Complexity Analysis:
- Since we visit each node once and perform constant time operations for each node, the time complexity of this approach is O(N), where N is the number of nodes in the binary tree.
- The space complexity is O(N), where N is the number of nodes in the binary tree. This space is used to store the nodes in the unordered_map during the traversal.

Code:
*/

// NOTE:- we are keeping track of levels because of the question condition but if no such condition exists, then no need of level only hd will work.

vector<vector<int>> verticalTraversal(TreeNode* root) {
    if (!root) return {};

    unordered_map<int, vector<pair<int, int>>> mp;
    int mini = 0, maxi = 0;
    queue<pair<int, TreeNode*>> q;
    q.push({0, root});

    int lvl = 0;
    while (!q.empty()) {
        int n = q.size();
        for (int i = 0; i < n; i++) {
            auto p = q.front();
            q.pop();
            TreeNode* curr = p.second;
            int hd = p.first;
            if (curr->left) {
                mini = min(mini, hd - 1);
                q.push({hd - 1, curr->left});
            }
            if (curr->right) {
                maxi = max(maxi, hd + 1);
                q.push({hd + 1, curr->right});
            }
            mp[hd].push_back({lvl, curr->val});
        }
        lvl++;
    }

    vector<vector<int>> ans;
    for (int i = mini; i <= maxi; i++) {
        sort(mp[i].begin(), mp[i].end());
        vector<int> temp;
        for (auto it : mp[i])
            temp.push_back(it.second);
        ans.push_back(temp);
    }

    return ans;
}
```

#### 09. Top View

```cpp
/*
Question:
Given a binary tree, print its top view.

Approach:
- We can perform a level order traversal of the binary tree while keeping track of the horizontal distance (hd) of each node from the root.
- For each node, if the horizontal distance is not present in the map, we add it to the map along with its value.
- Since we want to print the nodes in the order of their horizontal distance, we maintain the minimum and maximum horizontal distances (`mini` and `maxi`) during the traversal.
- Finally, we iterate over the range from `mini` to `maxi` and retrieve the corresponding values from the map, and add them to the result vector.

Complexity Analysis:
- Since we visit each node once and perform constant time operations for each node, the time complexity of this approach is O(N), where N is the number of nodes in the binary tree.
- The space complexity is O(N), where N is the number of nodes in the binary tree. This space is used to store the nodes in the map during the traversal.

Code:
*/

vector<int> getTopView(TreeNode<int> *root) {
    if (!root) return {};

    unordered_map<int, int> mp;
    int mini = 0, maxi = 0;
    queue<pair<int, TreeNode<int>*>> q;
    q.push({0, root});

    while (!q.empty()) {
        auto p = q.front();
        q.pop();
        TreeNode<int>* curr = p.second;
        int hd = p.first;
        if (curr->left) {
            mini = min(mini, hd - 1);
            q.push({hd - 1, curr->left});
        }
        if (curr->right) {
            maxi = max(maxi, hd + 1);
            q.push({hd + 1, curr->right});
        }
        if (mp.find(hd) == mp.end())
            mp[hd] = curr->data;
    }

    vector<int> ans;
    for (int i = mini; i <= maxi; i++) {
        ans.push_back(mp[i]);
    }

    return ans;
}
```

#### 10. Bottom View

```cpp
/*
Question:
Given a binary tree, print its bottom view.

Approach:
- We can perform a level order traversal of the binary tree while keeping track of the horizontal distance (hd) and the level of each node from the root.
- For each node, we update its horizontal distance and level in the map.
- Since we want to print the nodes in the order of their horizontal distance, we maintain the minimum and maximum horizontal distances (`mini` and `maxi`) during the traversal.
- Finally, we iterate over the range from `mini` to `maxi` and retrieve the corresponding values from the map, and add them to the result vector.

Complexity Analysis:
- Since we visit each node once and perform constant time operations for each node, the time complexity of this approach is O(N), where N is the number of nodes in the binary tree.
- The space complexity is O(N), where N is the number of nodes in the binary tree. This space is used to store the nodes in the map during the traversal.

Code:
*/

vector<int> getBottomView(TreeNode<int> *root) {
    if (!root) return {};

    unordered_map<int, pair<int, int>> mp;
    int mini = 0, maxi = 0;
    queue<pair<TreeNode<int>*, pair<int, int>>> q;
    q.push({root, {0, 0}});

    while (!q.empty()) {
        auto p = q.front();
        q.pop();
        TreeNode<int>* curr = p.first;
        int hd = p.second.first;
        int level = p.second.second;

        mp[hd] = {curr->data, level};
        mini = min(mini, hd);
        maxi = max(maxi, hd);

        if (curr->left) {
            q.push({curr->left, {hd - 1, level + 1}});
        }
        if (curr->right) {
            q.push({curr->right, {hd + 1, level + 1}});
        }
    }

    vector<int> ans;
    for (int i = mini; i <= maxi; i++) {
        ans.push_back(mp[i].first);
    }

    return ans;
}
```

#### 11. Left or Right View

```cpp
/*
Question: Given the root of a binary tree, imagine yourself standing on the right side of it,
return the values of the nodes you can see ordered from top to bottom.
*/

/*
Approach:
- Perform a level order traversal of the binary tree.
- For each level, keep track of the last node encountered (the rightmost node from the viewer's perspective).
- Add the value of the last node at each level to the result.

Complexity Analysis:
- Time complexity: O(N), where N is the number of nodes in the binary tree.
- Space complexity: O(M), where M is the maximum number of nodes at any level in the tree.

CODE:-
*/
vector<int> rightSideView(TreeNode* root) {
    if (!root) return {};

    vector<int> ans;
    queue<TreeNode*> q;
    q.push(root);

    while (!q.empty()) {
        int n = q.size();
        for (int i = 0; i < n; i++) {
            TreeNode* curr = q.front();
            q.pop();
            if (curr->left) {
                q.push(curr->left);
            }
            if (curr->right) {
                q.push(curr->right);
            }
            // Add only the last node of the level to the answer for right view in case of left view push only the first element
            if (i == n - 1) {
                ans.push_back(curr->val);
            }
        }
    }

    return ans;
}
```

#### 12. Symmetric Tree

```cpp
/**
 QUESTION:
 Given the root of a binary tree, check whether it is a mirror of itself
 (i.e., symmetric around its center).
 
 Example:
 Input: root = [1,2,2,3,4,4,3]
 Output: true
 */

/**
 APPROACH:
 We can solve this problem using a recursive approach.
 1. Define a helper function "isMirror" that takes two tree nodes as input.
 2. Base case:
    - If both nodes are NULL, return true.
    - If either node is NULL, return false.
 3. Check if the values of the two nodes are equal.
 4. Recursively call "isMirror" on the left and right children of the two nodes:
    - isMirror(node1->left, node2->right)
    - isMirror(node1->right, node2->left)
 5. Return the logical AND of the above two recursive calls.
 6. In the main "isSymmetric" function, return the result of calling "isMirror" on the root's left and right children.
 
 COMPLEXITY ANALYSIS:
 - The time complexity is O(N), where N is the number of nodes in the binary tree, as we need to visit all the nodes once.
 - The space complexity is O(H), where H is the height of the tree, due to the recursive function calls on the stack.
   In the worst case, the height of the tree can be equal to the number of nodes, resulting in O(N) space complexity.

CODE:-
*/

bool isMirror(TreeNode* node1, TreeNode* node2) {
    if (!node1 && !node2)
        return true;
    if (!node1 || !node2)
        return false;
    return (node1->val == node2->val) &&
           isMirror(node1->left, node2->right) &&
           isMirror(node1->right, node2->left);
}

bool isSymmetric(TreeNode* root) {
    return isMirror(root->left, root->right);
}
```

### 3. Hard

#### 01. All root to leaf paths

```cpp
/**Question:**

Write a program to print the path from the root to a given node in a binary tree. You are given a binary tree and a node value. You need to find and print the path from the root to the node.

**Approach:**

To find the path from the root to the given node, we can use a recursive function. The idea is to traverse the tree from the root and keep track of the path in a vector. If the target node is found, add the node's value to the path vector, and return true. Otherwise, recursively search for the target node in the left and right subtrees. If the target node is not found, remove the last node from the path vector before returning false.

**Complexity Analysis:**

Let N be the number of nodes in the binary tree.

- Time Complexity: The time complexity of the recursive function is O(N) as we may visit all nodes in the worst case.
- Space Complexity: The space complexity is O(N) due to the space used by the recursion stack and the path vector.

**Code:**/

bool findPath(TreeNode* root, int target, vector<int>& path) {
    if (!root) return false;

    path.push_back(root->val);

    if (root->val == target) {
        return true;
    }

    if (findPath(root->left, target, path) || findPath(root->right, target, path)) {
        return true;
    }

    path.pop_back();
    return false;
}

vector<int> getPathFromRootToNode(TreeNode* root, int target) {
    vector<int> path;
    findPath(root, target, path);
    return path;
}


```

#### 02. Lowest Common Ancestor

```cpp
/* QUESTION:

Given a binary tree, find the lowest common ancestor (LCA) of two given nodes in the tree.

According to the definition of LCA on Wikipedia: "The lowest common ancestor is defined between two nodes p and q as the lowest node in T that has both p and q as descendants (where we allow a node to be a descendant of itself)."

Example 1:
Input: root = [3,5,1,6,2,0,8,null,null,7,4], p = 5, q = 1
Output: 3
Explanation: The LCA of nodes 5 and 1 is 3.


APPROACH:

To find the lowest common ancestor (LCA) of two nodes `p` and `q` in a binary tree, we can use a recursive approach. We start from the root of the tree and check if either `p` or `q` matches the current node. If one of them matches, it means that the current node is the LCA. Otherwise, we recursively search for `p` and `q` in the left and right subtrees.

COMPLEXITY ANALYSIS:

Let `n` be the number of nodes in the binary tree.
- Time Complexity: The time complexity of this approach is O(n) since we may have to visit all nodes of the binary tree in the worst case.
- Space Complexity: The space complexity is O(h) for the recursive call stack, where `h` is the height of the binary tree. In the worst case, when the binary tree is skewed, the space complexity becomes O(n).


CODE:
*/

TreeNode* lowestCommonAncestor(TreeNode* root, TreeNode* p, TreeNode* q) {
    if (!root) return NULL;
    if (root->val == p->val || root->val == q->val) return root;

    TreeNode* lef = lowestCommonAncestor(root->left, p, q);
    TreeNode* rig = lowestCommonAncestor(root->right, p, q);

    if (!lef)
        return rig;
    if (!rig)
        return lef;
    return root;
}
```

#### 03. Max width of binary tree

```cpp
/* QUESTION:

Given the root of a binary tree, return the maximum width of the given tree.

The maximum width of a tree is the maximum width among all levels.

The width of one level is defined as the length between the end-nodes (the leftmost and rightmost non-null nodes), where the null nodes between the end-nodes that would be present in a complete binary tree extending down to that level are also counted into the length calculation.

It is guaranteed that the answer will be in the range of a 32-bit signed integer.

Example 1:
Input: root = [1,3,2,5,3,null,9]
Output: 4
Explanation: The maximum width exists in the third level with length 4 (5,3,null,9).


APPROACH:

To find the maximum width, we can perform a level-order traversal (BFS) of the binary tree while keeping track of the indices of nodes at each level. For each level, we calculate the width by finding the difference between the indices of the leftmost and rightmost non-null nodes. The maximum width among all levels will be the answer.

COMPLEXITY ANALYSIS:

Let `n` be the number of nodes in the binary tree.
- Time Complexity: The time complexity of this approach is O(n) since we need to traverse all nodes in the binary tree using BFS.
- Space Complexity: The space complexity is O(w) for the queue, where `w` is the maximum width of the binary tree at any level.

CODE:
*/

int widthOfBinaryTree(TreeNode* root) {
    if (!root) return 0;
    long long ans = 0;
    queue<pair<long long, TreeNode*>> q;
    q.push({0, root});

    while (!q.empty()) {
        int n = q.size();
        long long start = q.front().first;
        long long end = q.back().first;

        for (int i = 0; i < n; i++) {
            auto p = q.front();
            q.pop();
            // note we are doing -start because we don't need previous value
            long long index = p.first - start;
            TreeNode* curr = p.second;

            if (curr->left) q.push({2 * index + 1, curr->left});
            if (curr->right) q.push({2 * index + 2, curr->right});
        }

        ans = max(ans, end - start + 1);
    }

    return (int)ans;
}
```

#### 04. Check children sum property

```cpp
/* QUESTION:

Given a Binary Tree. Return true if, for every node X in the tree other than the leaves, its value is equal to the sum of its left subtree's value and its right subtree's value. Else return false.

An empty tree is also a Sum Tree as the sum of an empty tree can be considered to be 0. A leaf node is also considered a Sum Tree.


Example 1:
Input:
    3
  /   \    
 1     2

Output: 1
Explanation:
The sum of left subtree and right subtree is 1 + 2 = 3, which is the value of the root node.
Therefore, the given binary tree is a sum tree.


APPROACH:

To determine if a binary tree is a Sum Tree, we can perform a post-order traversal of the tree and check if each node satisfies the condition of being a Sum Tree.

For each node in the tree, we will calculate the sum of its left subtree and right subtree. If both subtrees are Sum Trees and the value of the current node is equal to the sum of its subtrees, then the current node is also a Sum Tree. Otherwise, it is not a Sum Tree.

To indicate that the current node is not a Sum Tree, we return a special value (e.g., INT_MIN) from the recursive function. If the result is INT_MIN, then the binary tree is not a Sum Tree. Otherwise, it is a Sum Tree.

COMPLEXITY ANALYSIS:

Let `n` be the number of nodes in the binary tree.
- Time Complexity: The time complexity of this approach is O(n) as we visit each node in the binary tree once during the post-order traversal.
- Space Complexity: The space complexity is O(h) due to the recursion stack, where h is the height of the binary tree.

CODE:
*/

int solve(Node* root) {
    if (!root) return 0;
    if (!root->left && !root->right) return root->data;
    
    int lef = solve(root->left);
    int rig = solve(root->right);
    
    return (lef + rig == root->data) ? 2 * root->data : INT_MIN;
}

bool isSumTree(Node* root) {
    int ans = solve(root);
    return (ans == INT_MIN) ? false : true;
}
```

#### 05. All nodes at distance K

```cpp
/* QUESTION:

Given the root of a binary tree, the value of a target node target, and an integer k, return an array of the values of all nodes that have a distance k from the target node.

You can return the answer in any order.

Example 1:
Input: root = [3,5,1,6,2,0,8,null,null,7,4], target = 5, k = 2
Output: [7,4,1]
Explanation: The nodes that are a distance 2 from the target node (with value 5) have values 7, 4, and 1.


APPROACH:

To find the nodes that are at a distance k from the target node, we can perform a two-step process:
1. First, traverse the binary tree to build a map of each node to its parent node using BFS. This map will help us later to backtrack from the target node to its ancestors.
2. Next, perform a BFS from the target node to find all nodes at a distance k from it. While doing this, we also mark visited nodes to avoid revisiting the same nodes.

COMPLEXITY ANALYSIS:

Let `n` be the number of nodes in the binary tree.
- Time Complexity: The time complexity of this approach is O(n) since we need to traverse the entire binary tree to build the parent map and perform BFS from the target node.
- Space Complexity: The space complexity is O(n) for the parent map and O(k) for the queue used in BFS. In the worst case, when k approaches n, the space complexity becomes O(n).

CODE:
*/

vector<int> distanceK(TreeNode* root, TreeNode* target, int k) {
    vector<int> ans;
    unordered_map<int, TreeNode*> parent;
    queue<TreeNode*> q;
    q.push(root);

    while (!q.empty()) {
        int si = q.size();
        for (int i = 0; i < si; i++) {
            auto top = q.front();
            q.pop();

            if (top->left) {
                parent[top->left->val] = top;
                q.push(top->left);
            }

            if (top->right) {
                parent[top->right->val] = top;
                q.push(top->right);
            }
        }
    }

    unordered_map<int, int> visited;
    q.push(target);
    while (k-- && !q.empty()) {
        int size = q.size();

        for (int i = 0; i < size; i++) {
            auto top = q.front();
            q.pop();

            visited[top->val] = 1;

            if (top->left && !visited[top->left->val]) {
                q.push(top->left);
            }

            if (top->right && !visited[top->right->val]) {
                q.push(top->right);
            }

            if (parent[top->val] && !visited[parent[top->val]->val]) {
                q.push(parent[top->val]);
            }
        }
    }

    while (!q.empty()) {
        ans.push_back(q.front()->val);
        q.pop();
    }
    return ans;
}
```

#### 06. Min time to burn binary tree

```cpp
/* QUESTION:

Given a binary tree and a node data called target. Find the minimum time required to burn the complete binary tree if the target is set on fire. It is known that in 1 second, all nodes connected to a given node get burned. That is its left child, right child, and parent.
Note: The tree contains unique values.

Example 1:
Input:
          1
        /   \
      2      3
    /  \      \
   4    5      6
       / \      \
      7   8      9
                   \
                   10

Target Node = 8
Output: 7
Explanation: If the leaf with the value 8 is set on fire:
After 1 sec: 5 is set on fire.
After 2 sec: 2, 7 are set to fire.
After 3 sec: 4, 1 are set to fire.
After 4 sec: 3 is set to fire.
After 5 sec: 6 is set to fire.
After 6 sec: 9 is set to fire.
After 7 sec: 10 is set to fire.
It takes 7s to burn the complete tree.


APPROACH:

To find the minimum time required to burn the complete binary tree, we need to perform a BFS (level-order traversal) starting from the target node. While doing BFS, we will also keep track of the parent node for each node using a hash map. The parent node will be used to traverse upward from the target node in the BFS process.

We will burn the target node and its adjacent nodes (left child, right child, and parent) one by one in each second. By the time we burn all nodes in the last level, all other nodes in the binary tree would have been burned as well.

Finally, we will count the number of seconds it took to burn the complete binary tree.

COMPLEXITY ANALYSIS:

Let `n` be the number of nodes in the binary tree.
- Time Complexity: The time complexity of this approach is O(n) since we perform a BFS starting from the target node, visiting all nodes in the binary tree once.
- Space Complexity: The space complexity is O(n) for the queue and the hash map.

CODE:
*/

void setParent(BinaryTreeNode<int>* root, unordered_map<BinaryTreeNode<int>*, BinaryTreeNode<int>*>& parent) {
    if (!root) return;
    if (root->data == start->data) s = root;

    if (root->left) parent[root->left] = root;
    if (root->right) parent[root->right] = root;

    setParent(root->left, parent);
    setParent(root->right, parent);
}

int timeToBurnTree(BinaryTreeNode<int>* root, BinaryTreeNode<int>* start) {
    unordered_map<BinaryTreeNode<int>*, BinaryTreeNode<int>*> parent;
    setParent(root, parent);

    queue<BinaryTreeNode<int>*> q;
    q.push(start);
    int time = 0;
    unordered_map<BinaryTreeNode<int>*, bool> vis;

    while (!q.empty()) {
        int n = q.size();
        for (int i = 0; i < n; i++) {
            auto curr = q.front();
            q.pop();

            if (curr->left && !vis[curr->left]) q.push(curr->left);
            if (curr->right && !vis[curr->right]) q.push(curr->right);
            if (parent[curr] && !vis[parent[curr]]) q.push(parent[curr]);
            
            vis[curr] = true;
        }
        time++;
    }
    return time - 1;
}
```

#### 07. Count nodes in complete binary tree

```cpp
/* QUESTION:

Given the root of a complete binary tree, return the number of nodes in the tree.

According to Wikipedia, every level, except possibly the last, is completely filled in a complete binary tree, and all nodes in the last level are as far left as possible. It can have between 1 and 2h nodes inclusive at the last level h.

Design an algorithm that runs in less than O(n) time complexity.


APPROACH:

To count the number of nodes in the complete binary tree efficiently, we can make use of the property of complete binary trees. Since all levels of the tree, except possibly the last level, are completely filled, we can perform binary search on the last level to find the number of nodes.

1. First, we calculate the height of the left and right subtrees starting from the root.
2. If the height of the left subtree is equal to the height of the right subtree, it means that the last level is completely filled, and the number of nodes in the tree is 2^h - 1, where h is the height of the tree.
3. If the heights are not equal, it means that the last level is not completely filled. In this case, we recursively calculate the number of nodes in the left and right subtrees and add 1 (for the root node) to get the total number of nodes in the tree.

COMPLEXITY ANALYSIS:

Let n be the number of nodes in the complete binary tree.
- Time Complexity: The time complexity of this approach is O(log^2 n), as we perform binary search on the last level, and at each step, we calculate the height of the left and right subtrees, which takes O(log n) time. We do this operation recursively, so the overall time complexity is O(log^2 n).
- Space Complexity: The space complexity is O(log n) due to the recursion stack, where n is the height of the complete binary tree.

CODE:
*/

int leftHeight(TreeNode* root) {
    int h = 1;
    while (root) {
        h++;
        root = root->left;
    }
    return h;
}

int rightHeight(TreeNode* root) {
    int h = 1;
    while (root) {
        h++;
        root = root->right;
    }
    return h;
}

int countNodes(TreeNode* root) {
    if (!root) return 0;
    int lh = leftHeight(root->left);
    int rh = rightHeight(root->right);
    if (lh == rh)
        return pow(2, lh) - 1;
    return 1 + countNodes(root->left) + countNodes(root->right);
}
```

#### 08. Construct BT from inorder and preorder

```cpp
/* QUESTION:

Given two integer arrays preorder and inorder where preorder is the preorder traversal of a binary tree and inorder is the inorder traversal of the same tree, construct and return the binary tree.

APPROACH:

The preorder traversal follows the root-left-right order, while the inorder traversal follows the left-root-right order. Based on these two traversals, we can construct the binary tree recursively.

1. The first element in the preorder traversal array is the root of the binary tree.
2. We can find the position of the root in the inorder traversal array. All the elements to the left of this position will be in the left subtree, and all the elements to the right will be in the right subtree.
3. Recursively, we can build the left and right subtrees using the corresponding portions of the preorder and inorder traversal arrays.
4. The recursive function takes the index of the current element in the preorder traversal array, the starting and ending indices of the current portion in the inorder traversal array, and the preorder and inorder traversal arrays as inputs.
5. In each recursive call, we create a new node with the value of the current element in the preorder traversal array and determine its left and right subtrees by calling the recursive function on the corresponding portions of the inorder and preorder traversal arrays.
6. The base case is when the starting index is greater than the ending index, indicating an empty portion of the tree. In this case, we return NULL.
7. Finally, we return the root of the constructed binary tree.

COMPLEXITY ANALYSIS:

Let n be the number of nodes in the binary tree.
- Time Complexity: The time complexity of this approach is O(n), as we visit each node once.
- Space Complexity: The space complexity is O(n) for the recursive call stack.

CODE:
*/

TreeNode* solve(int i, int ins, int ine, vector<int>& preorder, vector<int>& inorder) {
    if (i >= preorder.size() || ins > ine) return NULL;

    int loc = -1;
    for (int j = ins; j <= ine; j++) {
        if (inorder[j] == preorder[i])
            loc = j;
    }
    TreeNode* root = new TreeNode(preorder[i]);
    root->left = solve(i + 1, ins, loc - 1, preorder, inorder);
    // Note: the index of the right child in preorder is the number of nodes in the left subtree + 1
    root->right = solve(i + (loc - ins + 1), loc + 1, ine, preorder, inorder);

    return root;
}

TreeNode* buildTree(vector<int>& preorder, vector<int>& inorder) {
    int n = inorder.size();
    return solve(0, 0, n - 1, preorder, inorder);
}
```

#### 09. Construct BT from inorder and postorder

```cpp
/* QUESTION:

Given two integer arrays inorder and postorder where inorder is the inorder traversal of a binary tree and postorder is the postorder traversal of the same tree, construct and return the binary tree.

APPROACH:

The postorder traversal follows the left-right-root order, while the inorder traversal follows the left-root-right order. Based on these two traversals, we can construct the binary tree recursively.

1. The last element in the postorder traversal array is the root of the binary tree.
2. We can find the position of the root in the inorder traversal array. All the elements to the left of this position will be in the left subtree, and all the elements to the right will be in the right subtree.
3. Recursively, we can build the left and right subtrees using the corresponding portions of the inorder and postorder traversal arrays.
4. The recursive function takes the index of the current element in the postorder traversal array, the starting and ending indices of the current portion in the inorder traversal array, and the inorder and postorder traversal arrays as inputs.
5. In each recursive call, we create a new node with the value of the current element in the postorder traversal array and determine its left and right subtrees by calling the recursive function on the corresponding portions of the inorder and postorder traversal arrays.
6. The base case is when the starting index is greater than the ending index, indicating an empty portion of the tree. In this case, we return NULL.
7. Finally, we return the root of the constructed binary tree.

COMPLEXITY ANALYSIS:

Let n be the number of nodes in the binary tree.
- Time Complexity: The time complexity of this approach is O(n), as we visit each node once.
- Space Complexity: The space complexity is O(n) for the recursive call stack.

CODE:
*/

TreeNode* solve(int pi, int ins, int ine, vector<int>& inorder, vector<int>& postorder) {
    if (pi < 0 || ins > ine) return NULL;

    int loc = -1;
    for (int i = ins; i <= ine; i++) {
        if (inorder[i] == postorder[pi])
            loc = i;
    }

    TreeNode* root = new TreeNode(postorder[pi]);
    root->right = solve(pi - 1, loc + 1, ine, inorder, postorder);
    root->left = solve(pi - (ine - loc + 1), ins, loc - 1, inorder, postorder);

    return root;
}

TreeNode* buildTree(vector<int>& inorder, vector<int>& postorder) {
    int n = inorder.size();
    return solve(n - 1, 0, n - 1, inorder, postorder);
}
```

#### 11. Morris Preorder Traversal

```cpp
/* QUESTION:

Given a binary tree, find the preorder traversal of the tree without using extra space.

APPROACH:

We can achieve a non-recursive preorder traversal without using extra space by modifying the binary tree itself.

1. We start with the current node as the root.
2. While the current node is not NULL, we do the following:
   - If the current node does not have a left child, we visit the current node and move to its right child.
   - If the current node has a left child, we find the rightmost node of its left subtree.
     - If the rightmost node does not have a right child, we visit the current node, make the right child of the rightmost node point to the current node, and move to the left child.
     - If the rightmost node already has a right child (which points back to the current node), we reset the right child to NULL, visit the current node, and move to its right child.
3. We repeat this process until we have visited all the nodes in the tree.
4. Finally, we return the result vector containing the preorder traversal.

COMPLEXITY ANALYSIS:

Let n be the number of nodes in the binary tree.
- Time Complexity: The time complexity of this approach is O(n) since we visit each node once.
- Space Complexity: The space complexity is O(1) since we don't use any extra space.

CODE:
*/

vector<int> preOrder(Node* root) {
    vector<int> ans;
    Node* curr = root;

    while (curr) {
        if (!curr->left) {
            ans.push_back(curr->data);
            curr = curr->right;
        } else {
            Node* rightmost = curr->left;
            while (rightmost->right && rightmost->right != curr)
                rightmost = rightmost->right;

            if (!rightmost->right) {
                ans.push_back(curr->data);
                rightmost->right = curr;
                curr = curr->left;
            } else {
                rightmost->right = NULL;
                curr = curr->right;
            }
        }
    }

    return ans;
}
```

#### 12. Morris Inorder Traversal

```cpp
/* QUESTION:

Given a binary tree, find the inorder traversal of the tree without using extra space.

APPROACH:

We can achieve a non-recursive inorder traversal without using extra space by modifying the binary tree itself.

1. We start with the current node as the root.
2. While the current node is not NULL, we do the following:
   - If the current node does not have a left child, we visit the current node and move to its right child.
   - If the current node has a left child, we find the rightmost node of its left subtree.
     - If the rightmost node does not have a right child, we make the right child point to the current node and move to the left child.
     - If the rightmost node already has a right child (which points back to the current node), we reset the right child to NULL, visit the current node, and move to its right child.
3. We repeat this process until we have visited all the nodes in the tree.
4. Finally, we return the result vector containing the inorder traversal.

COMPLEXITY ANALYSIS:

Let n be the number of nodes in the binary tree.
- Time Complexity: The time complexity of this approach is O(n) since we visit each node once.
- Space Complexity: The space complexity is O(1) since we don't use any extra space.

CODE:
*/

vector<int> inOrder(Node* root) {
    vector<int> ans;
    Node* curr = root;

    while (curr) {
        if (!curr->left) {
            ans.push_back(curr->data);
            curr = curr->right;
        } else {
            Node* rightmost = curr->left;
            while (rightmost->right && rightmost->right != curr)
                rightmost = rightmost->right;

            if (!rightmost->right) {
                rightmost->right = curr;
                curr = curr->left;
            } else {
                ans.push_back(curr->data);
                rightmost->right = NULL;
                curr = curr->right;
            }
        }
    }

    return ans;
}
```

#### 13. Flatten Binary Tree

```cpp
/* QUESTION:

Given the root of a binary tree, flatten the tree into a "linked list".

APPROACH:

To flatten the binary tree into a linked list, we can modify the tree in-place using a modified preorder traversal.

1. We start with the current node as the root.
2. While the current node is not NULL, we do the following:
   - If the current node has a left child, we find the rightmost node of its left subtree.
     - We make the right child of the rightmost node point to the right child of the current node.
     - We set the left child of the current node to NULL.
     - We set the right child of the current node to its left child.
   - We move to the right child of the current node.
3. We repeat this process until we have visited all the nodes in the tree.

COMPLEXITY ANALYSIS:

Let n be the number of nodes in the binary tree.
- Time Complexity: The time complexity of this approach is O(n) since we visit each node once.
- Space Complexity: The space complexity is O(1) since we don't use any extra space.

CODE:
*/

void flatten(TreeNode* root) {
    TreeNode* curr = root;

    while (curr) {
        if (curr->left) {
            TreeNode* temp = curr->left;
            while (temp->right)
                temp = temp->right;

            temp->right = curr->right;
            curr->left = NULL;
            curr->right = curr->left;
        }
        curr = curr->right;
    }
}
```

#### 14. Serialize and Deserialize

```cpp
/* QUESTION:

Serialization is the process of converting a data structure or object into a sequence of bits so that it can be stored in a file or memory buffer, or transmitted across a network connection link to be reconstructed later in the same or another computer environment.

Design an algorithm to serialize and deserialize a binary tree. There is no restriction on how your serialization/deserialization algorithm should work. You just need to ensure that a binary tree can be serialized to a string and this string can be deserialized to the original tree structure.

APPROACH:

To serialize the binary tree, we can perform a preorder traversal of the tree and append the node values to a string, separating them by a delimiter.

To deserialize the string back to the original tree structure, we can use a stringstream to split the string by the delimiter and recursively build the tree.

1. For serialization:
   - If the current node is NULL, we append "N," to the string.
   - Otherwise, we append the node value followed by a delimiter "," to the string.
   - We then recursively serialize the left and right subtrees.

2. For deserialization:
   - If the current string token is "N," indicating a NULL node, we return NULL.
   - Otherwise, we convert the string token to an integer and create a new TreeNode with the value.
   - We then recursively deserialize the left and right subtrees.

COMPLEXITY ANALYSIS:

Let n be the number of nodes in the binary tree.
- Time Complexity:
  - Serialization: O(n) - We visit each node once during the serialization process.
  - Deserialization: O(n) - We process each string token once during the deserialization process.
- Space Complexity: O(n) - The space required for the serialized string and the recursion stack.

CODE:
*/

void serialize(TreeNode* root, string& serialized) {
    if (!root) {
        serialized += "N,";
        return;
    }
    serialized += to_string(root->val) + ",";
    serialize(root->left, serialized);
    serialize(root->right, serialized);
}

string serialize(TreeNode* root) {
    string serialized;
    serialize(root, serialized);
    return serialized;
}

TreeNode* deserialize(stringstream& ss) {
    string token;
    getline(ss, token, ',');
    if (token == "N")
        return nullptr;
    TreeNode* root = new TreeNode(stoi(token));
    root->left = deserialize(ss);
    root->right = deserialize(ss);
    return root;
}

TreeNode* deserialize(string data) {
    stringstream ss(data);
    return deserialize(ss);
}
```


## 12. Binary Search Trees

### 1. Concept

#### 01. Intro to BST

```cpp
/**Question:**

Given an array `order`, which represents the inorder traversal of a binary search tree (BST), the task is to check if it's valid or not.

**Approach:**

A binary search tree is considered valid if its inorder traversal is in non-decreasing order. We can simply iterate through the `order` array and check if each element is smaller than the next element. If we find any element that is greater than or equal to the next element, the BST is not valid, and we return `false`. Otherwise, we return `true`.

**Complexity Analysis:**

Let's analyze the time and space complexity of our approach:

- Time Complexity: O(N)
  - In the worst case, we need to iterate through the entire `order` array once, where N is the number of elements in the array.

- Space Complexity: O(1)
  - We are not using any additional space that grows with the input size, so the space complexity is constant.

**Code:**/


bool isValidBST(vector<int> &order) {
    for (int i = 1; i < order.size(); i++) {
        if (order[i - 1] >= order[i]) {
            return false;
        }
    }
    return true;
}
```

#### 02. Search in BST

```cpp
/**Question:**

You are given the root of a binary search tree (BST) and an integer `val`. You need to find the node in the BST whose value equals `val` and return the subtree rooted with that node. If such a node does not exist, return `NULL`.

**Approach:**

Since the given binary tree is a binary search tree, we can utilize its property to efficiently find the node with the value `val`. We start from the root and compare its value with `val`. If the current node's value is equal to `val`, we return the current node as it is the node we are looking for. If the current node's value is greater than `val`, we need to search in the left subtree because all nodes in the left subtree have smaller values. Similarly, if the current node's value is smaller than `val`, we need to search in the right subtree. We recursively perform this process until we find the desired node or reach a leaf node (where the node is not present).

**Complexity Analysis:**

Let's analyze the time and space complexity of our approach:

- Time Complexity: O(log N) on average for balanced BST, O(N) in the worst case for skewed BST.
  - In a balanced binary search tree, each level reduces the search space by half, so the time complexity is logarithmic. However, in the worst case, the BST can be skewed, and we may need to traverse all nodes in one path, leading to linear time complexity.

- Space Complexity: O(H), where H is the height of the BST.
  - The space complexity is determined by the recursion stack. In the average case, the height of a balanced BST is logarithmic, resulting in a logarithmic space complexity. In the worst case, when the tree is skewed, the height is N, resulting in a space complexity of O(N).

**Code:**/


TreeNode* searchBST(TreeNode* root, int val) {
    if (!root) return NULL;
    if (root->val == val) return root;
    if (root->val > val) return searchBST(root->left, val);
    else return searchBST(root->right, val);
}
```

#### 03. Minimum value in BST

```cpp
/**QUESTION:**

Given a Binary Search Tree (BST), find the minimum value in it.

Example:


    8
   / 
  5
 / \
3   6 


BST for the given input looks like the above. The minimum value in this BST is `3`.

**APPROACH:**

To find the minimum value in a BST, we can traverse the left child nodes until we reach the leftmost leaf node, which will have the minimum value.

**COMPLEXITY ANALYSIS:**

Let 'n' be the number of nodes in the BST.

- Time Complexity: The time complexity of finding the minimum value in a BST is O(h), where 'h' is the height of the BST. In the worst case, the height of a skewed BST could be 'n', but in a balanced BST, the height is log(n), making the average time complexity O(log n).
- Space Complexity: The space complexity is O(1) as we are not using any extra space.

**CODE:**/

int minVal(Node* root) {
    if (!root) return -1;
    while (root->left)
        root = root->left;
    return root->data;	
}
```

### 2. Practice Problems

#### 01. Ceil in BST

```cpp
/**QUESTION:**

Given a Binary Search Tree (BST) and a number `X`, find the Ceil of `X`. Ceil(X) is a number that is either equal to `X` or is immediately greater than `X` in the BST.

If the Ceil of `X` could not be found, return `-1`.

**Example 1:**

Input:

      5
    /   \
   1     7
    \
     2 
      \
       3
X = 3

Output: 3

Explanation: We find 3 in the BST, so the ceil of 3 is 3.

**APPROACH:**

To find the Ceil of a given number `X`, we can perform a traversal of the BST and keep track of the node with the smallest value that is greater than or equal to `X`. 
We can use a recursive function to traverse the BST while updating the answer (`ans`) whenever we find a node with a greater value than `X`. If we find an exact match for `X`, we can directly set `ans` to `X`.

**COMPLEXITY ANALYSIS:**

The time complexity of this approach is O(h), where `h` is the height of the BST. In the worst case, the height of the BST can be `N` (for a skewed tree), where `N` is the number of nodes in the BST. 
In the average case, the height is usually log(N) for a balanced BST.

The space complexity is O(1) since we are using a constant amount of extra space (variables) to store the intermediate results.

**CODE:**/


void solve(Node* root, int x, int& ans) {
    if (!root) return;
    if (root->data == x) {
        ans = root->data;
        return;
    } 
    if (root->data > x) {
        ans = root->data;
        return solve(root->left, x, ans);
    }
    return solve(root->right, x, ans);
}

int findCeil(Node* root, int input) {
    if (root == NULL) return -1;
    int ans = -1;
    solve(root, input, ans);
    return ans;
}```

#### 02. Floor in BST

```cpp
// QUESTION:
// Given a Binary Search Tree (BST) with `n` number of nodes and a value `x`, find the greatest value node of the BST which is smaller than or equal to `x`.
// Note: If `x` is smaller than the smallest node of the BST, then return -1.

// APPROACH:
// To find the floor of `x` in the BST, we can perform a recursive traversal of the tree starting from the root. While traversing, we compare the value of the current node with `x` to find the largest value in the tree that is smaller than or equal to `x`. We update the `ans` variable with the current node's value if it is smaller than or equal to `x` and continue the traversal in the left or right subtree.

// Complexity Analysis
// Time complexity: O(h), where h is the height of the BST. In the worst case, the function needs to traverse the entire height of the BST.
// Space complexity: O(1), as the function uses a single integer variable (`ans`) to store the result.

// CODE:-

int findFloor(Node* root, int x) {
    if (!root) return -1;
    int ans = -1;
    while (root) {
        if (root->data == x) {
            ans = root->data;
            break;
        } else if (root->data < x) {
            ans = root->data;
            root = root->right;
        } else {
            root = root->left;
        }
    }
    return ans;
}


```

#### 03. Insert into BST

```cpp
/*
Question:
You are given the root node of a binary search tree (BST) and a value to insert into the tree. Return the root node of the BST after the insertion. It is guaranteed that the new value does not exist in the original BST.

Notice that there may exist multiple valid ways for the insertion, as long as the tree remains a BST after insertion. You can return any of them.

Example 1:
Input: root = [4,2,7,1,3], val = 5
Output: [4,2,7,1,3,5]
*/

/*
Approach:
1. To insert a value 'val' into the BST, we start from the root node and traverse down the tree to find the appropriate position for insertion.
2. If the BST is empty (i.e., root is null), we create a new node with value 'val' and make it the root of the BST.
3. If the value of the current node is less than 'val', we move to the right subtree, as the value to be inserted will be greater than the current node.
4. If the value of the current node is greater than or equal to 'val', we move to the left subtree, as the value to be inserted will be less than or equal to the current node.
5. We continue this process of traversing down the tree until we reach a leaf node where we can insert the new value 'val'.

Complexity Analysis
Time complexity: O(h), where h is the height of the BST. In the worst case, the function needs to traverse the entire height of the BST to find the appropriate position for insertion.
Space complexity: O(h), where h is the height of the BST. In the worst case, the function may have to traverse the entire height of the BST, leading to h recursive calls in the call stack.

CODE:-

*/

TreeNode* insertIntoBST(TreeNode* root, int val) {
    if (!root) return new TreeNode(val);
    if (root->val < val) root->right = insertIntoBST(root->right, val); 
    else root->left =  insertIntoBST(root->left, val);
    return root;
}
```

#### 04. Delete from BST

```cpp
/*
Question:
Given a root node reference of a BST and a key, delete the node with the given key in the BST. Return the root node reference (possibly updated) of the BST.

Basically, the deletion can be divided into two stages:

1. Search for a node to remove.
2. If the node is found, delete the node.

Approach:
To delete a node with a given key from the BST, we need to search for the node first. If the node is found, there are three possible cases:
1. The node to be deleted is a leaf node (no children).
2. The node to be deleted has only one child (left or right child).
3. The node to be deleted has both left and right children.

For the first case, we simply remove the node from the tree and return NULL as the new root.
For the second case, we return the non-NULL child of the node to be deleted as the new root.
For the third case, we find the maximum value node in the left subtree of the node to be deleted (the rightmost node of the left subtree), copy its value to the node to be deleted, and then recursively delete the maximum value node in the left subtree.

Example:
Input: root = [5,3,6,2,4,null,7], key = 3
Output: [5,4,6,2,null,null,7]
*/

// Time Complexity: O(log n) on average, O(n) in the worst case, where n is the number of nodes in the BST.
// The time complexity of the delete operation in a BST depends on the height of the tree, which is log n on average for a balanced BST. However, in the worst case, when the BST is skewed (all nodes have only one child), the time complexity becomes O(n).

// Space Complexity: O(log n) on average, O(n) in the worst case.
// The space complexity is determined by the recursion stack during the delete operation. In the average case, the maximum recursion depth is log n for a balanced BST. In the worst case, when the BST is skewed, the recursion depth becomes n.

// CODE:-

TreeNode* deleteNode(TreeNode* root, int key) {
    if (!root) return NULL;
    if (root->val == key) {
        if (!root->left && !root->right) return NULL; // Case: Node to be deleted is a leaf node
        if (!root->left || !root->right) return root->left ? root->left : root->right; // Case: Node to be deleted has only one child
        TreeNode* temp = root->left; // Case: Node to be deleted has both left and right children
        while (temp->right != NULL) temp = temp->right;
        root->val = temp->val;
        root->left = deleteNode(root->left, temp->val); // Delete the node that was copied into the current node
    } 
    if (root->val < key) root->right = deleteNode(root->right, key);
    root->left = deleteNode(root->left, key);
    return root;
}
```

#### 05. Kth smallest element in BST

```cpp
/*
Question:
Given the root of a binary search tree, and an integer k, return the kth smallest value (1-indexed) of all the values of the nodes in the tree.

Example:
Input: root = [3,1,4,null,2], k = 1
Output: 1

Approach:
To find the kth smallest value in a binary search tree (BST), we can perform an in-order traversal of the BST and keep track of the count of nodes visited so far. When the count becomes equal to k, we have found the kth smallest value.

1. Perform in-order traversal of the BST.
2. While traversing, keep track of the count of nodes visited and compare it with k.
3. When count becomes equal to k, store the value of the current node as the answer.

Example:
Consider the BST [3, 1, 4, null, 2].

          3
         / \
        1   4
         \
          2

In-order traversal of this BST gives: 1, 2, 3, 4. The 1st smallest value is 1, 2nd smallest value is 2, 3rd smallest value is 3, and so on.

Time Complexity: O(log n + k)
- The in-order traversal of a balanced BST takes O(log n) time on average.
- Finding the kth smallest value takes O(k) time in the worst case when k is close to n (the number of nodes in the BST).
- In the worst case, the total time complexity becomes O(log n + k).

Space Complexity: O(log n)
- The space complexity is determined by the recursion stack during the in-order traversal, which has a maximum depth of log n for a balanced BST.

CODE:-

*/

void inorder(TreeNode* root, int k, int& cnt, int& ans) {
    if (!root) return;
    inorder(root->left, k, cnt, ans);
    cnt++;
    if (cnt == k) {
        ans = root->val;
        return;
    }
    inorder(root->right, k, cnt, ans);
}

int kthSmallest(TreeNode* root, int k) {
    int ans = -1, cnt = 0;
    inorder(root, k, cnt, ans);
    return ans;
}
```

#### 06. Validate BST

```cpp
/*
Question:
Given the root of a binary tree, determine if it is a valid binary search tree (BST).

A valid BST is defined as follows:
- The left subtree of a node contains only nodes with keys less than the node's key.
- The right subtree of a node contains only nodes with keys greater than the node's key.
- Both the left and right subtrees must also be binary search trees.

Example:
Input: root = [5,1,4,null,null,3,6]
Output: false
Explanation: The root node's value is 5 but its right child's value is 4.

Approach:
- Initialize the range with LONG_MIN and LONG_MAX values.
- Now, if a node->val is out of the range then it's not a BST
- And, then check for the left and right subtrees with modified range 

Time Complexity: O(n)
- The in-order traversal visits each node exactly once, where n is the number of nodes in the binary tree.

Space Complexity: O(h)
- The space complexity is determined by the recursion stack during the in-order traversal, where h is the height of the binary tree.
- In the worst case, the height of the binary tree can be n for a skewed tree, so the space complexity becomes O(n).
- However, for a balanced BST, the height is log n, so the space complexity becomes O(log n).

*/

bool solve(TreeNode* root, long low, long high){
    if(!root) return true;
    if(root->val >= high || root->val <= low) return false;
    return solve(root->left,low,(long)root->val) && solve(root->right,(long)root->val,high); 
}

bool isValidBST(TreeNode* root) {
    if(!root) return true;
    return solve(root,LONG_MIN,LONG_MAX);
}
```

#### 07. LCA in BST

```cpp
/*
Question:
Given a binary search tree (BST), find the lowest common ancestor (LCA) node of two given nodes in the BST.

According to the definition of LCA on Wikipedia: “The lowest common ancestor is defined between two nodes p and q as the lowest node in T that has both p and q as descendants (where we allow a node to be a descendant of itself).”

Example:
Input: root = [6,2,8,0,4,7,9,null,null,3,5], p = 2, q = 8
Output: 6
Explanation: The LCA of nodes 2 and 8 is 6.

Approach:
- Traverse the BST from the root.
- If both the nodes p and q are smaller than the current node's value, then the LCA must be in the left subtree. So, recursively call the function on the left subtree.
- If both the nodes p and q are greater than the current node's value, then the LCA must be in the right subtree. So, recursively call the function on the right subtree.
- If the current node's value is between the values of nodes p and q, then the current node is the LCA.

Time Complexity: O(h)
- h is the height of the BST.
- In the worst case, the height of the BST can be n for a skewed tree, so the time complexity becomes O(n).
- However, for a balanced BST, the height is log n, so the time complexity becomes O(log n).

Space Complexity: O(h)
- The space complexity is determined by the recursion stack during the function call.
- In the worst case, the height of the BST can be n for a skewed tree, so the space complexity becomes O(n).
- However, for a balanced BST, the height is log n, so the space complexity becomes O(log n).
*/

TreeNode* lowestCommonAncestor(TreeNode* root, TreeNode* p, TreeNode* q) {
    if ((p->val < root->val) && (q->val < root->val)) {
        return lowestCommonAncestor(root->left, p, q);
    }
    if ((p->val > root->val) && (q->val > root->val)) {
        return lowestCommonAncestor(root->right, p, q);
    }
    return root;
}
```

#### 08. Build BST from Preorder Traversal

```cpp
/*
Question:
Given an array of integers preorder, which represents the preorder traversal of a BST (i.e., binary search tree), construct the tree and return its root.

It is guaranteed that there is always possible to find a binary search tree with the given requirements for the given test cases.

A binary search tree is a binary tree where for every node, any descendant of Node.left has a value strictly less than Node.val, and any descendant of Node.right has a value strictly greater than Node.val.

A preorder traversal of a binary tree displays the value of the node first, then traverses Node.left, then traverses Node.right.

Example:
Input: preorder = [8,5,1,7,10,12]
Output: [8,5,10,1,7,null,12]

Approach:
- The first element of the preorder traversal is the root of the BST.
- We start with the first element of the preorder traversal and recursively build the BST as follows:
    - If the current element is greater than the previous element, it must be the right child of the previous element. We build the right subtree of the previous element using this information and recursively move forward in the preorder array.
    - If the current element is smaller than the previous element, it must be a left child of one of the previous elements. We keep on traversing the preorder array until we find an element greater than the current element. This element will be the right child of one of the ancestors of the current element.

Time Complexity: O(n)
- In the worst case, we might need to traverse the entire preorder array to construct the BST.

Space Complexity: O(h)
- The space complexity is determined by the recursion stack during the function call.
- In the worst case, the height of the BST can be n for a skewed tree, so the space complexity becomes O(n).
- However, for a balanced BST, the height is log n, so the space complexity becomes O(log n).
*/

TreeNode* solve(int& index, vector<int>& pre, int bound) {
    if (index >= pre.size() || pre[index] > bound) {
        return NULL;
    }
    TreeNode* root = new TreeNode(pre[index++]);
    root->left = solve(index, pre, root->val);
    root->right = solve(index, pre, bound);
    return root;
}

TreeNode* bstFromPreorder(vector<int>& preorder) {
    int i = 0;
    return solve(i, preorder, INT_MAX);
}
```

#### 09. BST Iterator

```cpp
/*
Question:
Implement the BSTIterator class that represents an iterator over the in-order traversal of a binary search tree (BST):

BSTIterator(TreeNode root) Initializes an object of the BSTIterator class. The root of the BST is given as part of the constructor. The pointer should be initialized to a non-existent number smaller than any element in the BST.

boolean hasNext() Returns true if there exists a number in the traversal to the right of the pointer, otherwise returns false.

int next() Moves the pointer to the right, then returns the number at the pointer.

Approach:
- We are using a stack to keep track of the nodes during the in-order traversal of the BST.
- In the constructor, we initialize the stack by pushing all the leftmost nodes in the BST to the stack.
- The next() function returns the top element of the stack (which will be the next smallest element in the BST) and pops it from the stack.
- If the node has a right child, we push all the leftmost nodes in the right subtree to the stack before returning the node's value.
- The hasNext() function simply checks if the stack is empty or not.

Time Complexity:
- The constructor takes O(h) time, where h is the height of the BST, as it traverses the leftmost path in the BST.
- The next() and hasNext() functions take O(1) time as they only perform stack operations.

Space Complexity:
- The space complexity is O(h), where h is the height of the BST, as the stack stores the nodes in the leftmost path of the BST.

*/

stack<TreeNode*> st;

BSTIterator(TreeNode* root) {
    pushLeft(root);
}

void pushLeft(TreeNode* root) {
    while (root) {
        st.push(root);
        root = root->left;
    }
}

int next() {
    TreeNode* ans = st.top();
    st.pop();
    if (ans->right) {
        pushLeft(ans->right);
    }
    return ans->val;
}

bool hasNext() {
    return (!st.empty());
}
```

#### 10. Two Sum in BST

```cpp
/*
Question:
Given the root of a binary search tree and an integer k, return true if there exist two elements in the BST such that their sum is equal to k, or false otherwise.

Explanation:
- We are using two stacks, one for the left traversal and one for the right traversal of the BST.
- The next() function returns the next smallest element in the BST by popping the top element from the left stack and pushing all the leftmost nodes in its right subtree to the stack.
- The before() function returns the next largest element in the BST by popping the top element from the right stack and pushing all the rightmost nodes in its left subtree to the stack.
- We use the two pointer approach with the next() and before() functions to find the pair of elements in the BST whose sum is equal to k.

Time Complexity:
- The findTarget() function uses two pointers (one for the left and one for the right traversal of the BST) and performs a two pointer traversal of the BST, taking O(n) time, where n is the number of nodes in the BST.
- The next() and before() functions take O(h) time each, where h is the height of the BST, as they traverse the leftmost and rightmost paths in the BST.

Space Complexity:
- The space complexity is O(h), where h is the height of the BST, as the stacks store the nodes in the leftmost and rightmost paths of the BST.

*/

stack<TreeNode*> stl;
stack<TreeNode*> str;

void pushLeft(TreeNode* root) {
    while (root) {
        stl.push(root);
        root = root->left;
    }
}

void pushRight(TreeNode* root) {
    while (root) {
        str.push(root);
        root = root->right;
    }
}

int next() {
    if (stl.empty()) return 1e9;
    TreeNode* ans = stl.top();
    stl.pop();
    if (ans->right) {
        pushLeft(ans->right);
    }
    return ans->val;
}

int before() {
    if (str.empty()) return 1e9;
    TreeNode* ans = str.top();
    str.pop();
    if (ans->left) {
        pushRight(ans->left);
    }
    return ans->val;
}

bool findTarget(TreeNode* root, int k) {
    pushLeft(root);
    pushRight(root);

    int l = next();
    int r = before();
    while (l < r) {
        if (l == 1e9 || r == 1e9) return false;
        if (l + r == k) return true;
        else if (l + r < k) l = next();
        else r = before();
    }

    return false;
}
```

#### 11. Recover BST

```cpp
/*
Question:
You are given the root of a binary search tree (BST), where the values of exactly two nodes of the tree were swapped by mistake. Recover the tree without changing its structure.

Explanation:
- We perform an in-order traversal of the BST to find the two nodes that are swapped.
- During the in-order traversal, we keep track of the previous node and compare it with the current node. If the current node is less than the previous node, then we have found the two swapped nodes.
- We swap the values of the two nodes to recover the BST.

Time Complexity:
- The in-order traversal takes O(n) time, where n is the number of nodes in the BST.

Space Complexity:
- The space complexity is O(h), where h is the height of the BST, as the recursion stack stores the nodes in the leftmost path of the BST.

*/

TreeNode* prev = NULL;
TreeNode* first = NULL;
TreeNode* last = NULL;

void traversal(TreeNode* root) {
    if (!root) return;
    traversal(root->left);
    if (prev && root->val < prev->val) {
        if (!first)
            first = prev;
        last = root;
    }
    prev = root;
    traversal(root->right);
}

void recoverTree(TreeNode* root) {
    if (!root) return;
    traversal(root);
    int temp = first->val;
    first->val = last->val;
    last->val = temp;
}
```

#### 12. Largest BST in Binary Tree

```cpp
/*
Question:
Given a binary tree. Find the size of its largest subtree that is a Binary Search Tree.

Explanation:
- We use a recursive function to traverse the binary tree in a bottom-up manner.
- At each node, we check if the left and right subtrees are binary search trees.
- If the current node satisfies the binary search tree condition (i.e., the value of the current node is greater than the maximum value in the left subtree and less than the minimum value in the right subtree), then we update the size of the largest subtree.
- We return a triplet containing the size of the subtree, the minimum value in the subtree, and the maximum value in the subtree.

Time Complexity:
- The recursive function visits each node once, so the time complexity is O(n), where n is the number of nodes in the binary tree.

Space Complexity:
- The space complexity is O(h), where h is the height of the binary tree, as the recursion stack stores the nodes in the path from the root to the deepest leaf node.

*/

typedef pair<int,pair<int,int>> triplet;

triplet solve(Node* root) {
    if (!root) return {0, {INT_MAX, INT_MIN}};
    auto lef = solve(root->left);
    auto rig = solve(root->right);
    if (lef.second.second < root->data && root->data < rig.second.first)
        return {lef.first + rig.first + 1, {min(lef.second.first, root->data), max(rig.second.second, root->data)}};
    // here we are returning such values so that it bst condition doesn't satisfy upwards
    return {max(lef.first, rig.first), {INT_MIN, INT_MAX}};
}

int largestBst(Node *root) {
    auto ans = solve(root);
    return ans.first;
}
```


## 13. Graphs

### 1. Learning

#### 01. Count the number of graphs

```cpp
/*Question:-

Count the number of undirected graphs that can be formed with n vertices.

Approach:-
- calculate the number of edges with formula n*n-1/2
- return pow(2,edges) 

Complexity Analysis:-

Time Complexity = O(1)
Space Complexity = O(1)
*/

int countingGraphs(int n)
{
    int edges = (n*(n-1))/2;
    return pow(2,edges);
}```

#### 02. Graph Representation

```cpp
/*
Question:
Given the adjacency matrix representation of an undirected graph, your task is to return the adjacency list of the graph where each adjacency list contains the vertex itself at the first position and then all its adjacent nodes.

Explanation:
- We initialize an empty adjacency list vector of vectors.
- For each vertex in the graph, we add the vertex itself as the first element of its adjacency list.
- Then, for each edge (u, v) in the graph, we add v to the adjacency list of u and u to the adjacency list of v.
- Finally, we return the adjacency list.

Time Complexity:
- The time complexity is O(m), where m is the number of edges in the graph, as we iterate through each edge once.

Space Complexity:
- The space complexity is O(n + 2 * m), where n is the number of vertices and 2 * m is the total number of elements in all adjacency lists, as each edge is represented twice (once in the adjacency list of u and once in the adjacency list of v).

*/

vector<vector<int>> printAdjacency(int n, int m, vector<vector<int>>& edges) {
    vector<vector<int>> adj(n);
    for (int i = 0; i < n; i++) {
        adj[i].push_back(i);
    }
    for (auto e : edges) {
        adj[e[0]].push_back(e[1]);
        adj[e[1]].push_back(e[0]);
    }
    return adj;
}
```

#### 03. BFS

```cpp
/*
Question:
Given a directed graph, perform Breadth First Traversal (BFS) of the graph starting from vertex 0 and visit all the nodes directly or indirectly connected to Node 0.

Explanation:
- We initialize an empty vector 'ans' to store the BFS traversal.
- We also initialize a vector 'vis' to keep track of visited nodes, initialized with 'false' for all nodes.
- We use a queue 'q' to perform BFS. We start by pushing vertex 0 into the queue and mark it as visited.
- While the queue is not empty, we pop the front element and add it to the 'ans' vector.
- For each adjacent vertex of the current node, if it has not been visited, we push it into the queue and mark it as visited.
- We continue this process until the queue becomes empty and all connected nodes are visited.
- Finally, we return the 'ans' vector containing the BFS traversal.

Time Complexity:
- The time complexity is O(V + E), where V is the number of vertices and E is the number of edges in the graph. In the worst case, we visit all the vertices and edges.

Space Complexity:
- The space complexity is O(V), where V is the number of vertices, as we use extra space for the 'vis' vector and the 'q' queue.

*/

vector<int> bfsOfGraph(int V, vector<int> adj[]) {
    vector<int> ans;
    vector<bool> vis(V, false);

    queue<int> q;
    q.push(0);
    vis[0] = true;

    while (!q.empty()) {
        int node = q.front();
        q.pop();
        ans.push_back(node);
        for (auto i : adj[node]) {
            if (!vis[i]) {
                q.push(i);
                vis[i] = true;
            }
        }
    }

    return ans;
}
```

#### 04. DFS

```cpp
/*
Question:
Given a connected undirected graph, perform Depth First Traversal (DFS) of the graph starting from vertex 0 and visit all the nodes directly or indirectly connected to Node 0.

Explanation:
- We initialize an empty vector 'ans' to store the DFS traversal.
- We also initialize a vector 'vis' to keep track of visited nodes, initialized with 'false' for all nodes.
- We start DFS from vertex 0 by calling the recursive function 'dfs'.
- In the 'dfs' function, we push the current node into the 'ans' vector and mark it as visited.
- For each adjacent vertex of the current node, if it has not been visited, we call the 'dfs' function recursively for that vertex.
- We continue this process until all connected nodes are visited.
- Finally, we return the 'ans' vector containing the DFS traversal.

Time Complexity:
- The time complexity is O(V + E), where V is the number of vertices and E is the number of edges in the graph. In the worst case, we visit all the vertices and edges.

Space Complexity:
- The space complexity is O(V), where V is the number of vertices, as we use extra space for the 'vis' vector.

*/

void dfs(int node, vector<int> adj[], vector<int>& ans, vector<bool>& vis){
    ans.push_back(node);
    vis[node] = true;
    for(auto i : adj[node]){
        if(!vis[i])
            dfs(i, adj, ans, vis);
    }
}

vector<int> dfsOfGraph(int V, vector<int> adj[]) {
    vector<int> ans;
    vector<bool> vis(V, false);
    dfs(0, adj, ans, vis);
    return ans;
}
```

### 2. Traversal Problems

#### 01. Count the number of provinces

```cpp
/*
Question:
Given an n x n matrix 'isConnected' representing connections between cities (nodes), find the total number of provinces in the graph.

Explanation:
- The problem can be solved using Depth First Search (DFS).
- We first convert the given matrix 'isConnected' into an adjacency list 'adj' representing the graph.
- We use a 'vis' vector to keep track of visited cities, initialized to 'false' for all cities.
- We initialize a variable 'ans' to store the number of provinces.
- We then perform DFS from each city and mark all directly or indirectly connected cities as visited.
- We increment the 'ans' for each unvisited city and continue the process until all cities are visited.
- Finally, we return the 'ans' which represents the total number of provinces in the graph.

Time Complexity:
- The time complexity is O(n^2), where n is the number of cities. We traverse the entire 'isConnected' matrix to construct the adjacency list.

Space Complexity:
- The space complexity is O(n), where n is the number of cities. We use extra space for the adjacency list and the 'vis' vector.

*/

void dfs(int node, vector<int> adj[], vector<bool>& vis){
    vis[node] = true;
    for(auto v : adj[node]){
        if(!vis[v])
            dfs(v, adj, vis);
    }
}

int findCircleNum(vector<vector<int>>& isConnected) {
    int ans = 0, n = isConnected.size();
    vector<int> adj[n];
    
    // Convert isConnected matrix into adjacency list
    for(int i=0; i<n; i++){
        for(int j=0; j<n; j++){
            if(isConnected[i][j] == 1){
                adj[i].push_back(j);
            }
        }
    }
    
    vector<bool> vis(n, false);
    
    // Perform DFS to find the number of provinces
    for(int i=0; i<n; i++){
        if(!vis[i]){
            ans++;
            dfs(i, adj, vis);
        }
    }

    return ans;
}
```

#### 02. Rotten Oranges

```cpp
/*
Question: 

You are given an m x n grid where each cell can have one of three values:

0 representing an empty cell,
1 representing a fresh orange, or
2 representing a rotten orange.

Every minute, any fresh orange that is 4-directionally adjacent to a rotten orange becomes rotten.

Return the minimum number of minutes that must elapse until no cell has a fresh orange. If this is impossible, return -1.

Example:

Input: grid = [[2,1,1],[1,1,0],[0,1,1]]
Output: 4

Approach:

1. Use Breadth-First Search (BFS) to rot the oranges.
2. Initialize a queue to store the rotten oranges.
3. Iterate through the grid to find the rotten oranges and count the number of fresh oranges.
4. Perform BFS starting from each rotten orange and keep track of the time required to rot all the fresh oranges.
5. For each level in BFS (each minute), check adjacent cells to a rotten orange and mark them as rotten if they contain a fresh orange. Decrease the fresh count and add the newly rotten oranges to the queue.
6. Repeat this process until all fresh oranges are rotten or the queue is empty.
7. Return the time required (minutes) if all fresh oranges are rotten, otherwise, return -1.

Time Complexity: O(m * n) - where 'm' is the number of rows and 'n' is the number of columns in the grid.
Space Complexity: O(m * n) - due to the queue and the grid.

Code:
*/

int orangesRotting(vector<vector<int>>& grid) {
    int ans = -1, fresh = 0, m = grid.size(), n = grid[0].size();
    queue<pair<int, int>> q;

    for(int i = 0; i < m; i++) {
        for(int j = 0; j < n; j++) {
            if(grid[i][j] == 2) {
                q.push({i, j});
            }
            if(grid[i][j] == 1) {
                fresh++;
            }
        }
    }

    if(fresh == 0) {
        return 0;
    }

    vector<int> dr = {-1, 1, 0, 0};
    vector<int> dc = {0, 0, -1, 1};

    while(!q.empty()) {
        int k = q.size();
        while(k--) {
            auto p = q.front();
            q.pop();
            int x = p.first, y = p.second;

            for(int i = 0; i < 4; i++) {
                int nx = x + dr[i], ny = y + dc[i];
                if(nx >= 0 && nx < m && ny >= 0 && ny < n && grid[nx][ny] == 1) {
                    grid[nx][ny] = 2;
                    q.push({nx, ny});
                    fresh--;
                }
            }
        }
        ans++;
    }

    return (fresh > 0) ? -1 : ans;
}
```

#### 03. Flood-Fill Algorithm

```cpp
/*
QUESTION:

An image is represented by an m x n integer grid image where image[i][j] represents the pixel value of the image.

You are also given three integers sr, sc, and color. You should perform a flood fill on the image starting from the pixel image[sr][sc].

To perform a flood fill, consider the starting pixel, plus any pixels connected 4-directionally to the starting pixel of the same color as the starting pixel, plus any pixels connected 4-directionally to those pixels (also with the same color), and so on. Replace the color of all of the aforementioned pixels with color.

Return the modified image after performing the flood fill.

Example:

Input: image = [[1,1,1],[1,1,0],[1,0,1]], sr = 1, sc = 1, color = 2
Output: [[2,2,2],[2,2,0],[2,0,1]]
Explanation: From the center of the image with position (sr, sc) = (1, 1) (i.e., the red pixel), all pixels connected by a path of the same color as the starting pixel (i.e., the blue pixels) are colored with the new color.
Note the bottom corner is not colored 2, because it is not 4-directionally connected to the starting pixel.

CODE:
*/

vector<vector<int>> floodFill(vector<vector<int>>& image, int sr, int sc, int color) {
    vector<vector<int>> ans(image.begin(), image.end());
    int m = image.size(), n = image[0].size();
    queue<pair<int, int>> q;
    q.push({sr, sc});
    int s = ans[sr][sc];
    ans[sr][sc] = color;

    vector<int> dr = {-1, 1, 0, 0};
    vector<int> dc = {0, 0, -1, 1};

    while (!q.empty()) {
        int siz = q.size();
        while (siz--) {
            auto p = q.front();
            q.pop();
            int x = p.first, y = p.second;
            for (int i = 0; i < 4; i++) {
                int nx = x + dr[i], ny = y + dc[i];
                if (nx >= 0 && nx < m && ny >= 0 && ny < n && ans[nx][ny] == s && ans[nx][ny] != color) {
                    ans[nx][ny] = color;
                    q.push({nx, ny});
                }
            }
        }
    }

    return ans;
}
```

#### 04. Detect Cycle in Undirected Graph

```cpp
/*
QUESTION:-

Given an undirected graph with V vertices and E edges, check whether it contains any cycle or not. Graph is in the form of adjacency list where adj[i] contains all the nodes ith node is having an edge with.

APPROACH:
- To check whether the graph contains a cycle or not, we can perform a Depth-First Search (DFS) traversal on the graph and keep track of the visited nodes.
- During the DFS traversal, if we encounter a node that is already visited and is not the parent of the current node (indicating a back edge), then there is a cycle in the graph. We need to check this condition for every node in the graph.

COMPLEXITY ANALYSIS:
- Time Complexity: O(V + E), where V is the number of vertices and E is the number of edges in the graph. In the worst case, we may need to visit all the vertices and edges of the graph.
- Space Complexity: O(V), where V is the number of vertices. We use an additional array to keep track of visited nodes.
*/

bool dfs(int node, int parent, vector<int> adj[], vector<bool>& vis){
    vis[node] = true;
    for(auto v:adj[node]){
        if(!vis[v]){
            if(dfs(v,node,adj,vis))
                return true;
        }
        else if(v!=parent){
            return true;
        }
    }
    return false;
}

bool isCycle(int V, vector<int> adj[]) {
    vector<bool> vis(V);
    for(int i=0; i<V; i++){
        if(!vis[i]){
            if(dfs(i,-1,adj,vis))
                return true;
        }
    }
    return false;
}
```

#### 05. 01 Matrix

```cpp
/*
QUESTION:-
Given an m x n binary matrix mat, return the distance of the nearest 0 for each cell.

The distance between two adjacent cells is 1.

APPROACH:
- We can use a Breadth-First Search (BFS) traversal to find the distance of the nearest 0 for each cell.
- First, we initialize the distance matrix with -1 for all cells.
- Then, we iterate through the matrix and find all cells with the value 0. For each 0 cell found, we add it to the queue and set its distance to 0 in the distance matrix.
- Next, we perform a BFS starting from the cells with 0. During the BFS, we update the distance of each cell from the nearest 0 cell and continue the BFS until all cells are visited.
- Finally, we return the distance matrix.

COMPLEXITY ANALYSIS:
- Time Complexity: O(m * n), where m is the number of rows and n is the number of columns in the matrix. In the worst case, we may need to visit all the cells of the matrix.
- Space Complexity: O(m * n), where m is the number of rows and n is the number of columns in the matrix. We use additional space for the distance matrix and the queue during BFS.
*/

vector<vector<int>> updateMatrix(vector<vector<int>>& mat) {
    int m = mat.size(); 
    int n = mat[0].size();
    vector<vector<int>> dis(m, vector<int>(n, -1));
    queue<pair<int, int>> q;

    for(int i = 0; i < m; i++){
        for(int j = 0; j < n; j++){
            if(mat[i][j] == 0){
                dis[i][j] = 0;
                q.push({i, j});
            }
        }
    }

    vector<int> dr = {-1, 1, 0, 0};
    vector<int> dc = {0, 0, -1, 1};
    int level = 1;

    while(!q.empty()){
        int size = q.size();
        while(size--){
            auto p = q.front();
            q.pop();
            int x = p.first, y = p.second;
            for(int i = 0; i < 4; i++){
                int nx = x + dr[i], ny = y + dc[i];
                if(nx >= 0 && nx < m && ny >= 0 && ny < n && dis[nx][ny] == -1){
                    dis[nx][ny] = level;
                    q.push({nx, ny});
                }
            }
        }
        level++;
    }

    return dis;
}
```

#### 06. Surrounded Regions

```cpp
/*
QUESTION:-
Given an m x n matrix board containing 'X' and 'O', capture all regions that are 4-directionally surrounded by 'X'.

A region is captured by flipping all 'O's into 'X's in that surrounded region.

APPROACH:
- We can use Depth-First Search (DFS) to find all regions that are surrounded by 'X'.
- First, we initialize a copy of the board called 'vis' to store the visited status of each cell.
- Then, we perform a DFS starting from all border cells that have 'O's. During the DFS, we mark all connected 'O's as visited by changing them to a special character, such as '#', in the 'vis' matrix.
- After performing DFS from border cells, all remaining '#'s in the 'vis' matrix represent regions that are not surrounded by 'X'.
- Finally, we update the original board by flipping all remaining 'O's to 'X'.

COMPLEXITY ANALYSIS:
- Time Complexity: O(m * n), where m is the number of rows and n is the number of columns in the matrix. In the worst case, we may need to visit all the cells of the matrix during DFS.
- Space Complexity: O(m * n), where m is the number of rows and n is the number of columns in the matrix. We use additional space for the 'vis' matrix.
*/

void dfs(int i, int j, vector<vector<char>>& vis){
    if(i >= 0 && i < vis.size() && j >= 0 && j < vis[0].size() && vis[i][j] == 'O'){
        vis[i][j] = '#';
        dfs(i + 1, j, vis);
        dfs(i - 1, j, vis);
        dfs(i, j + 1, vis);
        dfs(i, j - 1, vis);
    }
}

void solve(vector<vector<char>>& board) {
    int m = board.size(), n = board[0].size();
    vector<vector<char>> vis(board.begin(), board.end());
    
    // Perform DFS from border cells
    for(int i = 0; i < n; i++){
        if(vis[0][i] == 'O')
            dfs(0, i, vis);
        if(vis[m - 1][i] == 'O')
            dfs(m - 1, i, vis);
    }
    for(int i = 0; i < m; i++){
        if(vis[i][0] == 'O')
            dfs(i, 0, vis);
        if(vis[i][n - 1] == 'O')
            dfs(i, n - 1, vis);
    }
    
    // Update the original board
    for(int i = 0; i < m; i++){
        for(int j = 0; j < n; j++){
            if(vis[i][j] == 'O')
                board[i][j] = 'X';
        }
    }
}
```

#### 07. Number of Enclaves

```cpp
/*
QUESTION:-
You are given an m x n binary matrix grid, where 0 represents a sea cell and 1 represents a land cell.

A move consists of walking from one land cell to another adjacent (4-directionally) land cell or walking off the boundary of the grid.

Return the number of land cells in grid for which we cannot walk off the boundary of the grid in any number of moves.

APPROACH:
- We can use Depth-First Search (DFS) to mark all land cells connected to the boundary of the grid as uncountable (i.e., cells that we can walk off the boundary).
- First, we initialize a copy of the grid called 'vis' to store the visited status of each cell.
- Then, we perform DFS from all land cells located at the boundary of the grid. During the DFS, we mark all connected land cells as visited by changing their value to -1 in the 'vis' matrix.
- After performing DFS from boundary cells, all remaining land cells in the 'vis' matrix represent cells that we cannot walk off the boundary of the grid.
- Finally, we count the number of land cells in the 'vis' matrix and return the count as the result.

COMPLEXITY ANALYSIS:
- Time Complexity: O(m * n), where m is the number of rows and n is the number of columns in the matrix. In the worst case, we may need to visit all the cells of the matrix during DFS.
- Space Complexity: O(m * n), where m is the number of rows and n is the number of columns in the matrix. We use additional space for the 'vis' matrix.
*/

void dfs(int i, int j, vector<vector<int>>& vis){
    if(i >= 0 && i < vis.size() && j >= 0 && j < vis[0].size() && vis[i][j] == 1){
        vis[i][j] = -1;
        dfs(i + 1, j, vis);
        dfs(i - 1, j, vis);
        dfs(i, j + 1, vis);
        dfs(i, j - 1, vis);
    }
}

int numEnclaves(vector<vector<int>>& grid) {
    int m = grid.size(), n = grid[0].size();
    vector<vector<int>> vis(grid.begin(), grid.end());
    
    // Perform DFS from boundary cells
    for(int i = 0; i < n; i++){
        if(vis[0][i] == 1)
            dfs(0, i, vis);
        if(vis[m - 1][i] == 1)
            dfs(m - 1, i, vis);
    }
    for(int i = 0; i < m; i++){
        if(vis[i][0] == 1)
            dfs(i, 0, vis);
        if(vis[i][n - 1] == 1)
            dfs(i, n - 1, vis);
    }
    
    // Count the number of land cells that are not on the boundary
    int ans = 0;
    for(auto row : vis){
        for(auto col : row){
            if(col == 1)
                ans++;
        }
    }
    return ans;
}
```

#### 08. Word Ladder

```cpp
/*
QUESTION:
A transformation sequence from word beginWord to word endWord using a dictionary wordList is a sequence of words beginWord -> s1 -> s2 -> ... -> sk such that:
1. Every adjacent pair of words differs by a single letter.
2. Every si for 1 <= i <= k is in wordList. Note that beginWord does not need to be in wordList.
3. sk == endWord

Given two words, beginWord and endWord, and a dictionary wordList, return the number of words in the shortest transformation sequence from beginWord to endWord, or 0 if no such sequence exists.

APPROACH:
- We can model this problem as a graph where each word is a node and there is an edge between two words if they differ by a single letter.
- First, we create an adjacency list to represent the graph based on the given wordList. Two words are adjacent if they differ by one character.
- Then, we use Breadth-First Search (BFS) to find the shortest transformation sequence from beginWord to endWord.
- We start BFS from the beginWord and traverse the graph level by level, marking visited words to avoid revisiting them.
- During the BFS, if we reach the endWord, we return the length of the transformation sequence.

COMPLEXITY ANALYSIS:
- Time Complexity: O(n^2 * m), where n is the size of wordList and m is the average length of the words in wordList. In the worst case, we may need to compare every pair of words in wordList to create the adjacency list.
- Space Complexity: O(n^2), where n is the size of wordList. We use additional space for the adjacency list and the visited map.
*/

bool isAdj(string& a, string& b){
    int cnt = 0;
    for(int i = 0; i < a.size(); i++){
        if(a[i] != b[i]){
            if(cnt > 0) return false;
            cnt++;
        }
    }
    return true;
}

int ladderLength(string beginWord, string endWord, vector<string>& wordList) {
    unordered_map<string, vector<string>> adj;
    wordList.push_back(beginWord);
    int n = wordList.size();
    
    // Create the adjacency list
    for(int i = 0; i < n; i++){
        for(int j = 0; j < n; j++){
            if(i != j && isAdj(wordList[i], wordList[j])){
                adj[wordList[i]].push_back(wordList[j]);
            }
        }
    }
    
    queue<string> q;
    unordered_map<string, bool> vis;
    q.push(beginWord);
    vis[beginWord] = true;
    int lvl = 1;
    
    // Perform BFS
    while(!q.empty()){
        int siz = q.size();
        while(siz--){
            string node = q.front();
            q.pop();
            if(node == endWord) return lvl;
            for(auto s : adj[node]){
                if(!vis[s]){
                    vis[s] = true;
                    q.push(s);
                }
            }
        }
        lvl++;
    }
    
    return 0;
}
```

#### 10. Distinct Islands

```cpp
/*
QUESTION:
Given a boolean 2D matrix grid of size n * m. You have to find the number of distinct islands where a group of connected 1s (horizontally or vertically) forms an island. Two islands are considered to be distinct if and only if one island is not equal to another (not rotated or reflected).

APPROACH:
- We can model this problem as a graph where each group of connected 1s forms an island.
- We can use Depth-First Search (DFS) to traverse the grid and identify each island.
- During the DFS, we keep track of the path taken to traverse each island. The path can be represented as a string, where each character in the string represents the direction of movement during the DFS (U for Up, D for Down, R for Right, and L for Left).
- We use a set to store the paths of all distinct islands. As sets store unique elements, we will have only unique paths in the set.
- Finally, we return the size of the set, which gives us the number of distinct islands.

COMPLEXITY ANALYSIS:
- Time Complexity: O(n * m), where n is the number of rows and m is the number of columns in the grid. We visit each cell at most once during the DFS.
- Space Complexity: O(n * m), where n is the number of rows and m is the number of columns in the grid. We use additional space to store the visited status of each cell and the paths of the islands in the set.
*/

void dfs(int i, int j, vector<vector<int>>& grid, string& path, vector<vector<bool>>& vis){
    if(i >= 0 && i < grid.size() && j >= 0 && j < grid[0].size() && grid[i][j] == 1 && !vis[i][j]){
        vis[i][j] = true;
        dfs(i + 1, j, grid, path += "U", vis);
        dfs(i - 1, j, grid, path += "D", vis);
        dfs(i, j + 1, grid, path += "R", vis);
        dfs(i, j - 1, grid, path += "L", vis);
    }  
}

int countDistinctIslands(vector<vector<int>>& grid) {
    int n = grid.size(), m = grid[0].size();
    vector<vector<bool>> vis(n, vector<bool>(m));
    
    unordered_set<string> st;
    for(int i = 0; i < n; i++){
        for(int j = 0; j < m; j++){
            if(grid[i][j] == 1 && !vis[i][j]){
                string path = "";
                dfs(i, j, grid, path, vis);
                st.insert(path);
            }
        }
    }
    
    return st.size();
}
```

#### 11. Bipartite Graph

```cpp
/*
QUESTION:
There is an undirected graph with n nodes, where each node is numbered between 0 and n - 1. You are given a 2D array graph, where graph[u] is an array of nodes that node u is adjacent to. More formally, for each v in graph[u], there is an undirected edge between node u and node v. The graph has the following properties:
1. There are no self-edges (graph[u] does not contain u).
2. There are no parallel edges (graph[u] does not contain duplicate values).
3. If v is in graph[u], then u is in graph[v] (the graph is undirected).
The graph may not be connected, meaning there may be two nodes u and v such that there is no path between them.

A graph is bipartite if the nodes can be partitioned into two independent sets A and B such that every edge in the graph connects a node in set A and a node in set B.

APPROACH:
- We can use Depth-First Search (DFS) to color the nodes in the graph such that we can partition them into two sets A and B.
- While performing the DFS, we use two colors: 1 and -1 to color the nodes. We start by coloring the first node with color 1.
- For each uncolored node, we perform DFS and color its neighbors with the opposite color.
- If we encounter a neighbor with the same color as the current node, the graph is not bipartite, and we return false.
- If the DFS completes without any conflicts, we return true, indicating that the graph is bipartite.

COMPLEXITY ANALYSIS:
- Time Complexity: O(V + E), where V is the number of nodes (vertices) in the graph, and E is the number of edges in the graph. We visit each node and each edge exactly once during the DFS.
- Space Complexity: O(V), where V is the number of nodes (vertices) in the graph. We use additional space to store the colors of the nodes.
*/

bool dfs(int node, int color, vector<vector<int>>& adj, vector<int>& vis){
    vis[node] = color;
    for(auto v : adj[node]){
        if(!vis[v] && !dfs(v, -color, adj, vis)){
            return false;
        }
        if(vis[v] == color){
            return false;
        }
    }
    return true;
}

bool isBipartite(vector<vector<int>>& graph) {
    int n = graph.size();
    vector<int> vis(n);
    for(int i = 0; i < n; i++){
        if(!vis[i] && !dfs(i, 1, graph, vis)){
            return false;
        }
    }
    return true;
}
```

#### 12. Detect Cycle in Directed Graph

```cpp
/*
QUESTION:
Given a Directed Graph with V vertices (Numbered from 0 to V-1) and E edges, check whether it contains any cycle or not.

APPROACH:
- To check for cycles in a directed graph, we can use Depth-First Search (DFS) with backtracking.
- During the DFS, we maintain a visited array to keep track of nodes that have been visited.
- We perform DFS from each unvisited node to explore the graph and check for cycles.
- If we encounter a node that is already visited in the current DFS traversal, it means we have found a cycle, and we return true.
- If we complete the DFS for all nodes without finding any cycle, we return false.

COMPLEXITY ANALYSIS:
- Time Complexity: O(V + E), where V is the number of vertices (nodes) and E is the number of edges in the graph. We visit each node and each edge exactly once during the DFS.
- Space Complexity: O(V), where V is the number of vertices (nodes) in the graph. We use additional space to store the visited status of the nodes.
*/

bool dfs(int node, vector<int> adj[], vector<bool>& vis){
    vis[node] = true;
    for(auto v : adj[node]){
        if(!vis[v] && dfs(v, adj, vis)){
            return true;
        }
        else if(vis[v]){
            return true;
        }
    }
    vis[node] = false;
    return false;
}

bool isCyclic(vector<vector<int>>& edges, int v, int e)
{
    vector<int> adj[v];
    for(auto it : edges){
        adj[it[0]].push_back(it[1]);
    }
    vector<bool> vis(v);
    for(int i = 0; i < v; i++){
        if(!vis[i] && dfs(i, adj, vis)){
            return true;
        }
    }
    return false;
}
```

### 3. Topo Sort Problems

#### 01. Topological Sorting

```cpp
/*
QUESTION:
Given a DAG (directed acyclic graph), print the Topological sorting of a given graph.

APPROACH:
- Topological sorting is a linear ordering of vertices in a directed acyclic graph (DAG) such that for every directed edge u -> v, vertex u comes before v in the ordering.
- To find the topological sorting, we can use Depth-First Search (DFS) with backtracking.
- We perform DFS starting from each unvisited node, and as we finish exploring a node and backtrack, we add it to the front of the topological sorting order.

COMPLEXITY ANALYSIS:
- Time Complexity: O(V + E), where V is the number of vertices (nodes) and E is the number of edges in the graph. We visit each node and each edge exactly once during the DFS.
- Space Complexity: O(V), where V is the number of vertices (nodes) in the graph. We use additional space to store the visited status of the nodes and the topological sorting order.
*/

bool dfs(int node, vector<int> adj[], vector<bool>& vis, vector<int>& ans){
    vis[node] = true;
    for(auto v : adj[node]){
        if(!vis[v]){
            dfs(v, adj, vis, st);
        }
    }
    ans.push_back(node);
}

vector<int> topologicalSort(vector<vector<int>>& graph, int edges, int nodes) {
    vector<int> adj[nodes];
    for(auto it : graph){
        adj[it[0]].push_back(it[1]);
    }
    vector<bool> vis(nodes);
    vector<int> ans;
    for(int i = 0; i < nodes; i++){
        if(!vis[i]){
            dfs(i, adj, vis, ans);
        }
    }

    reverse(ans.begin(),ans.end());

    return ans;
}
```

#### 02. Kahn's Algorithm

```cpp
/*
QUESTION:
Given a Directed Graph with V vertices (Numbered from 0 to V-1) and E edges, check whether it contains any cycle or not.

APPROACH:
- We can use Topological Sorting to check if a directed graph contains a cycle or not.
- If a directed graph is a DAG (Directed Acyclic Graph), it means it does not contain any cycle.
- So, to check for a cycle, we perform a variation of Topological Sorting using Kahn's algorithm, which is based on the concept of indegree.
- If there is no cycle in the graph, we can always find a node with an indegree of 0 (no incoming edges) and remove it along with its outgoing edges.
- We keep repeating this process, and if at any point we are unable to find a node with an indegree of 0, it means there is a cycle in the graph.

COMPLEXITY ANALYSIS:
- Time Complexity: O(V + E), where V is the number of vertices (nodes) and E is the number of edges in the graph. We perform a BFS-like traversal of all nodes and edges.
- Space Complexity: O(V), where V is the number of vertices (nodes) in the graph. We use additional space to store the indegree of each node and the queue for BFS.
*/

bool isCyclic(int V, vector<int> adj[]) {
    vector<int> indeg(V, 0);

    // Calculate the indegree of each node
    for (int i = 0; i < V; i++) {
        for (auto it : adj[i]) {
            indeg[it]++;
        }
    }

    queue<int> q;

    // Find nodes with indegree 0 and add them to the queue
    for (int i = 0; i < V; i++) {
        if (indeg[i] == 0) {
            q.push(i);
        }
    }

    int cnt = 0;

    while (!q.empty()) {
        int node = q.front();
        q.pop();
        cnt++;

        // Remove the node and its outgoing edges
        for (auto i : adj[node]) {
            indeg[i]--;
            if (indeg[i] == 0) {
                q.push(i);
            }
        }
    }

    // If the count of removed nodes is not equal to the total number of nodes, there is a cycle
    return !(cnt == V);
}
```

#### 03. Course Scheduler 1

```cpp
/*
QUESTION:
There are a total of numCourses courses you have to take, labeled from 0 to numCourses - 1. You are given an array prerequisites where prerequisites[i] = [ai, bi] indicates that you must take course bi first if you want to take course ai.

Return true if you can finish all courses. Otherwise, return false.

APPROACH:
- We can model the problem as a directed graph, where each course is a node, and a prerequisite pair [ai, bi] indicates a directed edge from course bi to course ai.
- To check if we can finish all courses, we need to ensure that the directed graph is a DAG (Directed Acyclic Graph) with no cycles.
- If there are cycles in the graph, it means there is a circular dependency between courses, and we cannot finish all courses in such cases.
- To check for cycles, we can use Kahn's algorithm for Topological Sorting.
- If we can perform a successful Topological Sort (i.e., there is no cycle), then it means we can finish all courses.

COMPLEXITY ANALYSIS:
- Time Complexity: O(N + E), where N is the number of courses (nodes) and E is the number of prerequisites (edges) in the graph. We perform a BFS-like traversal of all nodes and edges.
- Space Complexity: O(N + E), where N is the number of courses (nodes) and E is the number of prerequisites (edges) in the graph. We use additional space to store the adjacency list and indegree of each node.
*/

bool canFinish(int numCourses, vector<vector<int>>& prerequisites) {
    vector<int> indeg(numCourses, 0);
    vector<vector<int>> adj(numCourses);

    // Calculate the indegree of each course and build the adjacency list
    for (auto it : prerequisites) {
        indeg[it[0]]++;
        adj[it[1]].push_back(it[0]);
    }

    queue<int> q;

    // Find courses with indegree 0 and add them to the queue
    for (int i = 0; i < numCourses; i++) {
        if (indeg[i] == 0) {
            q.push(i);
        }
    }

    int cnt = 0;

    while (!q.empty()) {
        int node = q.front();
        q.pop();
        cnt++;

        // Remove the course and its outgoing edges
        for (auto v : adj[node]) {
            indeg[v]--;
            if (indeg[v] == 0) {
                q.push(v);
            }
        }
    }

    // If the count of finished courses is equal to the total number of courses, return true
    return cnt == numCourses;
}
```

#### 04. Course Scheduler 2

```cpp
/*
QUESTION:
There are a total of numCourses courses you have to take, labeled from 0 to numCourses - 1. You are given an array prerequisites where prerequisites[i] = [ai, bi] indicates that you must take course bi first if you want to take course ai.

Return the ordering of courses you should take to finish all courses. If there are many valid answers, return any of them. If it is impossible to finish all courses, return an empty array.

APPROACH:
- We can model the problem as a directed graph, where each course is a node, and a prerequisite pair [ai, bi] indicates a directed edge from course bi to course ai.
- To find the course ordering, we can use Kahn's algorithm for Topological Sorting.
- If we can perform a successful Topological Sort, it means we can finish all courses, and the order in which we pop the nodes from the queue will give us the correct course order.
- If there is a cycle in the graph (i.e., it is not possible to finish all courses), the algorithm will not be able to remove all nodes with indegree 0, and we will not get a valid course ordering.

COMPLEXITY ANALYSIS:
- Time Complexity: O(N + E), where N is the number of courses (nodes) and E is the number of prerequisites (edges) in the graph. We perform a BFS-like traversal of all nodes and edges.
- Space Complexity: O(N + E), where N is the number of courses (nodes) and E is the number of prerequisites (edges) in the graph. We use additional space to store the adjacency list and indegree of each node.
*/

vector<int> findOrder(int numCourses, vector<vector<int>>& prerequisites) {
    vector<int> indeg(numCourses, 0);
    vector<vector<int>> adj(numCourses);

    // Calculate the indegree of each course and build the adjacency list
    for (auto it : prerequisites) {
        indeg[it[0]]++;
        adj[it[1]].push_back(it[0]);
    }

    queue<int> q;

    // Find courses with indegree 0 and add them to the queue
    for (int i = 0; i < numCourses; i++) {
        if (indeg[i] == 0) {
            q.push(i);
        }
    }

    vector<int> courseOrder;

    while (!q.empty()) {
        int node = q.front();
        q.pop();
        courseOrder.push_back(node);

        // Remove the course and its outgoing edges
        for (auto v : adj[node]) {
            indeg[v]--;
            if (indeg[v] == 0) {
                q.push(v);
            }
        }
    }

    // If the size of the course order is equal to the total number of courses, return the order
    if (courseOrder.size() == numCourses) {
        return courseOrder;
    }

    // If not all courses are covered, return an empty array
    return {};
}
```

#### 05. Find Eventual Safe State

```cpp
/*
QUESTION:
There is a directed graph of n nodes with each node labeled from 0 to n - 1. The graph is represented by a 0-indexed 2D integer array graph where graph[i] is an integer array of nodes adjacent to node i, meaning there is an edge from node i to each node in graph[i].

A node is a terminal node if there are no outgoing edges. A node is a safe node if every possible path starting from that node leads to a terminal node (or another safe node).

APPROACH:
- We are given a directed graph, and we need to find all the safe nodes.
- A node is safe if every possible path starting from that node leads to a terminal node (or another safe node).
- To solve this, we can use a reverse graph approach along with a topological sorting method.
- We create a reverse adjacency list, where revadj[i] contains all the nodes from which there is a directed edge to node i (i.e., nodes that have an edge towards node i).
- We also keep track of the outdegree of each node, which represents the number of outgoing edges from that node.
- We then start with nodes that have an outdegree of 0 (i.e., terminal nodes) and perform a BFS-like traversal.
- During the traversal, we keep reducing the outdegree of the nodes from which there is a directed edge to the current node.
- If a node's outdegree becomes 0 during the traversal, we add it to the queue for further processing.
- All the nodes that become terminal nodes during the traversal are safe nodes.

COMPLEXITY ANALYSIS:
- Time Complexity: O(N + E), where N is the number of nodes, and E is the number of edges in the graph. We perform a BFS-like traversal of all nodes and edges.
- Space Complexity: O(N + E), where N is the number of nodes, and E is the number of edges in the graph. We use additional space to store the reverse adjacency list and outdegree of each node.
*/

vector<int> eventualSafeNodes(vector<vector<int>>& graph) {
    int n = graph.size();
    // Creating reverse adjacency list and outdegree array
    vector<int> revadj[n];
    vector<int> outdeg(n);
    for (int i = 0; i < n; i++) {
        outdeg[i] += graph[i].size();
        for (auto j : graph[i]) {
            revadj[j].push_back(i);
        }
    }

    queue<int> q;
    for (int i = 0; i < n; i++) {
        if (outdeg[i] == 0) q.push(i);
    }

    vector<int> ans;

    while (!q.empty()) {
        int siz = q.size();
        while (siz--) {
            int node = q.front();
            q.pop();
            ans.push_back(node);

            // Reduce outdegree of the nodes from which there is a directed edge to the current node
            for (auto v : revadj[node]) {
                outdeg[v]--;
                if (outdeg[v] == 0) {
                    q.push(v);
                }
            }
        }
    }

    // Sort the safe nodes in ascending order
    sort(ans.begin(), ans.end());
    return ans;
}
```

#### 06. Alien Dictonary

```cpp
/*
QUESTION:
Given a sorted dictionary of an alien language having N words and k starting alphabets of the standard dictionary. Find the order of characters in the alien language.

APPROACH:
- We are given a sorted dictionary of an alien language.
- To find the order of characters in the alien language, we can use a directed graph approach along with topological sorting.
- We create a directed graph where each node represents a character, and there is a directed edge from node 'a' to node 'b' if character 'a' comes before character 'b' in the alien language.
- We also keep track of the indegree of each node, which represents the number of characters that come before it in the alien language.
- We iterate through the dictionary and set the directed edges and indegrees accordingly.
- We then start with the nodes having an indegree of 0 (i.e., the characters that come first in the alien language) and perform a BFS-like traversal.
- During the traversal, we keep reducing the indegree of the nodes that come after the current node.
- The characters that become terminal nodes (i.e., their indegree becomes 0) during the traversal are the characters that come last in the alien language.
- We construct the order of characters based on the BFS traversal, and that will be the correct order of characters in the alien language.

COMPLEXITY ANALYSIS:
- Time Complexity: O(N), where N is the number of words in the dictionary. We iterate through the dictionary once to set the directed edges and indegrees.
- Space Complexity: O(K), where K is the number of starting alphabets in the standard dictionary. We use additional space to store the directed graph and indegrees.
*/

void setAdj(string a, string b, vector<int> adj[], vector<int>& indeg){
    int as = a.size(), bs = b.size();
    int n = min(as,bs);
    for(int i=0; i<n; i++){
        if(a[i]!=b[i]){
            adj[a[i]-'a'].push_back(b[i]-'a');
            indeg[b[i]-'a']++;
            break;
        }
    }
}

string findOrder(string dict[], int N, int K) {
    vector<int> adj[K];
    vector<int> indeg(K);

    // Set the directed edges and indegrees
    for(int i=1; i<N; i++){
        setAdj(dict[i-1],dict[i],adj,indeg);
    }

    queue<int> q;
    for(int i=0; i<K; i++){
        if(indeg[i]==0){
            q.push(i);
        } 
    }

    string ans = "";
    while(!q.empty()){
        int siz = q.size();
        while(siz--){
            int node = q.front();
            q.pop();
            ans += node+'a';
            for(auto v:adj[node]){
                indeg[v]--;
                if(indeg[v]==0) q.push(v);
            }
        }
    }

    return ans; 
}
```

### 4. Shortest Path Problems

#### 01. Shortest path in Undirected Graph having unit distance

```cpp
/*
QUESTION:
You are given an undirected graph with unit weight. Find the shortest path from the source vertex to all other vertices, and if it is unreachable to reach any vertex, then return -1 for that vertex.

APPROACH:
- To find the shortest path from the source vertex to all other vertices, we can use a BFS traversal of the graph.
- We create an adjacency list to represent the undirected graph.
- We use a queue to perform the BFS traversal, starting from the source vertex.
- During the BFS traversal, we keep track of the level (or distance) of each vertex from the source vertex.
- We maintain a boolean array to keep track of visited vertices so that we don't visit the same vertex again.
- If a vertex is reachable from the source vertex, its distance will be equal to the number of edges in the shortest path from the source vertex.
- After the BFS traversal is complete, we will have the distance of each vertex from the source vertex.

COMPLEXITY ANALYSIS:
- Time Complexity: O(N+M), where N is the number of vertices and M is the number of edges in the graph. We perform a BFS traversal, visiting each vertex and edge once.
- Space Complexity: O(N), where N is the number of vertices. We use additional space to store the adjacency list, visited array, and the distance array.
*/

vector<int> shortestPath(vector<vector<int>>& edges, int N, int M, int src){
    vector<int> adj[N];
    for(auto e:edges){
        adj[e[0]].push_back(e[1]);
        adj[e[1]].push_back(e[0]);
    }
    
    vector<bool> vis(N);
    vector<int> dis(N, -1);
    queue<int> q;
    q.push(src);
    vis[src] = true;
    
    int lvl = 0;
    while(!q.empty()){
        int siz = q.size();
        while(siz--){
            int node = q.front();
            q.pop();
            dis[node] = lvl;
            for(auto v:adj[node]){
                if(!vis[v]){
                    q.push(v);
                    vis[v] = true;
                }
            }
        }
        lvl++;
    }
    
    return dis;
}
```

#### 02. Shortest path in DAG

```cpp
/*
QUESTION:
Given a Directed Acyclic Graph of N vertices from 0 to N-1 and a 2D Integer array (or vector) edges[][] of length M, where there is a directed edge from edges[i][0] to edges[i][1] with a distance of edges[i][2] for all i.

Find the shortest path from the source (vertex 0) to all other vertices, and if it is impossible to reach any vertex, then return -1 for that vertex.

APPROACH:
- To find the shortest path from the source vertex to all other vertices in a Directed Acyclic Graph (DAG), we can use a topological sorting based approach along with dynamic programming (DP).
- First, we perform a topological sorting of the DAG. This will give us a linear order in which the vertices should be visited such that there are no backward edges.
- After obtaining the topological order, we initialize the distance array with a large value (infinity) for all vertices, except the source vertex whose distance is set to 0.
- We then iterate through the vertices in the topological order and update the distance for each vertex by considering all outgoing edges from that vertex and the distances of its neighboring vertices.
- Since the graph is a DAG, we are guaranteed that we visit all the parent nodes of a vertex before visiting the vertex itself. Hence, we can safely update the distance of each vertex in a topological order.
- After updating the distance array, if any vertex remains at the initial large value (infinity), it means that it is not reachable from the source vertex, and we set its distance to -1.

COMPLEXITY ANALYSIS:
- Time Complexity: O(N + M), where N is the number of vertices and M is the number of edges in the graph. The time complexity is dominated by the topological sorting and DP updates.
- Space Complexity: O(N + M), where N is the number of vertices and M is the number of edges in the graph. We use additional space for the adjacency list, visited array, topological order, and the distance array.
*/

bool dfs(int node, vector<pair<int, int>> adj[], vector<bool>& vis, vector<int>& topo){
    vis[node] = true;
    for(auto v : adj[node]){
        if(!vis[v.first]){
            dfs(v.first, adj, vis, topo);
        }
    }
    topo.push_back(node);
}

vector<int> shortestPath(int N, int M, vector<vector<int>>& edges){
    vector<pair<int, int>> adj[N];
    for(auto e : edges){
        adj[e[0]].push_back({e[1], e[2]});
    }
    
    vector<bool> vis(N);
    vector<int> topo;
    for(int i = 0; i < N; i++){
        if(!vis[i]){
            dfs(i, adj, vis, topo);
        }
    }
    reverse(topo.begin(), topo.end());
    
    vector<int> dis(N, 1e9);
    dis[0] = 0;
    
    for(auto u : topo){
        for(auto p : adj[u]){
            int v = p.first, d = p.second;
            dis[v] = min(dis[v], dis[u] + d);
        }
    }
    
    for(int i = 0; i < N; i++){
        if(dis[i] == 1e9){
            dis[i] = -1;
        }
    }
    
    return dis;
}
```

#### 03. Dijkstra's Algorithm

```cpp
/*
QUESTION:
Given a weighted, undirected, and connected graph of V vertices and an adjacency list 'adj', where 'adj[i]' is a list of lists containing two integers where the first integer of each list j denotes there is an edge between node i and node j, and the second integer corresponds to the weight of that edge. You are also given the source vertex S. You need to find the shortest distance of all vertices from the source vertex S. You have to return a list of integers denoting the shortest distance between each node and the source vertex S.

APPROACH:
- We can use Dijkstra's algorithm to find the shortest distance from the source vertex to all other vertices in a weighted graph.
- The algorithm maintains a priority queue (min-heap) to store the vertices based on their tentative distances from the source vertex. We start with the source vertex and update the distances of its neighbors, pushing them into the priority queue.
- We continue this process until all vertices are visited and their distances are finalized. The priority queue ensures that we always pick the vertex with the minimum tentative distance for processing.
- We initialize the distance array 'dis' with a large value (infinity) for all vertices, except the source vertex whose distance is set to 0.
- We push the source vertex into the priority queue along with its distance, and then perform Dijkstra's algorithm.
- After the algorithm completes, we have the shortest distances of all vertices from the source vertex in the 'dis' array.

COMPLEXITY ANALYSIS:
- Time Complexity: O(E + log(V)), where E is the number of edges and V is the number of vertices in the graph. The time complexity is dominated by the priority queue operations in Dijkstra's algorithm.
- Space Complexity: O(V + E), where V is the number of vertices and E is the number of edges in the graph. We use additional space for the adjacency list, the distance array, and the priority queue.
*/

vector<int> dijkstra(int n, vector<vector<int>> adj[], int s){
    vector<int> dis(n, 1e9);
    priority_queue<pair<int, int>, vector<pair<int, int>>, greater<pair<int, int>>> pq;

    dis[s] = 0;
    pq.push({0, s});

    while(!pq.empty()){
        int u = pq.top().second;
        pq.pop();
        for(auto p : adj[u]){
            int v = p[0], wt = p[1]; 
            if(dis[u] + wt < dis[v]){
                dis[v] = dis[u] + wt;
                pq.push({dis[v], v});
            }
        }
    }

    return dis;
}
```

#### 04. Shortest Path in binary matrix

```cpp
/* QUESTION:

Given an n x n binary matrix grid, return the length of the shortest clear path in the matrix. If there is no clear path, return -1.

A clear path in a binary matrix is a path from the top-left cell (i.e., (0, 0)) to the bottom-right cell (i.e., (n - 1, n - 1)) such that:
1. All the visited cells of the path are 0.
2. All the adjacent cells of the path are 8-directionally connected (i.e., they are different and they share an edge or a corner).
3. The length of a clear path is the number of visited cells of this path.

Example:
Input: grid = [[0,1],[1,0]]
Output: 2

APPROACH:
- We can use Breadth-First Search (BFS) to find the shortest path.
- Start BFS from the top-left cell (0, 0) and explore its neighboring cells in 8 directions.
- Mark the visited cells and continue BFS until reaching the bottom-right cell (n - 1, n - 1).
- The number of levels traversed in BFS will represent the length of the shortest clear path.
- If the bottom-right cell cannot be reached or there is no clear path, return -1.

COMPLEXITY ANALYSIS:
- The time complexity of BFS is O(n^2) as it explores all cells in the n x n matrix.
- The space complexity is also O(n^2) due to the usage of the queue and the visited matrix.

CODE:
*/

bool isValid(int x, int y, int n, vector<vector<bool>>& vis, vector<vector<int>>& grid) {
    return (x >= 0 && x < n && y >= 0 && y < n && !vis[x][y] && grid[x][y] == 0);
}

int shortestPathBinaryMatrix(vector<vector<int>>& grid) {
    int n = grid.size();
    if (grid[0][0] != 0 || grid[n - 1][n - 1] != 0) return -1;
    
    vector<vector<bool>> vis(n, vector<bool>(n));
    queue<pair<int, int>> q;
    q.push({0, 0});
    vis[0][0] = true;
    int lvl = 1;
    
    while (!q.empty()) {
        int siz = q.size();
        while (siz--) {
            auto p = q.front();
            q.pop();
            int x = p.first, y = p.second;
            if (x == n - 1 && y == n - 1) return lvl;
            
            for (int i = -1; i <= 1; i++) {
                for (int j = -1; j <= 1; j++) {
                    int nx = x + i, ny = y + j;
                    if (isValid(nx, ny, n, vis, grid)) {
                        q.push({nx, ny});
                        vis[nx][ny] = true;
                    }
                }
            }
        }
        lvl++;
    }
    return -1;
}
```

#### 05. Path with minimum effort

```cpp
/*QUESTION:

You are a hiker preparing for an upcoming hike. You are given heights, a 2D array of size rows x columns, where heights[row][col] represents the height of cell (row, col). You are situated in the top-left cell, (0, 0), and you hope to travel to the bottom-right cell, (rows-1, columns-1) (i.e., 0-indexed). You can move up, down, left, or right, and you wish to find a route that requires the minimum effort.

A route's effort is the maximum absolute difference in heights between two consecutive cells of the route.

Return the minimum effort required to travel from the top-left cell to the bottom-right cell.

Example:

Input: heights = [[1,2,2],[3,8,2],[5,3,5]]
Output: 2
Explanation: The route of [1,3,5,3,5] has a maximum absolute difference of 2 in consecutive cells.
This is better than the route of [1,2,2,2,5], where the maximum absolute difference is 3.

APPROACH:
- We can use Dijkstra's algorithm to find the minimum effort path from the top-left cell to the bottom-right cell.
- We will maintain a priority queue to keep track of cells with the minimum effort needed.
- Start from the top-left cell with effort 0 and explore neighboring cells in all four directions.
- Calculate the effort required to move to a neighboring cell and update the effort if it is lower than the current value.
- Continue this process until we reach the bottom-right cell.

COMPLEXITY ANALYSIS:
- Since we are using Dijkstra's algorithm, the time complexity is O((N*M) * log(N*M)), where N is the number of rows and M is the number of columns in the 2D array.
- The space complexity is O(N*M) to store the distance values.

CODE:
*/

typedef pair<int, pair<int, int>> tri;

int minimumEffortPath(vector<vector<int>>& heights) {
    int n = heights.size(), m = heights[0].size();
    vector<vector<int>> dis(n, vector<int>(m, 1e9));

    priority_queue<tri, vector<tri>, greater<tri>> pq;
    dis[0][0] = 0;
    pq.push({0, {0, 0}});

    vector<int> dr = {0, 0, 1, -1};
    vector<int> dc = {1, -1, 0, 0};

    int ans = INT_MIN;
    while (!pq.empty()) {
        tri t = pq.top();
        pq.pop();
        int x = t.second.first, y = t.second.second;
        ans = max(ans, t.first);
        if (x == n - 1 && y == m - 1) return ans;
        for (int i = 0; i < 4; i++) {
            int nx = x + dr[i], ny = y + dc[i];
            if (nx >= 0 && nx < n && ny >= 0 && ny < m && (dis[nx][ny] > abs(heights[x][y] - heights[nx][ny]))) {
                dis[nx][ny] = abs(heights[x][y] - heights[nx][ny]);
                pq.push({dis[nx][ny], {nx, ny}});
            }
        }
    }
    return -1; // If the bottom-right cell cannot be reached
}
```

#### 06. Cheapest Flights with K stops

```cpp
/* QUESTION:

There are n cities connected by some number of flights. You are given an array flights where flights[i] = [fromi, toi, pricei] indicates that there is a flight from city fromi to city toi with cost pricei.

You are also given three integers src, dst, and k, return the cheapest price from src to dst with at most k stops. If there is no such route, return -1.

Example:

Input: n = 4, flights = [[0,1,100],[1,2,100],[2,0,100],[1,3,600],[2,3,200]], src = 0, dst = 3, k = 1
Output: 700
Explanation:
The graph is shown above.
The optimal path with at most 1 stop from city 0 to 3 is marked in red and has cost 100 + 600 = 700.
Note that the path through cities [0,1,2,3] is cheaper but is invalid because it uses 2 stops.

APPROACH:
- We can use Breadth-First Search (BFS) to find the cheapest price from the source to the destination with at most k stops.
- We will create an adjacency list to represent the graph, where each node will have a list of neighboring nodes with their corresponding prices.
- We will use a queue to perform BFS starting from the source node.
- During BFS, we will keep track of the distance to each node and the number of stops made so far.
- If we reach the destination node and the number of stops is less than or equal to k, we will update the minimum cost to reach the destination.
- Continue BFS until we have explored all possible paths with at most k stops.
- Return the minimum cost to reach the destination if it is reachable, otherwise return -1.

COMPLEXITY ANALYSIS:
- The time complexity is O(n*k) since we can have at most k stops and for each stop, we will explore all n nodes.
- The space complexity is O(n) to store the distance values.

CODE:
*/


int findCheapestPrice(int n, vector<vector<int>>& flights, int src, int dst, int k) {
    vector<vector<pair<int, int>>> adj(n);
    for (auto flight : flights) {
        adj[flight[0]].push_back({flight[1], flight[2]});
    }

    queue<pair<int, int>> q;
    q.push({src, 0});

    vector<int> dis(n, 1e9);

    int stops = 0;
    while (!q.empty() && stops <= k) {
        int size = q.size();
        while (size--) {
            auto [u, uwt] = q.front();
            q.pop();
            for (auto& [v, vwt] : adj[u]) {
                if (vwt + uwt < dis[v]) {
                    dis[v] = uwt + vwt;
                    q.push({v, dis[v]});
                }
            }
        }
        stops++;
    }
    if (dis[dst] == 1e9)
        return -1;
    return dis[dst];
}
```

#### 07. Network Delay Time

```cpp
/* QUESTION:

You are given a network of n nodes, labeled from 1 to n. You are also given times, a list of travel times as directed edges times[i] = (ui, vi, wi), where ui is the source node, vi is the target node, and wi is the time it takes for a signal to travel from source to target.

We will send a signal from a given node k. Return the minimum time it takes for all the n nodes to receive the signal. If it is impossible for all the n nodes to receive the signal, return -1.

Example:

Input: times = [[2,1,1],[2,3,1],[3,4,1]], n = 4, k = 2
Output: 2

APPROACH:
- We can use Dijkstra's algorithm to find the minimum time it takes for all the nodes to receive the signal.
- We will create an adjacency list to represent the graph, where each node will have a list of neighboring nodes with their corresponding signal travel time.
- We will use a priority queue to perform Dijkstra's algorithm starting from the given node k.
- During Dijkstra's algorithm, we will keep track of the minimum time to reach each node from the given node k.
- Continue the algorithm until we have explored all nodes in the graph.
- Return the maximum time among all the nodes' signal travel times, as this represents the minimum time it takes for all the nodes to receive the signal.

COMPLEXITY ANALYSIS:
- The time complexity of Dijkstra's algorithm is O(E*log(V)), where E is the number of edges and V is the number of vertices.
- The space complexity is O(V) to store the distance values.

CODE:
*/

int networkDelayTime(vector<vector<int>>& times, int n, int k) {
    vector<pair<int, int>> adj[n + 1];
    for (auto time : times) {
        adj[time[0]].push_back({time[1], time[2]});
    }
    priority_queue<pair<int, int>, vector<pair<int, int>>, greater<pair<int, int>>> pq;
    vector<int> dis(n + 1, 1e9);
    dis[k] = 0;
    pq.push({0, k});
    while (!pq.empty()) {
        auto [uwt, u] = pq.top();
        pq.pop();
        for (auto [v, vwt] : adj[u]) {
            if (dis[v] > uwt + vwt) {
                dis[v] = uwt + vwt;
                pq.push({dis[v], v});
            }
        }
    }
    int ans = INT_MIN;
    for (int i = 1; i <= n; i++) {
        if (dis[i] == 1e9)
            return -1;
        ans = max(ans, dis[i]);
    }
    return ans;
}
```

#### 08. Bellman Ford Algorithm

```cpp
/* QUESTION:

Given a weighted, directed and connected graph of V vertices and E edges, Find the shortest distance of all the vertex's from the source vertex S.
Note: If the Graph contains a negative cycle then return an array consisting of only -1.

Example:

Input: E = [[0,1,5],[1,0,3],[1,2,-1],[2,0,1]], S = 2
Output: 1 6 0
Explanation:
For nodes 2 to 0, we can follow the path - 2 -> 0. This has a distance of 1.
For nodes 2 to 1, we can follow the path - 2 -> 0 -> 1, which has a distance of 1 + 5 = 6.

APPROACH:
- We can use Bellman-Ford algorithm to find the shortest distance of all the nodes from the given source vertex S.
- The Bellman-Ford algorithm can handle negative edge weights and identify negative cycles.
- We will initialize an array dis to store the shortest distance of each node from the source vertex. Initialize all distances to a very large value except for the source vertex, which will have a distance of 0.
- Run a loop for V-1 times (V is the number of vertices), and in each iteration, relax all the edges to minimize the distance.
- If there is a negative cycle, the distance will keep decreasing in the Vth iteration as well. In this case, we will return an array containing only -1.
- Otherwise, we return the dis array with the shortest distances of all nodes from the source vertex.

COMPLEXITY ANALYSIS:
- The time complexity of the Bellman-Ford algorithm is O(V*E), where V is the number of vertices and E is the number of edges.
- The space complexity is O(V) to store the distance values.

CODE:
*/


vector<int> bellman_ford(int V, vector<vector<int>>& edges, int S) {
    vector<pair<int, int>> adj[V];
    for (auto e : edges) {
        adj[e[0]].push_back({e[1], e[2]});
    }
    vector<int> dis(V, 1e8);
    dis[S] = 0;
    for (int i = 0; i < V; i++) {
        for (int u = 0; u < V; u++) {
            for (auto vec : adj[u]) {
                int v = vec.first, wt = vec.second;
                if (dis[u] != 1e8)
                    dis[v] = min(dis[v], dis[u] + wt);
            }
        }
    }
    for (int u = 0; u < V; u++) {
        for (auto vec : adj[u]) {
            int v = vec.first, wt = vec.second;
            if (dis[u] != 1e8 && dis[v] > dis[u] + wt)
                return {-1};
        }
    }
    return dis;
}
```

#### 09. Floyd Warshall Algorithm

```cpp
/* QUESTION:

The problem is to find the shortest distances between every pair of vertices in a given edge-weighted directed graph.
The graph is represented as an adjacency matrix of size n*n. Matrix[i][j] denotes the weight of the edge from i to j.
If Matrix[i][j] = -1, it means there is no edge from i to j.

Example:

Input: matrix = {{0, 25}, {-1, 0}}

Output: {{0, 25}, {-1, 0}}

Explanation: The shortest distance between every pair is already given (if it exists).

APPROACH:
- We will first replace all the "-1" entries in the adjacency matrix with a very large value (e.g., 1e9) to represent that there is no edge between those vertices.
- Then, we will apply the Floyd-Warshall algorithm to find the shortest distances between all pairs of vertices in the graph.
- In each iteration, we will consider an intermediate vertex k and update the shortest distance between each pair (i, j) if the path i -> k -> j is shorter than the current distance i -> j.
- After completing the algorithm, we will replace the entries with a very large value (e.g., 1e9) with -1 in the adjacency matrix to represent that there is no path between those vertices.

COMPLEXITY ANALYSIS:
- The time complexity of the Floyd-Warshall algorithm is O(V^3), where V is the number of vertices.
- The space complexity is O(1) since we are modifying the input matrix in-place.

CODE:
*/

void shortest_distance(vector<vector<int>>& matrix) {
    int v = matrix.size();

    for (int i = 0; i < v; i++) {
        for (int j = 0; j < v; j++) {
            if (matrix[i][j] == -1)
                matrix[i][j] = 1e9;
        }
    }

    for (int k = 0; k < v; k++) {
        for (int i = 0; i < v; i++) {
            for (int j = 0; j < v; j++) {
                if (i == j)
                    matrix[i][j] = 0;
                matrix[i][j] = min(matrix[i][j], (matrix[i][k] + matrix[k][j]));
            }
        }
    }

    for (int i = 0; i < v; i++) {
        for (int j = 0; j < v; j++) {
            if (matrix[i][j] == 1e9)
                matrix[i][j] = -1;
        }
    }
}
```

#### 10. Find city with smallest number of neighbours

```cpp
/* QUESTION:

There are n cities numbered from 0 to n-1. Given the array edges where edges[i] = [fromi, toi, weighti] represents a bidirectional and weighted edge between cities fromi and toi, and given the integer distanceThreshold.

Return the city with the smallest number of cities that are reachable through some path and whose distance is at most distanceThreshold. If there are multiple such cities, return the city with the greatest number.

Notice that the distance of a path connecting cities i and j is equal to the sum of the edges' weights along that path.

Example:

Input: n = 4, edges = [[0, 1, 3], [1, 2, 1], [1, 3, 4], [2, 3, 1]], distanceThreshold = 4
Output: 3
Explanation: The figure above describes the graph.
The neighboring cities at a distanceThreshold = 4 for each city are:
City 0 -> [City 1, City 2]
City 1 -> [City 0, City 2, City 3]
City 2 -> [City 0, City 1, City 3]
City 3 -> [City 1, City 2]
Cities 0 and 3 have 2 neighboring cities at a distanceThreshold = 4, but we have to return city 3 since it has the greatest number.

APPROACH:
- We will use Dijkstra's algorithm to find the shortest distances from each city to all other cities in the graph.
- For each city, we will find the count of cities that are reachable through some path and whose distance is at most distanceThreshold.
- We will keep track of this count for each city in a map.
- Finally, we will find the city with the smallest count, and if there are multiple such cities, we will return the city with the greatest number.

COMPLEXITY ANALYSIS:
- The time complexity of Dijkstra's algorithm is O(V^2), where V is the number of cities.
- Since we perform Dijkstra's algorithm for each city, the overall time complexity is O(V^3).
- The space complexity is O(V) for storing the distances and the count of reachable cities for each city.

CODE:
*/

int findTheCity(int n, vector<vector<int>>& edges, int distanceThreshold) {
    vector<pair<int, int>> adj[n];
    for (auto e : edges) {
        adj[e[0]].push_back({e[1], e[2]});
        adj[e[1]].push_back({e[0], e[2]});
    }

    vector<int> dis(n, numeric_limits<int>::max());
    unordered_map<int, int> mp;

    for (int i = 0; i < n; i++) {
        dis[i] = 0;
        priority_queue<pair<int, int>, vector<pair<int, int>>, greater<pair<int, int>>> pq;
        pq.push({0, i});

        while (!pq.empty()) {
            auto [uwt, u] = pq.top();
            pq.pop();

            for (auto [v, vwt] : adj[u]) {
                if (dis[v] > uwt + vwt) {
                    dis[v] = uwt + vwt;
                    pq.push({dis[v], v});
                }
            }
        }

        int nbrCnt = 0;
        for (int j = 0; j < n; j++) {
            if (i != j && dis[j] <= distanceThreshold)
                nbrCnt++;
            dis[j] = numeric_limits<int>::max();
        }
        mp[i] = nbrCnt;
    }

    int mini = numeric_limits<int>::max(), ans = 0;
    for (int i = 0; i < n; i++) {
        if (mp[i] < mini) {
            mini = mp[i];
            ans = i;
        } else if (mp[i] == mini)
            ans = max(ans, i);
    }

    return ans;
}
```

#### 11. Number of ways to arrive the destination with minimum distance

```cpp
/*
QUESTION:-
You are in a city that consists of n intersections numbered from 0 to n - 1 with bi-directional roads between some intersections. The inputs are generated such that you can reach any intersection from any other intersection, and that there is at most one road between any two intersections.

You are given an integer n and a 2D integer array roads where roads[i] = [ui, vi, timei] means that there is a road between intersections ui and vi that takes timei minutes to travel. You want to know in how many ways you can travel from intersection 0 to intersection n - 1 in the shortest amount of time.

Return the number of ways you can arrive at your destination in the shortest amount of time. Since the answer may be large, return it modulo 10^9 + 7.

Approach:
1. We can use Dijkstra's algorithm to find the shortest path from intersection 0 to intersection n-1 and also keep track of the number of ways to reach each intersection in the shortest time.
2. We start with intersection 0 and keep track of the minimum time required to reach each intersection.
3. During the process, we also keep track of the number of ways to reach each intersection in the shortest time.
4. If we find a shorter path to a particular intersection, we update its minimum time and reset the number of ways to reach that intersection to the number of ways to reach the previous intersection.
5. If we find an equal time path to a particular intersection, we add the number of ways to reach the previous intersection to the number of ways to reach the current intersection.

Complexity Analysis:
- Let n be the number of intersections and E be the number of roads in the input.
- Dijkstra's algorithm has a time complexity of O((n+E)log(n)) using a priority queue.
- The space complexity is O(n) to store the distance and ways arrays.
*/

#include <vector>
#include <queue>
using namespace std;

int countPaths(int n, vector<vector<int>>& roads) {
    vector<pair<int, int>> adj[n];
    for (auto road : roads) {
        adj[road[0]].push_back({ road[1], road[2] });
        adj[road[1]].push_back({ road[0], road[2] });
    }
    
    int mod = 1e9 + 7;
    priority_queue<pair<long long int, long long int>, vector<pair<long long int, long long int>>, greater<pair<long long int, long long int>>> pq;
    vector<long long int> dis(n, 1e18);
    vector<long long int> ways(n);
    
    dis[0] = 0;
    ways[0] = 1;
    pq.push({ 0, 0 });

    while (!pq.empty()) {
        auto [uwt, u] = pq.top();
        pq.pop();

        for (auto [v, vwt] : adj[u]) {
            if (dis[v] > uwt + vwt) {
                ways[v] = ways[u];
                dis[v] = uwt + vwt;
                pq.push({ dis[v], v });
            }
            else if (dis[v] == uwt + vwt) {
                ways[v] = (ways[v] + ways[u]) % mod;
            }
        }
    }

    int ans = ways[n - 1] % mod;
    return ans;
}
```

### 5. MST Problems

#### 01. Prim's Algorithm

```cpp
/* QUESTION:

Given a weighted, undirected and connected graph of V vertices and E edges, the task is to find the sum of weights of the edges of the Minimum Spanning Tree.

Example:

Input: 
3 3
0 1 5
1 2 3
0 2 1

Output:
4
Explanation:

The Spanning Tree resulting in a weight
of 4 is shown above.

APPROACH:
- We will use Prim's algorithm to find the Minimum Spanning Tree (MST) of the graph.
- The idea is to start from any vertex (let's say vertex 0) and add it to the MST.
- Then, we will add the edges connected to vertex 0 to a priority queue (min-heap), where the edges are sorted based on their weights in ascending order.
- We will keep adding the edges with the minimum weight to the MST and add their connected vertices to the priority queue if they are not already in the MST.
- We will repeat this process until all vertices are added to the MST.

COMPLEXITY ANALYSIS:
- The time complexity of Prim's algorithm is O(V^2) using an adjacency matrix representation, where V is the number of vertices.
- If an adjacency list representation is used, the time complexity reduces to O(E + V log V), where E is the number of edges and log V is the time complexity of priority queue operations.
- The space complexity is O(V) for the priority queue and other data structures.

CODE:
*/

int minimumSpanningTree(vector<vector<int>>& edges, int n) {
    vector<pair<int, int>> adj[n];
    for (auto e : edges) {
        adj[e[0]].push_back({e[2], e[1]});
        adj[e[1]].push_back({e[2], e[0]});
    }

    vector<bool> mst(n);
    priority_queue<pair<int, int>, vector<pair<int, int>>, greater<pair<int, int>>> pq;
    pq.push({0, 0});
    int ans = 0;

    while (!pq.empty()) {
        auto node = pq.top();
        int u = node.second, uwt = node.first;
        pq.pop();

        if (!mst[u]) {
            mst[u] = true;
            ans += uwt;

            for (auto vec : adj[u]) {
                int v = vec.second, vwt = vec.first;
                if (!mst[v])
                    pq.push({vwt, v});
            }
        }
    }

    return ans;
}
```

#### 02. Kruskal's Algorithm

```cpp
/* QUESTION:

Given a weighted, undirected and connected graph of V vertices and E edges, the task is to find the sum of weights of the edges of the Minimum Spanning Tree.

Example:

Input: 
3 3
0 1 5
1 2 3
0 2 1

Output:
4
Explanation:

The Spanning Tree resulting in a weight
of 4 is shown above.

APPROACH:
- We will use Kruskal's algorithm to find the Minimum Spanning Tree (MST) of the graph.
- First, we will sort all the edges in non-decreasing order based on their weights.
- Then, we will initialize a Disjoint Set data structure to keep track of connected components.
- We will start adding edges one by one from the sorted list of edges to the MST.
- Before adding an edge (u, v) to the MST, we will check if u and v belong to the same connected component using the Disjoint Set data structure. If they do not belong to the same connected component, we will add the edge to the MST and union the connected components of u and v.
- We will repeat this process until all vertices are added to the MST.

COMPLEXITY ANALYSIS:
- The time complexity of Kruskal's algorithm is O(E log E), where E is the number of edges, due to the sorting step.
- The space complexity is O(V) for the Disjoint Set data structure and other data structures.

CODE:
*/

class DisjointSet {
    vector<int> parent, size;

public:
    DisjointSet(int n) {
        parent.resize(n);
        size.resize(n, 1);
        for (int i = 0; i < n; i++)
            parent[i] = i;
    }

    int findUParent(int node) {
        if (parent[node] == node)
            return node;
        return parent[node] = findUParent(parent[node]);
    }

    void unionBySize(int u, int v) {
        int uP = findUParent(u), vP = findUParent(v);
        if (uP == vP)
            return;
        if (size[uP] > size[vP]) {
            parent[vP] = uP;
            size[uP] += size[vP];
        } else {
            parent[uP] = vP;
            size[vP] += size[uP];
        }
    }
};

int minimumSpanningTree(vector<vector<int>>& edges, int n) {
    DisjointSet djs(n);
    sort(edges.begin(), edges.end());

    int ans = 0;
    for (auto e : edges) {
        int wt = e[0], u = e[1], v = e[2];
        if (djs.findUParent(u) != djs.findUParent(v)) {
            ans += wt;
            djs.unionBySize(u, v);
        }
    }

    return ans;
}
```

#### 03. Number of Operations to make Network

```cpp
/* QUESTION:

There are n computers numbered from 0 to n - 1 connected by ethernet cables connections forming a network where connections[i] = [ai, bi] represents a connection between computers ai and bi. Any computer can reach any other computer directly or indirectly through the network.

You are given an initial computer network connections. You can extract certain cables between two directly connected computers, and place them between any pair of disconnected computers to make them directly connected.

Return the minimum number of times you need to do this in order to make all the computers connected. If it is not possible, return -1.

APPROACH:
- We can use the Disjoint Set data structure to keep track of connected components and find the minimum number of times we need to add connections.
- If the number of connections is less than n - 1 (number of computers minus one), it means the network is disconnected, and we cannot make all the computers connected. In this case, we return -1.
- Otherwise, we initialize a Disjoint Set data structure with n nodes representing each computer.
- We iterate through the given connections and union the connected components of each pair of computers using the Disjoint Set data structure.
- After this, we count the number of disconnected components using the findUPar function of the Disjoint Set data structure.
- The minimum number of times we need to add connections to make all computers connected is the number of disconnected components minus one.

COMPLEXITY ANALYSIS:
- The time complexity of this approach is O(E + V), where E is the number of connections and V is the number of computers. The log V factor is due to the unionBySize operation in the Disjoint Set data structure.
- The space complexity is O(V) for the Disjoint Set data structure and other data structures.

CODE:
*/

class DisjointSet {
    vector<int> parent, size;

public:
    DisjointSet(int n) {
        parent.resize(n);
        size.resize(n, 1);
        for (int i = 0; i < n; i++)
            parent[i] = i;
    }

    int findUPar(int node) {
        if (parent[node] == node)
            return node;
        return parent[node] = findUPar(parent[node]);
    }

    void unionBySize(int u, int v) {
        int uP = findUPar(u), vP = findUPar(v);
        int uPSize = size[uP], vPSize = size[vP];
        if (uPSize > vPSize) {
            parent[vP] = uP;
            size[uP] += vPSize;
        } else {
            parent[uP] = vP;
            size[vP] += uPSize;
        }
    }

    int disconnected(int n) {
        int cnt = 0;
        for (int i = 0; i < n; i++) {
            if (parent[i] == i)
                cnt++;
        }
        return cnt;
    }
};

int makeConnected(int n, vector<vector<int>>& connections) {
    if (n - 1 > connections.size())
        return -1;

    DisjointSet djs(n);
    for (auto c : connections) {
        int u = c[0], v = c[1];
        if (djs.findUPar(u) != djs.findUPar(v))
            djs.unionBySize(u, v);
    }

    int ans = djs.disconnected(n);
    return ans - 1;
}
```

#### 04. Most stones removed

```cpp
/*
QUESTION:

On a 2D plane, we place n stones at some integer coordinate points. Each coordinate point may have at most one stone.

A stone can be removed if it shares either the same row or the same column as another stone that has not been removed.

Given an array stones of length n where stones[i] = [xi, yi] represents the location of the ith stone, return the largest possible number of stones that can be removed.

Example 1:

Input: stones = [[0,0],[0,1],[1,0],[1,2],[2,1],[2,2]]
Output: 5
Explanation: One way to remove 5 stones is as follows:
1. Remove stone [2,2] because it shares the same row as [2,1].
2. Remove stone [2,1] because it shares the same column as [0,1].
3. Remove stone [1,2] because it shares the same row as [1,0].
4. Remove stone [1,0] because it shares the same column as [0,0].
5. Remove stone [0,1] because it shares the same row as [0,0].
Stone [0,0] cannot be removed since it does not share a row/column with another stone still on the plane.

APPROACH:

To solve this problem, we can use the Disjoint Set data structure to group stones that share the same row or column.
- First, we find the minimum and maximum row and column values to calculate the size of the grid.
- Then, we iterate through the stones and perform the union operation for stones that share the same row or column.
- Finally, we count the number of disjoint sets and subtract it from the total number of stones to get the maximum number of stones that can be removed.

COMPLEXITY ANALYSIS:

Let n be the number of stones and m be the size of the grid.

- Building the Disjoint Set: O(n)
- Finding the number of disjoint sets: O(n)
- Overall Time Complexity: O(n)
- Space Complexity: O(n) for the Disjoint Set data structure

CODE:-
*/


class DisjointSet {
    vector<int> parent, size;

public:
    DisjointSet(int n) {
        size.resize(n, 1);
        parent.resize(n);
        for (int i = 0; i < n; i++)
            parent[i] = i;
    }

    int findUPar(int node) {
        if (parent[node] == node)
            return node;
        return parent[node] = findUPar(parent[node]);
    }

    void unionBySize(int u, int v) {
        int uP = findUPar(u), vP = findUPar(v);
        int uSize = size[uP], vSize = size[vP];
        if (uP == vP)
            return;
        if (uSize > vSize) {
            parent[vP] = uP;
            size[uP] += vSize;
        } else {
            parent[uP] = vP;
            size[vP] += uSize;
        }
    }

    int countComponents(int n) {
        int cnt = 0;
        for (int i = 0; i < n; i++) {
            if (parent[i] == i)
                cnt++;
        }
        return cnt;
    }
};

int makeConnected(int n, vector<vector<int>>& connections) {
    if (n - 1 > connections.size())
        return -1;

    DisjointSet djs(n);
    for (auto c : connections) {
        int u = c[0], v = c[1];
        if (djs.findUPar(u) != djs.findUPar(v))
            djs.unionBySize(u, v);
    }

    int components = djs.countComponents(n);
    return components - 1;
}```

#### 05. Account Merge

```cpp
/*
QUESTION:-
Given a list of accounts where each element accounts[i] is a list of strings, where the first element accounts[i][0] is a name, and the rest of the elements are emails representing emails of the account.
Now, we would like to merge these accounts. Two accounts definitely belong to the same person if there is some common email to both accounts. Note that even if two accounts have the same name, they may belong to different people as people could have the same name. A person can have any number of accounts initially, but all of their accounts definitely have the same name.
After merging the accounts, return the accounts in the following format: the first element of each account is the name, and the rest of the elements are emails in sorted order. The accounts themselves can be returned in any order.

Approach:
1. We use a disjoint-set data structure to group accounts that belong to the same person based on their common emails.
2. Create a disjoint-set and an unordered map to store email to account index mapping.
3. Iterate through the list of accounts, for each account, iterate through its emails, and add them to the unordered map with the corresponding account index as the value.
4. Iterate through the unordered map and union accounts that share common emails using the disjoint-set.
5. Create a set for each group of accounts and add the emails of each account to the corresponding set.
6. Iterate through the disjoint-set and create the final merged accounts list by grouping emails for each account based on their root in the disjoint-set.

Complexity Analysis:
- Let n be the number of accounts and m be the average number of emails per account.
- The time complexity of this approach is O(n*m*α(n)), where α(n) is the inverse Ackermann function, which grows very slowly and is nearly constant.
- The space complexity is O(n*m) to store the emails and their corresponding account indices in the unordered map, and O(n*m) to store the merged accounts in the final result.
*/

class DisjointSet {
public:
    vector<int> parent, size;

    DisjointSet(int n) {
        size.resize(n, 1);
        parent.resize(n);
        for (int i = 0; i < n; i++)
            parent[i] = i;
    }

    int findUPar(int node) {
        if (parent[node] == node)
            return node;
        return parent[node] = findUPar(parent[node]);
    }

    void unionSize(int u, int v) {
        int uP = findUPar(u), vP = findUPar(v);
        int uS = size[uP], vS = size[vP];
        if (uS > vS) {
            parent[vP] = uP;
            size[uP] += vS;
        } else {
            parent[uP] = vP;
            size[vP] += uS;
        }
    }
};

vector<vector<string>> accountsMerge(vector<vector<string>>& accounts) {
    unordered_map<string, vector<int>> emailToAccountIndex;
    int n = accounts.size();
    DisjointSet djs(n);

    for (int u = 0; u < n; u++) {
        for (int i = 1; i < accounts[u].size(); i++) {
            emailToAccountIndex[accounts[u][i]].push_back(u);
        }
    }

    for (auto [email, users] : emailToAccountIndex) {
        for (int i = 1; i < users.size(); i++) {
            if (djs.findUPar(users[i - 1]) != djs.findUPar(users[i]))
                djs.unionSize(users[i - 1], users[i]);
        }
    }

    set<string> userMail[n];
    for (int i = 0; i < n; i++) {
        for (int m = 1; m < accounts[i].size(); m++) {
            userMail[djs.findUPar(i)].insert(accounts[i][m]);
        }
    }

    vector<vector<string>> ans;
    for (int i = 0; i < n; i++) {
        if (userMail[i].empty()) continue;
        vector<string> temp;
        temp.push_back(accounts[i][0]);
        for (auto m : userMail[i])
            temp.push_back(m);
        ans.push_back(temp);
    }

    return ans;
}
```

#### 06. Number of islands 2

```cpp
/*
QUESTION:-
You are given an n x m 2D matrix, and an array of size k denoting the number of operations. The matrix elements are 0 if there is water or 1 if there is land. Originally, the 2D matrix is all 0, which means there is no land in the matrix. The array has k operator(s) and each operator has two integers A[i][0], A[i][1], which means that you can change the cell matrix[A[i][0]][A[i][1]] from sea to an island. Return how many islands are there in the matrix after each operation. You need to return an array of size k.
Note: An island means a group of 1s such that they share a common side.

Example 1:
Input: n = 4, m = 5, k = 4, A = {{1,1},{0,1},{3,3},{3,4}}
Output: 1 1 2 2
Explanation:
0.  00000
    00000
    00000
    00000
1.  00000
    01000
    00000
    00000
2.  01000
    01000
    00000
    00000
3.  01000
    01000
    00000
    00010
4.  01000
    01000
    00000
    00011
*/


/* 
Approach:
1. Create a disjoint set to represent islands.
2. Initialize an empty grid to track the islands.
3. For each operation (i.e., changing sea to land), do the following:
   a. If the cell is not already land, mark it as land and increment the island count.
   b. For the neighboring cells that are land, check if they belong to the same island or not.
      - If they don't belong to the same island, union the sets and decrement the island count.
4. Return the island count after each operation as the result.

Complexity Analysis:
- The time complexity of each operation is O(4 * alpha(n*m)) due to the union operation, where alpha(n*m) is the inverse Ackermann function.
- Since there are k operations, the overall time complexity is O(k * alpha(n*m)).
- The space complexity is O(n*m) for storing the grid and the disjoint set.

CODE:-
*/

class DisjointSet {
    vector<int> parent, size;

public:
    DisjointSet(int n) {
        size.resize(n, 1);
        parent.resize(n);
        for (int i = 0; i < n; i++) parent[i] = i;
    }

    int findUPar(int node) {
        if (parent[node] == node) return node;
        return parent[node] = findUPar(parent[node]);
    }

    void unionSize(int u, int v) {
        int up = findUPar(u), vp = findUPar(v);
        int us = size[up], vs = size[vp];
        if (us > vs) {
            parent[vp] = up;
            size[up] += vs;
        } else {
            parent[up] = vp;
            size[vp] += us;
        }
    }
};

bool isLand(int x, int y, vector<vector<int>>& grid) {
    return (x >= 0 && x < grid.size() && y >= 0 && y < grid[0].size() && grid[x][y] == 1);
}

vector<int> numOfIslands(int n, int m, vector<vector<int>>& operators) {
    vector<int> ans;
    int islands = 0;
    DisjointSet djs(n * m);
    vector<vector<int>> grid(n, vector<int>(m, 0));

    vector<int> dr = { -1, 1, 0, 0 };
    vector<int> dc = { 0, 0, -1, 1 };

    for (auto op : operators) {
        int x = op[0], y = op[1];
        if (grid[x][y] != 1) {
            grid[x][y] = 1;
            islands++;
            int id = x * m + y;
            for (int i = 0; i < 4; i++) {
                int nx = x + dr[i], ny = y + dc[i];
                if (isLand(nx, ny, grid)) {
                    int nid = nx * m + ny;
                    if (djs.findUPar(id) != djs.findUPar(nid)) {
                        djs.unionSize(id, nid);
                        islands--;
                    }
                }
            }
        }
        ans.push_back(islands);
    }
    return ans;
}
```

#### 07. Making Large Island

```cpp
/*
QUESTION:-
You are given an n x n binary matrix grid. You are allowed to change at most one 0 to be 1.
Return the size of the largest island in grid after applying this operation.
An island is a 4-directionally connected group of 1s.

Approach:
1. Create a disjoint set to represent islands and initialize it with all cells.
2. For each 1 cell, union it with its 4-directionally connected 1 cells in the disjoint set.
3. Then, traverse the grid to find each 0 cell and count the size of connected islands that can be formed by changing this 0 to 1.
4. Update the answer with the maximum island size found so far.
5. Return the maximum island size.

Complexity Analysis:
- The time complexity of creating the disjoint set is O(n^2) as we need to initialize it with all cells.
- The time complexity of the first pass (connecting 1 cells) is also O(n^2) as we traverse the entire grid once.
- The time complexity of the second pass (counting island size for 0 cells) is O(n^2) as we again traverse the entire grid.
- The time complexity of finding the maximum island size using the disjoint set is O(n^2) as we iterate through all cells.
- Overall, the time complexity of the solution is O(n^2).
- The space complexity is O(n^2) due to the disjoint set data structure.

CODE:-
*/

class DisjointSet {
public:
    vector<int> parent, size;

    DisjointSet(int n) {
        size.resize(n, 1);
        parent.resize(n);
        for (int i = 0; i < n; i++)
            parent[i] = i;
    }

    int findUPar(int node) {
        if (parent[node] == node)
            return node;
        return parent[node] = findUPar(parent[node]);
    }

    void unionBySize(int u, int v) {
        int uP = findUPar(u), vP = findUPar(v);
        int uSize = size[uP], vSize = size[vP];
        if (uSize > vSize) {
            parent[vP] = uP;
            size[uP] += vSize;
        } else {
            parent[uP] = vP;
            size[vP] += uSize;
        }
    }
};

bool isLand(int i, int j, vector<vector<int>>& grid){
    return (i >= 0 && i < grid.size() && j >= 0 && j < grid.size() && grid[i][j] == 1);
}

int largestIsland(vector<vector<int>>& grid) {
    int n = grid.size();

    vector<int> dr = {1, -1, 0, 0};
    vector<int> dc = {0, 0, 1, -1};

    DisjointSet djs(n * n);

    for (int i = 0; i < n; i++) {
        for (int j = 0; j < n; j++) {
            if (grid[i][j] == 1) {
                int id = i * n + j;
                for (int d = 0; d < 4; d++) {
                    int ni = i + dr[d], nj = j + dc[d];
                    if (isLand(ni, nj, grid)) {
                        int nid = ni * n + nj;
                        if (djs.findUPar(id) != djs.findUPar(nid))
                            djs.unionBySize(id, nid);
                    }
                }
            }
        }
    }
    int ans = INT_MIN;
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < n; j++) {
            if (grid[i][j] == 0) {
                unordered_set<int> st;
                for (int d = 0; d < 4; d++) {
                    int ni = i + dr[d], nj = j + dc[d];
                    if (isLand(ni, nj, grid)) {
                        int nid = ni * n + nj;
                        st.insert(djs.findUPar(nid));
                    }
                }
                int siz = 0;
                for (auto u : st)
                    siz += djs.size[u];
                ans = max(ans, siz + 1);
            }
        }
    }
    for (int cellNo = 0; cellNo < n * n; cellNo++) {
        ans = max(ans, djs.size[djs.findUPar(cellNo)]);
    }
    return ans;
}```

#### 08. Swim in rising water

```cpp
/*
QUESTION:-
You are given an n x n integer matrix grid where each value grid[i][j] represents the elevation at that point (i, j).
The rain starts to fall. At time t, the depth of the water everywhere is t. You can swim from a square to another 4-directionally adjacent square if and only if the elevation of both squares individually are at most t. You can swim infinite distances in zero time. Of course, you must stay within the boundaries of the grid during your swim.

Return the least time until you can reach the bottom right square (n - 1, n - 1) if you start at the top left square (0, 0).

Approach:
1. We use a priority queue (min heap) to keep track of the cells in increasing order of their elevations.
2. Start from the top left cell (0, 0) and add it to the priority queue with its elevation as the key.
3. Mark this cell as visited.
4. While the priority queue is not empty, pop the cell with the minimum elevation.
5. Update the answer with the maximum of the current elevation and the answer so far.
6. Check the 4-directionally adjacent cells of the current cell.
7. If the adjacent cell is within the boundaries and not visited, add it to the priority queue with its elevation as the key.
8. Mark the adjacent cell as visited.
9. Continue the process until we reach the bottom right cell (n-1, n-1).
10. The answer at this point will be the least time until we can reach the bottom right cell.

Complexity Analysis:
- We need to visit all cells of the grid, so the time complexity of the solution is O(n^2).
- We use a priority queue to store at most n^2 cells, so the space complexity is also O(n^2).

CODE:-
*/

typedef pair<int, pair<int, int>> dup;

int swimInWater(vector<vector<int>>& grid) {
    int n = grid.size();

    vector<vector<bool>> vis(n, vector<bool>(n));
    priority_queue<dup, vector<dup>, greater<dup>> pq;
    pq.push({grid[0][0], {0, 0}});
    vis[0][0] = true;

    vector<int> dr = {-1, 1, 0, 0};
    vector<int> dc = {0, 0, -1, 1};

    int ans = 0;

    while (!pq.empty()) {
        auto [uwt, cord] = pq.top();
        pq.pop();
        int x = cord.first, y = cord.second;
        ans = max(ans, uwt);
        if (x == n - 1 && y == n - 1) return ans;
        for (int i = 0; i < 4; i++) {
            int nx = x + dr[i], ny = y + dc[i];
            if (nx >= 0 && nx < n && ny >= 0 && ny < n && !vis[nx][ny]) {
                vis[nx][ny] = true;
                pq.push({grid[nx][ny], {nx, ny}});
            }
        }
    }

    return ans;
}
```

### 6. Other Algorithms

#### 01. Bridges in graph

```cpp
/*
QUESTION:-
There are n servers numbered from 0 to n - 1 connected by undirected server-to-server connections forming a network where connections[i] = [ai, bi] represents a connection between servers ai and bi. Any server can reach other servers directly or indirectly through the network.
A critical connection is a connection that, if removed, will make some servers unable to reach some other server.
Return all critical connections in the network in any order.

Approach:
1. We can use Tarjan's algorithm to find the critical connections in the network.
2. Tarjan's algorithm is used to find bridges in an undirected graph, which are exactly the critical connections.
3. We perform a depth-first search (DFS) on the graph and keep track of the timestamp (time) when each node is visited.
4. We also maintain two arrays, tin and low, to store the timestamp of each node and the lowest timestamp reachable from the node using a back edge or a cross edge, respectively.
5. During the DFS, if we encounter an edge (u, v) such that low[v] > tin[u], it means the edge (u, v) is a critical connection (bridge).
6. We add all such critical connections to the result.

Complexity Analysis:
- Let n be the number of servers and m be the number of connections in the network.
- The time complexity of this approach is O(n + m) since we perform a single DFS on the graph.
- The space complexity is O(n + m) to store the graph adjacency list and O(n) for the auxiliary arrays.
*/


int time;

void dfs(int node, int parent, int tin[], int low[], vector<int> adj[], vector<vector<int>>& ans, vector<bool>& vis) {
    vis[node] = true;
    low[node] = tin[node] = time;
    time++;

    for (auto v : adj[node]) {
        if (v == parent) continue;
        if (vis[v]) {
            low[node] = min(low[node], low[v]);
        } else {
            dfs(v, node, tin, low, adj, ans, vis);
            low[node] = min(low[node], low[v]);
            if (low[v] > tin[node])
                ans.push_back({v, node});
        }
    }
}

vector<vector<int>> criticalConnections(int n, vector<vector<int>>& connections) {
    time = 0;
    vector<int> adj[n];
    for (auto c : connections) {
        adj[c[0]].push_back(c[1]);
        adj[c[1]].push_back(c[0]);
    }
    vector<vector<int>> ans;
    vector<bool> vis(n);
    int tin[n], low[n];
    dfs(0, -1, tin, low, adj, ans, vis);
    return ans;
}
```

#### 02. Strongly Connected Components

```cpp
/*
QUESTION:-
Given a Directed Graph with V vertices (Numbered from 0 to V-1) and E edges, Find the number of strongly connected components in the graph.

Approach:
1. We can use Kosaraju's algorithm to find the number of strongly connected components (SCCs) in a directed graph.
2. Kosaraju's algorithm performs two DFS traversal on the graph to find SCCs.
3. In the first DFS traversal, we find the order of vertices in which they finish their DFS traversal (topological ordering).
4. In the second DFS traversal, we visit the vertices in reverse order of their finish times (based on the first DFS traversal) and mark the SCCs.
5. The number of SCCs will be the number of times we perform the second DFS traversal and find a new SCC.

Complexity Analysis:
- Let V be the number of vertices and E be the number of edges in the directed graph.
- The time complexity of Kosaraju's algorithm is O(V + E) as we perform two DFS traversals.
- The space complexity is O(V + E) to store the adjacency list and O(V) for the auxiliary arrays.
*/


void topo(int node, vector<bool>& vis, vector<vector<int>>& adj, stack<int>& st) {
    vis[node] = true;
    for (auto v : adj[node]) {
        if (!vis[v]) {
            topo(v, vis, adj, st);
        }
    }
    st.push(node);
}

void dfs(int node, vector<bool>& vis, vector<int> revadj[]) {
    vis[node] = true;
    for (auto v : revadj[node]) {
        if (!vis[v]) {
            dfs(v, vis, revadj);
        }
    }
}

int kosaraju(int V, vector<vector<int>>& adj) {
    stack<int> st;
    vector<bool> vis(V);
    for (int i = 0; i < V; i++) {
        if (!vis[i])
            topo(i, vis, adj, st);
    }

    vector<int> revadj[V];
    for (int i = 0; i < V; i++) {
        for (auto j : adj[i]) {
            revadj[j].push_back(i);
        }
    }

    int ans = 0;
    vector<bool> visi(V);
    while (!st.empty()) {
        int node = st.top();
        st.pop();
        if (!visi[node]) {
            dfs(node, visi, revadj);
            ans++;
        }
    }
    return ans;
}
```


## 14. Dynamic Programming

### 1. Intro to DP

#### 01. Find the nth fibonacci number

```cpp
/*
QUESTION:-
Find the nth fibonacci number.

Approach:
1. We can use dynamic programming to calculate the nth Fibonacci number.
2. We define a helper function fibo(n, dp) that calculates the nth Fibonacci number using memoization.
3. The function checks if the nth Fibonacci number is already calculated and stored in the dp array. If yes, it returns the value from dp.
4. Otherwise, it calculates the nth Fibonacci number by recursively calling fibo(n-1, dp) and fibo(n-2, dp) and stores the result in dp.
5. The base cases are when n is 0 or 1, in which case the function returns n.
6. In the main function, we take the input for n and create a dp array of size n+1 initialized with -1.
7. We then call the fibo function passing n and the dp array as arguments.
8. Finally, we print the value of dp[n], which represents the nth Fibonacci number.

Complexity Analysis:
- The time complexity of the fibo function is O(n) because we are calculating and storing the Fibonacci numbers from 0 to n.
- The space complexity is also O(n) to store the dp array.
*/

// Memoization
int fibo(int n, vector<int>& dp) {
    if (n == 0 || n == 1)
        return dp[n] = n;
    if (dp[n] != -1)
        return dp[n];
    return dp[n] = fibo(n - 1, dp) + fibo(n - 2, dp);
}

// Tabulation
int fiboTab(int n){
    vector<int> dp(n+1);
    dp[0] = 0, dp[1] = 1;
    for(int i=2; i<=n; i++){
            dp[i] = dp[i-1]+dp[i-2];
    }
    return dp[n];
}

int main() {
    int n;
    cin >> n;
    vector<int> dp(n + 1, -1);
    fibo(n, dp);
    cout << dp[n];
    return 0;
}
```

### 2. 1D DP

#### 01. Climbing Stairs

```cpp
/*
QUESTION:-
You are climbing a staircase. It takes n steps to reach the top.
Each time you can either climb 1 or 2 steps. In how many distinct ways can you climb to the top?

Approach:
1. We can use dynamic programming with memoization to calculate the number of distinct ways to climb the staircase.
2. We define a helper function fmemo(n, dp) that calculates the number of distinct ways to climb n steps using memoization.
3. The function checks if the number of ways to climb n steps is already calculated and stored in the dp array. If yes, it returns the value from dp.
4. Otherwise, it calculates the number of ways to climb n steps by recursively calling fmemo(n-1, dp) and fmemo(n-2, dp) and stores the result in dp.
5. The base cases are when n is 1 or 2, in which case the function returns n.
6. In the main function climbStairs(n), we check if n is 1 or 2. If yes, we directly return n as the number of distinct ways to climb.
7. Otherwise, we create a dp array of size n+1 initialized with -1 and call the fmemo function passing n and the dp array as arguments.

Complexity Analysis:
- The time complexity of the fmemo function is O(n) because we are calculating and storing the number of ways to climb n steps.
- The space complexity is also O(n) to store the dp array.
*/


// Memoization
int fmemo(int n, vector<int>& dp) {
    if (n == 1 || n == 2)
        return dp[n] = n;
    if (dp[n] != -1)
        return dp[n];
    return dp[n] = fmemo(n - 1, dp) + fmemo(n - 2, dp);
}

// Tabulation
int ftab(int n){
    vector<int> dp(n+1);
    dp[1] = 1, dp[2] = 2;
    for(int i=3; i<=n; i++)
        dp[i] = dp[i-1]+dp[i-2];
    return dp[n];
}

// Space Optimization
int fopt(int n){
    int p1 = 1, p2 = 2, ans = 0;
    for(int i=3; i<=n; i++){
        ans = p1+p2;
        p1 = p2, p2 = ans;
    }
    return ans;
}

int climbStairs(int n) {
    if (n == 1 || n == 2)
        return n;
    return fopt(n);
}

```

#### 02. Frog Jump

```cpp
/*
QUESTION:-
Geek wants to climb from the 0th stair to the (n-1)th stair. At a time, the Geek can climb either one or two steps.
A height[N] array is also given. Whenever the geek jumps from stair i to stair j, the energy consumed in the jump is abs(height[i] - height[j]), where abs() means the absolute difference.
Return the minimum energy that can be used by the Geek to jump from stair 0 to stair N-1.

Approach:
1. We can use dynamic programming with memoization to find the minimum energy required to jump from the 0th stair to the (n-1)th stair.
2. We define a helper function fmemo(i, h, dp) that calculates the minimum energy required to jump from the 0th stair to the ith stair using memoization.
3. The function checks if the minimum energy for the ith stair is already calculated and stored in the dp array. If yes, it returns the value from dp.
4. Otherwise, it calculates the minimum energy by taking two possible jumps - either from (i-1)th stair or from (i-2)th stair - and stores the result in dp[i].
5. The base case is when i is 0, in which case the function returns 0 as the Geek is already at the 0th stair.
6. In the main function minimumEnergy(height, n), we create a dp array of size n initialized with -1 and call the fmemo function passing n-1 (last stair), the height array, and the dp array as arguments.

Complexity Analysis:
- The time complexity of the fmemo function is O(n) because we are calculating and storing the minimum energy for each stair.
- The space complexity is also O(n) to store the dp array.
*/

// Memoization
int fmemo(int i, vector<int>& h, vector<int>& dp) {
    if (i == 0)
        return dp[i] = 0;

    if (dp[i] != -1)
        return dp[i];

    int s1 = INT_MAX, s2 = INT_MAX;
    if (i - 1 >= 0)
        s1 = fmemo(i - 1, h, dp) + abs(h[i - 1] - h[i]);
    if (i - 2 >= 0)
        s2 = fmemo(i - 2, h, dp) + abs(h[i - 2] - h[i]);

    return dp[i] = min(s1, s2);
}

// Tabulation
int ftab(int n, vector<int>& h){
    vector<int> dp(n);
    dp[0] = 0;
    for(int i=1; i<n; i++){
        int s1 = INT_MAX, s2 = INT_MAX;
        if(i-1>=0) s1 = dp[i-1]+abs(h[i-1]-h[i]);
        if(i-2>=0) s2 = dp[i-2]+abs(h[i-2]-h[i]);
        dp[i] = min(s1,s2);
    }
    return dp[n-1];
}

// Space Optimized
int fopt(int n, vector<int>& h){
    int p1 = 0, p2 = 0, ans = 0;
    for(int i=1; i<n; i++){
        int s1 = INT_MAX, s2 = INT_MAX;
        if(i-1>=0) s1 = p1+abs(h[i-1]-h[i]);
        if(i-2>=0) s2 = p2+abs(h[i-2]-h[i]);
        ans = min(s1,s2);
        p2 = p1; p1 = ans;
    }
    return ans;
}

int minimumEnergy(vector<int>& height, int n) {
    return fopt(n, height);
}

```

#### 03. Frog K Jumps

```cpp
/*
QUESTION:-
Geek wants to climb from the 0th stair to the (n-1)th stair. At a time, the Geek can climb k steps.
A height[N] array is also given. Whenever the geek jumps from stair i to stair j, the energy consumed in the jump is abs(height[i] - height[j]), where abs() means the absolute difference.
Return the minimum energy that can be used by the Geek to jump from stair 0 to stair N-1.

Example:
Input:
4 2
10 40 30 10
Output:
40

Explanation:
For 'n' = 4, 'k' = 2, height = {10, 40, 30, 10}

Initially, we are present at stone 1 having height 10. We can reach stone 3 as 'k' is 2. So, the cost incurred is |10 - 30| = 20.

Now, we are present at stone 3, we can reach stone 4 as 'k' is 2. So, the cost incurred is |30 - 10| = 20. So, the total cost is 40. We can show any other path will lead to greater cost.

Approach:
1. We can use dynamic programming with memoization to find the minimum energy required to jump from the 0th stair to the (n-1)th stair.
2. We define a helper function fmemo(i, k, h, dp) that calculates the minimum energy required to jump from the 0th stair to the ith stair using memoization.
3. The function checks if the minimum energy for the ith stair is already calculated and stored in the dp array. If yes, it returns the value from dp.
4. Otherwise, it calculates the minimum energy by considering all possible jumps from i-j (where j varies from 1 to k) and stores the result in dp[i].
5. The base case is when i is 0, in which case the function returns 0 as the Geek is already at the 0th stair.
6. In the main function minimizeCost(n, k, height), we create a dp array of size n initialized with -1 and call the fmemo function passing n-1 (last stair), k, the height array, and the dp array as arguments.

Complexity Analysis:
- The time complexity of the fmemo function is O(n*k) because we are calculating and storing the minimum energy for each stair and considering k possible jumps at each stair.
- The space complexity is also O(n) to store the dp array.
*/

// Memoization
int fmemo(int i, int k, vector<int>& h, vector<int>& dp) {
    if (i == 0)
        return dp[i] = 0;

    if (dp[i] != -1)
        return dp[i];

    int ans = INT_MAX, temp = INT_MAX;
    for (int j = 1; j <= k; j++) {
        if (i - j >= 0)
            temp = fmemo(i - j, k, h, dp) + abs(h[i] - h[i - j]);
        ans = min(ans, temp);
    }

    return dp[i] = ans;
}

// Tabulation
int ftab(int i, int k, vector<int>& h){
    int n = h.size();
    vector<int> dp(n,INT_MAX);
    dp[0] = 0;

    int temp = INT_MAX;
    for(int i=1; i<n; i++){
        for(int j=1; j<=k; j++){
            if(i-j >= 0) temp = dp[i-j]+abs(h[i]-h[i-j]);
            dp[i] = min(dp[i],temp);
        }
    }
    return dp[n-1];
}

int minimizeCost(int n, int k, vector<int>& height) {
    vector<int> dp(n, -1);
    return fmemo(n - 1, k, height, dp);
}
```

#### 04. House Robber

```cpp
/*
QUESTION:-
You are a professional robber planning to rob houses along a street. Each house has a certain amount of money stashed, the only constraint stopping you from robbing each of them is that adjacent houses have security systems connected, and it will automatically contact the police if two adjacent houses were broken into on the same night.

Given an integer array nums representing the amount of money of each house, return the maximum amount of money you can rob tonight without alerting the police.

Example 1:
Input: nums = [1,2,3,1]
Output: 4
Explanation: Rob house 1 (money = 1) and then rob house 3 (money = 3).
Total amount you can rob = 1 + 3 = 4.

Approach:
1. We can use dynamic programming with memoization to solve this problem.
2. We define a helper function fmemo(i, nums, dp) that calculates the maximum amount of money that can be robbed from the 0th to the ith house using memoization.
3. The function checks if the maximum amount for the ith house is already calculated and stored in the dp array. If yes, it returns the value from dp.
4. Otherwise, it calculates the maximum amount by considering two options:
   a) Rob the current house and add the money with the maximum amount from the (i-2)th house (since adjacent houses cannot be robbed).
   b) Skip the current house and take the maximum amount from the (i-1)th house.
5. The base case is when i is less than 0, in which case the function returns 0 as there are no houses to rob.
6. In the main function rob(nums), we create a dp array of size n initialized with -1 and call the fmemo function passing n-1 (last house), the nums array, and the dp array as arguments.

Complexity Analysis:
- The time complexity of the fmemo function is O(n) because we are calculating the maximum amount for each house only once and storing it in the dp array.
- The space complexity is also O(n) to store the dp array.
*/

//Memoization
int fmemo(int i, vector<int>& nums, vector<int>& dp) {
    if (i < 0)
        return 0;

    if (i == 0)
        return dp[i] = nums[i];

    if (dp[i] != -1)
        return dp[i];

    int take = nums[i] + fmemo(i - 2, nums, dp);
    int notake = fmemo(i - 1, nums, dp);
    return dp[i] = max(take, notake);
}

//Tabulation
int ftab(int n, vector<int>& nums){
    vector<int> dp(n);
    dp[0] = nums[0];
    for(int i=1; i<n; i++){
        int take = nums[i];
        if(i-2 >= 0) take += dp[i-2];
        int notake = dp[i-1];
        dp[i] = max(take,notake);
    }
    return dp[n-1];
}

//Space Optimization
int fopt(int n, vector<int>& nums){
    int p1 = nums[0], p2 = 0, ans = p1;
    for(int i=1; i<n; i++){
        int take = nums[i];
        if(i-2 >= 0) take += p2;
        int notake = p1;
        ans = max(take,notake);
        p2 = p1; p1 = ans;
    }
    return ans;
}


int rob(vector<int>& nums) {
    int n = nums.size();
    vector<int> dp(n, -1);
    return fmemo(n - 1, nums, dp);
}
```

#### 05. House Robber 2

```cpp
/*
QUESTION:-
You are a professional robber planning to rob houses along a street. Each house has a certain amount of money stashed. All houses at this place are arranged in a circle. That means the first house is the neighbor of the last one. Meanwhile, adjacent houses have a security system connected, and it will automatically contact the police if two adjacent houses were broken into on the same night.

Given an integer array nums representing the amount of money of each house, return the maximum amount of money you can rob tonight without alerting the police.

Example 1:
Input: nums = [2,3,2]
Output: 3
Explanation: You cannot rob house 1 (money = 2) and then rob house 3 (money = 2), because they are adjacent houses.

Approach:
1. Since the houses are arranged in a circle, the robber cannot rob the first and last house together as they are adjacent.
2. To solve this problem, we can divide it into two subproblems: one where the robber robs from the first house to the second-last house (excluding the last house), and another where the robber robs from the second house to the last house (excluding the first house).
3. We can use dynamic programming with memoization to calculate the maximum amount of money that can be robbed in each subproblem.
4. We define a helper function fmemo(e, i, nums, dp) that calculates the maximum amount of money that can be robbed from the e-th to the i-th house using memoization.
5. The function checks if the maximum amount for the i-th house is already calculated and stored in the dp array. If yes, it returns the value from dp.
6. Otherwise, it calculates the maximum amount by considering two options:
   a) Rob the current house and add the money with the maximum amount from the (i-2)th house (since adjacent houses cannot be robbed).
   b) Skip the current house and take the maximum amount from the (i-1)th house.
7. The base case is when i is less than e, in which case the function returns 0 as there are no houses to rob.
8. In the main function rob(nums), we first check if there is only one house. If yes, the robber can only rob that house, so we return the amount in that case.
9. Otherwise, we create a dp array of size n initialized with -1 and call the fmemo function twice: one for robbing from the first to the second-last house and the other for robbing from the second to the last house.
10. Finally, we return the maximum amount from the two subproblems, which gives the maximum amount the robber can rob without alerting the police.

Complexity Analysis:
- The time complexity of the fmemo function is O(n) because we are calculating the maximum amount for each house only once and storing it in the dp array.
- The space complexity is also O(n) to store the dp array.
*/

// Memoization
int fmemo(int e, int i, vector<int>& nums, vector<int>& dp) {
    if (i < e)
        return 0;

    if (i == e)
        return dp[i] = nums[i];

    if (dp[i] != -1)
        return dp[i];

    int take = nums[i] + fmemo(e, i - 2, nums, dp);
    int notake = fmemo(e, i - 1, nums, dp);
    return dp[i] = max(take, notake);
}

// Tabulation
int ftab(int e, int n, vector<int>& nums){
    vector<int> dp(n);
    dp[e] = nums[e];
    for(int i=e+1; i<n-(!e); i++){
        int take = nums[i];
        if(i-2>=e)
            take += dp[i-2];
        int notake = dp[i-1];
        dp[i] = max(take,notake);
    }
    return dp[n-1-(!e)];
}

// Space Optimization
int fopt(int e, int n, vector<int>& nums){
    int p1 = nums[e], p2 = 0, ans = 0;
    for(int i=e+1; i<n-(!e); i++){
        int take = nums[i];
        if(i-2>=e)
            take += p2;
        int notake = p1;
        ans = max(take,notake);
        p2 = p1; p1 = ans;
    }
    return ans;
}

int rob(vector<int>& nums) {
    int n = nums.size();
    if (n == 1)
        return nums[0];

    vector<int> dp(n, -1);
    int s = fmemo(1, n - 1, nums, dp); // Rob from 1st to 2nd-last house
    dp.assign(n, -1);
    int e = fmemo(0, n - 2, nums, dp); // Rob from 2nd to last house
    return max(s, e);
}
```

### 3. 2D DP

#### 01. Ninja Training

```cpp
/*
QUESTION:-
Geek is going for n days training program, he can perform any one of these three activities Running, Fighting, and Learning Practice. Each activity has some point on each day. As Geek wants to improve all his skills, he can't do the same activity on two consecutive days. Help Geek to maximize his merit points as we were given a 2D array of n*3 points corresponding to each day and activity.

Example:
Input:
n = 3
points = [[1,2,5],[3,1,1],[3,3,3]]
Output:
11
Explanation:
Geek will learn a new move and earn 5 points on the first day,
then on the second day, he will do running and earn 3 points,
and on the third day, he will do fighting and earn 3 points.
So, the maximum points is 11.

Approach:
1. To maximize the merit points, we need to find the maximum sum of points such that the Geek can't perform the same activity on two consecutive days.
2. We can solve this problem using dynamic programming with memoization (top-down approach).
3. We define a helper function fmemo(n, prev, points, memo) that calculates the maximum points the Geek can earn from the nth day onwards, given that on the (n-1)th day, he performed the activity indexed by 'prev'.
4. The function checks if the maximum points for the (n-1)th day and 'prev' activity is already calculated and stored in the memo array. If yes, it returns the value from memo.
5. Otherwise, it calculates the maximum points for the nth day by considering all three activities except the one performed on the (n-1)th day. It then adds the points for the nth day and recursively calls the function for the (n-1)th day with the new activity and updates the maximum points.
6. The base case is when n is less than 0, in which case the function returns 0 as there are no days to earn points.
7. In the main function maximumPoints(points, n), we create a dp (memo) array of size n initialized with -1 and call the fmemo function for the nth day with the initial activity as -1 (since no activity is performed on the first day).
8. Finally, we return the maximum points obtained for all three possible starting activities (running, fighting, learning practice) as the result.

Complexity Analysis:
- The time complexity of the fmemo function is O(n) because we are calculating the maximum points for each day only once and storing it in the memo array.
- The space complexity is also O(n) to store the memo array.

*/

//Memoization
int fmemo(int n, int prev, vector<vector<int>>& points, vector<vector<int>>& memo) {
    if (n < 0)
        return 0;

    if (prev != -1 && memo[n][prev] != -1) {
        return memo[n][prev];
    }

    int ans = 0;
    for (int i = 0; i < 3; i++) {
        if (i != prev) {
            int temp = points[n][i] + fmemo(n - 1, i, points, memo);
            ans = max(ans, temp);
        }
    }

    if (prev != -1) {
        memo[n][prev] = ans;
    }

    return ans;
}

//Tbaulation
int ftab(int n, vector<vector<int>>& points) {
    vector<vector<int>> dp(n, vector<int>(3, 0));

    // Base case: for the first row, the maximum points for each column are the points in that row.
    for (int i = 0; i < 3; i++) {
        dp[0][i] = points[0][i];
    }

    // Calculate the maximum points for each row while considering the previous row's choices.
    for (int i = 1; i < n; i++) {
        for (int j = 0; j < 3; j++) {
            for (int k = 0; k < 3; k++) {
                if (j != k) {
                    dp[i][j] = max(dp[i][j], points[i][j] + dp[i - 1][k]);
                }
            }
        }
    }

    // Find the maximum points among all choices for the last row.
    int ans = 0;
    for (int i = 0; i < 3; i++) {
        ans = max(ans, dp[n - 1][i]);
    }

    return ans;
}

int maximumPoints(vector<vector<int>>& points, int n) {
    vector<vector<int>> memo(n, vector<int>(3, -1));
    return fmemo(n - 1, -1, points, memo);
}
```

#### 02. Unique Paths

```cpp
/*
QUESTION:-
There is a robot on an m x n grid. The robot is initially located at the top-left corner (i.e., grid[0][0]). The robot tries to move to the bottom-right corner (i.e., grid[m - 1][n - 1]). The robot can only move either down or right at any point in time.

Given the two integers m and n, return the number of possible unique paths that the robot can take to reach the bottom-right corner.

Example 1:
Input: m = 3, n = 7
Output: 28

Approach:
1. We can solve this problem using dynamic programming with memoization (top-down approach).
2. We define a helper function fmemo(i, j, dp) that calculates the number of unique paths from the top-left corner (0, 0) to the cell (i, j) on the grid.
3. The function checks if the number of unique paths for the cell (i, j) is already calculated and stored in the dp array. If yes, it returns the value from dp.
4. Otherwise, it calculates the number of unique paths for the cell (i, j) by adding the number of unique paths from the cell above (i-1, j) and the cell to the left (i, j-1).
5. The base case is when i or j is less than 0, in which case the function returns 0 as there are no paths to reach those cells.
6. In the main function uniquePaths(m, n), we create a dp array of size m x n initialized with -1 and call the fmemo function for the bottom-right cell (m-1, n-1).
7. Finally, we return the number of unique paths obtained for the bottom-right cell as the result.

Complexity Analysis:
- The time complexity of the fmemo function is O(m x n) because we are calculating the number of unique paths for each cell only once and storing it in the dp array.
- The space complexity is also O(m x n) to store the dp array.

Note: The given test cases are generated such that the answer will be less than or equal to 2 x 10^9.
*/

//Memeoization
int fmemo(int i, int j, vector<vector<int>>& dp) {
    if (i < 0 || j < 0)
        return 0;

    if (dp[i][j] != -1)
        return dp[i][j];

    int top = fmemo(i - 1, j, dp);
    int left = fmemo(i, j - 1, dp);
    return dp[i][j] = top + left;
}

//Tabulation
int ftab(int m, int n){
    vector<vector<int>> dp(m,vector<int>(n));
    dp[0][0] = 1;
    for(int i=0; i<m; i++){
        for(int j=0; j<n; j++){
            if(i==0 && j==0) continue;
            int top = 0, left = 0;
            if(i-1>=0) top = top = dp[i-1][j];
            if(j-1>=0) left = dp[i][j-1];
            dp[i][j] = top+left;
        }
    }
    return dp[m-1][n-1];
}

//Space Optimization
int fopt(int m, int n){
    vector<int> prev(n);
    prev[0] = 1;
    for(int i=0; i<m; i++){
        vector<int> curr(n);
        curr[0] = 1;
        for(int j=0; j<n; j++){
            if(i==0 && j==0) continue;
            int top = 0, left = 0;
            if(i-1>=0) top = top = prev[j];
            if(j-1>=0) left = curr[j-1];
            curr[j] = top+left;
        }
        prev = curr;
    }
    return prev[n-1];
}


int uniquePaths(int m, int n) {
    vector<vector<int>> dp(m, vector<int>(n, -1));
    return fmemo(m - 1, n - 1, dp);
}

```

#### 03. Unique Paths 2

```cpp
/*
QUESTION:-
You are given an m x n integer array grid. There is a robot initially located at the top-left corner (i.e., grid[0][0]). The robot tries to move to the bottom-right corner (i.e., grid[m - 1][n - 1]). The robot can only move either down or right at any point in time.

An obstacle and space are marked as 1 or 0 respectively in grid. A path that the robot takes cannot include any square that is an obstacle.

Return the number of possible unique paths that the robot can take to reach the bottom-right corner.

Example:
Input: obstacleGrid = [[0,0,0],[0,1,0],[0,0,0]]
Output: 2
Explanation: There is one obstacle in the middle of the 3x3 grid above.
There are two ways to reach the bottom-right corner:
1. Right -> Right -> Down -> Down
2. Down -> Down -> Right -> Right

Approach:
1. We can solve this problem using dynamic programming with memoization (top-down approach).
2. We define a helper function fmemo(i, j, grid, dp) that calculates the number of unique paths from the top-left corner (0, 0) to the cell (i, j) on the grid.
3. The function checks if the number of unique paths for the cell (i, j) is already calculated and stored in the dp array. If yes, it returns the value from dp.
4. If the cell (i, j) contains an obstacle (i.e., grid[i][j] == 1), then there is no possible path through that cell, so the function returns 0.
5. Otherwise, it calculates the number of unique paths for the cell (i, j) by adding the number of unique paths from the cell above (i-1, j) and the cell to the left (i, j-1).
6. The base case is when i or j is less than 0, in which case the function returns 0 as there are no paths to reach those cells.
7. In the main function uniquePathsWithObstacles(obstacleGrid), we create a dp array of size m x n initialized with -1 and call the fmemo function for the bottom-right cell (m-1, n-1).
8. Finally, we return the number of unique paths obtained for the bottom-right cell as the result.

Complexity Analysis:
- The time complexity of the fmemo function is O(m x n) because we are calculating the number of unique paths for each cell only once and storing it in the dp array.
- The space complexity is also O(m x n) to store the dp array.

Note: The given test cases are generated such that the answer will be less than or equal to 2 x 10^9.
*/

// Memoization
int fmemo(int i, int j, vector<vector<int>>& grid, vector<vector<int>>& dp) {
    if (i < 0 || j < 0)
        return 0;

    if (dp[i][j] != -1)
        return dp[i][j];

    if (grid[i][j] == 1)
        return dp[i][j] = 0;

    int top = fmemo(i - 1, j, grid, dp);
    int left = fmemo(i, j - 1, grid, dp);
    return dp[i][j] = top + left;
}

// Tabulation
int ftab(int m, int n, vector<vector<int>>& grid){
    vector<vector<int>> dp(m,vector<int>(n));
    for(int i=0; i<m; i++){
        for(int j=0; j<n; j++){
            if(i==0 && j==0){
                dp[i][j] = 1;
                continue;
            }
            if(grid[i][j]==1){
                dp[i][j] = 0;
                continue;
            }
            int top = 0, left = 0;
            if(i-1>=0) top = dp[i-1][j];
            if(j-1>=0) left = dp[i][j-1];
            dp[i][j] = top+left;
        }
    }
    return dp[m-1][n-1];
}

// Space Optimization
int fopt(int m, int n, vector<vector<int>>& grid){
    vector<int> prev(n);
    for(int i=0; i<m; i++){
        vector<int> curr(n);
        for(int j=0; j<n; j++){
            if(grid[i][j]==1){
                curr[j]=0;
                continue;
            }
            if(i==0 && j==0){
                curr[j]=1;
                continue;
            }
            int top = 0, left = 0;
            if(i-1>=0) top = prev[j];
            if(j-1>=0) left = curr[j-1];
            curr[j] = top+left;
        }
        prev = curr;
    }
    return prev[n-1];
}

int uniquePathsWithObstacles(vector<vector<int>>& obstacleGrid) {
    int m = obstacleGrid.size(), n = obstacleGrid[0].size();
    if (obstacleGrid[0][0] == 1 || obstacleGrid[m - 1][n - 1] == 1)
        return 0;

    vector<vector<int>> dp(m, vector<int>(n, -1));
    return fmemo(m - 1, n - 1, obstacleGrid, dp);
}
```

#### 04. Minimum Path Sum

```cpp
/*
QUESTION:-
Given a m x n grid filled with non-negative numbers, find a path from top left to bottom right, which minimizes the sum of all numbers along its path.

Note: You can only move either down or right at any point in time.

Example 1:
Input: grid = [[1,3,1],[1,5,1],[4,2,1]]
Output: 7
Explanation: Because the path 1 → 3 → 1 → 1 → 1 minimizes the sum.

Approach:
1. We can solve this problem using dynamic programming with memoization (top-down approach).
2. We define a helper function fmemo(i, j, grid, dp) that calculates the minimum sum path to reach the cell (i, j) on the grid.
3. The function checks if the minimum sum path for the cell (i, j) is already calculated and stored in the dp array. If yes, it returns the value from dp.
4. If i or j is less than 0 (out of bounds), the function returns a large value (e.g., 1e9) to represent an invalid path.
5. The base case is when i and j are both 0, in which case the function returns the value in the cell (0, 0) as the minimum sum path.
6. Otherwise, it calculates the minimum sum path for the cell (i, j) by taking the minimum of the minimum sum paths from the cell above (i-1, j) and the cell to the left (i, j-1), and then adding the value in the current cell (grid[i][j]).
7. The result is stored in the dp array to avoid recomputation when the function is called with the same parameters again.

Complexity Analysis:
- The time complexity of the fmemo function is O(m x n) because we are calculating the minimum sum path for each cell only once and storing it in the dp array.
- The space complexity is also O(m x n) to store the dp array.

*/

// Memoization
int fmemo(int i, int j, vector<vector<int>>& grid, vector<vector<int>>& dp) {
    if (i < 0 || j < 0)
        return 1e9;

    if (dp[i][j] != -1)
        return dp[i][j];

    if (i == 0 && j == 0)
        return dp[i][j] = grid[i][j];

    int top = fmemo(i - 1, j, grid, dp);
    int left = fmemo(i, j - 1, grid, dp);
    return dp[i][j] = min(top, left) + grid[i][j];
}

// Tabulation
int ftab(int m, int n, vector<vector<int>>& grid){
    vector<vector<int>> dp(m,vector<int>(n));
    for(int i=0; i<m; i++){
        for(int j=0; j<n; j++){
            if(i==0 && j==0){
                dp[i][j] = grid[i][j];
                continue;
            }
            int top = 1e9, left = 1e9;
            if(i-1>=0) top = dp[i-1][j];
            if(j-1>=0) left = dp[i][j-1];
            dp[i][j] = min(top,left)+grid[i][j];
        }
    }
    return dp[m-1][n-1];
}

// Space Optimization
int fopt(int m, int n, vector<vector<int>>& grid){
    vector<int> prev(n);
    for(int i=0; i<m; i++){
        vector<int> curr(n);
        for(int j=0; j<n; j++){
            if(i==0 && j==0){
                curr[j] = grid[i][j];
                continue;
            }
            int top = 1e9, left = 1e9;
            if(i-1>=0) top = prev[j];
            if(j-1>=0) left = curr[j-1];
            curr[j] = min(top,left)+grid[i][j];
        }
        prev = curr;
    }
    return prev[n-1];
}

int minPathSum(vector<vector<int>>& grid) {
    int m = grid.size(), n = grid[0].size();
    vector<vector<int>> dp(m, vector<int>(n, -1));
    return fmemo(m - 1, n - 1, grid, dp);
}
```

#### 05. Minimum Path in Triangle

```cpp
/*
QUESTION:-
Given a triangle array, return the minimum path sum from top to bottom.

For each step, you may move to an adjacent number of the row below. More formally, if you are on index i on the current row, you may move to either index i or index i + 1 on the next row.

Example:
Input: triangle = [[2],[3,4],[6,5,7],[4,1,8,3]]
Output: 11
Explanation: The triangle looks like:
   2
  3 4
 6 5 7
4 1 8 3
The minimum path sum from top to bottom is 2 + 3 + 5 + 1 = 11 (underlined above).

Approach:
1. We can solve this problem using dynamic programming with memoization (top-down approach).
2. We define a helper function fmemo(i, j, n, tri, dp) that calculates the minimum path sum from the current cell (i, j) to the bottom of the triangle.
3. The function checks if the minimum path sum for the current cell is already calculated and stored in the dp array. If yes, it returns the value from dp.
4. If i is equal to n-1, it means we are at the last row of the triangle, so the minimum path sum is the value in the current cell (tri[i][j]).
5. Otherwise, the function calculates the minimum path sum for the current cell by taking the minimum of the minimum path sums from the cells directly below (i+1, j) and (i+1, j+1), and then adding the value in the current cell (tri[i][j]).
6. The result is stored in the dp array to avoid recomputation when the function is called with the same parameters again.

Complexity Analysis:
- The time complexity of the fmemo function is O(n^2) because we are calculating the minimum path sum for each cell only once and storing it in the dp array.
- The space complexity is also O(n^2) to store the dp array.

*/

// Memoization
int fmemo(int i, int j, int n, vector<vector<int>>& tri, vector<vector<int>>& dp) {
    if (dp[i][j] != -1)
        return dp[i][j];

    if (i == n - 1)
        return dp[i][j] = tri[i][j];

    int a = fmemo(i + 1, j, n, tri, dp);
    int b = fmemo(i + 1, j + 1, n, tri, dp);
    return dp[i][j] = min(a, b) + tri[i][j];
}

// Tabulation
int ftab(int n, vector<vector<int>>& tri){
    vector<vector<int>> dp(n,vector<int>(n));
    for(int i=n-1; i>=0; i--){
        for(int j=i; j>=0; j--){
            if(i==n-1){
                dp[i][j] = tri[i][j];
                continue;
            }
            int a = dp[i+1][j];
            int b = dp[i+1][j+1];
            dp[i][j] = min(a,b)+tri[i][j];
        }
    }
    return dp[0][0];
}

// Space Optimization
int fopt(int n, vector<vector<int>>& tri){
    vector<int> prev(n);
    for(int i=n-1; i>=0; i--){
        vector<int> curr(n);
        for(int j=i; j>=0; j--){
            if(i==n-1){
                curr[j] = tri[i][j];
                continue;
            }
            int a = prev[j];
            int b = prev[j+1];
            curr[j] = min(a,b)+tri[i][j];
        }
        prev = curr;
    }
    return prev[0];
}

int minimumTotal(vector<vector<int>>& triangle) {
    int n = triangle.size();
    vector<vector<int>> dp(n, vector<int>(n, -1));
    return fmemo(0, 0, n, triangle, dp);
}
```

#### 06. Minimum Falling Path Sum

```cpp
/*
QUESTION:-
Given an n x n array of integers matrix, return the minimum sum of any falling path through matrix.

A falling path starts at any element in the first row and chooses the element in the next row that is either directly below or diagonally left/right. Specifically, the next element from position (row, col) will be (row + 1, col - 1), (row + 1, col), or (row + 1, col + 1).

Example:
Input: matrix = [[2,1,3],[6,5,4],[7,8,9]]
Output: 13
Explanation: There are two falling paths with a minimum sum as shown.

Approach:
1. We can solve this problem using dynamic programming with memoization (top-down approach).
2. We define a helper function fmemo(i, j, mat, dp) that calculates the minimum sum of any falling path starting from cell (i, j).
3. The function checks if the minimum sum for the current cell (i, j) is already calculated and stored in the dp array. If yes, it returns the value from dp.
4. If i is 0, it means we are at the first row, so the minimum sum starting from this cell is the value in the current cell (mat[i][j]).
5. Otherwise, the function calculates the minimum sum for the current cell by taking the minimum of the minimum sums of the cells above it (i-1, j-1), (i-1, j), and (i-1, j+1), and then adding the value in the current cell (mat[i][j]).
6. The result is stored in the dp array to avoid recomputation when the function is called with the same parameters again.
7. Finally, we find the minimum falling path sum for all cells in the first row and return the smallest value.

Complexity Analysis:
- The time complexity of the fmemo function is O(n^2) since we are calculating the minimum sum for each cell only once and storing it in the dp array.
- The space complexity is also O(n^2) to store the dp array.

*/

// Memoization
int fmemo(int i, int j, vector<vector<int>>& mat, vector<vector<int>>& dp) {
    if (j < 0 || j >= mat[0].size())
        return 1e9;

    if (dp[i][j] != -1)
        return dp[i][j];

    if (i == 0)
        return dp[i][j] = mat[i][j];

    int a = fmemo(i - 1, j - 1, mat, dp);
    int b = fmemo(i - 1, j, mat, dp);
    int c = fmemo(i - 1, j + 1, mat, dp);

    return dp[i][j] = min(a, min(b, c)) + mat[i][j];
}

// Tabulation
int ftab(int n, vector<vector<int>>& mat){
    vector<vector<int>> dp(n,vector<int>(n));
    for(int i=0; i<n; i++){
        for(int j=0; j<n; j++){
            if(i==0){
                dp[i][j] = mat[i][j];
                continue;
            }
            int a = 1e9, c = 1e9;
            if(j-1>=0) a = dp[i-1][j-1];
            int b = dp[i-1][j];
            if(j+1<n) c = dp[i-1][j+1];
            dp[i][j] = min(a,min(b,c))+mat[i][j];
        }
    }
    int ans = INT_MAX;
    for(auto i:dp[n-1]) ans = min(ans,i);
    return ans;
}

// Space Optmization
int fopt(int n, vector<vector<int>>& mat){
    vector<int> prev(n);
    for(int i=0; i<n; i++){
        vector<int> curr(n);
        for(int j=0; j<n; j++){
            if(i==0){
                curr[j] = mat[i][j];
                continue;
            }
            int a = 1e9, c = 1e9;
            if(j-1>=0) a = prev[j-1];
            int b = prev[j];
            if(j+1<n) c = prev[j+1];
            curr[j] = min(a,min(b,c))+mat[i][j];
        }
        prev = curr;
    }
    int ans = INT_MAX;
    for(auto i:prev) ans = min(ans,i);
    return ans;
}

int minFallingPathSum(vector<vector<int>>& matrix) {
    int n = matrix.size();
    vector<vector<int>> dp(n, vector<int>(n, -1));

    int ans = 1e9;
    for (int i = 0; i < n; i++) {
        ans = min(ans, fmemo(n - 1, i, matrix, dp));
    }

    return ans;
}
```

### 4. DP on Subsequences

#### 01. Subset sum equal to k

```cpp
/*
QUESTION:-
Given an array of non-negative integers, and a value sum, determine if there is a subset of the given set with sum equal to given sum.

Example:
Input:
N = 6
arr[] = {3, 34, 4, 12, 5, 2}
sum = 9
Output: 1
Explanation: Here there exists a subset with sum = 9, 4+3+2 = 9.

Approach:
1. We can solve this problem using dynamic programming with memoization (top-down approach).
2. We define a helper function fmemo(i, sum, arr, dp) that checks if there is a subset of elements up to index i whose sum is equal to the given sum.
3. The function checks if the target sum is 0. If yes, it means we have found a subset with the given sum and returns true.
4. If i is 0, it means we are at the first element, so the function checks if the first element is equal to the target sum.
5. If the dp value for the current index and sum is already calculated, it returns the stored value.
6. If the current element (arr[i]) is less than or equal to the target sum, the function recursively checks for two cases: including the current element in the subset (by reducing the sum) or excluding it (by not changing the sum).
7. If any of the above cases returns true, the dp value for the current index and sum is updated to true.
8. Finally, we return the dp value for the last index and the given sum.

Complexity Analysis:
- The time complexity of the fmemo function is O(n * sum), where n is the number of elements in the array and sum is the target sum. This is because the function calculates the result for each index and sum only once and stores it in the dp array.
- The space complexity is also O(n * sum) to store the dp array.

*/


// Memoization
bool fmemo(int i, int sum, vector<int>& arr, vector<vector<int>>& dp) {
    if (sum == 0)
        return true;

    if (dp[i][sum] != -1)
        return dp[i][sum];

    if (i == 0)
        return dp[i][sum] = (sum == arr[i]);

    bool t = false;
    if (arr[i] <= sum)
        t = fmemo(i - 1, sum - arr[i], arr, dp);

    bool nt = fmemo(i - 1, sum, arr, dp);

    return dp[i][sum] = (t || nt);
}

// Tabulation
bool ftab(int n, int tar, vector<int>& arr){
    vector<vector<int>> dp(n,vector<int>(tar+1));
    for(int i=0; i<n; i++){
        for(int sum=0; sum<=tar; sum++){
            if(sum==0){
                dp[i][sum] = true;
                continue;
            }
            if(i==0){
                dp[i][sum] = (sum==arr[i]);
                continue;
            }
            bool t = false;
            if(arr[i] <= sum) t = dp[i-1][sum-arr[i]];
            bool nt = dp[i-1][sum];
            dp[i][sum] = (t || nt);
        }
    }
    return dp[n-1][tar];
}

// Space Optimization
bool fopt(int n, int tar, vector<int>& arr){
    vector<int> prev(tar+1);
    for(int i=0; i<n; i++){
        vector<int> curr(tar+1);
        for(int sum=0; sum<=tar; sum++){
            if(sum==0){
                curr[sum] = true;
                continue;
            }
            if(i==0){
                curr[sum] = (sum==arr[i]);
                continue;
            }
            bool t = false;
            if(arr[i] <= sum) t = prev[sum-arr[i]];
            bool nt = prev[sum];
            curr[sum] = (t || nt);
        }
        prev = curr;
    }
    return prev[tar];
}

bool isSubsetSum(vector<int> arr, int sum) {
    int n = arr.size();
    vector<vector<int>> dp(n, vector<int>(sum + 1, -1));

    return fmemo(n - 1, sum, arr, dp);
}
```

#### 02. Partition array in two equal sum subsets

```cpp
/*
QUESTION:

Given an integer array `nums`, return `true` if you can partition the array into two subsets such that the sum of the elements in both subsets is equal, or `false` otherwise.

Example 1:
Input: nums = [1,5,11,5]
Output: true
Explanation: The array can be partitioned as [1, 5, 5] and [11].

APPROACH:

- To solve this problem, we can use dynamic programming.
- We'll create a 2D DP array where `dp[i][j]` represents whether it's possible to select a subset from the first `i` elements of the `nums` array that sums up to `j`.
- The base case is when `j` is 0, in which case it's always possible to select an empty subset.
- For each element in the `nums` array, we have two choices: include it in the subset or exclude it.
- So, the recurrence relation becomes:
  dp[i][j] = dp[i - 1][j] (exclude nums[i]) || dp[i - 1][j - nums[i]] (include nums[i])

COMPLEXITY ANALYSIS:

- The time complexity of this approach is O(n * sum), where `n` is the number of elements in the `nums` array and `sum` is the sum of all elements.

CODE:
*/
// Memoization
bool fmemo(int i, int sum, vector<int>& arr, vector<vector<int>>& dp) {
    if (sum == 0)
        return true;

    if (dp[i][sum] != -1)
        return dp[i][sum];

    if (i == 0)
        return dp[i][sum] = (sum == arr[i]);

    bool t = false;
    if (arr[i] <= sum)
        t = fmemo(i - 1, sum - arr[i], arr, dp);

    bool nt = fmemo(i - 1, sum, arr, dp);

    return dp[i][sum] = (t || nt);
}

// Tabulation
bool ftab(int n, int tar, vector<int>& arr){
    vector<vector<int>> dp(n,vector<int>(tar+1));
    for(int i=0; i<n; i++){
        for(int sum=0; sum<=tar; sum++){
            if(sum==0){
                dp[i][sum] = true;
                continue;
            }
            if(i==0){
                dp[i][sum] = (sum==arr[i]);
                continue;
            }
            bool t = false;
            if(arr[i] <= sum) t = dp[i-1][sum-arr[i]];
            bool nt = dp[i-1][sum];
            dp[i][sum] = (t || nt);
        }
    }
    return dp[n-1][tar];
}

// Space Optimization
bool fopt(int n, int tar, vector<int>& arr){
    vector<int> prev(tar+1);
    for(int i=0; i<n; i++){
        vector<int> curr(tar+1);
        for(int sum=0; sum<=tar; sum++){
            if(sum==0){
                curr[sum] = true;
                continue;
            }
            if(i==0){
                curr[sum] = (sum==arr[i]);
                continue;
            }
            bool t = false;
            if(arr[i] <= sum) t = prev[sum-arr[i]];
            bool nt = prev[sum];
            curr[sum] = (t || nt);
        }
        prev = curr;
    }
    return prev[tar];
}

bool canPartition(vector<int>& nums) {
    int sum = 0, n = nums.size();
    for(auto i:nums) sum+=i;
    if(sum%2!=0) return false;
    int k = sum/2;
    vector<vector<int>> dp(n, vector<int>(k + 1, -1));
    return fmemo(n-1,k,nums,dp);
}
```

#### 03. Minimum Sum Partition

```cpp
/*
QUESTION:
Given an array arr of size n containing non-negative integers,
the task is to divide it into two sets S1 and S2 such that the absolute
difference between their sums is minimum and find the minimum difference

Example 1:
Input: N = 4, arr[] = {1, 6, 11, 5}
Output: 1
Explanation:
Subset1 = {1, 5, 6}, sum of Subset1 = 12
Subset2 = {11}, sum of Subset2 = 11

APPROACH:
- Calculate the sum of all elements in the array.
- Initialize a 2D dp array of size n x (sum + 1) to store if it is possible to achieve a sum 's' using the first 'i' elements.
- Initialize dp[i][0] to true, since an empty subset can have a sum of 0.
- For each element 'arr[i]' and each possible sum 's' from 1 to 'sum':
  - Check if it's possible to achieve a sum of 's' using the first 'i-1' elements, or using 's - arr[i]' and the first 'i-1' elements.
  - Update dp[i][s] accordingly.
- Iterate through the dp array for the last row and find the minimum absolute difference between the sum 's' and 'totalSum - s' for which dp[n-1][s] is true.

COMPLEXITY ANALYSIS:
- The time complexity of the solution is O(n * sum), where 'n' is the number of elements and 'sum' is the sum of all elements.
- The space complexity is O(n * sum) for the dp array.

CODE:
*/


bool ftab(int n, int tar, int arr[], vector<vector<int>>& dp){
    for(int i = 0; i < n; i++){
        for(int sum = 0; sum <= tar; sum++){
            if(sum == 0){
                dp[i][sum] = true;
                continue;
            }
            if(i == 0){
                dp[i][sum] = (sum == arr[i]);
                continue;
            }
            bool t = false;
            if(arr[i] <= sum) t = dp[i-1][sum - arr[i]];
            bool nt = dp[i-1][sum];
            dp[i][sum] = (t || nt);
        }
    }
    return dp[n-1][tar];
}

int minDifference(int arr[], int n){
    int totalSum = 0;
    for(int i = 0; i < n; i++) totalSum += arr[i];
    vector<vector<int>> dp(n, vector<int>(totalSum + 1));
    ftab(n, totalSum, arr, dp);
    int ans = INT_MAX;
    for(int i = 0; i <= totalSum; i++){
        if(dp[n-1][i])
            ans = min(ans, abs(i - (totalSum - i)));
    }
    return ans;
}
```

#### 04. Count number of subsets with sum K

```cpp
/*
QUESTION:
Given an array arr[] of non-negative integers and an integer sum, 
the task is to count all subsets of the given array with a sum 
equal to a given sum.

Note: Answer can be very large, so, output answer modulo 10^9+7

Example 1:
Input: N = 6, arr[] = {2, 3, 5, 6, 8, 10}
       sum = 10
Output: 3
Explanation: {2, 3, 5}, {2, 8}, {10}

APPROACH:
- We'll use a bottom-up dynamic programming approach using a 2D dp array.
- Initialize dp[i][j] as the number of subsets with sum 'j' using the first 'i' elements.
- Base cases:
  - dp[0][0] = 1 since an empty subset has a sum of 0.
  - dp[i][0] = 1 since there's always an empty subset.
- For each element 'arr[i]' and each possible sum 'j' from 1 to 'sum':
  - dp[i][j] = dp[i-1][j] (not taking the current element)
  - if 'arr[i]' is less than or equal to 'j', then dp[i][j] += dp[i-1][j-arr[i]] (taking the current element)
- Return dp[n][sum] which represents the number of subsets with sum 'sum' using all 'n' elements.

COMPLEXITY ANALYSIS:
- The time complexity of the solution is O(n * sum), where 'n' is the number of elements and 'sum' is the required sum.
- The space complexity is O(n * sum) for the dp array.

CODE:
*/


const int mod = 1e9 + 7;

// Memoization
int fmemo(int i, int tar, int arr[], vector<vector<int>>& dp){
    if(i == 0){
        if(tar == 0 && arr[i] == 0) return dp[i][tar] = 2;
        if(tar == 0) return dp[i][tar] = 1;
        return dp[i][tar] = (arr[i] == tar);
    }

    if(dp[i][tar] != -1) return dp[i][tar];

    int take = 0;
    if(arr[i] <= tar) take = fmemo(i - 1, tar - arr[i], arr, dp);
    int notake = fmemo(i - 1, tar, arr, dp);
    return dp[i][tar] = (take + notake) % mod;
}

// Tabulation
int ftab(int n, int sum, int arr[]){
    vector<vector<int>> dp(n,vector<int>(sum+1));
    for(int i=0; i<n; i++){
        for(int tar=0; tar<=sum; tar++){
            if(i==0){
                if(tar==0 && arr[i]==0) dp[i][tar] = 2;
                else if(tar==0) dp[i][tar] = 1;
                else dp[i][tar] =  (arr[i]==tar);
                continue;
            }
            int take = 0;
            if(arr[i] <= tar) take = dp[i-1][tar-arr[i]];
            int notake = dp[i-1][tar];
            dp[i][tar] =  (take+notake)%mod;
        }
    }
    return dp[n-1][sum];
}

// Space Optimization
int fopt(int n, int sum, int arr[]){
    vector<int> prev(sum+1);
    for(int i=0; i<n; i++){
        vector<int> curr(sum+1);
        for(int tar=0; tar<=sum; tar++){
            if(i==0){
                if(tar==0 && arr[i]==0) curr[tar] = 2;
                else if(tar==0) curr[tar] = 1;
                else curr[tar] =  (arr[i]==tar);
                continue;
            }
            int take = 0;
            if(arr[i] <= tar) take = prev[tar-arr[i]];
            int notake = prev[tar];
            curr[tar] =  (take+notake)%mod;
        }
        prev = curr;
    }
    return prev[sum];
}

int perfectSum(int arr[], int n, int sum){
    vector<vector<int>> dp(n, vector<int>(sum + 1, -1));
    return fmemo(n - 1, sum, arr, dp);
}
```

#### 05. Partition with given difference

```cpp
/*
QUESTION:
Given an array arr, partition it into two subsets(possibly empty) 
such that their union is the original array. Let the sum of the 
elements of these two subsets be S1 and S2. 

Given a difference d, count the number of partitions in which S1 is 
greater than or equal to S2 and the difference S1 and S2 is equal to d. 
Since the answer may be large, return it modulo 10^9 + 7.

Example 1:
Input:
n = 4, d = 3
arr[] = {5, 2, 6, 4}
Output: 1
Explanation:
There is only one possible partition of this array. 
Partition: {6, 4}, {5, 2}. The subset difference between subset sums is: (6 + 4) - (5 + 2) = 3.

APPROACH:
- We'll use a similar approach as used in the subset sum count problem.
- Initialize dp[i][j] as the number of subsets with sum 'j' using the first 'i' elements.
- Base cases:
  - dp[0][0] = 1 since an empty subset has a sum of 0.
  - dp[i][0] = 1 since there's always an empty subset.
- For each element 'arr[i]' and each possible sum 'j' from 1 to 'sum':
  - dp[i][j] = dp[i-1][j] (not taking the current element)
  - if 'arr[i]' is less than or equal to 'j', then dp[i][j] += dp[i-1][j-arr[i]] (taking the current element)
- Initialize 'ans' as 0.
- For each possible subset sum 'i':
  - Check if the difference between (i - (sum - i)) is equal to 'd'.
  - If it is, add the result of fmemo(n, i, arr, dp) to 'ans'.
- Return 'ans' % mod which represents the answer.

COMPLEXITY ANALYSIS:
- The time complexity of the solution is O(n * sum), where 'n' is the number of elements and 'sum' is the required sum.
- The space complexity is O(n * sum) for the dp array.

CODE:
*/


const int mod = 1e9 + 7;

// Memoization
int fmemo(int i, int tar, int arr[], vector<vector<int>>& dp){
    if(i == 0){
        if(tar == 0 && arr[i] == 0) return dp[i][tar] = 2;
        if(tar == 0) return dp[i][tar] = 1;
        return dp[i][tar] = (arr[i] == tar);
    }

    if(dp[i][tar] != -1) return dp[i][tar];

    int take = 0;
    if(arr[i] <= tar) take = fmemo(i - 1, tar - arr[i], arr, dp);
    int notake = fmemo(i - 1, tar, arr, dp);
    return dp[i][tar] = (take + notake) % mod;
}

// Tabulation
int ftab(int n, int sum, int arr[]){
    vector<vector<int>> dp(n,vector<int>(sum+1));
    for(int i=0; i<n; i++){
        for(int tar=0; tar<=sum; tar++){
            if(i==0){
                if(tar==0 && arr[i]==0) dp[i][tar] = 2;
                else if(tar==0) dp[i][tar] = 1;
                else dp[i][tar] =  (arr[i]==tar);
                continue;
            }
            int take = 0;
            if(arr[i] <= tar) take = dp[i-1][tar-arr[i]];
            int notake = dp[i-1][tar];
            dp[i][tar] =  (take+notake)%mod;
        }
    }
    return dp[n-1][sum];
}

// Space Optimization
int fopt(int n, int sum, int arr[]){
    vector<int> prev(sum+1);
    for(int i=0; i<n; i++){
        vector<int> curr(sum+1);
        for(int tar=0; tar<=sum; tar++){
            if(i==0){
                if(tar==0 && arr[i]==0) curr[tar] = 2;
                else if(tar==0) curr[tar] = 1;
                else curr[tar] =  (arr[i]==tar);
                continue;
            }
            int take = 0;
            if(arr[i] <= tar) take = prev[tar-arr[i]];
            int notake = prev[tar];
            curr[tar] =  (take+notake)%mod;
        }
        prev = curr;
    }
    return prev[sum];
}

int countPartitions(int n, int d, vector<int>& arr) {
    int sum = 0, ans = 0;
    for(auto i:arr) sum += i;
    vector<vector<int>> dp(n, vector<int>(sum + 1, -1));
    for(int i = 0; i <= sum; i++){
        if(i - (sum - i) == d)
            ans = (ans + fmemo(n - 1, i, arr, dp)) % mod;
    }
    return ans;
}
```

#### 06. 01 Knapsack

```cpp
/*
QUESTION:
Given weights and values of 'N' items, the task is to put these 
items in a knapsack of capacity 'W' to get the maximum total value 
in the knapsack. The constraint is that each item can either be 
picked completely or not at all (0-1 property).

Example:
Input: 
N = 3
W = 4
values[] = {1, 2, 3}
weight[] = {4, 5, 1}
Output: 3

APPROACH:
- This problem can be solved using Dynamic Programming (DP).
- Initialize a 2D DP array 'dp' where dp[i][j] represents the 
  maximum value that can be obtained using the first 'i' items 
  and having a knapsack capacity of 'j'.
- Base cases:
  - dp[0][j] = 0 for all j (no items available)
  - dp[i][0] = 0 for all i (no capacity)
- For each item 'i' and each possible capacity 'j':
  - If the weight of the current item is less than or equal to 'j':
    - dp[i][j] = max(dp[i-1][j], val[i] + dp[i-1][j-wt[i]])
  - Otherwise, dp[i][j] = dp[i-1][j] (item cannot be included)
- The required answer will be dp[N][W] where 'N' is the number of items 
  and 'W' is the knapsack capacity.

COMPLEXITY ANALYSIS:
- The time complexity of the solution is O(N * W), where 'N' is the 
  number of items and 'W' is the knapsack capacity.
- The space complexity is O(N * W) for the dp array.

CODE:
*/

// Memoization
int fmemo(int i, int val[], int wt[], int W, vector<vector<int>>& dp){
    if(i == 0){
        if(W >= wt[i]) return dp[i][W] = val[i];
        else return dp[i][W] = 0;
    }
    
    if(dp[i][W] != -1) return dp[i][W];
    
    int take = INT_MIN;
    if(W >= wt[i]) take = val[i] + fmemo(i-1, val, wt, W - wt[i], dp);
    int notake = fmemo(i-1, val, wt, W, dp);
    
    return dp[i][W] = max(take, notake);
}

// Tabulation
int ftab(int n, int val[], int wt[], int weight){
    vector<vector<int>> dp(n,vector<int>(weight+1));
    for(int i=0; i<n; i++){
        for(int W=0; W<=weight; W++){
            if(i==0){
                if(W >= wt[i]) dp[i][W] = val[i];
                else dp[i][W] = 0;
                continue;
            }
            int take = INT_MIN;
            if(W >= wt[i]) take = val[i]+dp[i-1][W-wt[i]];
            int notake = dp[i-1][W];
            dp[i][W] = max(take,notake);
        }
    }
    return dp[n-1][weight];
}

// Space Optimization
int fopt(int n, int val[], int wt[], int weight){
    vector<int> prev(weight+1);
    for(int i=0; i<n; i++){
        vector<int> curr(weight+1);
        for(int W=0; W<=weight; W++){
            if(i==0){
                if(W >= wt[i]) curr[W] = val[i];
                else curr[W] = 0;
                continue;
            }
            int take = INT_MIN;
            if(W >= wt[i]) take = val[i]+prev[W-wt[i]];
            int notake = prev[W];
            curr[W] = max(take,notake);
        }
        prev = curr;
    }
    return dp[n-1][weight];
}

int knapSack(int W, int wt[], int val[], int n) {
    vector<vector<int>> dp(n, vector<int>(W + 1, -1));
    return fmemo(n - 1, val, wt, W, dp);
}
```

#### 07. Coin Change

```cpp
/*
QUESTION:
Given an integer array 'coins' representing coins of different 
denominations and an integer 'amount' representing a total amount 
of money, the task is to return the fewest number of coins that 
you need to make up that amount. If that amount of money cannot 
be made up by any combination of the coins, return -1.

Example:
Input: coins = [1, 2, 5], amount = 11
Output: 3
Explanation: 11 = 5 + 5 + 1

APPROACH:
- This problem can be solved using Dynamic Programming (DP).
- Initialize a 2D DP array 'dp' where dp[i][j] represents the minimum 
  number of coins needed to make up amount 'j' using the first 'i' coins.
- Base case:
  - dp[i][0] = 0 for all 'i' (no coins needed to make 0 amount)
  - dp[0][j] = 1e9 (no way to make up any amount using 0 coins)
- For each coin 'i' and each possible amount 'j':
  - dp[i][j] = min(dp[i-1][j], dp[i][j - coins[i]] + 1)
- The required answer will be dp[n][amount] where 'n' is the number 
  of coins and 'amount' is the given total amount.

COMPLEXITY ANALYSIS:
- The time complexity of the solution is O(N * amount), where 'N' is 
  the number of coins and 'amount' is the given total amount.
- The space complexity is O(N * amount) for the dp array.

CODE:
*/

// Memoization
int fmemo(int i, int amt, vector<int>& coins, vector<vector<int>>& dp){
    if(amt == 0) return 0;
    if(i == 0){
        if(amt % coins[i] == 0) return amt / coins[i];
        else return 1e9;
    }

    if(dp[i][amt] != -1) return dp[i][amt];

    int take = 1e9;
    if(coins[i] <= amt) take = 1 + fmemo(i, amt - coins[i], coins, dp);
    int notake = fmemo(i - 1, amt, coins, dp);
    
    return dp[i][amt] = min(take, notake);
}

// Tabulation
int ftab(int n, int amount, vector<int>& coins){
    vector<vector<int>> dp(n,vector<int>(amount+1));
    for(int i=0; i<n; i++){
        for(int amt=0; amt<=amount; amt++){
            if(amt==0) {
                dp[i][amt] = 0;
                continue;
            }
            if(i==0){
                if(amt%coins[i]==0) dp[i][amt] =  amt/coins[i];
                else dp[i][amt] = 1e9;
                continue;
            }
            int take = 1e9;
            if(coins[i]<=amt) take = 1+dp[i][amt-coins[i]];
            int notake = dp[i-1][amt];
            dp[i][amt] = min(take,notake);
        }
    }
    return dp[n-1][amount];
}

// Space Optimization
int fopt(int n, int amount, vector<int>& coins){
    vector<int> prev(amount+1);
    for(int i=0; i<n; i++){
        vector<int> curr(amount+1);
        for(int amt=0; amt<=amount; amt++){
            if(amt==0) {
                curr[amt] = 0;
                continue;
            }
            if(i==0){
                if(amt%coins[i]==0) curr[amt] =  amt/coins[i];
                else curr[amt] = 1e9;
                continue;
            }
            int take = 1e9;
            if(coins[i]<=amt) take = 1+curr[amt-coins[i]];
            int notake = prev[amt];
            curr[amt] = min(take,notake);
        }
        prev = curr;
    }
    return prev[amount];
}

int coinChange(vector<int>& coins, int amount) {
    int n = coins.size();
    vector<vector<int>> dp(n, vector<int>(amount + 1, -1));
    int ans = fmemo(n - 1, amount, coins, dp);
    return (ans == 1e9) ? -1 : ans;
}
```

#### 08. Target Sum

```cpp
/*
QUESTION:
Given an array 'nums' and an integer 'target', the task is to count 
the number of ways to make the sum of elements of one subset equal 
to 'target'.

Example:
Input: nums = [1, 1, 1, 1, 1], target = 3
Output: 5
Explanation: There are 5 ways to achieve the target sum: 
{1, 1, 1}, {1, 2}, {2, 1}, {1, 2}, {3}

APPROACH:
- The problem can be reduced to finding the count of subsets with a 
  given sum.
- Initialize dp[i][j] as the number of subsets with sum 'j' using 
  the first 'i' elements.
- Base cases:
  - dp[0][0] = 1 since an empty subset has a sum of 0.
  - dp[i][0] = 1 since there's always an empty subset.
- For each element 'nums[i]' and each possible sum 'j' from 1 to 'target':
  - dp[i][j] = dp[i-1][j] (not taking the current element)
  - if 'nums[i]' is less than or equal to 'j', then dp[i][j] += dp[i-1][j-nums[i]] (taking the current element)
- The required answer will be dp[n][target] where 'n' is the number 
  of elements in the array.

COMPLEXITY ANALYSIS:
- The time complexity of the solution is O(n * target), where 'n' 
  is the number of elements in the array.
- The space complexity is O(n * target) for the dp array.

CODE:
*/


// Memoization
int fmemo(int i, int tar, int arr[], vector<vector<int>>& dp){
    if(i == 0){
        if(tar == 0 && arr[i] == 0) return dp[i][tar] = 2;
        if(tar == 0) return dp[i][tar] = 1;
        return dp[i][tar] = (arr[i] == tar);
    }

    if(dp[i][tar] != -1) return dp[i][tar];

    int take = 0;
    if(arr[i] <= tar) take = fmemo(i - 1, tar - arr[i], arr, dp);
    int notake = fmemo(i - 1, tar, arr, dp);
    return dp[i][tar] = (take + notake);
}

// Tabulation
int ftab(int n, int sum, int arr[]){
    vector<vector<int>> dp(n,vector<int>(sum+1));
    for(int i=0; i<n; i++){
        for(int tar=0; tar<=sum; tar++){
            if(i==0){
                if(tar==0 && arr[i]==0) dp[i][tar] = 2;
                else if(tar==0) dp[i][tar] = 1;
                else dp[i][tar] =  (arr[i]==tar);
                continue;
            }
            int take = 0;
            if(arr[i] <= tar) take = dp[i-1][tar-arr[i]];
            int notake = dp[i-1][tar];
            dp[i][tar] =  (take+notake);
        }
    }
    return dp[n-1][sum];
}

// Space Optimization
int fopt(int n, int sum, int arr[]){
    vector<int> prev(sum+1);
    for(int i=0; i<n; i++){
        vector<int> curr(sum+1);
        for(int tar=0; tar<=sum; tar++){
            if(i==0){
                if(tar==0 && arr[i]==0) curr[tar] = 2;
                else if(tar==0) curr[tar] = 1;
                else curr[tar] =  (arr[i]==tar);
                continue;
            }
            int take = 0;
            if(arr[i] <= tar) take = prev[tar-arr[i]];
            int notake = prev[tar];
            curr[tar] =  (take+notake);
        }
        prev = curr;
    }
    return prev[sum];
}

int findTargetSumWays(vector<int>& nums, int target) {
    int n = nums.size(), sum = 0; 
    for(auto i:nums) sum += i;
    vector<vector<int>> dp(n, vector<int>(sum + 1, -1));
    return fmemo(n - 1, target, nums, dp);
}
```

#### 09. Coin Change 2

```cpp
/*
QUESTION:
Given an integer array 'coins' representing coins of different 
denominations and an integer 'amount' representing a total amount 
of money, the task is to return the number of combinations that 
make up that amount using the given coins. If that amount of money 
cannot be made up by any combination of the coins, return 0.

Example:
Input: amount = 5, coins = [1, 2, 5]
Output: 4
Explanation: There are four ways to make up the amount:
5 = 5
5 = 2 + 2 + 1
5 = 2 + 1 + 1 + 1
5 = 1 + 1 + 1 + 1 + 1

APPROACH:
- This problem can be solved using Dynamic Programming (DP).
- Initialize a 2D DP array 'dp' where dp[i][j] represents the number 
  of combinations to make up amount 'j' using the first 'i' coins.
- Base case:
  - dp[i][0] = 1 for all 'i' (one way to make 0 amount with any coin)
- For each coin 'i' and each possible amount 'j':
  - dp[i][j] = dp[i-1][j] + dp[i][j-coins[i]]
- The required answer will be dp[n][amount] where 'n' is the number 
  of coins and 'amount' is the given total amount.

COMPLEXITY ANALYSIS:
- The time complexity of the solution is O(N * amount), where 'N' is 
  the number of coins and 'amount' is the given total amount.
- The space complexity is O(N * amount) for the dp array.

CODE:
*/

// Memoization
int fmemo(int i, int tar, vector<int>& arr, vector<vector<int>>& dp){
    if(i == 0){
        if(tar % arr[i] != 0) return 0;
        return 1;
    }

    if(dp[i][tar] != -1) return dp[i][tar];

    int take = 0;
    if(arr[i] <= tar) take = fmemo(i, tar - arr[i], arr, dp);
    int notake = fmemo(i - 1, tar, arr, dp);
    
    return dp[i][tar] = (take + notake);
}

// Tabulation
 int ftab(int n, int amount, vector<int>& arr){
    vector<vector<int>> dp(n,vector<int>(amount+1));
    for(int i=0; i<n; i++){
        for(int tar=0; tar<=amount; tar++){
            if(i == 0){
                if(tar % arr[i]!=0) dp[i][tar] = 0;
                else dp[i][tar] = 1;
                continue;
            }
            int take = 0;
            if(arr[i] <= tar) take = dp[i][tar-arr[i]];
            int notake = dp[i-1][tar];
            dp[i][tar] = (take + notake);
        }
    }
    return dp[n-1][amount];
}

// Space Optimization
int fopt(int n, int amount, vector<int>& arr){
    vector<int> prev(amount+1);
    for(int i=0; i<n; i++){
        vector<int> curr(amount+1);
        for(int tar=0; tar<=amount; tar++){
            if(i == 0){
                if(tar % arr[i]!=0) curr[tar] = 0;
                else curr[tar] = 1;
                continue;
            }
            int take = 0;
            if(arr[i] <= tar) take = curr[tar-arr[i]];
            int notake = prev[tar];
            curr[tar] = (take + notake);
        }
        prev = curr;
    }
    return prev[amount];
}

int change(int amount, vector<int>& coins) {
    int n = coins.size();
    vector<vector<int>> dp(n, vector<int>(amount + 1, -1));
    return fmemo(n - 1, amount, coins, dp);
}
```

#### 10. Unbounded Knapsack

```cpp
/*
QUESTION:
Given a set of N items, each with a weight and a value, represented 
by the arrays w[] and val[] respectively, and a knapsack with weight 
limit 'W', the task is to fill the knapsack in such a way that we 
can get the maximum profit. Return the maximum profit.
Note: Each item can be taken any number of times.

Example:
Input: N = 2, W = 3
val[] = {1, 1}
wt[] = {2, 1}
Output: 3
Explanation: 
1. Pick the 2nd element thrice.
2. Total profit = 1 + 1 + 1 = 3. Also the total weight = 1 + 1 + 1 = 3 
   which is <= W.

APPROACH:
- This problem can be solved using Dynamic Programming (DP).
- Initialize a 2D DP array 'dp' where dp[i][j] represents the maximum 
  profit that can be obtained by using items from 0 to 'i' with a total 
  weight of 'j'.
- Base case: dp[0][j] = j / wt[0] * val[0] (maximum profit with only 
  the first item)
- For each item 'i' and each possible total weight 'j':
  - dp[i][j] = max(dp[i-1][j], val[i] + dp[i][j - wt[i]])
- The required answer will be dp[N-1][W] where 'N' is the number of items 
  and 'W' is the given weight limit.

COMPLEXITY ANALYSIS:
- The time complexity of the solution is O(N * W), where 'N' is the number 
  of items and 'W' is the given weight limit.
- The space complexity is O(N * W) for the dp array.

CODE:
*/

// Memoization
int fmemo(int i, int val[], int wt[], int W, vector<vector<int>>& dp){
    if(i == 0){
        if(W >= wt[i]){
            return dp[i][W] = (W / wt[i]) * val[i];
        }
        else return dp[i][W] = 0;
    }
    
    if(dp[i][W] != -1) return dp[i][W];
    
    int take = INT_MIN;
    if(W >= wt[i]) take = val[i] + fmemo(i, val, wt, W - wt[i], dp);
    int notake = fmemo(i - 1, val, wt, W, dp);
    
    return dp[i][W] = max(take, notake);
}

// Tabulation
int ftab(int n, int val[], int wt[], int weight){
    vector<vector<int>> dp(n,vector<int>(weight+1));
    for(int i=0; i<n; i++){
        for(int W=0; W<=weight; W++){
            if(i==0){
                if(W >= wt[i]) dp[i][W] = (W/wt[i])*val[i];
                else dp[i][W] = 0;
                continue;
            }
            int take = INT_MIN;
            if(W >= wt[i]) take = val[i]+dp[i][W-wt[i]];
            int notake = dp[i-1][W];
            dp[i][W] = max(take,notake);
        }
    }
    return dp[n-1][weight];
}

// Space Optimization
int fopt(int n, int val[], int wt[], int weight){
    vector<int> prev(weight+1);
    for(int i=0; i<n; i++){
        vector<int> curr(weight+1);
        for(int W=0; W<=weight; W++){
            if(i==0){
                if(W >= wt[i]) curr[W] = (W/wt[i])*val[i];
                else curr[W] = 0;
                continue;
            }
            int take = INT_MIN;
            if(W >= wt[i]) take = val[i]+curr[W-wt[i]];
            int notake = prev[W];
            curr[W] = max(take,notake);
        }
        prev = curr;
    }
    return dp[n-1][weight];
}


int knapSack(int N, int W, int val[], int wt[]){
    vector<vector<int>> dp(N, vector<int>(W + 1, -1));
    return fmemo(N - 1, val, wt, W, dp);
}
```

#### 11. Rod Cutting Problem

```cpp
/*
QUESTION:
Given a rod of length 'N' inches and an array of prices 'price[]', where 
price[i] denotes the value of a piece of length 'i', determine the maximum 
value obtainable by cutting up the rod and selling the pieces.

Example:
Input: N = 8, Price[] = {1, 5, 8, 9, 10, 17, 17, 20}
Output: 22
Explanation: The maximum obtainable value is 22 by cutting in two pieces 
             of lengths 2 and 6, i.e., 5 + 17 = 22.

APPROACH:
- This problem can be solved using Dynamic Programming (DP).
- Initialize a 2D DP array 'dp' where dp[i][j] represents the maximum 
  value obtainable by cutting a rod of length 'i' with available pieces 
  up to length 'j'.
- Base case: dp[0][j] = 0 (no rod, so value is 0)
- For each length 'i' and each possible total length 'j':
  - dp[i][j] = max(dp[i-1][j], price[i] + dp[i][j - i])
- The required answer will be dp[N][N] where 'N' is the given length of 
  the rod.

COMPLEXITY ANALYSIS:
- The time complexity of the solution is O(N^2), where 'N' is the length 
  of the rod.
- The space complexity is O(N^2) for the dp array.

CODE:
*/

// Memeoization
int fmemo(int i, int val[], int W, vector<vector<int>>& dp){
    if(i == 1){
        return (W / i) * val[i - 1];
    }
    
    if(dp[i][W] != -1) return dp[i][W];
    
    int take = INT_MIN;
    if(W >= i) take = val[i - 1] + fmemo(i, val, W - i, dp);
    int notake = fmemo(i - 1, val, W, dp);
    
    return dp[i][W] = max(take, notake);
}

// Tabulation
int ftab(int n, int val[]){
    vector<vector<int>> dp(n+1,vector<int>(n+1));
    for(int i=1; i<n; i++){
        for(int W=0; W<=n; W++){
            if(i==1){
                dp[i][W] = (W / i) * val[i - 1];
                continue;
            }
            int take = INT_MIN;
            if(W >= i) take = val[i]+dp[i][W-i];
            int notake = dp[i-1][W];
            dp[i][W] = max(take,notake);
        }
    }
    return dp[n][n];
}

int cutRod(int price[], int N) {
    vector<vector<int>> dp(N + 1, vector<int>(N + 1, -1));
    return fmemo(N, price, N, dp);
}
```

### 5. DP on Strings

#### 01. Longest Common Subsequence

```cpp
/*
QUESTION:
Given two strings 'text1' and 'text2', return the length of their longest 
common subsequence. If there is no common subsequence, return 0.

A subsequence of a string is a new string generated from the original 
string with some characters (can be none) deleted without changing the 
relative order of the remaining characters.

Example:
Input: text1 = "abcde", text2 = "ace"
Output: 3
Explanation: The longest common subsequence is "ace" and its length is 3.

APPROACH:
- This problem can be solved using Dynamic Programming (DP).
- Initialize a 2D DP array 'dp' where dp[i][j] represents the length of 
  the longest common subsequence between the prefixes text1[0..i] and 
  text2[0..j].
- Base case: dp[i][0] = 0 (empty second string) and dp[0][j] = 0 
  (empty first string).
- For each character at index 'i' in text1 and each character at index 
  'j' in text2:
  - If text1[i] == text2[j], then dp[i][j] = dp[i-1][j-1] + 1
  - Else, dp[i][j] = max(dp[i-1][j], dp[i][j-1])
- The required answer will be dp[n-1][m-1] where 'n' is the length of 
  text1 and 'm' is the length of text2.

COMPLEXITY ANALYSIS:
- The time complexity of the solution is O(n*m), where 'n' and 'm' are 
  the lengths of text1 and text2 respectively.
- The space complexity is O(n*m) for the dp array.

CODE:
*/

// Memoization
int fmemo(int i, int j, string& s, string& r, vector<vector<int>>& dp){
    if(i < 0 || j < 0) return 0;

    if(dp[i][j] != -1) return dp[i][j];

    if(s[i] == r[j]) return dp[i][j] = fmemo(i - 1, j - 1, s, r, dp) + 1;
    else return dp[i][j] = max(fmemo(i - 1, j, s, r, dp), fmemo(i, j - 1, s, r, dp));
}

// Tabulation
int ftab(int n, int m, string& s, string& r){
    vector<vector<int>> dp(n+1,vector<int>(m+1,0));
    for(int i=1; i<=n; i++){
        for(int j=1; j<=m; j++){
            if(s[i-1]==r[j-1]) dp[i][j] = dp[i-1][j-1]+1;
            else dp[i][j] = max(dp[i-1][j],dp[i][j-1]);
        }
    }
    return dp[n][m];
}

// Space Optimization
int fopt(int n, int m, string& s, string& r){
    vector<int> prev(m+1,0);
    for(int i=1; i<=n; i++){
        vector<int> curr(m+1,0);
        for(int j=1; j<=m; j++){
            if(s[i-1]==r[j-1]) curr[j] = prev[j-1]+1;
            else curr[j] = max(prev[j],curr[j-1]);
        }
        prev = curr;
    }
    return prev[m];
}

int longestCommonSubsequence(string text1, string text2) {
    int n = text1.size(), m = text2.size();
    vector<vector<int>> dp(n, vector<int>(m, -1));
    return fmemo(n - 1, m - 1, text1, text2, dp);
}
```

#### 02. Print the LCS

```cpp
/*
QUESTION:
Print the Longest Common Subsequence between two strings.

APPROACH:
- We will use dynamic programming to find the longest common subsequence (LCS) between two strings.
- We will create a 2D array 'dp' of size (n+1) x (m+1), where n is the length of the first string and m is the length of the second string.
- dp[i][j] will store the length of LCS between the first i characters of string s1 and the first j characters of string s2.
- We will iterate through the strings and fill up the dp array as follows:
  - If s1[i-1] matches s2[j-1], then dp[i][j] = dp[i-1][j-1] + 1, as we are extending the LCS by one character.
  - Otherwise, dp[i][j] = max(dp[i-1][j], dp[i][j-1]), taking the maximum length LCS till the previous characters.
- Once the dp array is filled, we will backtrack from the bottom-right corner (dp[n][m]) to reconstruct the LCS.
- We will start from dp[n][m] and go to dp[0][0], following the conditions mentioned above. If s1[i-1] matches s2[j-1], we add that character to the LCS.
- Finally, we reverse the obtained LCS to get the correct order.

COMPLEXITY ANALYSIS:
- The time complexity of the dynamic programming part is O(n * m), where n is the length of the first string and m is the length of the second string.
- The space complexity is also O(n * m) due to the dp array.
- The space required for storing the LCS is O(min(n, m)), which is the maximum length of the LCS.
- Overall, the algorithm runs in O(n * m) time and O(n * m) space.

CODE:
*/


void ftab(int n, int m, string &s1, string &s2, vector<vector<int>> &dp) {
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= m; j++) {
            if (s1[i - 1] == s2[j - 1])
                dp[i][j] = dp[i - 1][j - 1] + 1;
            else
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1]);
        }
    }
}

string findLCS(int n, int m, string &s1, string &s2) {
    vector<vector<int>> dp(n + 1, vector<int>(m + 1));
    ftab(n, m, s1, s2, dp);
    int i = n, j = m;
    string lcs = "";
    while (i > 0 && j > 0) {
        if (s1[i - 1] == s2[j - 1]) {
            lcs += s1[i - 1];
            i = i - 1;
            j = j - 1;
        } else {
            if (dp[i - 1][j] > dp[i][j - 1])
                i = i - 1;
            else
                j = j - 1;
        }
    }
    reverse(lcs.begin(), lcs.end());
    return lcs;
}
```

#### 03. Longest Common Substring

```cpp
/*
QUESTION:
Given two strings. The task is to find the length of the longest common substring.

Example:
Input: S1 = "ABCDGH", S2 = "ACDGHR", n = 6, m = 6
Output: 4
Explanation: The longest common substring is "CDGH" which has length 4.

APPROACH:
- This problem can be solved using Dynamic Programming (DP).
- Initialize a 2D DP array 'dp' where dp[i][j] represents the length of 
  the longest common suffix of substrings S1[0..i-1] and S2[0..j-1].
- Initialize a variable 'maxi' to keep track of the maximum length found.
- For each character at index 'i' in S1 and each character at index 'j' 
  in S2:
  - If S1[i] == S2[j], then dp[i][j] = dp[i-1][j-1] + 1
  - Else, dp[i][j] = 0 (as no common suffix found)
  - Update 'maxi' with dp[i][j]
- The required answer will be 'maxi'.

COMPLEXITY ANALYSIS:
- The time complexity of the solution is O(n*m), where 'n' and 'm' are 
  the lengths of S1 and S2 respectively.
- The space complexity is O(n*m) for the dp array.

CODE:
*/

int maxi = 0;

int fmemo(int i, int j, string& s, string& r, vector<vector<int>>& dp){
    if(i < 0 || j < 0) return 0;

    if(dp[i][j] != -1) return dp[i][j];

    if(s[i] == r[j]){
        dp[i][j] = fmemo(i - 1, j - 1, s, r, dp) + 1;
        maxi = max(maxi, dp[i][j]);
    }
    else dp[i][j] = 0;

    fmemo(i - 1, j, s, r, dp);
    fmemo(i, j - 1, s, r, dp);

    return dp[i][j];
}

int longestCommonSubstr(string S1, string S2, int n, int m){
    vector<vector<int>> dp(n, vector<int>(m, -1));
    fmemo(n - 1, m - 1, S1, S2, dp);
    return maxi;
}
```

#### 04. Longest Palindromic Subsequence

```cpp
/*
QUESTION:
Given a string s, find the longest palindromic subsequence's length in s.

Example:
Input: s = "bbbab"
Output: 4
Explanation: One possible longest palindromic subsequence is "bbbb".

APPROACH:
- This problem can be solved using Dynamic Programming (DP).
- Initialize a 2D DP array 'dp' where dp[i][j] represents the length of 
  the longest palindromic subsequence in the substring s[i..j].
- For each character at index 'i' and each character at index 'j':
  - If s[i] == s[j], then dp[i][j] = dp[i+1][j-1] + 2
  - Else, dp[i][j] = max(dp[i+1][j], dp[i][j-1])
- The required answer will be dp[0][n-1], where 'n' is the length of 's'.

COMPLEXITY ANALYSIS:
- The time complexity of the solution is O(n^2), where 'n' is the length of the input string.
- The space complexity is O(n^2) for the dp array.

CODE:
*/

// Memoization
int fmemo(int i, int j, string& s, string& r, vector<vector<int>>& dp){
    if(i < 0 || j < 0) return 0;

    if(dp[i][j] != -1) return dp[i][j];

    if(s[i] == r[j]) return dp[i][j] = fmemo(i - 1, j - 1, s, r, dp) + 1;
    else return dp[i][j] = max(fmemo(i - 1, j, s, r, dp), fmemo(i, j - 1, s, r, dp));
}

// Tabulation
int ftab(int n, int m, string& s, string& r){
    vector<vector<int>> dp(n+1,vector<int>(m+1,0));
    for(int i=1; i<=n; i++){
        for(int j=1; j<=m; j++){
            if(s[i-1]==r[j-1]) dp[i][j] = dp[i-1][j-1]+1;
            else dp[i][j] = max(dp[i-1][j],dp[i][j-1]);
        }
    }
    return dp[n][m];
}

// Space Optimization
int fopt(int n, int m, string& s, string& r){
    vector<int> prev(m+1,0);
    for(int i=1; i<=n; i++){
        vector<int> curr(m+1,0);
        for(int j=1; j<=m; j++){
            if(s[i-1]==r[j-1]) curr[j] = prev[j-1]+1;
            else curr[j] = max(prev[j],curr[j-1]);
        }
        prev = curr;
    }
    return prev[m];
}

int longestPalindromeSubseq(string s) {
    int n = s.size();
    string r = s;
    reverse(r.begin(),r.end());
    vector<vector<int>> dp(n, vector<int>(n, -1));
    return fmemo(n-1,n-1,s,r,dp);
}
```

#### 05. Minimum steps to make string palindrome

```cpp
/*
QUESTION:
Given a string s. In one step you can insert any character at any index of the string.
Return the minimum number of steps to make s palindrome.

APPROACH:
- The problem can be reduced to finding the minimum number of insertions needed to make a string a palindrome.
- We can find the Longest Common Subsequence (LCS) between the given string and its reverse.
- The length of the LCS gives us the length of the longest palindromic subsequence in the string.
- The minimum number of insertions required to make the string a palindrome is equal to the difference between the length of the string and the length of the LCS.
- Return this difference as the answer.

COMPLEXITY ANALYSIS:
- The time complexity of finding the LCS is O(n^2), where n is the length of the string.
- The space complexity is O(n^2) due to the dp array.
- Overall, the algorithm runs in O(n^2) time and O(n^2) space.

CODE:
*/


int fmemo(int i, int j, string &s, string &r, vector<vector<int>> &dp) {
    if (i < 0 || j < 0)
        return 0;

    if (dp[i][j] != -1)
        return dp[i][j];

    if (s[i] == r[j])
        return dp[i][j] = fmemo(i - 1, j - 1, s, r, dp) + 1;
    else
        return dp[i][j] = max(fmemo(i - 1, j, s, r, dp), fmemo(i, j - 1, s, r, dp));
}

int minInsertions(string s) {
    int n = s.size();
    string r = s;
    reverse(r.begin(), r.end());
    vector<vector<int>> dp(n, vector<int>(n, -1));
    int lcs = fmemo(n - 1, n - 1, s, r, dp);
    return n - lcs;
}
```

#### 06. Minimum steps to make other string

```cpp
/*
QUESTION:
Given two strings word1 and word2, return the minimum number of steps required to make word1 and word2 the same.
In one step, you can delete exactly one character in either string.

APPROACH:
- The problem can be reduced to finding the length of the Longest Common Subsequence (LCS) between the two strings.
- The idea is to find the length of the LCS and then subtracting it from the sum of the lengths of the two strings.
- The reason is that the characters not present in the LCS need to be deleted from both strings to make them the same.
- Therefore, the minimum number of steps required is equal to the sum of the lengths of the strings minus twice the length of the LCS.

COMPLEXITY ANALYSIS:
- The time complexity of finding the LCS is O(n*m), where n and m are the lengths of the two strings.
- The space complexity is O(n*m) due to the dp array.
- Overall, the algorithm runs in O(n*m) time and O(n*m) space.

CODE:
*/


int fmemo(int i, int j, string &s, string &r, vector<vector<int>> &dp) {
    if (i < 0 || j < 0)
        return 0;

    if (dp[i][j] != -1)
        return dp[i][j];

    if (s[i] == r[j])
        return dp[i][j] = fmemo(i - 1, j - 1, s, r, dp) + 1;
    else
        return dp[i][j] = max(fmemo(i - 1, j, s, r, dp), fmemo(i, j - 1, s, r, dp));
}

int minDistance(string word1, string word2) {
    int n = word1.size(), m = word2.size();
    vector<vector<int>> dp(n, vector<int>(m, -1));
    int lcs = fmemo(n - 1, m - 1, word1, word2, dp);
    return (n + m) - 2 * lcs;
}
```

#### 07. Shortest Common Supersequence

```cpp
/*
QUESTION:
Given two strings str1 and str2, return the shortest string that has both str1 and str2 as subsequences. 
If there are multiple valid strings, return any of them.

APPROACH:
- This problem can be solved using dynamic programming to find the length of the shortest common supersequence (SCS).
- The SCS is the shortest string that contains both str1 and str2 as subsequences.
- The idea is to first find the length of the SCS using a dynamic programming approach.
- Once the length is found, we can construct the SCS using the dp array and backtracking.
- We start from the last cell of the dp array and move either diagonally (when characters match) or towards the direction with the greater value.
- During backtracking, we append the characters from str1 or str2 to the SCS string based on the movement direction.

COMPLEXITY ANALYSIS:
- The time complexity of finding the length of the SCS is O(n*m), where n and m are the lengths of the two strings.
- The space complexity is O(n*m) due to the dp array.
- The backtracking process takes O(n + m) time.
- Overall, the algorithm runs in O(n*m) time and O(n*m) space.

CODE:
*/

string shortestCommonSupersequence(string str1, string str2) {
    int n = str1.size(), m = str2.size();
    vector<vector<int>> dp(n + 1, vector<int>(m + 1, 0));

    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= m; j++) {
            if (str1[i - 1] == str2[j - 1])
                dp[i][j] = dp[i - 1][j - 1] + 1;
            else
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1]);
        }
    }

    int i = n, j = m;
    string scs = "";
    while (i > 0 && j > 0) {
        if (str1[i - 1] == str2[j - 1]) {
            scs = str1[i - 1] + scs;
            i--;
            j--;
        } else {
            if (dp[i - 1][j] > dp[i][j - 1]) {
                scs = str1[i - 1] + scs;
                i--;
            } else {
                scs = str2[j - 1] + scs;
                j--;
            }
        }
    }
    while (i > 0) {
        scs = str1[i - 1] + scs;
        i--;
    }
    while (j > 0) {
        scs = str2[j - 1] + scs;
        j--;
    }
    return scs;
}
```

#### 08. Distinct Subsequences

```cpp
/*
QUESTION:
Given two strings s and t, return the number of distinct subsequences of s which equals t.

APPROACH:
- The problem can be solved using dynamic programming.
- Let dp[i][j] represent the number of distinct subsequences of the first i characters of string s that match the first j characters of string t.
- If s[i] equals t[j], we have two choices: we can either include the current character (s[i]) in the subsequence, in which case we add dp[i-1][j-1] to our count, or we can exclude it and move on, so we add dp[i-1][j] to our count.
- If s[i] doesn't match t[j], we have no choice but to exclude s[i], so we add dp[i-1][j] to our count.
- Base cases: When j equals -1 (meaning we've matched all characters of t), return 1. When i equals -1 (meaning we've exhausted all characters of s), return 0.
- Return dp[n-1][m-1], where n is the length of s and m is the length of t.

COMPLEXITY ANALYSIS:
- The time complexity of this approach is O(n * m), where n is the length of string s and m is the length of string t.
- The space complexity is O(n * m) due to the dp array.
- Overall, the algorithm runs in O(n * m) time and O(n * m) space.

CODE:
*/

int fmemo(int i, int j, string& s, string& t, vector<vector<int>>& dp) {
    if (j < 0) return 1;
    if (i < 0) return 0;
    if (dp[i][j] != -1) return dp[i][j];
    if (s[i] == t[j])
        return dp[i][j] = fmemo(i - 1, j - 1, s, t, dp) + fmemo(i - 1, j, s, t, dp);
    else
        return dp[i][j] = fmemo(i - 1, j, s, t, dp);
}

int ftab(int n, int m, string& s, string& t){
    vector<vector<int>> dp(n+1,vector<int>(m+1));
    for(int i=1; i<=n; i++){
        for(int j=1; j<=m; j++){
            if(s[i-1]==t[j-1]) dp[i][j] = dp[i-1][j-1]+dp[i-1][j];
            else dp[i][j] = dp[i-1][j];
        }
    }
    return dp[n-1][m-1];
}

int numDistinct(string s, string t) {
    int n = s.size(), m = t.size();
    vector<vector<int>> dp(n, vector<int>(m, -1));
    return fmemo(n - 1, m - 1, s, t, dp);
}
```

#### 09. Wildcard Matching

```cpp
/*
QUESTION:
Given an input string (s) and a pattern (p), implement wildcard pattern matching with support for '?' and '*' where:
- '?' Matches any single character.
- '*' Matches any sequence of characters (including the empty sequence).
The matching should cover the entire input string (not partial).

APPROACH:
- This problem can be solved using dynamic programming.
- Let dp[i][j] represent whether the substring of s up to index i can be matched with the substring of p up to index j.
- If s[i] equals p[j] or p[j] is '?', the characters match and we move diagonally to check the next characters.
- If p[j] is '*', we have two options:
  1. Move vertically up (skip the '*').
  2. Move horizontally left (count '*' as matching zero characters).
- Base cases: When both i and j are -1, return true. When only j is -1, check if the remaining characters in p are all '*'.
- Return dp[n-1][m-1], where n is the length of s and m is the length of p.

COMPLEXITY ANALYSIS:
- The time complexity of this approach is O(n * m), where n is the length of string s and m is the length of string p.
- The space complexity is O(n * m) due to the dp array.
- Overall, the algorithm runs in O(n * m) time and O(n * m) space.

CODE:
*/

bool allStars(int i, string& p) {
    for (int j = i; j >= 0; j--) {
        if (p[j] != '*') return false;
    }
    return true;
}

int fmemo(int i, int j, string& s, string& p, vector<vector<int>>& dp) {
    if (i < 0 && j < 0) return true;
    if (j < 0 && i >= 0) return false;
    if (i < 0 && j >= 0) {
        if (allStars(j, p)) return true;
        return false;
    }
    
    if (dp[i][j] != -1) return dp[i][j];

    if (s[i] == p[j] || p[j] == '?')
        return dp[i][j] = fmemo(i - 1, j - 1, s, p, dp);
    else {
        if (p[j] == '*')
            return dp[i][j] = (fmemo(i - 1, j, s, p, dp) || fmemo(i, j - 1, s, p, dp));
        return dp[i][j] = false;
    }
}

bool isMatch(string s, string p) {
    int n = s.size(), m = p.size();
    vector<vector<int>> dp(n, vector<int>(m, -1));
    return fmemo(n - 1, m - 1, s, p, dp);
}
```

### 6. DP on Stocks

#### 01. Best time to buy and sell stocks

```cpp
/*
QUESTION:
You are given an array prices where prices[i] is the price of a given stock on the ith day.
You want to maximize your profit by choosing a single day to buy one stock and choosing a different day in the future to sell that stock.
Return the maximum profit you can achieve from this transaction. If you cannot achieve any profit, return 0.

Example:
Input: prices = [7, 1, 5, 3, 6, 4]
Output: 5
Explanation: Buy on day 2 (price = 1) and sell on day 5 (price = 6), profit = 6 - 1 = 5.
Note that buying on day 2 and selling on day 1 is not allowed because you must buy before you sell.

APPROACH:
- Initialize a variable minprice with the price on the first day and initialize ans to 0.
- Iterate through the array from the second day to the last day.
- Update ans with the maximum of its current value and the difference between the current price and minprice.
- Update minprice with the minimum of its current value and the current price.
- Return the final value of ans.

COMPLEXITY ANALYSIS:
- The time complexity of this approach is O(n), where n is the length of the prices array.
- The space complexity is O(1) as we are using constant extra space.
- Overall, the algorithm runs in O(n) time and O(1) space.

CODE:
*/

int maxProfit(vector<int>& prices) {
    int minprice = prices[0];
    int ans = 0;
    for(int i = 1; i < prices.size(); i++){
        ans = max(ans, prices[i] - minprice);
        minprice = min(minprice, prices[i]);
    }
    return ans;
}
```

#### 02. Best time to buy and sell stock 2

```cpp
/*
QUESTION:
You are given an integer array prices where prices[i] is the price of a given stock on the ith day.
On each day, you may decide to buy and/or sell the stock. You can only hold at most one share of the stock at any time.
However, you can buy it then immediately sell it on the same day.
Find and return the maximum profit you can achieve.

Example:
Input: prices = [7, 1, 5, 3, 6, 4]
Output: 7
Explanation: Buy on day 2 (price = 1) and sell on day 3 (price = 5), profit = 5 - 1 = 4.
Then buy on day 4 (price = 3) and sell on day 5 (price = 6), profit = 6 - 3 = 3.
Total profit is 4 + 3 = 7.

APPROACH:
- This problem can be solved using dynamic programming.
- We need to keep track of whether we are holding a stock or not on each day.
- Define a 2D DP array `dp` where dp[i][hold] represents the maximum profit achievable starting from day i while holding or not holding a stock.
- The base case is dp[n][0] = dp[n][1] = 0, where n is the number of days.
- Iterate through each day i in reverse order.
- If holding a stock, we can either sell the stock or continue holding.
- If not holding a stock, we can either buy the stock or continue not holding.
- Return dp[0][0], which represents the maximum profit achievable starting from day 0 while not holding a stock.

COMPLEXITY ANALYSIS:
- The time complexity of this approach is O(n), where n is the number of days.
- The space complexity is O(n) due to the dp array.
- Overall, the algorithm runs in O(n) time and O(n) space.

CODE:
*/

int fmemo(int i, int hold, vector<int>& prices, vector<vector<int>>& dp){
    if(i == prices.size()) return 0;

    if(dp[i][hold] != -1) return dp[i][hold];

    if(hold){
        // sell 
        int a = prices[i] + fmemo(i + 1, 0, prices, dp);
        // not sell
        int b = fmemo(i + 1, 1, prices, dp);
        return dp[i][hold] = max(a, b);
    }
    else{
        // buy
        int a = -prices[i] + fmemo(i + 1, 1, prices, dp);
        // not buy
        int b = fmemo(i + 1, 0, prices, dp);
        return dp[i][hold] = max(a, b);
    }
}

int maxProfit(vector<int>& prices) {
    int n = prices.size();
    vector<vector<int>> dp(n, vector<int>(2, -1));
    return fmemo(0, 0, prices, dp);
}
```

#### 03. Best time to buy and sell stock upto 2 transaction

```cpp
/*
QUESTION:
You are given an array prices where prices[i] is the price of a given stock on the ith day.
Find the maximum profit you can achieve. You may complete at most two transactions.
Note: You may not engage in multiple transactions simultaneously (i.e., you must sell the stock before you buy again).

Example:
Input: prices = [3, 3, 5, 0, 0, 3, 1, 4]
Output: 6
Explanation: Buy on day 4 (price = 0) and sell on day 6 (price = 3), profit = 3 - 0 = 3.
Then buy on day 7 (price = 1) and sell on day 8 (price = 4), profit = 4 - 1 = 3.

APPROACH:
- This problem can be solved using dynamic programming.
- We need to keep track of the number of transactions completed so far (cap) and whether we are holding a stock or not on each day.
- Define a 3D DP array `dp` where dp[i][hold][cap] represents the maximum profit achievable starting from day i while holding or not holding a stock and having completed cap transactions.
- The base case is dp[n][0][0] = dp[n][0][1] = dp[n][0][2] = dp[n][1][0] = dp[n][1][1] = dp[n][1][2] = 0, where n is the number of days.
- Iterate through each day i in reverse order.
- If holding a stock, we can either sell the stock or continue holding.
- If not holding a stock, we can either buy the stock or continue not holding.
- Return dp[0][0][0], which represents the maximum profit achievable starting from day 0 while not holding a stock and having completed 0 transactions.

COMPLEXITY ANALYSIS:
- The time complexity of this approach is O(n), where n is the number of days.
- The space complexity is O(n) due to the dp array.
- Overall, the algorithm runs in O(n) time and O(n) space.

CODE:
*/

int fmemo(int i, int hold, int cap, vector<int>& prices, vector<vector<vector<int>>>& dp){
    if(i == prices.size()) return 0;
    if(cap == 3) return 0;

    if(dp[i][hold][cap] != -1) return dp[i][hold][cap];

    if(hold){
        // sell 
        int a = prices[i] + fmemo(i + 1, 0, cap, prices, dp);
        // not sell
        int b = fmemo(i + 1, 1, cap, prices, dp);
        return dp[i][hold][cap] = max(a, b);
    }
    else{
        // buy
        int a = -prices[i] + fmemo(i + 1, 1, cap + 1, prices, dp);
        // not buy
        int b = fmemo(i + 1, 0, cap, prices, dp);
        return dp[i][hold][cap] = max(a, b);
    }
}

int maxProfit(vector<int>& prices) {
    int n = prices.size();
    vector<vector<vector<int>>> dp(n, vector<vector<int>>(2, vector<int>(3, -1)));
    return fmemo(0, 0, 0, prices, dp);
}
```

#### 04. Best time to buy and sell stock uoto k transaction

```cpp
/*
QUESTION:
You are given an integer array prices where prices[i] is the price of a given stock on the ith day, and an integer k.
Find the maximum profit you can achieve. You may complete at most k transactions: i.e. you may buy at most k times and sell at most k times.
Note: You may not engage in multiple transactions simultaneously (i.e., you must sell the stock before you buy again).

Example:
Input: k = 2, prices = [2, 4, 1]
Output: 2
Explanation: Buy on day 1 (price = 2) and sell on day 2 (price = 4), profit = 4 - 2 = 2.

APPROACH:
- This problem can be solved using dynamic programming.
- We need to keep track of the number of transactions completed so far (cap) and whether we are holding a stock or not on each day.
- Define a 3D DP array `dp` where dp[i][hold][cap] represents the maximum profit achievable starting from day i while holding or not holding a stock and having completed cap transactions.
- The base case is dp[n][0][0] = dp[n][0][1] = ... = dp[n][0][k] = dp[n][1][0] = ... = dp[n][1][k] = 0, where n is the number of days and k is the given limit of transactions.
- Iterate through each day i in reverse order.
- If holding a stock, we can either sell the stock or continue holding.
- If not holding a stock, we can either buy the stock or continue not holding.
- Return dp[0][0][0], which represents the maximum profit achievable starting from day 0 while not holding a stock and having completed 0 transactions.

COMPLEXITY ANALYSIS:
- The time complexity of this approach is O(n * k), where n is the number of days and k is the given limit of transactions.
- The space complexity is O(n * k) due to the dp array.
- Overall, the algorithm runs in O(n * k) time and O(n * k) space.

CODE:
*/

int maxi;
int fmemo(int i, int hold, int cap, vector<int>& prices, vector<vector<vector<int>>>& dp){
    if(i == prices.size()) return 0;
    if(cap == maxi + 1) return 0;

    if(dp[i][hold][cap] != -1) return dp[i][hold][cap];

    if(hold){
        // sell 
        int a = prices[i] + fmemo(i + 1, 0, cap, prices, dp);
        // not sell
        int b = fmemo(i + 1, 1, cap, prices, dp);
        return dp[i][hold][cap] = max(a, b);
    }
    else{
        // buy
        int a = -prices[i] + fmemo(i + 1, 1, cap + 1, prices, dp);
        // not buy
        int b = fmemo(i + 1, 0, cap, prices, dp);
        return dp[i][hold][cap] = max(a, b);
    }
}

int maxProfit(int k, vector<int>& prices) {
    int n = prices.size();
    maxi = k;
    vector<vector<vector<int>>> dp(n, vector<vector<int>>(2, vector<int>(k + 1, -1)));
    return fmemo(0, 0, 0, prices, dp);
}
```

#### 05. Buy and sell stocks with cooldown

```cpp
/*
QUESTION:
You are given an array prices where prices[i] is the price of a given stock on the ith day.
Find the maximum profit you can achieve. You may complete as many transactions as you like (i.e., buy one and sell one share of the stock multiple times) with the following restrictions:
- After you sell your stock, you cannot buy stock on the next day (i.e., cooldown one day).
Note: You may not engage in multiple transactions simultaneously (i.e., you must sell the stock before you buy again).

Example:
Input: prices = [1, 2, 3, 0, 2]
Output: 3
Explanation: transactions = [buy, sell, cooldown, buy, sell]

APPROACH:
- This problem can be solved using dynamic programming.
- We need to keep track of whether we are holding a stock or not on each day.
- Define a 2D DP array `dp` where dp[i][hold] represents the maximum profit achievable starting from day i while holding or not holding a stock.
- The base case is dp[n][0] = dp[n][1] = 0, where n is the number of days.
- Iterate through each day i in reverse order.
- If holding a stock, we can either sell the stock or continue holding.
- If not holding a stock, we can either buy the stock or continue not holding.
- Return dp[0][0], which represents the maximum profit achievable starting from day 0 while not holding a stock.

COMPLEXITY ANALYSIS:
- The time complexity of this approach is O(n), where n is the number of days.
- The space complexity is O(n) due to the dp array.
- Overall, the algorithm runs in O(n) time and O(n) space.

CODE:
*/

int fmemo(int i, int hold, vector<int>& prices, vector<vector<int>>& dp){
    if(i >= prices.size()) return 0;

    if(dp[i][hold] != -1) return dp[i][hold];

    if(hold){
        // sell 
        int a = prices[i] + fmemo(i + 2, 0, prices, dp);
        // not sell
        int b = fmemo(i + 1, 1, prices, dp);
        return dp[i][hold] = max(a, b);
    }
    else{
        // buy
        int a = -prices[i] + fmemo(i + 1, 1, prices, dp);
        // not buy
        int b = fmemo(i + 1, 0, prices, dp);
        return dp[i][hold] = max(a, b);
    }
}

int maxProfit(vector<int>& prices) {
    int n = prices.size();
    vector<vector<int>> dp(n, vector<int>(2, -1));
    return fmemo(0, 0, prices, dp);
}
```

#### 06. Buy and sell stocks with transaction fee

```cpp
/*
QUESTION:
You are given an array prices where prices[i] is the price of a given stock on the ith day, and an integer fee representing a transaction fee.
Find the maximum profit you can achieve. You may complete as many transactions as you like, but you need to pay the transaction fee for each transaction.
Note:
- You may not engage in multiple transactions simultaneously (i.e., you must sell the stock before you buy again).
- The transaction fee is only charged once for each stock purchase and sale.

Example:
Input: prices = [1, 3, 2, 8, 4, 9], fee = 2
Output: 8
Explanation: The maximum profit can be achieved by:
- Buying at prices[0] = 1
- Selling at prices[3] = 8
- Buying at prices[4] = 4
- Selling at prices[5] = 9
The total profit is ((8 - 1) - 2) + ((9 - 4) - 2) = 8.

APPROACH:
- This problem can be solved using dynamic programming.
- We need to keep track of whether we are holding a stock or not on each day.
- Define a 2D DP array `dp` where dp[i][hold] represents the maximum profit achievable starting from day i while holding or not holding a stock.
- The base case is dp[n][0] = dp[n][1] = 0, where n is the number of days.
- Iterate through each day i.
- If holding a stock, we can either sell the stock or continue holding.
- If not holding a stock, we can either buy the stock or continue not holding.
- Return dp[0][0], which represents the maximum profit achievable starting from day 0 while not holding a stock.

COMPLEXITY ANALYSIS:
- The time complexity of this approach is O(n), where n is the number of days.
- The space complexity is O(n) due to the dp array.
- Overall, the algorithm runs in O(n) time and O(n) space.

CODE:
*/

int f;
int fmemo(int i, int hold, vector<int>& prices, vector<vector<int>>& dp){
    if(i == prices.size()) return 0;

    if(dp[i][hold] != -1) return dp[i][hold];

    if(hold){
        // sell 
        int a = prices[i] - f + fmemo(i + 1, 0, prices, dp);
        // not sell
        int b = fmemo(i + 1, 1, prices, dp);
        return dp[i][hold] = max(a, b);
    }
    else{
        // buy
        int a = -prices[i] + fmemo(i + 1, 1, prices, dp);
        // not buy
        int b = fmemo(i + 1, 0, prices, dp);
        return dp[i][hold] = max(a, b);
    }
}

int maxProfit(vector<int>& prices, int fee) {
    int n = prices.size();
    f = fee;
    vector<vector<int>> dp(n, vector<int>(2, -1));
    return fmemo(0, 0, prices, dp);
}
```

### 7. DP on LIS

#### 01. Longest Increasing Subsequence

```cpp
/*
QUESTION:
Given an integer array nums, return the length of the longest strictly increasing subsequence.

APPROACH:
- This problem can be solved using dynamic programming.
- Let dp[i] represent the length of the longest increasing subsequence ending at index i.
- For each element at index i, we iterate through all the previous indices (prev) from 0 to i-1.
- If nums[prev] is smaller than nums[i], it means we can extend the increasing subsequence ending at prev by including nums[i].
- We update dp[i] as max(dp[prev] + 1, dp[i]).
- Initialize a variable ans to keep track of the maximum value in dp.
- Return ans as the length of the longest increasing subsequence.

COMPLEXITY ANALYSIS:
- The time complexity of this approach is O(n^2), where n is the length of the input array nums.
- The space complexity is O(n) due to the dp array.
- Overall, the algorithm runs in O(n^2) time and O(n) space.

CODE:
*/

int ftab(int n, vector<int>& nums) {
    vector<int> dp(n, 1);
    for (int i = 0; i < n; i++) {
        for (int prev = 0; prev < i; prev++) {
            if (nums[prev] < nums[i]) {
                dp[i] = max(dp[prev] + 1, dp[i]);
            }
        }
    }
    int ans = -1;
    for (auto i : dp) ans = max(ans, i);
    return ans;
}

int lengthOfLIS(vector<int>& nums) {
    int n = nums.size();
    return ftab(n, nums);
}
```

#### 02. Print LIS

```cpp
/*
QUESTION:
Given an integer n and an array of integers, return the Longest Increasing Subsequence which is lexicographically smallest corresponding to the indices of the elements.

APPROACH:
- This problem can be solved using dynamic programming.
- Let dp[i] represent the length of the longest increasing subsequence ending at index i.
- Additionally, maintain a prevmap to track the previous index in the increasing subsequence.
- Iterate through the array and for each index i, iterate through all previous indices (prev) from 0 to i-1.
- If arr[prev] < arr[i] and dp[i] < dp[prev] + 1, update dp[i] and prevmap[i].
- Find the index i where dp has the maximum value.
- Construct the Longest Increasing Subsequence using the prevmap and the found index i.
- Return the LIS in reverse order to get the lexicographically smallest sequence.

COMPLEXITY ANALYSIS:
- The time complexity of this approach is O(n^2), where n is the length of the input array arr.
- The space complexity is O(n) due to the dp and prevmap arrays, as well as the lis vector.
- Overall, the algorithm runs in O(n^2) time and O(n) space.

CODE:
*/

vector<int> ftab(int n, vector<int>& arr) {
    vector<int> dp(n, 1);
    vector<int> prevmap(n, -1);
    
    for (int i = 0; i < n; i++) {
        for (int prev = 0; prev < i; prev++) {
            if (arr[prev] < arr[i] && dp[i] < dp[prev] + 1) {
                dp[i] = dp[prev] + 1;
                prevmap[i] = prev;
            }
        }
    }
    
    int i = max_element(dp.begin(), dp.end()) - dp.begin();
    vector<int> lis;
    
    while (i >= 0) {
        lis.push_back(arr[i]);
        i = prevmap[i];
    }
    
    reverse(lis.begin(), lis.end());
    return lis;
}

vector<int> longestIncreasingSubsequence(int n, vector<int>& arr) {
    return ftab(n, arr);
}
```

#### 03. Largest Divisible Subset

```cpp
/*
QUESTION:
Given a set of distinct positive integers nums, return the largest subset answer such that every pair (answer[i], answer[j]) of elements in this subset satisfies:
- answer[i] % answer[j] == 0, or
- answer[j] % answer[i] == 0
If there are multiple solutions, return any of them.

APPROACH:
- This problem can be solved using dynamic programming.
- Sort the input array nums in ascending order.
- Let dp[i] represent the size of the largest divisible subset ending at index i.
- Additionally, maintain a prevmap to track the previous index in the subset.
- Iterate through the sorted array and for each index i, iterate through all previous indices (prev) from 0 to i-1.
- If nums[i] is divisible by nums[prev] and dp[i] < dp[prev] + 1, update dp[i] and prevmap[i].
- Find the index i where dp has the maximum value.
- Construct the largest divisible subset using the prevmap and the found index i.
- Return the subset.

COMPLEXITY ANALYSIS:
- The time complexity of this approach is O(n^2), where n is the length of the input array nums.
- The space complexity is O(n) due to the dp and prevmap arrays, as well as the lis vector.
- Overall, the algorithm runs in O(n^2) time and O(n) space.

CODE:
*/

vector<int> ftab(int n, vector<int>& nums) {
    vector<int> dp(n, 1);
    vector<int> prevmap(n, -1);
    
    for (int i = 0; i < n; i++) {
        for (int prev = 0; prev < i; prev++) {
            if (nums[i] % nums[prev] == 0 && dp[i] < dp[prev] + 1) {
                dp[i] = dp[prev] + 1;
                prevmap[i] = prev;
            }
        }
    }
    
    int i = max_element(dp.begin(), dp.end()) - dp.begin();
    vector<int> lis;
    
    while (i >= 0) {
        lis.push_back(nums[i]);
        i = prevmap[i];
    }
    
    return lis;
}

vector<int> largestDivisibleSubset(vector<int>& nums) {
    int n = nums.size();
    sort(nums.begin(), nums.end());
    return ftab(n, nums);
}
```

#### 04. Longest Bitonic Subsequence

```cpp
/*
QUESTION:
Given an array of positive integers, find the maximum length of a Bitonic subsequence.
A subsequence of an array is called Bitonic if it is first strictly increasing and then strictly decreasing.

APPROACH:
- This problem can be solved using dynamic programming.
- Compute two DP arrays: one from the left and another from the right.
- The left DP array, `left`, represents the length of the longest increasing subsequence ending at index i.
- The right DP array, `right`, represents the length of the longest decreasing subsequence starting at index i.
- Iterate through the array and compute the `left` DP array, considering elements from the left to the right.
- Iterate through the array again and compute the `right` DP array, considering elements from the right to the left.
- The maximum length of the Bitonic subsequence is the maximum sum of the corresponding elements from the `left` and `right` DP arrays minus 1 (to avoid double counting the element at the peak).
- Return the maximum length.

COMPLEXITY ANALYSIS:
- The time complexity of this approach is O(n^2), where n is the length of the input array nums.
- The space complexity is O(n) due to the left and right DP arrays.
- Overall, the algorithm runs in O(n^2) time and O(n) space.

CODE:
*/

vector<int> fromLeft(int n, vector<int>& nums) {
    vector<int> dp(n, 1);
    for (int i = 0; i < n; i++) {
        for (int prev = 0; prev < i; prev++) {
            if (nums[prev] < nums[i]) {
                dp[i] = max(dp[prev] + 1, dp[i]);
            }
        }
    }
    return dp;
}

vector<int> fromRight(int n, vector<int>& nums) {
    vector<int> dp(n, 1);
    for (int i = n - 1; i >= 0; i--) {
        for (int prev = i + 1; prev < n; prev++) {
            if (nums[prev] < nums[i]) {
                dp[i] = max(dp[prev] + 1, dp[i]);
            }
        }
    }
    return dp;
}

int LongestBitonicSequence(vector<int> nums) {
    int n = nums.size();
    vector<int> left = fromLeft(n, nums);
    vector<int> right = fromRight(n, nums);
    
    int ans = -1;
    for (int i = 0; i < n; i++) {
        ans = max(ans, left[i] + right[i] - 1);
    }
    
    return ans;
}
```

#### 05. Number of LIS

```cpp
/*
QUESTION:
Given an integer array nums, return the number of longest increasing subsequences.
Notice that the sequence has to be strictly increasing.

APPROACH:
- This problem can be solved using dynamic programming.
- Compute two DP arrays: one for the length of the longest increasing subsequence ending at index i (`dp`) and another for the count of such subsequences (`cnt`).
- Iterate through the array and for each index i, iterate through all previous indices (prev) from 0 to i-1.
- If nums[prev] < nums[i], update the `dp` and `cnt` arrays accordingly.
- Find the maximum value in the `dp` array to get the length of the longest increasing subsequence (`lis`).
- Iterate through the `dp` array again and count the number of subsequences that have the length equal to `lis`.
- Return the total count of such subsequences.

COMPLEXITY ANALYSIS:
- The time complexity of this approach is O(n^2), where n is the length of the input array nums.
- The space complexity is O(n) due to the dp and cnt arrays.
- Overall, the algorithm runs in O(n^2) time and O(n) space.

CODE:
*/

int ftab(int n, vector<int>& nums) {
    vector<int> dp(n, 1);
    vector<int> cnt(n, 1);
    
    for (int i = 0; i < n; i++) {
        for (int prev = 0; prev < i; prev++) {
            if (nums[prev] < nums[i]) {
                if (dp[i] == dp[prev] + 1) {
                    cnt[i] += cnt[prev];
                } else if (dp[prev] + 1 > dp[i]) {
                    dp[i] = dp[prev] + 1;
                    cnt[i] = cnt[prev];
                }
            }
        }
    }
    
    int lis = *max_element(dp.begin(), dp.end());
    int ans = 0;
    
    for (int i = 0; i < n; i++) {
        if (dp[i] == lis) {
            ans += cnt[i];
        }
    }
    
    return ans;
}

int findNumberOfLIS(vector<int>& nums) {
    int n = nums.size();
    return ftab(n, nums);
}
```

### 8. DP on Partition

#### 01. MCM

```cpp
/*
QUESTION:
Given a sequence of matrices, find the most efficient way to multiply these matrices together. The efficient way is the one that involves the least number of multiplications.
The dimensions of the matrices are given in an array arr[] of size N (such that N = number of matrices + 1) where the ith matrix has the dimensions (arr[i-1] x arr[i]).

Example 1:
Input: N = 5
arr = {40, 20, 30, 10, 30}
Output: 26000
Explanation: There are 4 matrices of dimension 
40x20, 20x30, 30x10, 10x30. Say the matrices are 
named as A, B, C, D. Out of all possible combinations,
the most efficient way is (A*(B*C))*D. 
The number of operations are -
20*30*10 + 40*20*10 + 40*10*30 = 26000.

APPROACH:
- This problem can be solved using dynamic programming.
- The dp[i][j] represents the minimum number of scalar multiplications required to compute the matrix chain multiplication of matrices from i to j.
- Iterate through the chain lengths from 2 to N (chain length of 2 means considering two matrices at a time).
- For each chain length, iterate through all possible starting matrices (i).
- For each starting matrix, calculate the cost of multiplying the matrices and update dp[i][j].
- Finally, return dp[1][N-1], which represents the minimum number of scalar multiplications needed for the entire matrix chain multiplication.

COMPLEXITY ANALYSIS:
- The time complexity of this approach is O(n^3), where n is the length of the array arr.
- The space complexity is O(n^2) due to the dp array.
- Overall, the algorithm runs in O(n^3) time and O(n^2) space.

CODE:-
*/

int fmemo(int i, int j, int arr[], vector<vector<int>>& dp){
    if(i==j) return 0;

    if(dp[i][j] != -1) return dp[i][j];

    int mini = INT_MAX;
    for(int k=i; k<j; k++){
        int cost = arr[i-1]*arr[k]*arr[j] + fmemo(i,k,arr,dp) + fmemo(k+1,j,arr,dp);
        mini = min(cost,mini);
    }
    return dp[i][j] = mini;
}

int matrixMultiplication(int N, int arr[]){
    int i=1, j = N-1;
    vector<vector<int>> dp(N,vector<int>(N,-1));
    return fmemo(i,j,arr,dp);
}

```

#### 02. Minimum cost to cut stick

```cpp
/*
QUESTION:
Given a wooden stick of length n units. The stick is labelled from 0 to n.
Given an integer array cuts where cuts[i] denotes a position you should perform a cut at.
You should perform the cuts in order, you can change the order of the cuts as you wish.
The cost of one cut is the length of the stick to be cut, the total cost is the sum of costs of all cuts.
Return the minimum total cost of the cuts.

Example:
Input: n = 7, cuts = [1,3,4,5]
Output: 16
Explanation: Using cuts [1, 3, 4, 5] as the order, the total cost is 1 + 3 + 3 + 4 + 5 = 16.

APPROACH:
- This problem can be solved using dynamic programming.
- Define a 2D DP array `dp` where dp[i][j] represents the minimum total cost to cut the stick between cuts[i] and cuts[j].
- Initialize dp[i][i] to 0 because there is no cost for a single cut.
- Iterate over the stick lengths from length 2 to the length of cuts + 1.
- For each stick length, iterate through all possible cut starting points (i).
- Calculate the cost for cutting the stick between cuts[i] and cuts[i + len - 1] and update the dp array.
- Finally, return dp[0][cuts.size() - 1], which represents the minimum total cost of the cuts.

COMPLEXITY ANALYSIS:
- The time complexity of this approach is O(n^3), where n is the length of the cuts array.
- The space complexity is O(n^2) due to the dp array.
- Overall, the algorithm runs in O(n^3) time and O(n^2) space.

CODE:
*/

int fmemo(int i, int j, vector<int>& cuts, vector<vector<int>>& dp){
    if(i > j) return 0;

    if(dp[i][j] != -1) return dp[i][j];

    int mini = 1e9;
    for(int k = i; k <= j; k++){
        int cost = (cuts[j + 1] - cuts[i - 1]) + fmemo(i, k - 1, cuts, dp) + fmemo(k + 1, j, cuts, dp);
        mini = min(cost, mini);
    }
    return dp[i][j] = mini;
}

int minCost(int n, vector<int>& cuts) {
    vector<int> cut;
    cut.push_back(0);
    for(auto i : cuts)
        cut.push_back(i);
    cut.push_back(n);
    sort(cut.begin(), cut.end());
    int s = cut.size();
    vector<vector<int>> dp(s, vector<int>(s, -1));
    int i = 1, j = cuts.size();
    return fmemo(i, j, cut, dp);
}
```

#### 03. Burst Ballons

```cpp
/*
QUESTION:
You are given n balloons, indexed from 0 to n - 1. Each balloon is painted with a number on it represented by an array nums.
You are asked to burst all the balloons.
If you burst the ith balloon, you will get nums[i - 1] * nums[i] * nums[i + 1] coins.
If i - 1 or i + 1 goes out of bounds of the array, then treat it as if there is a balloon with a 1 painted on it.
Return the maximum coins you can collect by bursting the balloons wisely.

Example:
Input: nums = [3, 1, 5, 8]
Output: 167
Explanation:
nums = [3, 1, 5, 8] --> [3, 5, 8] --> [3, 8] --> [8] --> []
coins = 3*1*5 + 3*5*8 + 1*3*8 + 1*8*1 = 167.

APPROACH:
- This problem can be solved using dynamic programming.
- Define a 2D DP array `dp` where dp[i][j] represents the maximum coins collected by bursting balloons between indices i and j.
- Iterate over the stick lengths from length 2 to the length of nums - 1.
- For each subarray length, iterate through all possible starting indices (i).
- Calculate the maximum coins collected by bursting balloons in the subarray between i and j, and update the dp array.
- Finally, return dp[1][n - 2], which represents the maximum coins collected by bursting all the balloons.

COMPLEXITY ANALYSIS:
- The time complexity of this approach is O(n^3), where n is the length of the nums array.
- The space complexity is O(n^2) due to the dp array.
- Overall, the algorithm runs in O(n^3) time and O(n^2) space.

CODE:
*/

int fmemo(int i, int j, vector<int>& nums, vector<vector<int>>& dp){
    if(j < i) return 0;

    if(dp[i][j] != -1) return dp[i][j];

    int ans = -1e9;
    // the main curx is we are finding the last ballon remaining instead of the one bursting so that both sub problems remain independent
    for(int k = i; k <= j; k++){
        int coins = (nums[i - 1] * nums[k] * nums[j + 1]) + fmemo(i, k - 1, nums, dp) + fmemo(k + 1, j, nums, dp);
        ans = max(ans, coins);
    }
    return dp[i][j] = ans;
}

int maxCoins(vector<int>& nums) {
    nums.insert(nums.begin(), 1);
    nums.push_back(1);
    int n = nums.size();
    int i = 1, j = n - 2;
    vector<vector<int>> dp(n, vector<int>(n, -1));
    return fmemo(i, j, nums, dp);
}

```

#### 05. Palindorme Partionting 2

```cpp
/*
QUESTION:
Given a string s, partition s such that every substring of the partition is a palindrome.
Return the minimum cuts needed for a palindrome partitioning of s.

Example:
Input: s = "aab"
Output: 1
Explanation: The palindrome partitioning ["aa","b"] could be produced using 1 cut.

APPROACH:
- This problem can be solved using dynamic programming.
- Define a 1D DP array `dp` where dp[i] represents the minimum cuts needed for a palindrome partitioning of s starting from index i.
- Iterate through each index i of the string.
- For each index i, iterate through all possible ending indices j such that j is in the range [i, n).
- Check if the substring from index i to j is a palindrome. If yes, update the dp[i] value by taking the minimum of its current value and dp[j + 1] + 1.
- Finally, return dp[0] - 1, which represents the minimum cuts needed for a palindrome partitioning of the entire string.

COMPLEXITY ANALYSIS:
- The time complexity of this approach is O(n^2), where n is the length of the string.
- The space complexity is O(n) due to the dp array.
- Overall, the algorithm runs in O(n^2) time and O(n) space.

CODE:
*/

bool isPalindrome(int i, int j, string& s){
    while(i < j){
        if(s[i] != s[j]) return false;
        i++; j--;
    }
    return true;
}

int fmemo(int i, string& s, vector<int>& dp){
    if(i == s.size()) return 0;

    if(dp[i] != -1) return dp[i];

    int ans = 1e9;
    for(int j = i; j < s.size(); j++){
        if(isPalindrome(i, j, s)){
            int cost = 1 + fmemo(j + 1, s, dp);
            ans = min(ans, cost);
        }
    }
    return dp[i] = ans;
}

int minCut(string s) {
    int n = s.size();
    vector<int> dp(n, -1);
    return fmemo(0, s, dp) - 1;
}
```

#### 06. Partition array for maximum sum

```cpp
/*
QUESTION:
Given an integer array arr, partition the array into (contiguous) subarrays of length at most k.
After partitioning, each subarray has their values changed to become the maximum value of that subarray.
Return the largest sum of the given array after partitioning. Test cases are generated so that the answer fits in a 32-bit integer.

Example:
Input: arr = [1, 15, 7, 9, 2, 5, 10], k = 3
Output: 84
Explanation: arr becomes [15, 15, 15, 9, 10, 10, 10]

APPROACH:
- This problem can be solved using dynamic programming.
- Define a 1D DP array `dp` where dp[i] represents the largest sum of the array after partitioning from index i to the end.
- Iterate through each index i of the array in reverse order.
- For each index i, iterate through all possible partition lengths from 1 to k.
- Calculate the maximum sum for the current partition, which is the maximum element within the partition multiplied by the length of the partition.
- Update dp[i] with the maximum value among all possible partition scenarios.
- Finally, return dp[0], which represents the largest sum of the array after partitioning.

COMPLEXITY ANALYSIS:
- The time complexity of this approach is O(n * k), where n is the length of the array.
- The space complexity is O(n) due to the dp array.
- Overall, the algorithm runs in O(n * k) time and O(n) space.

CODE:
*/

int fmemo(int i, int k, vector<int>& arr, vector<int>& dp){
    if(i == arr.size()) return 0;

    if(dp[i] != -1) return dp[i];

    int n = arr.size();
    int maxi = 0, ans = 0;
    for(int j = i; j < min(i + k, n); j++){
        maxi = max(maxi, arr[j]);
        int maxSum = maxi * (j - i + 1) + fmemo(j + 1, k, arr, dp);
        ans = max(ans, maxSum);
    }
    return dp[i] = ans;
}

int maxSumAfterPartitioning(vector<int>& arr, int k) {
    int n = arr.size();
    vector<int> dp(n, -1);
    return fmemo(0, k, arr, dp);
}
```

### 9. DP on Squares

#### 01. Maximal Square

```cpp
/*
QUESTION:
Given an m x n binary matrix filled with 0's and 1's, find the largest square containing only 1's and return its area.

Example:
Input: matrix = [["1","0","1","0","0"],["1","0","1","1","1"],["1","1","1","1","1"],["1","0","0","1","0"]]
Output: 4

APPROACH:
- This problem can be solved using dynamic programming.
- We need to find the largest square containing only 1's.
- Define a 2D DP array `dp` where dp[i][j] represents the side length of the largest square ending at (i, j).
- The base case is dp[i][0] = matrix[i][0] and dp[0][j] = matrix[0][j].
- Iterate through each cell (i, j) in the matrix starting from (1, 1).
- If matrix[i][j] is '1', update dp[i][j] as the minimum of (dp[i-1][j], dp[i-1][j-1], dp[i][j-1]) + 1.
- Update the maximum side length `maxSide` accordingly.
- Return `maxSide * maxSide`, which is the area of the largest square containing only 1's.

COMPLEXITY ANALYSIS:
- The time complexity of this approach is O(m * n), where m is the number of rows and n is the number of columns in the matrix.
- The space complexity is O(m * n) due to the dp array.
- Overall, the algorithm runs in O(m * n) time and O(m * n) space.

CODE:
*/

int ftab(int m, int n, vector<vector<char>>& matrix){
    vector<vector<int>> dp(m+1, vector<int>(n+1, 0));
    int maxSide = 0;
    for(int i = 1; i <= m; i++){
        for(int j = 1; j <= n; j++){
            if(matrix[i-1][j-1] == '1'){
                int temp = min(dp[i-1][j], dp[i-1][j-1]);
                dp[i][j] = min(dp[i][j-1], temp) + 1;
                maxSide = max(maxSide, dp[i][j]);
            }
        }
    }
    return maxSide * maxSide;
}

int maximalSquare(vector<vector<char>>& matrix) {
    int m = matrix.size(), n = matrix[0].size();
    return ftab(m, n, matrix);
}
```

#### 02. Count square submatrices

```cpp
/*
QUESTION:
Given a m * n matrix of ones and zeros, return how many square submatrices have all ones.

Example:
Input: matrix =
[
  [0,1,1,1],
  [1,1,1,1],
  [0,1,1,1]
]
Output: 15
Explanation: 
There are 10 squares of side 1.
There are 4 squares of side 2.
There is  1 square of side 3.
Total number of squares = 10 + 4 + 1 = 15.

APPROACH:
- This problem can be solved using dynamic programming.
- We need to find the count of square submatrices with all ones.
- Define a 2D DP array `dp` where dp[i][j] represents the side length of the largest square ending at (i, j).
- The base case is dp[i][0] = matrix[i][0] and dp[0][j] = matrix[0][j].
- Iterate through each cell (i, j) in the matrix starting from (1, 1).
- If matrix[i][j] is 1, update dp[i][j] as the minimum of (dp[i-1][j], dp[i-1][j-1], dp[i][j-1]) + 1.
- Add dp[i][j] to the `ans` variable to keep track of the total count of squares.
- Return the `ans`.

COMPLEXITY ANALYSIS:
- The time complexity of this approach is O(m * n), where m is the number of rows and n is the number of columns in the matrix.
- The space complexity is O(m * n) due to the dp array.
- Overall, the algorithm runs in O(m * n) time and O(m * n) space.

CODE:
*/

int ftab(int m, int n, vector<vector<int>>& matrix){
    vector<vector<int>> dp(m+1, vector<int>(n+1, 0));
    int ans = 0;
    for(int i = 1; i <= m; i++){
        for(int j = 1; j <= n; j++){
            if(matrix[i-1][j-1] == 1){
                int temp = min(dp[i-1][j], dp[i-1][j-1]);
                dp[i][j] = min(dp[i][j-1], temp) + 1;
                ans += dp[i][j];
            }
        }
    }
    return ans;
}

int countSquares(vector<vector<int>>& matrix) {
    int m = matrix.size(), n = matrix[0].size();
    return ftab(m, n, matrix);
}
```


## 15. Tries

### 1. Theory

#### 01. Implement Trie (Prefix Tree)

```cpp
/*
QUESTION:
Implement the Trie class, which supports insertion, search, and startsWith operations.

Approach:
- Create a TrieNode class with an array of child nodes, each representing a letter.
- The Trie class maintains a root TrieNode.
- For insertion, traverse the trie, creating new nodes as necessary for each character.
- For search, traverse the trie, checking if nodes exist for each character and if the final node is marked as a complete word.
- For startsWith, traverse the trie similarly to search, but don't require the final node to be marked as a complete word.

Complexity Analysis:
- Insertion, search, and startsWith operations take O(L) time, where L is the length of the word or prefix.
- Space complexity is O(N * M), where N is the number of words and M is the average length of the words.

CODE:-
*/

class TrieNode{
public:
    TrieNode* child[26];
    bool isWord;

    TrieNode(){
        this->isWord = false;
        for(int i=0; i<26; i++){
            this->child[i] = NULL;
        }
    }
};

class Trie {
public:
    TrieNode* root;

    Trie() {
        root = new TrieNode();
    }
    
    void insert(string word) {
        TrieNode* curr = root;
        for(int i=0; i<word.size(); i++){
            int ltr = word[i] - 'a';
            if(!curr->child[ltr])
                curr->child[ltr] = new TrieNode();
            curr = curr->child[ltr];
        }
        curr->isWord = true;
    }
    
    bool search(string word) {
        TrieNode* curr = root;
        for(int i=0; i<word.size(); i++){
            int ltr = word[i]-'a';
            if(!curr->child[ltr]) return false;
            curr = curr->child[ltr];
        }
        return curr && curr->isWord;
    }
    
    bool startsWith(string prefix) {
        TrieNode* curr = root;
        for(int i=0; i<prefix.size(); i++){
            int ltr = prefix[i]-'a';
            if(!curr->child[ltr]) return false;
            curr = curr->child[ltr];
        }
        return curr;
    }
};```

### 2. Problems

#### 01. Implement Trie 2

```cpp
/*
QUESTION:
Ninja has to implement a data structure "TRIE" from scratch. Implement the functions as follows:
1) Trie(): Initializes the trie object.
2) insert("WORD"): Inserts the string "WORD" into the trie.
3) countWordsEqualTo("WORD"): Returns how many times the string "WORD" is present in the trie.
4) countWordsStartingWith("PREFIX"): Returns how many words in the trie have the string "PREFIX" as a prefix.
5) erase("WORD"): Deletes one occurrence of the string "WORD" from the trie.

Approach:
- Create a TrieNode class with an array of child nodes, each representing a letter.
- Maintain the count of words with a specific prefix (cntPre) and the count of words (cntWord) at each node.
- Implement insert, countWordsEqualTo, countWordsStartingWith, and erase functions using TrieNode operations.

Complexity Analysis:
- All operations take O(L) time, where L is the length of the word or prefix.
- Space complexity is O(N * M), where N is the number of words and M is the average length of the words.
*/

class TrieNode {
public:
    int cntWord, cntPre;
    TrieNode* child[26];
    
    TrieNode() {
        this->cntPre = 0;
        this->cntWord = 0;
        for (int i = 0; i < 26; i++) {
            this->child[i] = NULL;
        }
    }
};

class Trie {
public:
    TrieNode* root;

    Trie() {
        root = new TrieNode();
    }

    void insert(string &word) {
        TrieNode* curr = root;
        for (int i = 0; i < word.size(); i++) {
            int ltr = word[i] - 'a';
            if (!curr->child[ltr])
                curr->child[ltr] = new TrieNode();
            curr = curr->child[ltr];
            curr->cntPre++;
        }
        curr->cntWord++;
    }

    int countWordsEqualTo(string &word) {
        TrieNode* curr = root;
        for (int i = 0; i < word.size(); i++) {
            int ltr = word[i] - 'a';
            if (!curr->child[ltr])
                return 0;
            curr = curr->child[ltr];
        }
        return curr->cntWord;
    }

    int countWordsStartingWith(string &prefix) {
        TrieNode* curr = root;
        for (int i = 0; i < prefix.size(); i++) {
            int ltr = prefix[i] - 'a';
            if (!curr->child[ltr])
                return 0;
            curr = curr->child[ltr];
        }
        return curr->cntPre;
    }

    void erase(string &word) {
        TrieNode* curr = root;
        for (int i = 0; i < word.size(); i++) {
            int ltr = word[i] - 'a';
            curr = curr->child[ltr];
            curr->cntPre--;
        }
        curr->cntWord--;
    }
};

```

#### 02. Complete String

```cpp
/*
QUESTION:
Ninja developed a fascination for arrays and strings, so this time his teacher gave him an array of strings 'A' of size 'N'. Each element of this array is a string. A string is called a complete string if every prefix of this string is also present in the array 'A'. Ninja is challenged to find the longest complete string in the array 'A'. If there are multiple strings with the same length, return the lexicographically smallest one, and if no string exists, return "None".

Example:
N = 4
A = ["ab", "abc", "a", "bp"]
Explanation:
- Only prefix of the string "a" is "a", which is present in array 'A'. So, it is one of the possible strings.
- Prefixes of the string "ab" are "a" and "ab", both of which are present in array 'A'. So, it is one of the possible strings.
- Prefixes of the string "bp" are "b" and "bp". "b" is not present in array 'A'. So, it cannot be a valid string.
- Prefixes of the string "abc" are "a", "ab", and "abc", all of which are present in array 'A'. So, it is one of the possible strings.
- We need to find the maximum length string, so "abc" is the required string.

Approach:
- Create a Trie data structure to store the strings in the array 'A'.
- Insert all the strings into the Trie.
- Iterate through each string in array 'A':
  - Check if the string is a valid complete string using the Trie.
  - If it is valid, update the answer string based on the length and lexicographical order.

Complexity Analysis:
- Inserting each string into the Trie takes O(N*K) time and space, where N is the number of strings and K is the average length of strings.
- Validating each string takes O(K) time.
- The overall time complexity is O(N*K) and the space complexity is O(N*K), where N is the number of strings and K is the average length of strings.
*/

class TrieNode {
public:
    TrieNode* children[26];
    bool end;

    TrieNode() {
        this->end = false;
        for (int i = 0; i < 26; i++) {
            this->children[i] = NULL;
        }
    }
};

class Trie {
public:
    TrieNode* root;

    Trie() {
        root = new TrieNode();
    }

    void insert(string& word) {
        TrieNode* curr = root;
        int n = word.size();
        for (int i = 0; i < n; i++) {
            int key = word[i] - 'a';
            if (curr->children[key] == NULL) {
                curr->children[key] = new TrieNode();
            }
            curr = curr->children[key];
        }
        curr->end = true;
    }

    bool isvalid(string& word) {
        TrieNode* curr = root;
        int n = word.size();
        for (int i = 0; i < n; i++) {
            int key = word[i] - 'a';
            if (curr->children[key] == NULL || curr->children[key]->end == false) {
                return false;
            }
            curr = curr->children[key];
        }
        return curr != NULL && curr->end;
    }
};

string completeString(int n, vector<string>& a) {

    Trie tr;

    for (auto it : a) {
        tr.insert(it);
    }

    string ans = "";

    for (auto it : a) {
        if (tr.isvalid(it)) {
            if (ans.size() < it.size())
                ans = it;
            else if (ans.size() == it.size() && it < ans)
                ans = it;
        }
    }
    if (ans.size() == 0)
        return "None";
    return ans;

}
```

#### 03. Count distinct subsitrings

```cpp
/*
QUESTION:
Given a string of length N of lowercase alphabet characters. Implement the function countDistinctSubstring() to return the count of total distinct substrings of the given string.

Approach:
- Create a Trie data structure to efficiently store and count distinct substrings.
- For each character in the string, insert its suffixes into the Trie, and each insertion increases the count of distinct substrings.
- Return the total count of distinct substrings.

Complexity Analysis:
- Inserting each substring into the Trie takes O(N) time and O(N) space.
- Overall time complexity is O(N^2) since there are O(N^2) substrings in total.
- Space complexity is O(N) to store the Trie.
*/

class TrieNode {
public:
    TrieNode* child[26];
    
    TrieNode() {
        for (int i = 0; i < 26; i++) {
            this->child[i] = NULL;
        }
    }
};

class Trie {
public:
    TrieNode* root;
    Trie() {
        root = new TrieNode();
    }
    
    void insert(string word, int& cnt) {
        TrieNode* curr = root;
        for (int i = 0; i < word.size(); i++) {
            int ltr = word[i] - 'a';
            if (!curr->child[ltr]) {
                cnt++;
                curr->child[ltr] = new TrieNode();
            }
            curr = curr->child[ltr];
        }
    }
};

int countDistinctSubstring(string s) {
    int cnt = 0;
    Trie* tr = new Trie();
    for (int i = 0; i < s.size(); i++) {
        tr->insert(s.substr(i), cnt);
    }
    return cnt + 1; // Adding 1 for the empty string itself
}
```

#### 04. Bitwise basic operations

```cpp
/*
QUESTION:
You are given six positive integers: 'a', 'b', 'c', 'd', 'e', and 'f'.
You will be given three functions: 'getXOR', 'getBit', and 'setBit'.
Your task is to do the following:
1. In the function 'getXOR', you will be given two parameters, 'a', and 'b'. Your task is to return the XOR of 'a' and 'b'.
2. In the function 'getBit', you will be given two parameters, 'c' and 'd'. Your task is to return 1 if the 'c'th bit of 'd' is set. Otherwise, return 0.
3. In the function 'setBit', you will be given two parameters, 'e' and 'f'. Your task is to set the 'e'th bit in 'f' if it is not set. At last, return the integer 'f'. The expected time complexity is 'O(1)', and the expected space complexity is 'O(1').

CODE:

Approach:
1. For the 'getXOR' function, simply use the XOR (^) operator to get the XOR of 'a' and 'b'.
2. For the 'getBit' function, use the right shift (>>) and bitwise AND (&) operators to check if the 'c'th bit of 'd' is set or not.
3. For the 'setBit' function, use the bitwise OR (|) operator and left shift (<<) to set the 'e'th bit in 'f'.

Complexity Analysis:
- All three functions have a time complexity of O(1) as they involve simple bitwise operations.
- All three functions have a space complexity of O(1) as they do not require additional memory allocation.
*/

int getXOR(int a, int b) {
    return a ^ b;
}

int getBit(int c, int d) {
    return (d >> c) & 1;
}

int setBit(int e, int f) {
    return f | (1 << e);
}
```

#### 05. Maximum XOR of two numbers

```cpp
/*
QUESTION:
Given an integer array nums, return the maximum result of nums[i] XOR nums[j], where 0 <= i <= j < n.

Example:

Input: nums = [3,10,5,25,2,8]
Output: 28
Explanation: The maximum result is 5 XOR 25 = 28.

Approach:
1. Create a Trie data structure that stores binary representations of the given numbers.
2. For each number, insert its binary representation into the Trie.
3. For each number, find the maximum XOR that can be obtained with any other number using the Trie.
   - Traverse the Trie for each bit of the number and try to find a bit in the other number's binary representation that gives the maximum XOR.
   - If a complementary bit is found, set the corresponding bit in the result.
4. Return the maximum XOR found.

Complexity Analysis:
- The Trie insertion and search operations both take O(32) time since we are dealing with 32 bits (maximum). Therefore, the time complexity of the solution is O(n * 32), which simplifies to O(n).
- The space complexity is also O(n) since we are storing the Trie.

CODE:
*/

class TrieNode {
public:
    TrieNode* child[2];
    
    TrieNode() {
        for(int i = 0; i < 2; i++) {
            this->child[i] = NULL;
        }
    }
};

class Trie {
public:
    TrieNode* root;
    
    Trie() {
        root = new TrieNode();
    }
    
    void insert(int num) {
        TrieNode* curr = root;
        for(int i = 31; i >= 0; i--) {
            int bit = (num >> i) & 1;
            if(!curr->child[bit]) {
                curr->child[bit] = new TrieNode();
            }
            curr = curr->child[bit];
        }
    }
    
    int findMax(int num) {
        TrieNode* curr = root;
        int maxNum = 0;
        for(int i = 31; i >= 0; i--) {
            int bit = (num >> i) & 1;
            if(curr->child[1 - bit]) {
                maxNum = maxNum | (1 << i);
                curr = curr->child[1 - bit];
            } else {
                curr = curr->child[bit];
            }
        }
        return maxNum;
    }
};

class Solution {
public:
    int findMaximumXOR(vector<int>& nums) {
        Trie* tr = new Trie();
        for(auto i : nums) {
            tr->insert(i);
        }
        int ans = 0;
        for(auto i : nums) {
            int temp = tr->findMax(i);
            ans = max(ans, temp);
        }
        return ans;
    }
};

```


## 16. Strings (Hard)

### Hard

#### 01. Minimum number of insertions to make parenthesis valid

```cpp
/*
QUESTION:
A parentheses string is valid if and only if:
- It is the empty string,
- It can be written as AB (A concatenated with B), where A and B are valid strings, or
- It can be written as (A), where A is a valid string.
You are given a parentheses string s. In one move, you can insert a parenthesis at any position of the string.
Return the minimum number of moves required to make s valid.

Example:

Input: s = "())"
Output: 1

Approach:
- We can keep track of the balance of parentheses using two variables: open and close.
- Traverse through the string, and for each character:
  - If it's an opening parenthesis '(', increment the open count.
  - If it's a closing parenthesis ')':
    - If there are open parentheses available (open > 0), decrement the open count.
    - Otherwise, increment the close count.
- The total number of moves required to make the string valid would be equal to open + close.

Complexity Analysis:
- The solution traverses the input string once, so the time complexity is O(n), where n is the length of the string.
- The space complexity is O(1) as we are using only two extra variables.

CODE:
*/

int minAddToMakeValid(string s) {
    int open = 0, close = 0;
    for(char c : s) {
        if(c == '(') {
            open++;
        } else {
            if(open > 0) {
                open--; // balance it with an open parenthesis
            } else {
                close++;
            }
        }
    }
    return open + close; // total moves required
}
```

#### 02. Count and Say

```cpp
/*
QUESTION:
The count-and-say sequence is a sequence of digit strings defined by the recursive formula:

countAndSay(1) = "1"
countAndSay(n) is the way you would "say" the digit string from countAndSay(n-1), which is then converted into a different digit string.
To determine how you "say" a digit string, split it into the minimal number of substrings such that each substring contains exactly one unique digit. Then for each substring, say the number of digits, then say the digit. Finally, concatenate every said digit.

Input: n = 4
Output: "1211"
Explanation:
countAndSay(1) = "1"
countAndSay(2) = say "1" = one 1 = "11"
countAndSay(3) = say "11" = two 1's = "21"
countAndSay(4) = say "21" = one 2 + one 1 = "12" + "11" = "1211"

Approach:
- We can solve this problem using recursion.
- The base case is when n = 1, in which case we return "1".
- Otherwise, we calculate the count-and-say string for n-1 using recursion.
- Then, we iterate through the previous string and build the new string based on the count of consecutive characters.

Complexity Analysis:
- Since we are using recursion to generate the count-and-say sequence, the time complexity is O(2^n), where n is the given input.
- The space complexity is O(1) as we are using a constant amount of extra space for each recursion level.

CODE:
*/

string countAndSay(int n) {
    if(n == 1) {
        return "1";
    }
    string prev = countAndSay(n - 1);
    string ans = "";
    for(int i = 0; i < prev.size(); i++) {
        int j = i + 1;
        while(j < prev.size() && prev[j - 1] == prev[j]) {
            j++;
        }
        ans += to_string(j - i) + prev[i];
        i = j - 1;
    }
    return ans;
}
```

#### 03. KMP or Z string matching algo

```cpp
/*
QUESTION:
Given two strings needle and haystack, return the index of the first occurrence of needle in haystack, or -1 if needle is not part of haystack.

Example 1:
Input: haystack = "sadbutsad", needle = "sad"
Output: 0
Explanation: "sad" occurs at index 0 and 6.
The first occurrence is at index 0, so we return 0.

Approach:
- We can solve this problem using the KMP (Knuth-Morris-Pratt) string matching algorithm.
- First, we calculate the LPS (Longest Prefix Suffix) array for the needle string.
- Then, we create a new string by concatenating needle, a special character (not present in either needle or haystack), and haystack.
- We iterate through the new string and compare characters using the LPS array to determine if there is a match.
- If the LPS value becomes equal to the length of the needle, it means we have found a match, and we return the starting index of the match in the haystack string.

Complexity Analysis:
- The time complexity of this solution is O(m + n), where m is the length of the needle and n is the length of the haystack.
- The space complexity is O(m + n) but can be reduced to O(n), where m is the length of the needle.

CODE:
*/

vector<int> lps(string& s){
    int n = s.size();
    vector<int> pi(n);
    for(int i = 1; i < n; i++){
        int j = pi[i - 1];
        while(j > 0 && s[j] != s[i]) {
            j = pi[j - 1];
        }
        if(s[j] == s[i]) {
            j++;
        }
        pi[i] = j;
    }
    return pi;
}

int strStr(string haystack, string needle) {
    if(needle.empty()) {
        return 0;
    }
    string temp = needle + '$' + haystack;
    vector<int> lpsArray = lps(temp);
    for(int i = 0; i < lpsArray.size(); i++) {
        if(lpsArray[i] == needle.size()) {
            return i - 2 * needle.size();
        }
    }
    return -1;
}
```

#### 04. Longest Happy Prefix

```cpp
/*
QUESTION:
A string is called a happy prefix if it is a non-empty prefix that is also a suffix (excluding itself).

Given a string s, return the longest happy prefix of s. Return an empty string "" if no such prefix exists.

Example 1:
Input: s = "level"
Output: "l"
Explanation: s contains 4 prefixes excluding itself ("l", "le", "lev", "leve") and suffixes ("l", "el", "vel", "evel"). The largest prefix that is also a suffix is "l".

Approach:
- We can solve this problem using the KMP (Knuth-Morris-Pratt) algorithm.
- First, we calculate the LPS (Longest Prefix Suffix) array for the given string s.
- The last value in the LPS array, lps[n-1], represents the length of the longest prefix that is also a suffix.
- We extract the corresponding substring from s and return it as the longest happy prefix.

Complexity Analysis:
- The time complexity of this solution is O(n), where n is the length of the string s.
- The space complexity is O(n) to store the LPS array.

CODE:
*/

vector<int> kmp(string& s){
    int n = s.size();
    vector<int> pi(n);
    for(int i = 1; i < n; i++){
        int j = pi[i - 1];
        while(j > 0 && s[i] != s[j]) {
            j = pi[j - 1];
        }
        if(s[i] == s[j]) {
            j++;
        }
        pi[i] = j;
    }
    return pi;
}

string longestPrefix(string s) {
    int n = s.size();
    vector<int> lps = kmp(s);
    int length = lps[n - 1]; // Length of the longest prefix that is also a suffix
    return s.substr(0, length);
}
```

#### 05. Shortest Palindrome

```cpp
/*
QUESTION:
You are given a string s. You can convert s to a palindrome by adding characters in front of it.
Return the shortest palindrome you can find by performing this transformation.

Example 1:
Input: s = "aacecaaa"
Output: "aaacecaaa"

Approach:
1. We can solve this problem using the KMP (Knuth-Morris-Pratt) algorithm.
2. First, we reverse the string s and store it in the string rev.
3. We concatenate s and rev with a special character '$' in between, creating the string temp.
4. We calculate the LPS (Longest Prefix Suffix) array for the string temp using KMP.
5. The last value in the LPS array, lps.back(), represents the length of the longest prefix of temp that is also a suffix.
6. We extract the substring of s starting from index lps.back() to the end and reverse it.
7. Finally, we concatenate the reversed substring with s and return the result as the shortest palindrome.

Complexity Analysis:
- The time complexity of this solution is O(n), where n is the length of the string s.
- The space complexity is O(n) to store the LPS array.

CODE:
*/

vector<int> kmp(string& s) {
    int n = s.size();
    vector<int> pi(n);
    for(int i = 1; i < n; i++) {
        int j = pi[i - 1];
        while(j > 0 && s[i] != s[j]) {
            j = pi[j - 1];
        }
        if(s[i] == s[j]) {
            j++;
        }
        pi[i] = j;
    }
    return pi;
}

string shortestPalindrome(string s) {
    string rev = s;
    reverse(rev.begin(), rev.end());
    string temp = s + "$" + rev;
    vector<int> lps = kmp(temp);
    string toAdd = s.substr(lps.back());
    reverse(toAdd.begin(), toAdd.end());
    return toAdd + s;
}
```

