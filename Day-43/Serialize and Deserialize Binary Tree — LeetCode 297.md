# **Serialize and Deserialize Binary Tree — LeetCode 297**

**Problem:** Binary Tree को String में convert करना (**Serialize**) और उस String से वापस Binary Tree बनाना (**Deserialize**) है।

**दो मुख्य Operations:**

1. **Serialize:** Tree → String
2. **Deserialize:** String → Tree

Example:

```plaintext
Input Tree:

       1
      / \
     2   3
        / \
       4   5

Serialized String:
"1,2,N,N,3,4,N,N,5,N,N"

Deserialize करने पर वही Original Tree मिलेगा।
```

## **1. Brute Force — Level Order + Queue**

**Idea:** BFS यानी Level Order Traversal से Tree को String में convert करेंगे। Missing children के लिए `N` store करेंगे। Deserialize करते समय Queue से nodes बनाकर उनके children attach करेंगे।

```java

public class Codec {

    // Serialize: Tree to String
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

    // Deserialize: String to Tree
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

- Serialize Time: O(n)
- Deserialize Time: O(n)
- Space: O(n)

## **2. Better — Preorder Traversal + String**

**Idea:** Preorder Traversal (`Root → Left → Right`) से String बनाएंगे। Null nodes के लिए `N` रखेंगे।

Deserialize करते समय उसी order में values पढ़कर recursively tree बनाएंगे।

```java

public class Codec {

    // Serialize
    public String serialize(TreeNode root) {

        StringBuilder sb = new StringBuilder();

        buildString(root, sb);

        return sb.toString();
    }

    void buildString(TreeNode root, StringBuilder sb) {

        if (root == null) {
            sb.append("N,");
            return;
        }

        sb.append(root.val).append(",");

        buildString(root.left, sb);
        buildString(root.right, sb);
    }

    // Deserialize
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

- Serialize Time: O(n)
- Deserialize Time: O(n)
- Space: O(n)

## **3. Optimal — Preorder + StringBuilder + Index Pointer**

**Idea:** Preorder Traversal ही use करेंगे, लेकिन Deserialize में Queue की जगह एक index pointer से String के elements पढ़ेंगे।

इससे Queue की अतिरिक्त memory बचती है।

Optimal Practical Approach

```java

public class Codec {

    int index;

    // Serialize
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

    // Deserialize
    public TreeNode deserialize(String data) {

        String[] values = data.split(",");

        index = 0;

        return buildTree(values);
    }

    TreeNode buildTree(String[] values) {

        if (values[index].equals("N")) {
            index++;
            return null;
        }

        TreeNode root = new TreeNode(
            Integer.parseInt(values[index++])
        );

        root.left = buildTree(values);
        root.right = buildTree(values);

        return root;
    }
}

```

**Complexity:**

- Serialize Time: O(n)
- Deserialize Time: O(n)
- Space: O(n) — String storage और recursion stack।

## **Dry Run**

Original Tree:

```plaintext
       1
      / \
     2   3
        / \
       4   5
```

**Step 1: Preorder Traversal**

```plaintext
1 → 2 → N → N → 3 → 4 → N → N → 5 → N → N
```

**Step 2: Serialized String**

```plaintext
"1,2,N,N,3,4,N,N,5,N,N"
```

**Step 3: Deserialize**

- `1` → Root
- `2` → Left child of 1
- `N` → 2 का Left null
- `N` → 2 का Right null
- `3` → Right child of 1
- `4` → Left child of 3
- `5` → Right child of 3

Original Tree वापस मिल गया।

## **Complexity Comparison**

| Approach                   | Serialize | Deserialize | Extra Space |
| -------------------------- | --------- | ----------- | ----------- |
| Brute — BFS + Queue        | O(n)      | O(n)        | O(n)        |
| Better — Preorder + Queue  | O(n)      | O(n)        | O(n)        |
| Optimal — Preorder + Index | O(n)      | O(n)        | O(n)        |

**Important:** Optimal approach में Queue हटती है, लेकिन String और recursion stack की memory फिर भी लगती है। इसलिए overall auxiliary space O(n) ही है।

## **Interview में याद रखने वाली बातें**

1. Serialize = Tree को String में convert करना।
2. Deserialize = String से Tree बनाना।
3. Null nodes को store करना जरूरी है, ताकि original structure वापस बनाया जा सके।
4. Preorder + Null Marker एक standard approach है।
5. Deserialize में index pointer से values sequentially पढ़ सकते हैं।

**Interview Recommendation:** Preorder + StringBuilder + Index Pointer वाला approach याद रखो। यह सरल, efficient और commonly accepted solution है।
