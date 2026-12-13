# **8. Invert Binary Tree — LeetCode 226**

**Question:** Binary Tree को उल्टा (Mirror) करना है। हर node के left और right child को swap करना है।

**Example:**

Before:

```
       4
      / \
     2   7
    / \ / \
   1  3 6  9
```

After:

```
       4
      / \
     7   2
    / \ / \
   9  6 3  1
```

## **1. Brute Force — Level Order Traversal (BFS)**

**Idea:**

1. Queue में root डालो।
2. हर node का left और right child swap करो।
3. दोनों children को Queue में डालो।
4. सभी nodes process होने तक repeat करो।

**Java Code:**

```
import java.util.*;

class Solution {
    public TreeNode invertTree(TreeNode root) {
        if (root == null) return null;

        Queue<TreeNode> queue = new LinkedList<>();
        queue.offer(root);

        while (!queue.isEmpty()) {
            TreeNode node = queue.poll();

            // Left और Right swap
            TreeNode temp = node.left;
            node.left = node.right;
            node.right = temp;

            if (node.left != null) {
                queue.offer(node.left);
            }

            if (node.right != null) {
                queue.offer(node.right);
            }
        }

        return root;
    }
}
```

**Complexity:**

- Time: O(n)
- Space: O(w), जहाँ w maximum width है।

## **2. Better — Iterative DFS (Stack)**

**Idea:**

- Stack में root डालो।
- हर node का left और right swap करो।
- उसके children को Stack में डालो।
- सभी nodes process करो।

**Java Code:**

```
import java.util.*;

class Solution {
    public TreeNode invertTree(TreeNode root) {
        if (root == null) return null;

        Stack<TreeNode> stack = new Stack<>();
        stack.push(root);

        while (!stack.isEmpty()) {
            TreeNode node = stack.pop();

            // Left और Right swap
            TreeNode temp = node.left;
            node.left = node.right;
            node.right = temp;

            if (node.left != null) {
                stack.push(node.left);
            }

            if (node.right != null) {
                stack.push(node.right);
            }
        }

        return root;
    }
}
```

**Complexity:**

- Time: O(n)
- Space: O(h) average, O(n) worst case।

## **3. Optimal — Recursive DFS**

Most Recommended

**Idea:**

1. अगर root `null` है तो `null` return करो।
2. Left और right children को swap करो।
3. दोनों subtrees को recursively invert करो।
4. Root return करो।

**Java Code:**

```
class Solution {
    public TreeNode invertTree(TreeNode root) {
        if (root == null) {
            return null;
        }

        // Left और Right swap
        TreeNode temp = root.left;
        root.left = root.right;
        root.right = temp;

        // दोनों subtrees invert करो
        invertTree(root.left);
        invertTree(root.right);

        return root;
    }
}
```

**Complexity:**

- Time: O(n) — हर node एक बार visit होता है।
- Space: O(h) — recursion stack।

## **याद रखने वाली बात**

| Approach                | Time | Space                    |
| ----------------------- | ---- | ------------------------ |
| Brute — BFS             | O(n) | O(w)                     |
| Better — Iterative DFS  | O(n) | O(h) average, O(n) worst |
| Optimal — Recursive DFS | O(n) | O(h)                     |

**सबसे जरूरी pattern:**

हर node पर:

```
TreeNode temp = root.left;
root.left = root.right;
root.right = temp;
```

**याद रखो:** Invert Binary Tree में केवल हर node के left और right child को swap करना है।
