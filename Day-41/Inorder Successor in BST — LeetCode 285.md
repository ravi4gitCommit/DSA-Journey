# **Inorder Successor in BST — LeetCode 285**

**Problem:** BST में given node `p` का Inorder Successor find करना है।

**Inorder Successor:** किसी node के Inorder Traversal में उसके ठीक बाद आने वाला अगला node।

**BST Inorder:** Left → Root → Right (Sorted Order)

Example:

```
        5
       / \
      3   8
     / \ / \
    2  4 6  9

Inorder = [2, 3, 4, 5, 6, 8, 9]

p = 5
Successor = 6
```

## **1. Brute Force — Inorder + List**

**Idea:** पूरा Inorder Traversal करके nodes को List में store करेंगे। फिर `p` के बाद वाला node return करेंगे।

```

class Solution {
    public TreeNode inorderSuccessor(TreeNode root, TreeNode p) {
        List<TreeNode> list = new ArrayList<>();

        inorder(root, list);

        for (int i = 0; i < list.size() - 1; i++) {
            if (list.get(i) == p) {
                return list.get(i + 1);
            }
        }

        return null;
    }

    void inorder(TreeNode root, List<TreeNode> list) {
        if (root == null) return;

        inorder(root.left, list);
        list.add(root);
        inorder(root.right, list);
    }
}

```

**Complexity:**

- Time: O(n)
- Space: O(n)

## **2. Better — Iterative Inorder + Stack**

**Idea:** Stack से Inorder Traversal करेंगे। जैसे ही `p` visit होगा, अगला visited node successor होगा।

```

class Solution {
    public TreeNode inorderSuccessor(TreeNode root, TreeNode p) {
        Stack<TreeNode> stack = new Stack<>();
        boolean found = false;

        while (root != null || !stack.isEmpty()) {

            while (root != null) {
                stack.push(root);
                root = root.left;
            }

            root = stack.pop();

            if (found) return root;

            if (root == p) {
                found = true;
            }

            root = root.right;
        }

        return null;
    }
}

```

**Complexity:**

- Time: O(n) worst case
- Space: O(h)

## **3. Optimal — BST Property**

**Idea:** BST की sorted property का उपयोग करेंगे।

दो Cases:

1. अगर `p` के पास right child है, तो successor उसके right subtree का सबसे छोटा node होगा।
2. अगर right child नहीं है, तो root से search करेंगे। जिस node की value `p.val` से बड़ी होगी, वह possible successor है। उसे candidate बनाकर left में search करेंगे।

Optimal Approach

```

class Solution {
    public TreeNode inorderSuccessor(TreeNode root, TreeNode p) {

        // Case 1: Right subtree exists
        if (p.right != null) {
            TreeNode curr = p.right;

            while (curr.left != null) {
                curr = curr.left;
            }

            return curr;
        }

        // Case 2: Right subtree does not exist
        TreeNode successor = null;

        while (root != null) {

            if (p.val < root.val) {
                successor = root;
                root = root.left;
            }
            else {
                root = root.right;
            }
        }

        return successor;
    }
}

```

**Complexity:**

- Time: O(h)
- Space: O(1)

## **Dry Run**

```
        5
       / \
      3   8
     / \ / \
    2  4 6  9

p = 5
```

- `p.right` = 8
- Right subtree का सबसे छोटा node = 6
- Answer = **6**

दूसरा Case:

```
p = 4
```

- `p.right == null`
- Root से search करेंगे।
- `5 > 4` → successor = 5
- `3 < 4` → Right में जाएंगे।
- `4` तक पहुँचेंगे।
- Answer = **5**

## **Complexity Comparison**

| Approach               | Time | Space |
| ---------------------- | ---- | ----- |
| Brute — Inorder + List | O(n) | O(n)  |
| Better — Stack         | O(n) | O(h)  |
| Optimal — BST Property | O(h) | O(1)  |

**Interview Recommendation:** BST Property वाला Optimal Approach सबसे अच्छा है।

**याद रखो:**

- Right subtree exists → Right का Minimum.
- Right subtree absent → Root से सबसे छोटा बड़ा ancestor खोजो।

*Note: LeetCode 285 में nodes के unique values होते हैं और `p` tree में मौजूद होता है।*
