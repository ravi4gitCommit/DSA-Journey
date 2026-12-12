# **LeetCode 543 — Diameter of Binary Tree**

**Pattern:** Binary Tree — DFS / Recursion / Postorder Traversal

इस problem में हमें Binary Tree का diameter निकालना है।

**Diameter:** Tree के किसी भी दो nodes के बीच सबसे लंबा path, यानी maximum number of edges.

Example:

```
        1
       / \
      2   3
     / \
    4   5
```

Output:

```
3
```

क्योंकि longest path है: `4 → 2 → 1 → 3`

इसमें 3 edges हैं।

## **1. Brute Force — Calculate Height at Every Node**

**Idea:** हर node को diameter का center मानकर उसके left और right subtree की height निकालो। Maximum diameter update करो।

```
class Solution {

    int diameter = 0;

    public int diameterOfBinaryTree(TreeNode root) {

        if (root == null) return 0;

        calculate(root);

        return diameter;
    }

    void calculate(TreeNode root) {

        if (root == null) return;

        // Current node ki left aur right height
        int left = height(root.left);
        int right = height(root.right);

        // Diameter update karo
        diameter = Math.max(diameter, left + right);

        calculate(root.left);
        calculate(root.right);
    }

    int height(TreeNode root) {

        if (root == null) return 0;

        return 1 + Math.max(height(root.left), height(root.right));
    }
}
```

- **Time:** O(n²) worst case.
- **Space:** O(h) recursion stack.

## **2. Better — DFS with Height and Diameter Arrays**

**Idea:** हर node की height और diameter को arrays में store करेंगे, ताकि height बार-बार calculate न करनी पड़े।

```
class Solution {

    int[] height;
    int[] diameter;

    public int diameterOfBinaryTree(TreeNode root) {

        if (root == null) return 0;

        int n = countNodes(root);

        height = new int[n];
        diameter = new int[n];

        dfs(root);

        return diameter[0];
    }

    int dfs(TreeNode root) {

        if (root == null) return -1;

        int leftHeight = dfs(root.left);
        int rightHeight = dfs(root.right);

        int left = leftHeight + 1;
        int right = rightHeight + 1;

        int id = index++;

        height[id] = 1 + Math.max(left, right);
        diameter[id] = Math.max(left + right,
                                Math.max(diameter[leftId], diameter[rightId]));

        return height[id];
    }

    int index = 0;

    int countNodes(TreeNode root) {

        if (root == null) return 0;

        return 1 + countNodes(root.left) + countNodes(root.right);
    }
}
```

**Note:** इस approach में node indexing और child indices को अलग से track करना पड़ेगा। इसलिए यह अनावश्यक रूप से complex है और interview में recommend नहीं की जाती।

## **3. Optimal — Single DFS (Postorder)**

Best approach

**Idea:** हर node पर left और right subtree की height निकालो। उनका sum diameter हो सकता है। Maximum update करो और parent को current height return करो।

**Formula:**

\\[ Diameter = \max(Diameter,\ LeftHeight + RightHeight) \\]

```
class Solution {

    int diameter = 0;

    public int diameterOfBinaryTree(TreeNode root) {

        height(root);

        return diameter;
    }

    int height(TreeNode root) {

        // Null node ki height 0
        if (root == null) {
            return 0;
        }

        // Left subtree ki height
        int left = height(root.left);

        // Right subtree ki height
        int right = height(root.right);

        // Diameter update karo (edges)
        diameter = Math.max(diameter, left + right);

        // Current node ki height return karo
        return 1 + Math.max(left, right);
    }
}
```

- **Time:** O(n)
- **Space:** O(h) recursion stack; worst case O(n).

## **Important Difference**

| Approach | Technique                         |
| -------- | --------------------------------- |
| Brute    | Every node par height recalculate |
| Better   | Height and diameter store karna   |
| Optimal  | Single DFS + Postorder            |

**याद रखने की लाइन:**

1. Left height निकालो।
2. Right height निकालो।
3. `left + right` से diameter update करो।
4. Parent को `1 + max(left, right)` return करो।

**Important:** Diameter edges में पूछा गया है, इसलिए `left + right` return होगा, `left + right + 1` नहीं।
