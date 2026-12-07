# 第11回 Webエンジニアリング演習 レポート

アプリのリポジトリURL：[https://github.com/4724129/web-eng-todo-app]


## 学籍番号
4724129


### 説明

今回のTODO画面は、一覧を表示する部分をサーバで実行する Server Component に、入力やクリックを扱う部分をブラウザで動く Client Component に分けた。

サーバで実行する部品は、`TodosPage`、`TodoList`、`TodoItem` の3つ。
`TodosPage`（`app/todos/page.tsx`）は、型付きの仮データ `todos` を用意し、画面全体の部品を組み合わせる。
`TodosPage` は `TodoList` へ `todos: Todo[]` をPropsで渡す。
`TodoList` は受け取った配列を `map` で並べ、`TodoItem` へ `todo: Todo` を1件ずつ渡す。
`TodoItem` は、渡された1件分のタイトルと完了状態を表示する。
この3つは、表示を組み立てるだけで、StateやイベントはPropsだけで足りるため、`"use client"` を付けなかった。

ブラウザで動く部品は、`AddTodoForm` と `ToggleButton` の2つである。
`AddTodoForm` は、入力中の `title` をStateで保持し、入力欄と「入力中」の表示に反映する。
`ToggleButton` は、`TodoItem` から `id` と `completed` をPropsで受け取り、`completed` に応じてボタンの文言を決め、クリックされると `id` をConsoleへ出す。
どちらも、Stateやクリックの処理はブラウザでしか行えないため、ファイルの先頭に `"use client"` を書いた。

なお、Client Componentも初回表示ではサーバでHTMLが作られる。
その後、Hydrationによって、表示済みのHTMLにクリックや入力の処理が結び付く。
そのため、表示が見える段階と、操作できる段階は異なる。

### コード（`app/todos/page.tsx`）

```tsx
import { todos } from "@/lib/todos-data";
import { AddTodoForm } from "./components/AddTodoForm";
import { TodoList } from "./components/TodoList";

export default function TodosPage() {
  return (
    <main>
      <h1>TODO</h1>
      <AddTodoForm />
      <TodoList todos={todos} />
    </main>
  );
}
```

### 確認結果

`TodosPage` の `return` の直前に `console.log("サーバで一覧を組み立てる");` を一時的に加えた。
結果は、ターミナルに、
サーバで一覧を組み立てる
 GET /todos 200 in 46ms (next.js: 13ms, application-code: 33ms)
 という表記が出た。

確認後、このログは削除した。


### Propsの型

```tsx
"use client";

type ToggleButtonProps = {
  id: number;
  completed: boolean;
};

export function ToggleButton({ id, completed }: ToggleButtonProps) {
  return (
    <button onClick={() => console.log(id)}>
      {completed ? "未完了に戻す" : "完了にする"}
    </button>
  );
}
```

### 説明

**型の意味**

- `id: number` は、「どのTODOを操作したか」を表す数値である。
- `completed: boolean` は、「現在完了しているか」を表す真偽値である。
- Propsは親から子への入力なので、子は受け取った値を書き換えずに表示や処理へ使う。

**境界を `ToggleButton` に置いた理由**

- `onClick` でクリックを受け取る処理は、ブラウザでしか行えない。そのため、この部品には `"use client"` が必要である。
- `TodoList` や `TodoItem` は、配列から表示を作るだけで、StateやイベントはPropsだけで足りる。そのため、サーバで実行できる。
- `TodoList` 全体を Client Component にすると、`import` されている `TodoItem` も含めて、一覧全体の処理がブラウザ側へ送られる。
  必要なのはクリックを受ける部分だけなので、境界は最小の `ToggleButton` に置いた。
- `TodoItem` には `"use client"` を付けず、子の `ToggleButton.tsx` を境界にした。

### 確認結果

一時的に `TodoItem.tsx` の `id={todo.id}` を `id="1"` に書き換えた。
結果は
・ToggleButton の id に赤い波線が表示された。
・マウスを乗せると、string型の値はnumber型に割り当てられない、という内容のエラーが表示された。
確認後、`id={todo.id}` に戻した。

### 確認した内容と結果

| 確認 | 期待する結果 | 実際の結果 |
|---|---|---|
| `/todos` を開く | 2件のTODOが見える | [書く] |
| 入力欄に文字を打つ | 「入力中：」の表示も変わる | [書く] |
| ページを再読み込みする | 入力Stateが初期値（空）へ戻る | [書く] |
| 1件目のボタンを押す | Consoleに `1` が出る | [書く] |
| 2件目のボタンを押す | Consoleに `2` が出る | [書く] |
| ボタンの文言を見る | `completed` に応じて変わる | [書く。例：1件目は「未完了に戻す」、2件目は「完了にする」] |

### 説明

- 入力欄の値は `AddTodoForm` のStateで持つ。そのため、入力すると「入力中」の表示も変わる。
  ただし、サーバ側のTODO配列は変わらない。再読み込みで入力が空に戻ったのは、Stateがブラウザ上で保持されているだけで、保存されていないためである。
- ボタンの `console.log(id)` はブラウザで実行されるため、出力はブラウザのConsoleに出る。
  一方、`TodosPage` に加えた `console.log` は、サーバで実行されるため、サーバのターミナルに出る。
  この違いから、サーバとブラウザで実行場所が分かれていることを確かめられた。

### 型・ビルドの確認

```bash
pnpm exec next typegen
pnpm exec tsc --noEmit
pnpm run lint
pnpm run build
```
4つのコマンドは、いずれもエラーなく完了した。
