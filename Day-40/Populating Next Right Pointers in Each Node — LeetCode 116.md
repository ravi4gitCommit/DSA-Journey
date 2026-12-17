# **15. Populating Next Right Pointers in Each Node — LeetCode 116**

**Question:** Perfect Binary Tree दिया गया है। हर node के `next` pointer को उसी level के अगले right node से connect करना है। अगर right में कोई node नहीं है, तो `next = null` रहेगा।

**Perfect Binary Tree:** हर parent के exactly 2 children होते हैं और सभी leaf nodes एक ही level पर होते हैं।

**Example:**

Before:

```
        1
       / \
      2   3
     / \ / \
    4  5 6  7
```

After:

```
        1 --------> null
       / \
      2 -> 3 ------> null
     / \  / \
    4->5->6->7 ----> null
```

## **1. Brute Force — BFS + Queue**

**Idea:**

1. Level Order Traversal करो।
2. हर level के nodes को Queue से निकालो।
3. Current node का `next` अगले node से connect करो।
4. हर level के last node का `next = null` रखो।

**Java Code:**

```
import java.util.*;

class Solution {
    public Node connect(Node root) {
        if (root == null) return null;

        Queue<Node> queue = new LinkedList<>();
        queue.offer(root);

        while (!queue.isEmpty()) {
            int size = queue.size();

            Node prev = null;

            for (int i = 0; i < size; i++) {
                Node node = queue.poll();

                if (prev != null) {
                    prev.next = node;
                }

                prev = node;

                if (node.left != null) {
                    queue.offer(node.left);
                }

                if (node.right != null) {
                    queue.offer(node.right);
                }
            }

            // Last node का next null
            prev.next = null;
        }

        return root;
    }
}
```

**Complexity:**

- Time: O(n)
- Space: O(n) worst case (Queue)।

## **2. Better — Level Traversal Using Next Pointers**

**Idea:**

1. Current level के nodes पहले से connected हैं।
2. `next` pointer की मदद से current level traverse करो।
3. हर parent के left child को right child से connect करो।
4. Parent के right child को अगले parent के left child से connect करो।
5. अगले level पर चले जाओ।

**Java Code:**

```
class Solution {
    public Node connect(Node root) {
        if (root == null) return null;

        Node level = root;

        while (level.left != null) {
            Node current = level;

            while (current != null) {

                // Left child को Right child से connect करो
                current.left.next = current.right;

                // Current parent के Right child को
                // अगले parent के Left child से connect करो
                if (current.next != null) {
                    current.right.next = current.next.left;
                }

                current = current.next;
            }

            // अगले level पर जाओ
            level = level.left;
        }

        return root;
    }
}
```

**Complexity:**

- Time: O(n)
- Space: O(1)

## **3. Optimal — Constant Space Connection**

Most Recommended

**Idea:**

यह Better approach जैसा ही है, लेकिन current level के `next` pointers से अगला level connect करते हैं।

- `left.next = right`
- `right.next = next.left`
- हर level के leftmost node से अगला level शुरू करो।
- किसी Queue या extra data structure की जरूरत नहीं।

**Java Code:**

```
class Solution {
    public Node connect(Node root) {
        if (root == null) return null;

        Node leftmost = root;

        while (leftmost.left != null) {
            Node current = leftmost;

            while (current != null) {

                current.left.next = current.right;

                if (current.next != null) {
                    current.right.next = current.next.left;
                }

                current = current.next;
            }

            leftmost = leftmost.left;
        }

        return root;
    }
}
```

**Complexity:**

- Time: O(n)
- Space: O(1) auxiliary space।

## **Dry Run**

```
        1
       / \
      2   3
     / \ / \
    4  5 6  7
```

| Step    | Connection      |
| ------- | --------------- |
| Level 1 | `1.next = null` |
| Level 2 | `2.next = 3`    |
| Level 3 | `4.next = 5`    |
| Level 3 | `5.next = 6`    |
| Level 3 | `6.next = 7`    |
| Level 3 | `7.next = null` |

## **याद रखने वाली बात**

| Approach | Technique                 | Time | Auxiliary Space |
| -------- | ------------------------- | ---- | --------------- |
| Brute    | BFS + Queue               | O(n) | O(n)            |
| Better   | Next Pointer Traversal    | O(n) | O(1)            |
| Optimal  | Constant Space Connection | O(n) | O(1)            |

**सबसे जरूरी logic:**

```
current.left.next = current.right;

if (current.next != null) {
    current.right.next = current.next.left;
}
```

**याद रखो:** Perfect Binary Tree होने के कारण हर parent के दो children मौजूद हैं। इसी property से बिना Queue के सभी nodes connect कर सकते हैं।

**Important:** Better और Optimal दोनों का algorithm और complexity समान है। ये अलग-अलग नाम वाले approaches नहीं, बल्कि एक ही standard O(1) space solution के दो equivalent implementations हैं।
