# **Convert Sorted Array to Binary Search Tree — LeetCode 108**

**Problem:** एक sorted ascending array दिया है। उसे Height-Balanced Binary Search Tree (BST) में convert करना है।

**Height-Balanced BST:** हर node के left और right subtree की height का difference अधिकतम 1 होना चाहिए।

Example:

```
Input: [-10, -3, 0, 5, 9]

Output:
        0
       / \
     -10  5
       \    \
       -3    9
```

**Important Concept:** हमेशा middle element को root बनाएंगे। Left half से left subtree और right half से right subtree बनाएंगे।

## **1. Brute Force — Insert One by One**

**Idea:** Sorted array के elements को एक-एक करके BST में insert करेंगे।

```

class Solution {
    public TreeNode sortedArrayToBST(int[] nums) {
        TreeNode root = null;

        for (int num : nums) {
            root = insert(root, num);
        }

        return root;
    }

    TreeNode insert(TreeNode root, int val) {
        if (root == null) {
            return new TreeNode(val);
        }

        if (val < root.val) {
            root.left = insert(root.left, val);
        } else {
            root.right = insert(root.right, val);
        }

        return root;
    }
}

```

**Complexity:**

- Time: O(n²) worst case — sorted array में tree skewed हो सकता है।
- Space: O(n) — tree और recursion stack।

## **2. Better — Recursive Middle Element**

**Idea:** Array का middle element root बनाएंगे। फिर recursively left और right halves से subtrees बनाएंगे।

```

class Solution {
    public TreeNode sortedArrayToBST(int[] nums) {
        return build(nums, 0, nums.length - 1);
    }

    TreeNode build(int[] nums, int left, int right) {
        if (left > right) {
            return null;
        }

        // Middle element find karo
        int mid = left + (right - left) / 2;

        // Middle ko root banao
        TreeNode root = new TreeNode(nums[mid]);

        // Left half se left subtree
        root.left = build(nums, left, mid - 1);

        // Right half se right subtree
        root.right = build(nums, mid + 1, right);

        return root;
    }
}

```

**Complexity:**

- Time: O(n)
- Space: O(log n) — recursion stack for balanced tree.

## **3. Optimal — Iterative Middle Element (Queue)**

**Idea:** Recursion की जगह Queue में array के ranges store करेंगे। हर range का middle element node बनाकर उसके left और right children बनाएंगे।

```

class Solution {
    public TreeNode sortedArrayToBST(int[] nums) {

        if (nums.length == 0) return null;

        Queue<int[]> queue = new LinkedList<>();

        TreeNode root = new TreeNode(0);

        // Range: left, right, parent, direction
        queue.offer(new int[]{0, nums.length - 1, 0, 0});

        Map<Integer, TreeNode> nodes = new HashMap<>();
        nodes.put(0, root);

        while (!queue.isEmpty()) {

            int[] range = queue.poll();

            int left = range[0];
            int right = range[1];
            int parentId = range[2];
            int direction = range[3];

            if (left > right) continue;

            int mid = left + (right - left) / 2;

            TreeNode node = new TreeNode(nums[mid]);

            if (direction == 0) {
                root = node;
            } else if (direction == 1) {
                nodes.get(parentId).left = node;
            } else {
                nodes.get(parentId).right = node;
            }

            int id = nodes.size();
            nodes.put(id, node);

            queue.offer(new int[]{left, mid - 1, id, 1});
            queue.offer(new int[]{mid + 1, right, id, 2});
        }

        return root;
    }
}

```

**Complexity:**

- Time: O(n)
- Space: O(n) — Queue और HashMap।

## **Dry Run**

```
nums = [-10, -3, 0, 5, 9]

Step 1: Middle = 0 → Root

Step 2: Left half = [-10, -3]
        Middle = -10 → Left Child

Step 3: Right half = [5, 9]
        Middle = 5 → Right Child

Final BST:

        0
       / \
     -10  5
       \    \
       -3    9
```

## **Complexity Comparison**

| Approach                  | Time  | Space    |
| ------------------------- | ----- | -------- |
| Brute — Insert One by One | O(n²) | O(n)     |
| Better — Recursive Middle | O(n)  | O(log n) |
| Optimal — Iterative Queue | O(n)  | O(n)     |

**Interview Recommendation:** Recursive Middle Element Approach सबसे अच्छा और standard solution है।

**याद रखो:** Sorted Array → Middle Element → Left Half + Right Half → Recursion.

Note: यहाँ Better approach ही practical optimal solution है। Iterative Queue approach केवल recursion हटाने का alternative है, asymptotically बेहतर नहीं।
