# **Validate Binary Search Tree — LeetCode 98**

**BST Property:** हर node के लिए:

- Left subtree की सभी values `root.val` से छोटी हों।
- Right subtree की सभी values `root.val` से बड़ी हों।
- Duplicate values allowed नहीं हैं।

Example: `[2,1,3]` → `true`

`[5,1,4,null,null,3,6]` → `false`

## **1. Brute Force — हर subtree की जाँच**

**Idea:** हर node के लिए उसके पूरे left और right subtree की maximum/minimum value निकालकर BST property check करेंगे।

```

class Solution {
    public boolean isValidBST(TreeNode root) {
        if (root == null) return true;

        // Left subtree ki maximum value
        if (root.left != null && findMax(root.left) >= root.val)
            return false;

        // Right subtree ki minimum value
        if (root.right != null && findMin(root.right) <= root.val)
            return false;

        return isValidBST(root.left) &&
               isValidBST(root.right);
    }

    int findMax(TreeNode root) {
        if (root == null) return Integer.MIN_VALUE;

        return Math.max(root.val,
               Math.max(findMax(root.left), findMax(root.right)));
    }

    int findMin(TreeNode root) {
        if (root == null) return Integer.MAX_VALUE;

        return Math.min(root.val,
               Math.min(findMin(root.left), findMin(root.right)));
    }
}

```

**Complexity:**

- Time: O(n²) worst case
- Space: O(h) recursion stack

## **2. Better — Inorder Traversal + List**

**Idea:** BST का Inorder Traversal हमेशा sorted ascending order देता है। इसलिए values को List में store करके check करेंगे कि हर अगली value पिछली से बड़ी है या नहीं।

```

class Solution {
    public boolean isValidBST(TreeNode root) {
        List<Integer> list = new ArrayList<>();

        inorder(root, list);

        for (int i = 1; i < list.size(); i++) {
            if (list.get(i) <= list.get(i - 1))
                return false;
        }

        return true;
    }

    void inorder(TreeNode root, List<Integer> list) {
        if (root == null) return;

        inorder(root.left, list);
        list.add(root.val);
        inorder(root.right, list);
    }
}

```

**Complexity:**

- Time: O(n)
- Space: O(n)

## **3. Optimal — Range / Min-Max Approach**

**Idea:** हर node के लिए valid range maintain करेंगे।

- Root: `Long.MIN_VALUE` से `Long.MAX_VALUE`
- Left child: Upper limit `root.val`
- Right child: Lower limit `root.val`
- अगर कोई node अपनी range के बाहर है, तो BST invalid है।

Optimal Approach

```

class Solution {
    public boolean isValidBST(TreeNode root) {
        return check(root, Long.MIN_VALUE, Long.MAX_VALUE);
    }

    boolean check(TreeNode root, long min, long max) {
        if (root == null) return true;

        // Current node valid range mein hona chahiye
        if (root.val <= min || root.val >= max)
            return false;

        // Left subtree: value must be smaller
        // Right subtree: value must be greater
        return check(root.left, min, root.val) &&
               check(root.right, root.val, max);
    }
}

```

**Complexity:**

- Time: O(n) — हर node एक बार visit होता है।
- Space: O(h) — recursion stack।

## **Dry Run**

Tree: `[5,1,4,null,null,3,6]`

[Validate Binary Search Tree — LeetCode | by Lim Zhen Yang | Medium](https://images.openai.com/static-rsc-4/BXEIDItvtDOxybTB-wcbf9nA6IWcIuS26AnS3y8jji9598KOLF1dR6Cu2Vjj99hJ0FtuTBWp3J2uBS4RAjGyVASDpH0xdvVEr4OCsa4AtdhIJ7dUukMzEASOOCBFBpjrn9WIluOAW5_mc47bWETDV1cjV6dkcBER06kJ3ztK5JM?purpose=inline)

[medium.com](https://medium.com/%40zzhenyyang/validate-binary-search-tree-leetcode-68186d817f41?utm_source=chatgpt.com)

- Root `5` → valid.
- Left child `1` → valid range `(-∞, 5)`.
- Right child `4` → valid range `(5, +∞)` होना चाहिए।
- लेकिन `4 < 5`, इसलिए **Invalid BST**.

## **याद रखने वाली बात**

| Approach        | Time  | Space |
| --------------- | ----- | ----- |
| Brute Force     | O(n²) | O(h)  |
| Inorder + List  | O(n)  | O(n)  |
| Range / Min-Max | O(n)  | O(h)  |

**Interview में Optimal:** Range / Min-Max Approach.

ध्यान रहे: केवल parent और उसके immediate children को check करना काफी नहीं है। पूरे subtree की range check करनी होती है।
