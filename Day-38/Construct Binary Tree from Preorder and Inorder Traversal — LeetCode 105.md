# **9. Construct Binary Tree from Preorder and Inorder Traversal — LeetCode 105**

**Question:** दो arrays दिए गए हैं:

- `preorder`: Root → Left → Right
- `inorder`: Left → Root → Right

इनकी मदद से Binary Tree construct करना है।

**Example:**

```
preorder = [3, 9, 20, 15, 7]
inorder  = [9, 3, 15, 20, 7]
```

Output:

```
       3
      / \
     9   20
        /  \
       15   7
```

## **1. Brute Force — Linear Search**

**Idea:**

1. Preorder का पहला element root होगा।
2. Inorder में root को search करो।
3. Root के left में left subtree और right में right subtree होगा।
4. इसी तरह recursively tree बनाओ।
5. हर बार Inorder में root को linear search से find करेंगे।

**Java Code:**

```
class Solution {
    int preIndex = 0;

    public TreeNode buildTree(int[] preorder, int[] inorder) {
        preIndex = 0;
        return build(preorder, inorder, 0, inorder.length - 1);
    }

    TreeNode build(int[] pre, int[] in, int start, int end) {
        if (start > end) {
            return null;
        }

        // Preorder का पहला element root है
        TreeNode root = new TreeNode(pre[preIndex++]);

        // Inorder में root की position find करो
        int mid = start;

        while (in[mid] != root.val) {
            mid++;
        }

        // Left और Right subtree बनाओ
        root.left = build(pre, in, start, mid - 1);
        root.right = build(pre, in, mid + 1, end);

        return root;
    }
}
```

**Complexity:**

- Time: O(n²) worst case
- Space: O(h) recursion stack

## **2. Better — HashMap + Recursive Construction**

**Idea:**

1. Inorder के सभी elements की index `HashMap` में store करो।
2. Preorder का पहला element root होगा।
3. HashMap से root की position O(1) average में find करो।
4. Left और Right subtree recursively बनाओ।

**Java Code:**

```
import java.util.*;

class Solution {
    int preIndex = 0;
    Map<Integer, Integer> map = new HashMap<>();

    public TreeNode buildTree(int[] preorder, int[] inorder) {
        preIndex = 0;
        map.clear();

        // Inorder की positions store करो
        for (int i = 0; i < inorder.length; i++) {
            map.put(inorder[i], i);
        }

        return build(preorder, 0, inorder.length - 1);
    }

    TreeNode build(int[] pre, int start, int end) {
        if (start > end) {
            return null;
        }

        TreeNode root = new TreeNode(pre[preIndex++]);

        int mid = map.get(root.val);

        root.left = build(pre, start, mid - 1);
        root.right = build(pre, mid + 1, end);

        return root;
    }
}
```

**Complexity:**

- Time: O(n) average
- Space: O(n) — HashMap + recursion stack

## **3. Optimal — HashMap + Range-Based Recursion**

Most Recommended

**Idea:**

यह Better approach का optimized implementation है। इसमें Preorder और Inorder दोनों के range maintain करते हैं।

1. Preorder का पहला available element root होगा।
2. Inorder में HashMap से root की position `mid` मिलेगी।
3. `leftSize = mid - inStart` से left subtree का size मिलेगा।
4. Preorder और Inorder की सही ranges से दोनों subtrees बनेंगे।

**Java Code:**

```
import java.util.*;

class Solution {
    Map<Integer, Integer> map = new HashMap<>();

    public TreeNode buildTree(int[] preorder, int[] inorder) {
        map.clear();

        for (int i = 0; i < inorder.length; i++) {
            map.put(inorder[i], i);
        }

        return build(preorder, 0, 0, inorder.length - 1);
    }

    TreeNode build(int[] pre, int preStart,
                   int inStart, int inEnd) {

        if (inStart > inEnd) {
            return null;
        }

        // Preorder से root बनाओ
        TreeNode root = new TreeNode(pre[preStart]);

        // Inorder में root की position
        int mid = map.get(root.val);

        // Left subtree का size
        int leftSize = mid - inStart;

        // Left subtree बनाओ
        root.left = build(
            pre,
            preStart + 1,
            inStart,
            mid - 1
        );

        // Right subtree बनाओ
        root.right = build(
            pre,
            preStart + leftSize + 1,
            mid + 1,
            inEnd
        );

        return root;
    }
}
```

**Complexity:**

- Time: O(n) average — हर node एक बार process होता है।
- Space: O(n) — HashMap और recursion stack।

## **Dry Run**

```
preorder = [3, 9, 20, 15, 7]
inorder  = [9, 3, 15, 20, 7]
```

| Step | Root | Inorder Position | Left Size |
| ---- | ---- | ---------------- | --------- |
| 1    | 3    | 1                | 1         |
| 2    | 9    | 0                | 0         |
| 3    | 20   | 3                | 1         |
| 4    | 15   | 2                | 0         |
| 5    | 7    | 4                | 0         |

इस तरह पूरा Binary Tree construct हो जाएगा।

## **याद रखने वाली बात**

| Approach                        | Time  | Space |
| ------------------------------- | ----- | ----- |
| Brute — Linear Search           | O(n²) | O(h)  |
| Better — HashMap + Recursion    | O(n)  | O(n)  |
| Optimal — Range-Based Recursion | O(n)  | O(n)  |

**सबसे जरूरी formulas:**

\\[ leftSize = mid - inStart \\]

\\[ rightPreStart = preStart + leftSize + 1 \\]

**Pattern याद रखो:**

- Preorder → Root find करने के लिए।
- Inorder → Left और Right subtree अलग करने के लिए।
- HashMap → Root की position जल्दी find करने के लिए।

**Note:** Better और Optimal दोनों की asymptotic complexity O(n) है। Range-based approach में subtree boundaries साफ रहती हैं और extra shared index पर निर्भरता नहीं रहती।
