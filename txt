
void main() {
   Solution solution=new Solution();
   System.out.println(Arrays.toString(solution.twoSum(new int[]{2,2,3,4,5,6,62,4,5,6}, 4)));
}

class Solution {
    public int[] twoSum(int[] nums, int target) {
        return IntStream.range(0, nums.length)
                .boxed()
                .flatMap(i ->
                        IntStream.range(i + 1, nums.length)
                                .filter(j -> nums[i] + nums[j] == target)
                                .mapToObj(j -> new int[]{i, j})
                )
                .findFirst()
                .orElse(new int[]{});

    }
}
