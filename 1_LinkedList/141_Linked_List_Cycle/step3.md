## 復讐

- Floyd's Cycle Detectionを使った解法

```TypeScript
/**

 * Definition for singly-linked list.
 * class ListNode {
 *     val: number
 *     next: ListNode | null
 *     constructor(val?: number, next?: ListNode | null) {
 *         this.val = (val===undefined ? 0 : val)
 *         this.next = (next===undefined ? null : next)
 *     }
 * }
 */

function hasCycle(head: ListNode | null): boolean {
    if (head === null) return false

    let current_first = head
    let current_slow = head

    while (current_first !== null && current_first.next !== null) {
        current_first = current_first.next.next
        current_slow = current_slow.next
        if (current_first === current_slow) return true
    }
    return false
};
```

- Setを使ったインスタンス比較の解法

```TypeScript
/**

 * Definition for singly-linked list.
 * class ListNode {
 *     val: number
 *     next: ListNode | null
 *     constructor(val?: number, next?: ListNode | null) {
 *         this.val = (val===undefined ? 0 : val)
 *         this.next = (next===undefined ? null : next)
 *     }
 * }
 */

function hasCycle(head: ListNode | null): boolean {
    if (head === null) return false

    let current_head = head
    const list_node_set = new Set()
    list_node_set.add(head)

    while (current_head !== null) {
        if (list_node_set.has(current_head.next)) return true
        current_head = current_head.next
        list_node_set.add(current_head)
    }
    return false
};
```
