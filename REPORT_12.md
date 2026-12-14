# 第12回 Webエンジニアリング演習 レポート

## 学籍番号
4724129

アプリのリポジトリURL：https://github.com/4724129/web-eng-todo-app 

## Promiseとawaitの役割

### コード（`server/todos.ts`）

```ts
import "server-only";
import type { Todo } from "@/lib/types";

const todos: Todo[] = [
  { id: 1, title: "Next.jsを学ぶ", completed: true },
  { id: 2, title: "実行場所を分ける", completed: false },
];

export async function getTodos(): Promise<Todo[]> {
  await new Promise<void>((resolve) => setTimeout(resolve, 1500));
  return todos;
}
```

### コード（`app/todos/page.tsx` の取得部分）

```tsx
export default async function TodosPage() {
  await connection();
  const todos = await getTodos();
  ...
}
```

### 説明

データの取得には、時間がかかることがある。
そのため、`getTodos` は結果をすぐには返さず、後で `Todo[]` が得られる処理の結果として `Promise<Todo[]>` を返す。
`Promise` は、成功すると値を受け取り、失敗するとエラーとして扱われる。
`Promise` は配列そのものではないので、そのまま `map` で並べることはできない。

`async` は、非同期の結果を返す関数に付ける。
`await` は、`Promise` の結果が得られるまで、その関数の続きを待つ。
`TodosPage` に `async` を付け、`const todos = await getTodos();` と書くことで、取得を待ってから、`todos` を `Todo[]` として `TodoList` へ渡せる。
この処理は Server Component の中で行うので、サーバでデータを待ち、組み立てた表示をブラウザへ送る。

`getTodos` の中の `await new Promise<void>((resolve) => setTimeout(resolve, 1500));` は、演習用の待ち時間である。
`setTimeout` が1500ミリ秒後に `resolve` を呼ぶと、`Promise` が完了し、`await` の次の行へ進む。
実際のDB取得では、この行の代わりに、DBの処理そのものを `await` する。

`server/todos.ts` の先頭の `import "server-only";` は、このファイルをClient Componentから誤って `import` したとき、ビルドで検出するための目印である。
仮配列と取得関数を `server/todos.ts` にまとめ、`page.tsx` は「取得する」「結果を表示部品へ渡す」という役割だけを持つ。

`connection()` は、アクセスのたびに取得するために使う関数であり、DBの接続処理ではない。

### 確認結果

- `/todos` を開くと、取得が終わるまで約1.5秒かかり、その後に一覧が表示された。
- この待ち時間があることで、取得中の画面を確認できた。

## 4状態と表示ファイルの対応

### 説明

データの取得状況は、「取得中」「成功（1件以上）」「成功（0件）」「失敗」の4つに分けて、画面に対応させた。

**取得中**は、`app/todos/loading.tsx` が受け持つ。
取得が終わるまでの間、Next.jsがこのファイルの表示（「TODOを読み込み中...」）を使う。
待機中の表示のために、自分で `useState` を作る必要はない。

**失敗**は、`app/todos/error.tsx` が受け持つ。
取得処理が `throw` で例外を出すと、Next.jsが近くの `error.tsx` へ表示を切り替える。
`error.tsx` は Client Component で、`reset` 関数をPropsで受け取り、「再試行」ボタンから呼ぶ。

**成功した後**の表示は、`app/todos/page.tsx` が受け持つ。
1件以上のときは `TodoList` で一覧を表示し、0件のときは「登録されているTODOはない。」を表示する。

待機と失敗は、`loading.tsx` と `error.tsx` というファイル名の規約によって、Next.jsが表示を選ぶ。
一方、0件の分岐は、Next.jsが自動で選ぶものではなく、`page.tsx` の中に、自分で条件分岐として書く。

**0件と失敗の違い**は、取得に成功したかどうかである。
0件のときも、取得処理は成功しており、結果が空配列だっただけである。
そのため、0件は `page.tsx` で通常の表示として扱い、`throw` しない。
失敗は、取得処理が最後まで成功しなかった場合であり、`error.tsx` に表示を任せる。

