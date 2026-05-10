## 考えたこと

- うさぎとかめのアルゴリズムというものがあることを知った
  - 連結リストのサイクル検出といえば、とのこと
  - https://github.com/enari-k/LeetCode/pull/65
- 初めて聞いたアルゴリズムなので、ちょっと調べてこの記事を読んだ
  - この記事でも、連結リストのサイクル検出には、Floyd's Cycle Detection（ウサギとカメのアルゴリズム）があるという風に書いてあった
  - https://zenn.dev/enumura/articles/f69ed5ec07922c
- コメント集も見たら書いてあった
  - 自力で見つけたら、チューリング賞を撮ったFloyd並に賢い・・・。Step1で1時間ぐらい格闘していたので、諦めて早めに他の人の実装読んだほうが時間無駄にならなかったな。次は、5分考えて分からなかったら答えを見る
  - https://docs.google.com/document/d/11HV35ADPo9QxJOpJQ24FcZvtvioli770WWdZZDaLOfg/edit?tab=t.0#heading=h.2k4z0wt6ytf9
- 概念を理解したので、そのアルゴリズムを実装してみる
  - Firstを2個ずつ、Slowを一個ずつ進める
  - ループしているなら、SlowはどこかのタイミングでFirstと追いつき、値が一緒になる
  - ループしていないなら、値は一緒にならない
  - 上だと思ったら違いそう。valueではなく、headそのものを比較すると上手く行った
- 解き方が分かると、すんなりクリアできて拍子抜けした。解き方を知っているかどうか？の問題なのかな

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

- 他にも解き方はないか？とGeminiに聞いたら、ハッシュを使うやり方を教えてもらった
- このPRの解法でも、HashSetによる解法を最初はしていたって書いてある
  - https://github.com/enari-k/LeetCode/pull/65
- TypeScriptでハッシュって扱ったことないけど、なんだ
- MDNしらべたら、Setについて出てきた
  - https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Global_Objects/Set
- MDN読んだら使い方だいたいわかったので、実装してみる。書いてみたら一発で通る実装ができた。拍子抜け。
- ListNodeインスタンスの重複を確認する実装になっていると理解したけど、なんかまだ良く分かっていないことがありそう
- [1, 1, 1]を渡しても、それぞれインスタンスが違う、同じ値でも、インスタンス単位では別物ってことらしい
  - オブジェクトで比較をすると、インスタンスで比較することになるっぽい

  ```JavaScript
    const node1 = { val: 1 };
    const node2 = { val: 1 };
    console.log(node1 === node2);  // 値は同じだけどfalseになった
  ```

  - さっきの上の解法で、headそのものを比較すると上手く行ったのは、値の比較じゃなくて、インスタンスの比較をしていたらか上手く行ったのか、とここで理解

- じゃあ、1 === 1がtrueになるのはなぜ？
  - Geminiに解説させたら、「プリミティブ型（基本型）」と「オブジェクト型（参照型）」とのこと
  - プリミティブ、オブジェクト、ワードとしては聞いてたけど、この挙動についてはちゃんと理解していなかったな
  - プリミティブ型の場合は、値の一致を見る。オブジェクト型の場合は、インスタンスの一致を見るという仕組み
  - ただ、`new Number(1)`みたいなことをすると、オブジェクト型としてプリミティブな値を扱えるらしい。面白い。
  - プリミティブ型はメソッドを持たないのに、"foo".includes("f")と書けるようにするために、オブジェクト変換とprototypeがあるのか。prototypeちょっと分かったかも
  - JavaScriptキモいな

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
    const list_node_set = new Set();
    list_node_set.add(head)

    while (current_head !== null) {
        if (list_node_set.has(current_head.next)) return true
        list_node_set.add(current_head.next)
        current_head = current_head.next
    }
    return false
};
```
