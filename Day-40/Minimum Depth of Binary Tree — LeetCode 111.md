# **13. Minimum Depth of Binary Tree — LeetCode 111**

**Question:** Root से किसी भी nearest **leaf node** तक की minimum depth find करनी है।

**Depth:** Root से leaf तक nodes की संख्या।

**Example:**

```
       3
      / \
     9   20
        /  \
       15   7
```

**Output:&#x20;**`2`

क्योंकि सबसे छोटा root-to-leaf path `3 → 9` है।

## **1. Brute Force — DFS + All Leaf Paths**

**Idea:**

1. DFS से सभी leaf nodes तक जाओ।
2. हर leaf तक की depth calculate करो।
3. सभी depths में minimum return करो।

**Java Code:**

```
class Solution {
    int minDepth = Integer.MAX_VALUE;

    public int minDepth(TreeNode root) {
        minDepth = Integer.MAX_VALUE;

        if (root == null) return 0;

        dfs(root, 1);
        return minDepth;
    }

    void dfs(TreeNode root, int depth) {
        if (root == null) return;

        // केवल leaf node पर answer update करो
        if (root.left == null && root.right == null) {
            minDepth = Math.min(minDepth, depth);
            return;
        }

        dfs(root.left, depth + 1);
        dfs(root.right, depth + 1);
    }
}
```

**Complexity:**

- Time: O(n)
- Space: O(h) recursion stack।

## **2. Better — Iterative DFS + Stack**

**Idea:**

1. Stack में node और उसकी depth store करो।
2. हर node के children को उनकी depth के साथ push करो।
3. Leaf node मिलने पर minimum depth update करो।
4. सभी nodes process करने के बाद minimum return करो।

**Java Code:**

```
import java.util.*;

class Solution {
    public int minDepth(TreeNode root) {
        if (root == null) return 0;

        Stack<TreeNode> nodes = new Stack<>();
        Stack<Integer> depths = new Stack<>();

        nodes.push(root);
        depths.push(1);

        int minDepth = Integer.MAX_VALUE;

        while (!nodes.isEmpty()) {
            TreeNode node = nodes.pop();
            int depth = depths.pop();

            if (node.left == null && node.right == null) {
                minDepth = Math.min(minDepth, depth);
            }

            if (node.left != null) {
                nodes.push(node.left);
                depths.push(depth + 1);
            }

            if (node.right != null) {
                nodes.push(node.right);
                depths.push(depth + 1);
            }
        }

        return minDepth;
    }
}
```

**Complexity:**

- Time: O(n)
- Space: O(n) worst case।

## **3. Optimal — BFS + Queue**

Most Recommended

**Idea:**

BFS level-by-level चलता है। इसलिए जो पहला leaf node मिलेगा, वही minimum depth पर होगा।

1. Queue में root डालो।
2. हर level के nodes process करो।
3. अगर leaf node मिल जाए तो उसकी depth return करो।
4. Otherwise उसके children Queue में डालो।

**Java Code:**

```
import java.util.*;

class Solution {
    public int minDepth(TreeNode root) {
        if (root == null) return 0;

        Queue<TreeNode> queue = new LinkedList<>();
        queue.offer(root);

        int depth = 1;

        while (!queue.isEmpty()) {
            int size = queue.size();

            for (int i = 0; i < size; i++) {
                TreeNode node = queue.poll();

                // पहला leaf node ही minimum depth देगा
                if (node.left == null && node.right == null) {
                    return depth;
                }

                if (node.left != null) {
                    queue.offer(node.left);
                }

                if (node.right != null) {
                    queue.offer(node.right);
                }
            }

            depth++;
        }

        return depth;
    }
}
```

**Complexity:**

- Time: O(n) worst case
- Space: O(w), जहाँ w maximum tree width है।

## **Dry Run**

```
       3
      / \
     9   20
        /  \
       15   7
```

| Level | Nodes | Leaf मिला? |
| ----- | ----- | ---------- |
| 1     | 3     | No         |
| 2     | 9, 20 | Yes — 9    |

**Answer = 2**

## **याद रखने वाली बात**

| Approach | Technique             | Time | Space |
| -------- | --------------------- | ---- | ----- |
| Brute    | DFS + All Leaves      | O(n) | O(h)  |
| Better   | Iterative DFS + Stack | O(n) | O(n)  |
| Optimal  | BFS + Queue           | O(n) | O(w)  |

**सबसे जरूरी concept:**

```
if (node.left == null && node.right == null) {
    return depth;
}
```

**याद रखो:**

- Maximum Depth → DFS बहुत अच्छा है।
- Minimum Depth → BFS सबसे अच्छा है, क्योंकि पहला leaf ही nearest leaf होता है।

**Important:** अगर किसी node का केवल एक child है, तो दूसरे `null` child को leaf नहीं मानना है।
