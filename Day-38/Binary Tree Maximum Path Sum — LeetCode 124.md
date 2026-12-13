# **7. Binary Tree Maximum Path Sum — LeetCode 124**

**Question:** Binary Tree में किसी भी दो nodes के बीच maximum path sum find करना है।

**Path:** Path किसी भी node से शुरू और किसी भी node पर खत्म हो सकता है। लेकिन एक node से दूसरी तक जाने में कोई node दोबारा नहीं आ सकता।

उदाहरण:

```
       -10
       /  \
      9    20
          /  \
         15   7
```

**Output: 42**

Path: `15 → 20 → 7`

\\[ 15 + 20 + 7 = 42 \\]

## **1. Brute Force — हर Node को Highest Point मानना**

**Idea:**

1. हर node को path का highest point मानो।
2. उसके left और right subtree से maximum downward path sum निकालो।
3. दोनों को current node के साथ जोड़कर answer update करो।
4. हर node के लिए यही process दोहराओ।

**Java Code:**

```
class Solution {
    int maxSum = Integer.MIN_VALUE;

    public int maxPathSum(TreeNode root) {
        maxSum = Integer.MIN_VALUE;
        checkAllNodes(root);
        return maxSum;
    }

    void checkAllNodes(TreeNode root) {
        if (root == null) return;

        int left = maxGain(root.left);
        int right = maxGain(root.right);

        maxSum = Math.max(maxSum, root.val + left + right);

        checkAllNodes(root.left);
        checkAllNodes(root.right);
    }

    int maxGain(TreeNode root) {
        if (root == null) return 0;

        int left = Math.max(0, maxGain(root.left));
        int right = Math.max(0, maxGain(root.right));

        return root.val + Math.max(left, right);
    }
}
```

**Complexity:**

- Time: O(n²) worst case
- Space: O(h) recursion stack

## **2. Better — Iterative Postorder + HashMap**

**Idea:**

- Postorder traversal में children का maximum gain पहले calculate करो।
- `HashMap` में हर node का gain store करो।
- हर node पर left और right gain से maximum path sum update करो।
- हर node केवल एक बार process होगा।

**Java Code:**

```
import java.util.*;

class Solution {
    public int maxPathSum(TreeNode root) {
        Map<TreeNode, Integer> gain = new HashMap<>();
        Stack<TreeNode> stack = new Stack<>();

        TreeNode current = root;
        TreeNode lastVisited = null;

        int maxSum = Integer.MIN_VALUE;

        while (current != null || !stack.isEmpty()) {

            if (current != null) {
                stack.push(current);
                current = current.left;
            } else {
                TreeNode node = stack.peek();

                if (node.right != null && lastVisited != node.right) {
                    current = node.right;
                } else {
                    stack.pop();

                    int left = Math.max(0,
                        gain.getOrDefault(node.left, 0));

                    int right = Math.max(0,
                        gain.getOrDefault(node.right, 0));

                    maxSum = Math.max(maxSum,
                        node.val + left + right);

                    gain.put(node,
                        node.val + Math.max(left, right));

                    lastVisited = node;
                }
            }
        }

        return maxSum;
    }
}
```

**Complexity:**

- Time: O(n)
- Space: O(n)

## **3. Optimal — Recursive DFS (Postorder)**

Most Recommended

**Idea:**

हर node पर दो चीजें समझनी हैं:

1. **Maximum Gain:** Parent को केवल एक तरफ का path दे सकते हैं।
2. **Maximum Path Sum:** Current node + left gain + right gain.

Steps:

- `null` पर `0` return करो।
- Negative gain को `0` मानो, क्योंकि negative path लेने से sum कम होगा।
- Current node से गुजरने वाला maximum sum निकालकर answer update करो।
- Parent को केवल maximum one-side gain return करो।

**Java Code:**

```
class Solution {
    int maxSum = Integer.MIN_VALUE;

    public int maxPathSum(TreeNode root) {
        maxSum = Integer.MIN_VALUE;
        maxGain(root);
        return maxSum;
    }

    int maxGain(TreeNode root) {
        if (root == null) {
            return 0;
        }

        // Negative gain को ignore करो
        int left = Math.max(0, maxGain(root.left));
        int right = Math.max(0, maxGain(root.right));

        // Current node से गुजरने वाला maximum path
        int currentSum = root.val + left + right;

        maxSum = Math.max(maxSum, currentSum);

        // Parent को केवल एक तरफ का gain दे सकते हैं
        return root.val + Math.max(left, right);
    }
}
```

**Complexity:**

- Time: O(n) — हर node एक बार visit होता है।
- Space: O(h) — recursion stack।

## **Dry Run**

```
       -10
       /  \
      9    20
          /  \
         15   7
```

| Node | Left Gain | Right Gain | Current Path Sum |
| ---- | --------- | ---------- | ---------------- |
| 15   | 0         | 0          | 15               |
| 7    | 0         | 0          | 7                |
| 20   | 15        | 7          | 42               |
| 9    | 0         | 0          | 9                |
| -10  | 9         | 27         | 26               |

Answer = 42

## **याद रखने वाली बात**

| Approach                     | Time  | Space |
| ---------------------------- | ----- | ----- |
| Brute Force                  | O(n²) | O(h)  |
| Better — Iterative Postorder | O(n)  | O(n)  |
| Optimal — Recursive DFS      | O(n)  | O(h)  |

**सबसे जरूरी formula:**

Maximum path through current node:

\\[ root.val + \max(0,left) + \max(0,right) \\]

Parent को return:

\\[ root.val + \max(0,left,right) \\]

**याद रखो:** Answer में दोनों sides जोड़ सकते हैं, लेकिन parent को केवल एक side return करनी है।
