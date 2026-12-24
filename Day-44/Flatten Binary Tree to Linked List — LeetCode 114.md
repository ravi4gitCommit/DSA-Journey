# **Flatten Binary Tree to Linked List — LeetCode 114**

**Problem:** Binary Tree को Preorder Traversal के order में Linked List जैसा बनाना है।

**Preorder:** Root → Left → Right

Conditions:

- हर node का `left = null` होना चाहिए।
- `right` pointer अगले node को point करेगा।
- Existing nodes को ही rearrange करना है।

## **Example**

[Flatten Binary Tree to Linked List](https://images.openai.com/static-rsc-4/RoAqJXjcfByO5i95i_V-sQ7KrL7CBXsx7HryZzBfPhoqHRINde2F_rukkaU6dpAbzBvYkClWL00-eFZuY45qined1FQ32XB64Zof6aOartbmFnsndgYb-hLrvf03JQact6iKLyNEqur8ChkW_LnGJuPexnbo0vCH050va-IqVRo?purpose=inline)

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

**Idea:** Preorder traversal करके सभी nodes को List में store करेंगे। फिर सभी nodes को एक-दूसरे से `right` pointer द्वारा connect करेंगे।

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

## **2. Better — Reverse Preorder + Recursion**

**Idea:** Reverse Preorder traversal करेंगे:

`Right → Left → Root`

एक `prev` pointer रखेंगे, जो पिछली processed node को store करेगा। Current node का `right = prev` करेंगे और `left = null` कर देंगे।

```java

class Solution {

    TreeNode prev = null;

    public void flatten(TreeNode root) {
        if (root == null) return;

        // Right subtree first
        flatten(root.right);

        // Left subtree second
        flatten(root.left);

        // Current node ko previous node se connect karo
        root.right = prev;
        root.left = null;

        // Previous node update karo
        prev = root;
    }
}

```

**Complexity:**

- Time: O(n)
- Space: O(h) — recursion stack.

## **3. Optimal — Morris Traversal (Iterative)**

**Idea:** हर node के left subtree का rightmost node find करेंगे। उसे current node के right subtree से connect करेंगे। फिर left subtree को right side shift करेंगे।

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

                // Original right subtree ko connect karo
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

- Time: O(n) amortized
- Space: O(1) auxiliary.

## **Dry Run**

```plaintext
Original:

       1
      / \
     2   5
    / \   \
   3   4   6

Step 1:
1 ke left subtree ka rightmost = 4
4.right = 5
1.right = 2
1.left = null

Step 2:
2 ke left subtree ka rightmost = 3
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

| Approach                  | Time | Space |
| ------------------------- | ---- | ----- |
| Brute — Preorder + List   | O(n) | O(n)  |
| Better — Reverse Preorder | O(n) | O(h)  |
| Optimal — Morris          | O(n) | O(1)  |

## **Interview Important Points**

1. Flattening हमेशा Preorder order में होगा।
2. `left` pointer हमेशा `null` करना है।
3. Reverse Preorder में `prev` pointer use होता है।
4. Morris approach में left subtree का rightmost node, original right subtree से connect होता है।

**Interview Recommendation:** Reverse Preorder सबसे आसान और practical approach है। O(1) extra space के लिए Morris approach याद रखो।
