# **Binary Tree Right Side View — LeetCode 199**

**Problem:** Binary Tree को right side से देखने पर हर level का सबसे right वाला node दिखाई देता है। उन सभी nodes की values return करनी हैं।

## **Example**

[199. Binary Tree Right Side View. Given the root of a binary tree… | by Hanxiong | Medium](https://images.openai.com/static-rsc-4/sC5pyGjuOM8S2Q9mY0cERyTJSn95S5j1hY55W2bt3luk3W3_7o4_d7UTV5kNTHwzhbet8IX9R-C_u9Rp0YMN29K4ffCJVjte9p1jwSk9NGz0u1FdpVzsi5b-MVuAEKqsU5FWzG6P6RRZm3ciqCl60IB5lYTGnZnHGBGqNCnlxww?purpose=inline)

```plaintext
       1
      / \
     2   3
      \   \
       5   4

Output: [1, 3, 4]
```

## **1. Brute Force — BFS + Queue**

**Idea:** Level Order Traversal करेंगे। हर level का last node answer में add करेंगे।

```java

class Solution {
    public List<Integer> rightSideView(TreeNode root) {

        List<Integer> result = new ArrayList<>();

        if (root == null) return result;

        Queue<TreeNode> queue = new LinkedList<>();
        queue.offer(root);

        while (!queue.isEmpty()) {

            int size = queue.size();

            for (int i = 0; i < size; i++) {

                TreeNode node = queue.poll();

                // Level ka last node
                if (i == size - 1) {
                    result.add(node.val);
                }

                if (node.left != null) {
                    queue.offer(node.left);
                }

                if (node.right != null) {
                    queue.offer(node.right);
                }
            }
        }

        return result;
    }
}

```

**Complexity:**

- Time: O(n)
- Space: O(w) — Queue, जहाँ `w` maximum width है।

## **2. Better — DFS + Level Tracking**

**Idea:** Preorder DFS करेंगे: Root → Left → Right.

हर level पर पहली बार मिलने वाले node को answer में add करेंगे। Left पहले visit होता है, इसलिए यह Right Side View के लिए नहीं, Left Side View के लिए होगा। Right Side View पाने के लिए Right → Left visit करना जरूरी है।

```java

class Solution {
    List<Integer> result = new ArrayList<>();

    public List<Integer> rightSideView(TreeNode root) {
        dfs(root, 0);
        return result;
    }

    void dfs(TreeNode root, int level) {
        if (root == null) return;

        // Level par pehli baar node mila
        if (level == result.size()) {
            result.add(root.val);
        }

        // Right subtree first
        dfs(root.right, level + 1);

        // Left subtree second
        dfs(root.left, level + 1);
    }
}

```

**Complexity:**

- Time: O(n)
- Space: O(h) — Recursion stack, excluding result.

## **3. Optimal — DFS + Maximum Depth**

**Idea:** Right subtree को पहले visit करेंगे। `maxDepth` track करेंगे। अगर current level पहली बार आया है, तो उसका node answer में add करेंगे।

Optimal Approach

```java

class Solution {
    List<Integer> result = new ArrayList<>();
    int maxDepth = 0;

    public List<Integer> rightSideView(TreeNode root) {
        dfs(root, 1);
        return result;
    }

    void dfs(TreeNode root, int depth) {
        if (root == null) return;

        // Naya level mila
        if (depth > maxDepth) {
            result.add(root.val);
            maxDepth = depth;
        }

        // Right first
        dfs(root.right, depth + 1);

        // Left second
        dfs(root.left, depth + 1);
    }
}

```

**Complexity:**

- Time: O(n)
- Space: O(h) — Recursion stack, excluding result.

## **Dry Run**

```plaintext
       1
      / \
     2   3
      \   \
       5   4

Right-first DFS:

Visit 1 → Level 1 → Add 1
Visit 3 → Level 2 → Add 3
Visit 4 → Level 3 → Add 4
Visit 2 → Level 2 → Already visited
Visit 5 → Level 3 → Already visited

Output = [1, 3, 4]
```

## **Complexity Comparison**

| Approach                  | Time | Space |
| ------------------------- | ---- | ----- |
| Brute — BFS               | O(n) | O(w)  |
| Better — Right-first DFS  | O(n) | O(h)  |
| Optimal — Right-first DFS | O(n) | O(h)  |

**Important:** Better और Optimal दोनों एक ही Right-first DFS technique हैं। `level == result.size()` और `maxDepth` से level tracking करने के दो तरीके हैं; इनकी asymptotic complexity समान है।

## **Interview Recommendation**

Right-first DFS + Level Tracking सबसे आसान और efficient approach है।

**याद रखो:** Right Side View = हर level का पहला node जब Right → Left DFS करते हैं।
