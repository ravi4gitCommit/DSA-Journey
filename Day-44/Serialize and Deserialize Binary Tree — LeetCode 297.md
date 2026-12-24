# **Serialize and Deserialize Binary Tree — LeetCode 297**

यह वही problem है जिसे हमने अभी cover किया था। इस बार तीनों approaches को सही complexity और implementation के साथ revise करते हैं।

**दो Operations:**

1. **Serialize:** Binary Tree → String
2. **Deserialize:** String → Original Binary Tree

Example:

```plaintext
       1
      / \
     2   3
        / \
       4   5

Serialized:
"1,2,N,N,3,4,N,N,5,N,N"
```

यहाँ `N` का मतलब `null` है।

## **1. Brute Force — Level Order (BFS)**

**Idea:** Queue से Level Order Traversal करेंगे। हर null child को `N` से represent करेंगे।

```java

public class Codec {

    public String serialize(TreeNode root) {
        if (root == null) return "N";

        StringBuilder sb = new StringBuilder();
        Queue<TreeNode> queue = new LinkedList<>();

        queue.offer(root);

        while (!queue.isEmpty()) {
            TreeNode node = queue.poll();

            if (node == null) {
                sb.append("N,");
                continue;
            }

            sb.append(node.val).append(",");

            queue.offer(node.left);
            queue.offer(node.right);
        }

        return sb.toString();
    }

    public TreeNode deserialize(String data) {
        if (data.equals("N")) return null;

        String[] values = data.split(",");
        Queue<TreeNode> queue = new LinkedList<>();

        TreeNode root = new TreeNode(
            Integer.parseInt(values[0])
        );

        queue.offer(root);

        int i = 1;

        while (!queue.isEmpty()) {
            TreeNode node = queue.poll();

            if (!values[i].equals("N")) {
                node.left = new TreeNode(
                    Integer.parseInt(values[i])
                );
                queue.offer(node.left);
            }
            i++;

            if (!values[i].equals("N")) {
                node.right = new TreeNode(
                    Integer.parseInt(values[i])
                );
                queue.offer(node.right);
            }
            i++;
        }

        return root;
    }
}

```

**Complexity:**

- Serialize: O(n)
- Deserialize: O(n)
- Space: O(n)

## **2. Better — Recursive Preorder + Queue**

**Idea:** Preorder traversal से values और null markers store करेंगे। Deserialize करते समय Queue से एक-एक value निकालकर tree बनाएंगे।

```java

public class Codec {

    public String serialize(TreeNode root) {
        StringBuilder sb = new StringBuilder();

        preorder(root, sb);

        return sb.toString();
    }

    void preorder(TreeNode root, StringBuilder sb) {
        if (root == null) {
            sb.append("N,");
            return;
        }

        sb.append(root.val).append(",");

        preorder(root.left, sb);
        preorder(root.right, sb);
    }

    public TreeNode deserialize(String data) {
        Queue<String> queue = new LinkedList<>(
            Arrays.asList(data.split(","))
        );

        return buildTree(queue);
    }

    TreeNode buildTree(Queue<String> queue) {
        String value = queue.poll();

        if (value.equals("N")) return null;

        TreeNode root = new TreeNode(
            Integer.parseInt(value)
        );

        root.left = buildTree(queue);
        root.right = buildTree(queue);

        return root;
    }
}

```

**Complexity:**

- Serialize: O(n)
- Deserialize: O(n)
- Space: O(n)

## **3. Optimal — Preorder + Index Pointer**

**Idea:** Preorder traversal के साथ `StringBuilder` use करेंगे। Deserialize में Queue की जगह index pointer से values पढ़ेंगे।

Recommended Approach

```java

public class Codec {

    int index;

    // Serialize: Tree to String
    public String serialize(TreeNode root) {
        StringBuilder sb = new StringBuilder();

        preorder(root, sb);

        return sb.toString();
    }

    void preorder(TreeNode root, StringBuilder sb) {
        if (root == null) {
            sb.append("N,");
            return;
        }

        sb.append(root.val).append(",");

        preorder(root.left, sb);
        preorder(root.right, sb);
    }

    // Deserialize: String to Tree
    public TreeNode deserialize(String data) {
        String[] values = data.split(",");

        index = 0;

        return buildTree(values);
    }

    TreeNode buildTree(String[] values) {
        String value = values[index++];

        if (value.equals("N")) return null;

        TreeNode root = new TreeNode(
            Integer.parseInt(value)
        );

        root.left = buildTree(values);
        root.right = buildTree(values);

        return root;
    }
}

```

**Complexity:**

- Serialize: O(n)
- Deserialize: O(n)
- Space: O(n) — String/array storage और recursion stack।

## **Dry Run**

```plaintext
Tree:

       1
      / \
     2   3
        / \
       4   5

Preorder:
1, 2, N, N, 3, 4, N, N, 5, N, N
```

Deserialize में:

| Value | Operation                |
| ----- | ------------------------ |
| 1     | Root                     |
| 2     | Root का Left             |
| N     | 2 का Left = null         |
| N     | 2 का Right = null        |
| 3     | Root का Right            |
| 4     | 3 का Left                |
| N, N  | 4 के दोनों children null |
| 5     | 3 का Right               |
| N, N  | 5 के दोनों children null |

Original Tree वापस मिल जाएगा।

## **Complexity Comparison**

| Approach         | Serialize | Deserialize | Space |
| ---------------- | --------- | ----------- | ----- |
| BFS + Queue      | O(n)      | O(n)        | O(n)  |
| Preorder + Queue | O(n)      | O(n)        | O(n)  |
| Preorder + Index | O(n)      | O(n)        | O(n)  |

**Important:** तीनों approaches की asymptotic time complexity समान है। तीसरे approach में Queue की जरूरत नहीं होती, इसलिए implementation सरल और efficient है; इसे O(n) से बेहतर space complexity नहीं कह सकते।

**Interview में सबसे पहले Preorder + Index Pointer वाला approach लिखना सीखो।**
