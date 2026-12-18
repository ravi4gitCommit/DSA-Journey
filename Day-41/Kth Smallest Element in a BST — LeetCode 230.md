# **Kth Smallest Element in a BST — LeetCode 230**

**Problem:** BST में `k-th` smallest element find करना है।

**Important Concept:** BST का Inorder Traversal (`Left → Root → Right`) हमेशा sorted ascending order देता है।

Example:

```
        5
       / \
      3   6
     / \
    2   4
   /
  1

k = 3

Sorted: [1, 2, 3, 4, 5, 6]
Answer = 3
```

## **1. Brute Force — Inorder + List**

**Idea:** पूरा Inorder Traversal करके सभी values List में store करेंगे। फिर `k-1` index return करेंगे।

```

class Solution {
    public int kthSmallest(TreeNode root, int k) {
        List<Integer> list = new ArrayList<>();

        inorder(root, list);

        return list.get(k - 1);
    }

    void inorder(TreeNode root, List<Integer> list) {
        if (root == null) return;

        inorder(root.left, list);
        list.add(root.val);
        inorder(root.right, list);
    }
}

```

**Complexity:**

- Time: O(n)
- Space: O(n)

## **2. Better — Iterative Inorder + Stack**

**Idea:** Recursion की जगह Stack से Inorder Traversal करेंगे। हर node visit होने पर `k` decrease करेंगे। जब `k == 0` होगा, वही answer है।

```

class Solution {
    public int kthSmallest(TreeNode root, int k) {
        Stack<TreeNode> stack = new Stack<>();

        while (root != null || !stack.isEmpty()) {

            // Leftmost node tak jao
            while (root != null) {
                stack.push(root);
                root = root.left;
            }

            // Smallest remaining node nikalo
            root = stack.pop();
            k--;

            if (k == 0) return root.val;

            // Ab right subtree check karo
            root = root.right;
        }

        return -1;
    }
}

```

**Complexity:**

- Time: O(h + k), worst case O(n)
- Space: O(h)

## **3. Optimal — Morris Inorder Traversal**

**Idea:** Stack और recursion के बिना Inorder Traversal करेंगे। Temporary threads (links) बनाकर tree traverse करेंगे और `k` nodes visit होने पर answer निकालेंगे।

O(1) Extra Space

```

class Solution {
    public int kthSmallest(TreeNode root, int k) {
        int count = 0;
        int answer = -1;

        while (root != null) {

            if (root.left == null) {
                // Current node visit karo
                count++;

                if (count == k) {
                    answer = root.val;
                }

                root = root.right;

            } else {
                // Left subtree ka inorder predecessor find karo
                TreeNode pred = root.left;

                while (pred.right != null && pred.right != root) {
                    pred = pred.right;
                }

                if (pred.right == null) {
                    // Temporary thread banao
                    pred.right = root;
                    root = root.left;

                } else {
                    // Thread remove karo
                    pred.right = null;

                    count++;

                    if (count == k) {
                        answer = root.val;
                    }

                    root = root.right;
                }
            }
        }

        return answer;
    }
}

```

**Complexity:**

- Time: O(n)
- Auxiliary Space: O(1)

Note: Morris traversal tree में temporary links बनाता है और उन्हें वापस restore करता है। पूरा traversal करना पड़ता है ताकि tree restore हो जाए।

## **Dry Run**

```
BST:       5
          / \
         3   6
        / \
       2   4
      /
     1

Inorder: 1, 2, 3, 4, 5, 6

k = 3

Visit 1 → count = 1
Visit 2 → count = 2
Visit 3 → count = 3

Answer = 3
```

## **Complexity Comparison**

| Approach         | Time     | Space |
| ---------------- | -------- | ----- |
| Brute — List     | O(n)     | O(n)  |
| Better — Stack   | O(h + k) | O(h)  |
| Optimal — Morris | O(n)     | O(1)  |

**Interview Recommendation:** Iterative Inorder + Stack सबसे practical approach है। अगर O(1) extra space पूछा जाए, Morris Traversal use करें।
