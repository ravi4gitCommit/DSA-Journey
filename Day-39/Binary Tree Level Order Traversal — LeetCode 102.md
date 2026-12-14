# **10. Binary Tree Level Order Traversal — LeetCode 102**

**Question:** Binary Tree को level-by-level traverse करना है और हर level के nodes को अलग-अलग list में store करना है।

**Example:**

```
       3
      / \
     9   20
        /  \
       15   7
```

**Output:**

```
[[3], [9, 20], [15, 7]]
```

## **1. Brute Force — DFS + Level Tracking**

**Idea:**

1. DFS से tree traverse करो।
2. हर node के साथ उसका level भी track करो।
3. जिस level पर node मिले, उसी level की list में add करो।
4. अगर उस level की list मौजूद नहीं है तो नई list बनाओ।

**Java Code:**

```
import java.util.*;

class Solution {
    List<List<Integer>> result = new ArrayList<>();

    public List<List<Integer>> levelOrder(TreeNode root) {
        dfs(root, 0);
        return result;
    }

    void dfs(TreeNode root, int level) {
        if (root == null) return;

        // नया level आने पर नई list बनाओ
        if (result.size() == level) {
            result.add(new ArrayList<>());
        }

        result.get(level).add(root.val);

        dfs(root.left, level + 1);
        dfs(root.right, level + 1);
    }
}
```

**Complexity:**

- Time: O(n)
- Space: O(h) recursion stack, output को छोड़कर।

## **2. Better — BFS + Queue (Level Size के बिना)**

**Idea:**

1. Queue में root डालो।
2. Queue से एक-एक node निकालो।
3. उसके children को Queue में डालो।
4. Level बदलने की पहचान के लिए `null` marker इस्तेमाल करो।

**Java Code:**

```
import java.util.*;

class Solution {
    public List<List<Integer>> levelOrder(TreeNode root) {
        List<List<Integer>> result = new ArrayList<>();

        if (root == null) return result;

        Queue<TreeNode> queue = new LinkedList<>();
        queue.offer(root);
        queue.offer(null);

        List<Integer> level = new ArrayList<>();

        while (!queue.isEmpty()) {
            TreeNode node = queue.poll();

            if (node == null) {
                result.add(level);
                level = new ArrayList<>();

                if (!queue.isEmpty()) {
                    queue.offer(null);
                }

                continue;
            }

            level.add(node.val);

            if (node.left != null) {
                queue.offer(node.left);
            }

            if (node.right != null) {
                queue.offer(node.right);
            }
        }

        return result;
    }
}
```

**Complexity:**

- Time: O(n)
- Space: O(n)

## **3. Optimal — BFS + Queue (Level Size)**

Most Recommended

**Idea:**

1. Queue में root डालो।
2. `queue.size()` से current level के nodes की संख्या निकालो।
3. उतने ही nodes process करो।
4. उनके children को Queue में डालो।
5. Current level की list को result में add करो।

**Java Code:**

```
import java.util.*;

class Solution {
    public List<List<Integer>> levelOrder(TreeNode root) {
        List<List<Integer>> result = new ArrayList<>();

        if (root == null) return result;

        Queue<TreeNode> queue = new LinkedList<>();
        queue.offer(root);

        while (!queue.isEmpty()) {

            int size = queue.size();
            List<Integer> level = new ArrayList<>();

            // Current level के सभी nodes process करो
            for (int i = 0; i < size; i++) {
                TreeNode node = queue.poll();

                level.add(node.val);

                if (node.left != null) {
                    queue.offer(node.left);
                }

                if (node.right != null) {
                    queue.offer(node.right);
                }
            }

            result.add(level);
        }

        return result;
    }
}
```

**Complexity:**

- Time: O(n) — हर node एक बार visit होता है।
- Space: O(n) — Queue और output।

## **Dry Run**

```
       3
      / \
     9   20
        /  \
       15   7
```

| Level | Queue से निकले Nodes | Result  |
| ----- | -------------------- | ------- |
| 0     | 3                    | [3]     |
| 1     | 9, 20                | [9, 20] |
| 2     | 15, 7                | [15, 7] |

**Output:**

```
[[3], [9, 20], [15, 7]]
```

## **याद रखने वाली बात**

| Approach | Technique         | Time | Space          |
| -------- | ----------------- | ---- | -------------- |
| Brute    | DFS + Level       | O(n) | O(h) auxiliary |
| Better   | BFS + Null Marker | O(n) | O(n)           |
| Optimal  | BFS + Level Size  | O(n) | O(n)           |

**सबसे जरूरी pattern:**

```
int size = queue.size();

for (int i = 0; i < size; i++) {
    // Current level process करो
}
```

**याद रखो:** Binary Tree Level Order Traversal में सबसे important pattern **BFS + Queue + Level Size** है।
