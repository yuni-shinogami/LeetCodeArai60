## 考えたこと

- LeetCode初めて触る
- AtCoderと違って、標準入力・標準出力をする必要はなく、表示されているfunctionに実装を書けば良いらしい
- とりあえず以下のように実装をした。ただ、これでは、同じ数値のノードを持つテストケースに対応できない
- 再帰関数の書き方を勘違いして、しばらく `return hasCycle(head.next)`と書くべき場所を、`hasCycle(head.next)` と書いてドツボにハマっていた。再帰関数ちゃんと理解していなかった
- 最近、AIにコード書かせてばかりだったので、コード書く力が落ちていることを実感

```Typescript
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

const checked_value_list = []

function hasCycle(head: ListNode | null): boolean {
    if (head === null || head.next === null) {
        return false
    }
    checked_value_list.push(head.val)
    if (checked_value_list.includes(head.next.val)) {
        return true
    }
    return hasCycle(head.next)
};
```

- 近くに競技プログラミングが得意な友達がいたので聞いてみたら、「ずるい解き方だけどね」と前置きをされた上でこんな回答を持ってきた
- -10^5 <= Node.val <= 10^5という条件なので、O(1)になるよって聞いた
- 問題文の制約を考えるとそうだけど、確かにずるいので、他の人の実装を見て別の解き方を探してみる

```Typescript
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

const checked_value_list = []

function hasCycle(head: ListNode | null): boolean {
    if (head === null) return false
    let i = 0
    let current_head = head
    while (i < 10**5) {
        if (current_head.next === null) return false
        i++
        current_head = current_head.next
    }
    return true
};
```
