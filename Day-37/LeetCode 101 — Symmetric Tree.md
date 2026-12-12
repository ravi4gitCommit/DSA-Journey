# **LeetCode 101 — Symmetric Tree**

**Pattern:** Binary Tree — Recursion / DFS / BFS

इस problem में हमें check करना है कि Binary Tree अपने center से mirror image की तरह symmetric है या नहीं।

Example:

```
        1
       / \
      2   2
     / \ / \
    3  4 4  3
```

Output:

```
true
```

**Symmetric होने के Rules:**

1. Left और Right nodes की values same होनी चाहिए।
2. Left का Left = Right का Right।
3. Left का Right = Right का Left।

## **1. Brute Force — Mirror Tree + Compare**

**Idea:** Original tree की mirror copy बनाओ और दोनों trees compare करो।

```
class Solution {

    public boolean isSymmetric(TreeNode root) {

        if (root == null) return true;

        TreeNode mirror = createMirror(root);

        return isSame(root, mirror);
    }

    TreeNode createMirror(TreeNode root) {

        if (root == null) return null;

        TreeNode node = new TreeNode(root.val);

        node.left = createMirror(root.right);
        node.right = createMirror(root.left);

        return node;
    }

    boolean isSame(TreeNode a, TreeNode b) {

        if (a == null && b == null) return true;

        if (a == null || b == null || a.val != b.val) {
            return false;
        }

        return isSame(a.left, b.left) &&
               isSame(a.right, b.right);
    }
}
```

- **Time:** O(n)
- **Space:** O(n) for mirror tree and recursion.

## **2. Better — Iterative BFS Using Queue**

**Idea:** Queue में mirror positions के node pairs रखेंगे। हर pair की values compare करेंगे।

```
import java.util.*;

class Solution {

    public boolean isSymmetric(TreeNode root) {

        if (root == null) return true;

        Queue<TreeNode> queue = new LinkedList<>();

        queue.add(root.left);
        queue.add(root.right);

        while (!queue.isEmpty()) {

            TreeNode a = queue.poll();
            TreeNode b = queue.poll();

            if (a == null && b == null) continue;

            if (a == null || b == null || a.val != b.val) {
                return false;
            }

            // Mirror order mein nodes add karo
            queue.add(a.left);
            queue.add(b.right);

            queue.add(a.right);
            queue.add(b.left);
        }

        return true;
    }
}
```

- **Time:** O(n)
- **Space:** O(n) for queue.

## **3. Optimal — Recursive DFS**

Best approach

**Idea:** दो nodes को mirror की तरह compare करेंगे।

**Important comparison:**

- `a.left` को `b.right` से compare करो।
- `a.right` को `b.left` से compare करो।

```
class Solution {

    public boolean isSymmetric(TreeNode root) {

        if (root == null) return true;

        return isMirror(root.left, root.right);
    }

    boolean isMirror(TreeNode a, TreeNode b) {

        // Dono null hain
        if (a == null && b == null) {
            return true;
        }

        // Ek null hai ya values different hain
        if (a == null || b == null || a.val != b.val) {
            return false;
        }

        // Opposite sides compare karo
        return isMirror(a.left, b.right) &&
               isMirror(a.right, b.left);
    }
}
```

- **Time:** O(n)
- **Space:** O(h) recursion stack; worst case O(n).

## **Important Difference**

| Approach | Technique             |
| -------- | --------------------- |
| Brute    | Mirror Tree + Compare |
| Better   | Iterative BFS + Queue |
| Optimal  | Recursive DFS         |

**याद रखने की लाइन:**

Normal Tree में Left → Left compare होता है।

Symmetric Tree में Left → Right और Right → Left compare होता है।
