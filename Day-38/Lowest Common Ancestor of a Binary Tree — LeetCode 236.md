# **6. Lowest Common Ancestor of a Binary Tree — LeetCode 236**

**Question:** Binary Tree में दो nodes `p` और `q` दिए हैं। उनका Lowest Common Ancestor (LCA) find करना है।

**LCA:** वह सबसे नीचे वाला node जो `p` और `q` दोनों का ancestor हो। Node खुद भी अपना ancestor हो सकता है।

उदाहरण:

```
        3
       / \
      5   1
     / \ / \
    6  2 0  8
      / \
     7   4
```

- `p = 5`, `q = 1` → LCA = `3`
- `p = 5`, `q = 4` → LCA = `5`

## **1. Brute Force — दोनों Nodes के Paths Find करना**

**Idea:**

1. Root से `p` तक का path find करो।
2. Root से `q` तक का path find करो।
3. दोनों paths में आखिरी common node ही LCA है।

**Java Code:**

```
import java.util.*;

class Solution {
    public TreeNode lowestCommonAncestor(
        TreeNode root, TreeNode p, TreeNode q) {

        List<TreeNode> pathP = new ArrayList<>();
        List<TreeNode> pathQ = new ArrayList<>();

        findPath(root, p, pathP);
        findPath(root, q, pathQ);

        TreeNode lca = null;

        for (int i = 0; i < Math.min(pathP.size(), pathQ.size()); i++) {
            if (pathP.get(i) == pathQ.get(i)) {
                lca = pathP.get(i);
            } else {
                break;
            }
        }

        return lca;
    }

    boolean findPath(TreeNode root, TreeNode target,
                     List<TreeNode> path) {

        if (root == null) {
            return false;
        }

        path.add(root);

        if (root == target) {
            return true;
        }

        if (findPath(root.left, target, path) ||
            findPath(root.right, target, path)) {
            return true;
        }

        path.remove(path.size() - 1);
        return false;
    }
}
```

**Complexity:**

- Time: O(n)
- Space: O(n) — दोनों paths और recursion stack।

## **2. Better — Parent Mapping + Ancestor Set**

**Idea:**

1. हर node का parent `HashMap` में store करो।
2. `p` से root तक सभी ancestors `HashSet` में रखो।
3. `q` से ऊपर जाते हुए पहला ऐसा node find करो जो Set में मौजूद हो।

**Java Code:**

```
import java.util.*;

class Solution {
    public TreeNode lowestCommonAncestor(
        TreeNode root, TreeNode p, TreeNode q) {

        Map<TreeNode, TreeNode> parent = new HashMap<>();
        Queue<TreeNode> queue = new LinkedList<>();

        parent.put(root, null);
        queue.offer(root);

        while (!parent.containsKey(p) || !parent.containsKey(q)) {
            TreeNode node = queue.poll();

            if (node.left != null) {
                parent.put(node.left, node);
                queue.offer(node.left);
            }

            if (node.right != null) {
                parent.put(node.right, node);
                queue.offer(node.right);
            }
        }

        Set<TreeNode> ancestors = new HashSet<>();

        while (p != null) {
            ancestors.add(p);
            p = parent.get(p);
        }

        while (!ancestors.contains(q)) {
            q = parent.get(q);
        }

        return q;
    }
}
```

**Complexity:**

- Time: O(n)
- Space: O(n)

## **3. Optimal — Recursive DFS**

Most Recommended

**Idea:**

1. अगर root `null`, `p` या `q` है तो root return करो।
2. Left subtree में LCA search करो।
3. Right subtree में LCA search करो।
4. अगर दोनों तरफ non-null result मिले, तो current root ही LCA है।
5. अगर एक तरफ result मिले, तो वही return करो।

**Java Code:**

```
class Solution {
    public TreeNode lowestCommonAncestor(
        TreeNode root, TreeNode p, TreeNode q) {

        // Base case
        if (root == null || root == p || root == q) {
            return root;
        }

        // Left और Right subtree में search
        TreeNode left = lowestCommonAncestor(root.left, p, q);
        TreeNode right = lowestCommonAncestor(root.right, p, q);

        // दोनों तरफ node मिला, current root ही LCA है
        if (left != null && right != null) {
            return root;
        }

        // जिस तरफ node मिला, उसे return करो
        return left != null ? left : right;
    }
}
```

**Complexity:**

- Time: O(n) — हर node अधिकतम एक बार visit होता है।
- Space: O(h) — recursion stack।

## **याद रखने वाली बात**

| Approach                  | Time | Space |
| ------------------------- | ---- | ----- |
| Brute — Path Comparison   | O(n) | O(n)  |
| Better — Parent Map + Set | O(n) | O(n)  |
| Optimal — Recursive DFS   | O(n) | O(h)  |

**सबसे जरूरी logic:**

- Left और Right दोनों से result मिले → `root` is LCA.
- केवल Left से मिले → Left return.
- केवल Right से मिले → Right return.
- `root == p || root == q` → root return.

**Pattern:** Binary Tree + Recursion + Postorder DFS.