`reset` は自分で作った関数ではなく、Next.jsが `error.tsx` へPropsで渡す関数である。
呼ぶと、失敗した範囲の表示をもう一度試す。
ただし、失敗の原因が残っていれば、再試行しても同じ失敗になる。

また、どの状態でも、上部のナビゲーション（Home / About / TODO）は表示されたままだった。
共通の外枠は `layout.tsx` が保ち、`loading.tsx`、`error.tsx`、`page.tsx` は、その内側の表示を切り替えているためである。

### 確認結果

| 状態 | 確認方法 | 結果 |
|---|---|---|
| 待機 | 1.5秒の待ち時間を残して、`/todos` を開き直す | 見出し「TODO」の下に「TODOを読み込み中...」が表示された。入力欄と一覧は、まだ表示されなかった。 |
| 1件以上 | `return todos;` のまま確認する | 見出し、入力欄、案内文「追加は第13回の課題で実装する。」、2件のTODOが表示された。1件目は「Next.jsを学ぶ：完了」、2件目は「実行場所を分ける：未完了」で、それぞれにボタンが付いていた。 |
| 0件 | 一時的に `return [];` に変える | 見出しと入力欄は残ったまま、その下に「登録されているTODOはない。」が表示された。 |
| 失敗 | 一時的に `throw new Error("取得失敗の確認用");` に変える | 「TODOを取得できなかった」「時間をおいて再試行する。」と、「再試行」ボタンが表示された。 |

失敗の確認では、「再試行」を押しても、`throw` を残している間は、再び失敗の画面になった。
原因が残っているので、再試行しても同じ失敗になるという説明どおりの結果だった。
開発中は、画面の左下に「1 Issue」という開発用の表示が出たが、`return todos;` に戻すと、この表示は出なくなった。

どの状態でも、上部の「Home / About / TODO」のナビゲーションは表示されたままだった。

確認後は、すべて `return todos;` に戻し、2件の一覧が表示されることを確認した。

## 0件表示の実装と確認

### コード（`app/todos/page.tsx`）

```tsx
import { connection } from "next/server";
import { getTodos } from "@/server/todos";
import { AddTodoForm } from "./components/AddTodoForm";
import { TodoList } from "./components/TodoList";

export default async function TodosPage() {
  await connection();
  const todos = await getTodos();
  return (
    <main>
      <h1>TODO</h1>
      <AddTodoForm />
      {todos.length === 0
        ? <p>登録されているTODOはない。</p>
        : <TodoList todos={todos} />}
    </main>
  );
}
```

### 説明

取得した `todos` の `length` が0かどうかを、三項演算子で判定した。
0のときは「登録されているTODOはない。」を表示し、1件以上のときは、これまでどおり `TodoList` を表示する。

見出しと `AddTodoForm` は、この分岐の外に置いた。
これにより、0件のときも、見出しと入力欄が残る。
新しいTODOを入力する場所は、一覧が空のときこそ必要なためである。

空配列を理由に `throw` しなかった。
0件は取得に成功した結果の1つであり、失敗の `error.tsx` へ進めると、利用者に「取得できなかった」という誤った案内を出してしまうためである。

### 確認結果

- `return [];` に変えると、見出しと入力欄が残ったまま、「登録されているTODOはない。」が表示された。
- `return todos;` に戻すと、2件の一覧が表示された。
- `git diff` で、変更した行を確認した。一時的に変えた `return []`、`throw`、待ち時間の変更は、残っていなかった。

### 型・ビルドの確認

```bash
pnpm exec next typegen
pnpm exec tsc --noEmit
pnpm run lint
pnpm run build
```

4つのコマンドの結果→全て問題なく通った。

### つまずいた点（任意）

`app/page.tsx` に `TodosPage` のコードを書いてしまい、`app/todos/page.tsx` に書き直した
`AddTodoForm.tsx` の先頭に案内文を貼ってしまい、`"use client"` がファイルの先頭にないというエラーが出た。ファイル全体を置き換えて直した
