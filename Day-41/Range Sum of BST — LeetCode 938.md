# **Range Sum of BST — LeetCode 938**

**Problem:** BST और दो integers `low` और `high` दिए हैं। BST में उन सभी nodes की values का sum निकालना है जो `[low, high]` range में आती हैं।

**Example:**

```
        10
       /  \
      5    15
     / \     \
    3   7     18

low = 7, high = 15

Valid values = 7, 10, 15

Output = 32
```

## **1. Brute Force — Complete Tree Traversal**

**Idea:** पूरा tree traverse करेंगे। जिस node की value range में होगी, उसे sum में add करेंगे।

```

class Solution {
    int sum = 0;

    public int rangeSumBST(TreeNode root, int low, int high) {
        if (root == null) return 0;

        // Current node range mein hai
        if (root.val >= low && root.val <= high) {
            sum += root.val;
        }

        rangeSumBST(root.left, low, high);
        rangeSumBST(root.right, low, high);

        return sum;
    }
}

```

**Complexity:**

- Time: O(n)
- Space: O(h)

## **2. Better — Iterative DFS + Stack**

**Idea:** Stack की मदद से पूरा tree traverse करेंगे और valid values को sum में add करेंगे।

```

class Solution {
    public int rangeSumBST(TreeNode root, int low, int high) {

        int sum = 0;
        Stack<TreeNode> stack = new Stack<>();

        if (root != null) {
            stack.push(root);
        }

        while (!stack.isEmpty()) {

            TreeNode node = stack.pop();

            if (node.val >= low && node.val <= high) {
                sum += node.val;
            }

            if (node.left != null) {
                stack.push(node.left);
            }

            if (node.right != null) {
                stack.push(node.right);
            }
        }

        return sum;
    }
}

```

**Complexity:**

- Time: O(n)
- Space: O(h) average, O(n) worst case.

## **3. Optimal — BST Pruning (Recursive)**

**Idea:** BST property का उपयोग करके unnecessary subtrees को skip करेंगे।

- अगर `root.val < low` → केवल right subtree check करो।
- अगर `root.val > high` → केवल left subtree check करो।
- Otherwise → current value + left subtree + right subtree।

Optimal Approach

```

class Solution {
    public int rangeSumBST(TreeNode root, int low, int high) {

        if (root == null) return 0;

        // Current value low se chhoti hai
        if (root.val < low) {
            return rangeSumBST(root.right, low, high);
        }

        // Current value high se badi hai
        if (root.val > high) {
            return rangeSumBST(root.left, low, high);
        }

        // Current value range mein hai
        return root.val
             + rangeSumBST(root.left, low, high)
             + rangeSumBST(root.right, low, high);
    }
}

```

**Complexity:**

- Time: O(n) worst case; BST pruning से अक्सर कम nodes visit होते हैं।
- Space: O(h) recursion stack.

## **Dry Run**

```
        10
       /  \
      5    15
     / \     \
    3   7     18

low = 7, high = 15
```

| Node | Condition | Action             |
| ---- | --------- | ------------------ |
| 10   | Range में | Add 10             |
| 5    | 5 < 7     | Left subtree skip  |
| 7    | Range में | Add 7              |
| 15   | Range में | Add 15             |
| 18   | 18 > 15   | Right subtree skip |

**Answer = 10 + 7 + 15 = 32**

## **Complexity Comparison**

| Approach              | Time       | Space |
| --------------------- | ---------- | ----- |
| Brute — DFS           | O(n)       | O(h)  |
| Better — Stack        | O(n)       | O(h)  |
| Optimal — BST Pruning | O(n) worst | O(h)  |

**Interview Recommendation:** BST Pruning सबसे अच्छा approach है।

**याद रखो:**

- `root.val < low` → Go Right.
- `root.val > high` → Go Left.
- Otherwise → Add + Both Subtrees.
