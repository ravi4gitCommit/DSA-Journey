# **12. Binary Tree Right Side View — LeetCode 199**

**Question:** Binary Tree को right side से देखने पर हर level पर जो सबसे दाईं ओर दिखाई देने वाला node है, उसे return करना है।

**Example:**

```
        1
       / \
      2   3
       \   \
        5   4
```

**Output:**

```
[1, 3, 4]
```

## **1. Brute Force — BFS + Last Node**

**Idea:**

1. Queue से Level Order Traversal करो।
2. हर level के सभी nodes process करो।
3. उस level का last node answer में add करो।

**Java Code:**

```
import java.util.*;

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

                // Level का last node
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
- Space: O(w), जहाँ w maximum width है।

## **2. Better — DFS (Right First)**

**Idea:**

1. पहले Right subtree traverse करो।
2. फिर Left subtree traverse करो।
3. हर level पर पहली बार मिलने वाला node answer में add करो।
4. `result.size() == level` से पता चलेगा कि इस level पर पहली बार आए हैं।

**Java Code:**

```
import java.util.*;

class Solution {
    List<Integer> result = new ArrayList<>();

    public List<Integer> rightSideView(TreeNode root) {
        result.clear();
        dfs(root, 0);
        return result;
    }

    void dfs(TreeNode root, int level) {
        if (root == null) return;

        // इस level पर पहला node
        if (result.size() == level) {
            result.add(root.val);
        }

        // पहले Right, फिर Left
        dfs(root.right, level + 1);
        dfs(root.left, level + 1);
    }
}
```

**Complexity:**

- Time: O(n)
- Space: O(h) recursion stack, output को छोड़कर।

## **3. Optimal — DFS + Depth Tracking**

Most Recommended

**Idea:**

यह भी Right-first DFS है, लेकिन current depth और maximum visited depth को अलग-अलग track करते हैं।

1. पहले Right subtree visit करो।
2. फिर Left subtree visit करो।
3. अगर `level == maxDepth` है, तो current node पहली बार इस depth पर मिला है।
4. उसका value answer में add करो और `maxDepth` बढ़ाओ।

**Java Code:**

```
import java.util.*;

class Solution {
    List<Integer> result = new ArrayList<>();
    int maxDepth = 0;

    public List<Integer> rightSideView(TreeNode root) {
        result.clear();
        maxDepth = 0;

        dfs(root, 1);

        return result;
    }

    void dfs(TreeNode root, int level) {
        if (root == null) return;

        // इस depth पर पहली बार node मिला
        if (level > maxDepth) {
            result.add(root.val);
            maxDepth = level;
        }

        // Right पहले, Left बाद में
        dfs(root.right, level + 1);
        dfs(root.left, level + 1);
    }
}
```

**Complexity:**

- Time: O(n)
- Space: O(h) recursion stack, output को छोड़कर।

## **Dry Run**

```
        1
       / \
      2   3
       \   \
        5   4
```

| Level | Right-first DFS | Answer  |
| ----- | --------------- | ------- |
| 1     | 1               | 1       |
| 2     | 3               | 1, 3    |
| 3     | 4               | 1, 3, 4 |

**Final Output:**

```
[1, 3, 4]
```

## **याद रखने वाली बात**

| Approach | Technique               | Time | Auxiliary Space |
| -------- | ----------------------- | ---- | --------------- |
| Brute    | BFS + Last Node         | O(n) | O(w)            |
| Better   | Right-first DFS + Level | O(n) | O(h)            |
| Optimal  | Right-first DFS + Depth | O(n) | O(h)            |

**सबसे जरूरी pattern:**

```
dfs(root.right, level + 1);
dfs(root.left, level + 1);
```

**याद रखो:** Right Side View = Right-first DFS + हर level का पहला node.

*Note: Better और Optimal दोनों की complexity समान है; ये दो अलग-अलग depth-tracking implementations हैं, asymptotically faster algorithms नहीं।*
