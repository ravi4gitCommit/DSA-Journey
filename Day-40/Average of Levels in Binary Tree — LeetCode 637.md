# **14. Average of Levels in Binary Tree — LeetCode 637**

**Question:** Binary Tree के हर level के सभी nodes का average calculate करना है।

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
[3.0, 14.5, 11.0]
```

- Level 1: `3 / 1 = 3.0`
- Level 2: `(9 + 20) / 2 = 14.5`
- Level 3: `(15 + 7) / 2 = 11.0`

## **1. Brute Force — DFS + Level Tracking**

**Idea:**

1. DFS से हर node visit करो।
2. हर node का level track करो।
3. उस level का sum और count अलग-अलग arrays में store करो।
4. अंत में हर level का average निकालो।

**Java Code:**

```
import java.util.*;

class Solution {
    List<Double> averageOfLevels(TreeNode root) {
        List<Double> result = new ArrayList<>();

        List<Long> sums = new ArrayList<>();
        List<Integer> counts = new ArrayList<>();

        dfs(root, 0, sums, counts);

        for (int i = 0; i < sums.size(); i++) {
            result.add((double) sums.get(i) / counts.get(i));
        }

        return result;
    }

    void dfs(TreeNode root, int level,
             List<Long> sums, List<Integer> counts) {

        if (root == null) return;

        if (level == sums.size()) {
            sums.add(0L);
            counts.add(0);
        }

        sums.set(level, sums.get(level) + root.val);
        counts.set(level, counts.get(level) + 1);

        dfs(root.left, level + 1, sums, counts);
        dfs(root.right, level + 1, sums, counts);
    }
}
```

**Complexity:**

- Time: O(n)
- Space: O(h) auxiliary, excluding result and level arrays.

## **2. Better — Iterative DFS + Stack**

**Idea:**

1. Stack में node और उसका level store करो।
2. हर node का sum और count उसके level पर update करो।
3. अंत में हर level का average calculate करो।

**Java Code:**

```
import java.util.*;

class Solution {
    public List<Double> averageOfLevels(TreeNode root) {
        List<Double> result = new ArrayList<>();

        if (root == null) return result;

        Stack<TreeNode> nodes = new Stack<>();
        Stack<Integer> levels = new Stack<>();

        List<Long> sums = new ArrayList<>();
        List<Integer> counts = new ArrayList<>();

        nodes.push(root);
        levels.push(0);

        while (!nodes.isEmpty()) {
            TreeNode node = nodes.pop();
            int level = levels.pop();

            if (level == sums.size()) {
                sums.add(0L);
                counts.add(0);
            }

            sums.set(level, sums.get(level) + node.val);
            counts.set(level, counts.get(level) + 1);

            if (node.left != null) {
                nodes.push(node.left);
                levels.push(level + 1);
            }

            if (node.right != null) {
                nodes.push(node.right);
                levels.push(level + 1);
            }
        }

        for (int i = 0; i < sums.size(); i++) {
            result.add((double) sums.get(i) / counts.get(i));
        }

        return result;
    }
}
```

**Complexity:**

- Time: O(n)
- Space: O(n) worst case.

## **3. Optimal — BFS + Queue**

Most Recommended

**Idea:**

1. Queue में root डालो।
2. `queue.size()` से current level के nodes की संख्या निकालो।
3. उस level के सभी nodes का sum calculate करो।
4. Sum को count से divide करके average निकालो।
5. अगले level के लिए repeat करो।

**Java Code:**

```
import java.util.*;

class Solution {
    public List<Double> averageOfLevels(TreeNode root) {
        List<Double> result = new ArrayList<>();

        if (root == null) return result;

        Queue<TreeNode> queue = new LinkedList<>();
        queue.offer(root);

        while (!queue.isEmpty()) {
            int size = queue.size();

            long sum = 0;

            for (int i = 0; i < size; i++) {
                TreeNode node = queue.poll();

                sum += node.val;

                if (node.left != null) {
                    queue.offer(node.left);
                }

                if (node.right != null) {
                    queue.offer(node.right);
                }
            }

            // Current level का average
            result.add((double) sum / size);
        }

        return result;
    }
}
```

**Complexity:**

- Time: O(n)
- Space: O(w), जहाँ w maximum width है।

## **Dry Run**

Original amountsEqual shares9107

\\(\bar{x} = \frac{9 + 10 + 7}{3} = \frac{26}{3} = 8\ \frac{2}{3}\\)

x̄ is the arithmetic mean (simple average)

\\(x_1\\)

\\(x_2\\)

\\(x_3\\)

Remove valueAdd value

Give feedback

| Level | Nodes | Sum | Average |
| ----- | ----- | --- | ------- |
| 1     | 3     | 3   | 3.0     |
| 2     | 9, 20 | 29  | 14.5    |
| 3     | 15, 7 | 22  | 11.0    |

**Final Output:**

```
[3.0, 14.5, 11.0]
```

## **याद रखने वाली बात**

| Approach | Technique             | Time | Space          |
| -------- | --------------------- | ---- | -------------- |
| Brute    | DFS + Level Tracking  | O(n) | O(h) auxiliary |
| Better   | Iterative DFS + Stack | O(n) | O(n)           |
| Optimal  | BFS + Queue           | O(n) | O(w)           |

**सबसे जरूरी pattern:**

```
int size = queue.size();
long sum = 0;

// Current level के सभी nodes का sum
result.add((double) sum / size);
```

**याद रखो:** Average of Levels = Level Order BFS + Sum / Count.

`double` में convert करना जरूरी है ताकि decimal average भी सही मिले।
