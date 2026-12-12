# **LeetCode 112 — Path Sum**

**Pattern:** Binary Tree — DFS / BFS / Recursion

इस problem में हमें एक Binary Tree और `targetSum` दिया जाता है। Check करना है कि Root से किसी Leaf Node तक ऐसा path है या नहीं जिसका sum `targetSum` के बराबर हो।

**Important:** Leaf Node वह होता है जिसके Left और Right दोनों children `null` हों।

Example:

```
        5
       / \
      4   8
     /   / \
    11  13  4
   /  \       \
  7    2       1

targetSum = 22
```

Output:

```
true
```

क्योंकि `5 + 4 + 11 + 2 = 22`

## **1. Brute Force — Generate All Root-to-Leaf Paths**

**Idea:** सभी Root-to-Leaf paths बनाओ। हर path का sum calculate करके target से compare करो।

```
import java.util.*;

class Solution {

    public boolean hasPathSum(TreeNode root, int targetSum) {

        List<List<Integer>> paths = new ArrayList<>();

        generate(root, new ArrayList<>(), paths);

        for (List<Integer> path : paths) {

            int sum = 0;

            for (int num : path) {
                sum += num;
            }

            if (sum == targetSum) {
                return true;
            }
        }

        return false;
    }

    void generate(TreeNode root, List<Integer> current,
                  List<List<Integer>> paths) {

        if (root == null) return;

        current.add(root.val);

        if (root.left == null && root.right == null) {
            paths.add(new ArrayList<>(current));
        } else {
            generate(root.left, current, paths);
            generate(root.right, current, paths);
        }

        current.remove(current.size() - 1);
    }
}
```

- **Time:** O(n²) worst case, because paths are copied and their sums calculated.
- **Space:** O(n²) for storing paths, worst case.

## **2. Better — Iterative DFS Using Stack**

**Idea:** Stack में node और उस node तक का sum store करेंगे। Leaf पर target sum match होने पर `true` return करेंगे।

```
import java.util.*;

class Solution {

    public boolean hasPathSum(TreeNode root, int targetSum) {

        if (root == null) return false;

        Stack<TreeNode> nodes = new Stack<>();
        Stack<Long> sums = new Stack<>();

        nodes.push(root);
        sums.push((long) root.val);

        while (!nodes.isEmpty()) {

            TreeNode node = nodes.pop();
            long sum = sums.pop();

            // Leaf node check
            if (node.left == null && node.right == null) {

                if (sum == targetSum) {
                    return true;
                }
            }

            if (node.left != null) {
                nodes.push(node.left);
                sums.push(sum + node.left.val);
            }

            if (node.right != null) {
                nodes.push(node.right);
                sums.push(sum + node.right.val);
            }
        }

        return false;
    }
}
```

- **Time:** O(n)
- **Space:** O(n) for stack.

## **3. Optimal — Recursive DFS**

Best approach

**Idea:** हर node की value को `targetSum` से subtract करते हुए आगे बढ़ेंगे। Leaf पर remaining sum zero है तो answer `true` होगा।

```
class Solution {

    public boolean hasPathSum(TreeNode root, int targetSum) {

        // Empty tree mein path nahi hai
        if (root == null) {
            return false;
        }

        // Current node ki value subtract karo
        targetSum -= root.val;

        // Leaf node par check karo
        if (root.left == null && root.right == null) {
            return targetSum == 0;
        }

        // Left ya Right mein se koi ek path valid hona chahiye
        return hasPathSum(root.left, targetSum) ||
               hasPathSum(root.right, targetSum);
    }
}
```

- **Time:** O(n)
- **Space:** O(h) recursion stack; worst case O(n).

## **Important Difference**

| Approach | Technique                          |
| -------- | ---------------------------------- |
| Brute    | Generate all paths + calculate sum |
| Better   | Iterative DFS + Stack              |
| Optimal  | Recursive DFS + remaining target   |

**याद रखने की लाइन:**

`targetSum -= root.val`

Leaf node पर `targetSum == 0` है तो `true`, otherwise आगे Left और Right check करो।
