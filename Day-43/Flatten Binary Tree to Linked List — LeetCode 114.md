# **Flatten Binary Tree to Linked List — LeetCode 114**

**Problem:** Binary Tree को Inorder नहीं, बल्कि **Preorder Traversal (Root → Left → Right)** के order में Linked List जैसा बनाना है।

- सभी nodes का `left = null` होना चाहिए।
- सभी nodes का `right` अगले node को point करना चाहिए।
- Existing nodes को ही rearrange करना है।

**Example:**

[Flatten Binary Tree to Linked List](https://images.openai.com/static-rsc-4/RoAqJXjcfByO5i95i_V-sQ7KrL7CBXsx7HryZzBfPhoqHRINde2F_rukkaU6dpAbzBvYkClWL00-eFZuY45qined1FQ32XB64Zof6aOartbmFnsndgYb-hLrvf03JQact6iKLyNEqur8ChkW_LnGJuPexnbo0vCH050va-IqVRo?purpose=inline)

[afteracademy.com](https://afteracademy.com/article/flatten-binary-tree-to-linked-list?utm_source=chatgpt.com)

```plaintext
Input:
       1
      / \
     2   5
    / \   \
   3   4   6

Output:
1 → 2 → 3 → 4 → 5 → 6
```

## **1. Brute Force — Preorder + List**

**Idea:** पहले Preorder Traversal से सभी nodes List में store करेंगे। फिर List के according `left = null` और `right = next node` set करेंगे।

```java

class Solution {
    public void flatten(TreeNode root) {

        List<TreeNode> list = new ArrayList<>();

        preorder(root, list);

        for (int i = 0; i < list.size(); i++) {

            TreeNode node = list.get(i);

            node.left = null;

            if (i + 1 < list.size()) {
                node.right = list.get(i + 1);
            } else {
                node.right = null;
            }
        }
    }

    void preorder(TreeNode root, List<TreeNode> list) {
        if (root == null) return;

        list.add(root);

        preorder(root.left, list);
        preorder(root.right, list);
    }
}

```

**Complexity:**

- Time: O(n)
- Space: O(n)

## **2. Better — Reverse Preorder (Recursion)**

**Idea:** Reverse Preorder traversal करेंगे:

`Right → Left → Root`

हर node पर पिछले processed node को `right` में connect करेंगे।

```java

class Solution {

    TreeNode prev = null;

    public void flatten(TreeNode root) {
        if (root == null) return;

        // Right first
        flatten(root.right);

        // Then left
        flatten(root.left);

        // Current node ko previous node se connect karo
        root.right = prev;
        root.left = null;

        prev = root;
    }
}

```

**Complexity:**

- Time: O(n)
- Space: O(h) — recursion stack.

## **3. Optimal — Morris Traversal (Iterative)**

**Idea:** हर node के left subtree का rightmost node find करेंगे। उसे current node के right subtree से connect करेंगे। फिर left subtree को right में shift करेंगे।

O(1) Auxiliary Space

```java

class Solution {
    public void flatten(TreeNode root) {

        TreeNode curr = root;

        while (curr != null) {

            if (curr.left != null) {

                // Left subtree ka rightmost node find karo
                TreeNode prev = curr.left;

                while (prev.right != null) {
                    prev = prev.right;
                }

                // Right subtree ko left subtree ke end mein jodo
                prev.right = curr.right;

                // Left subtree ko right side shift karo
                curr.right = curr.left;
                curr.left = null;
            }

            // Next node par jao
            curr = curr.right;
        }
    }
}

```

**Complexity:**

- Time: O(n)
- Space: O(1) auxiliary.

## **Dry Run**

```plaintext
Original:

       1
      / \
     2   5
    / \   \
   3   4   6

Step 1: Node 1
Rightmost of left subtree = 4
4.right = 5
1.right = 2
1.left = null

Step 2: Node 2
Rightmost of left subtree = 3
3.right = 4
2.right = 3
2.left = null

Final:

1
 \
  2
   \
    3
     \
      4
       \
        5
         \
          6
```

## **Complexity Comparison**

| Approach                   | Time | Space |
| -------------------------- | ---- | ----- |
| Brute — Preorder + List    | O(n) | O(n)  |
| Better — Reverse Preorder  | O(n) | O(h)  |
| Optimal — Morris Traversal | O(n) | O(1)  |

**Interview Recommendation:**

- सबसे आसान: Preorder + List.
- सबसे ज्यादा पूछे जाने वाला: Reverse Preorder.
- O(1) extra space: Morris Traversal.

**याद रखने का तरीका:**

`Preorder = Root → Left → Right`

`Reverse Preorder = Right → Left → Root`

Reverse Preorder में `prev` pointer से Linked List बनती है।
