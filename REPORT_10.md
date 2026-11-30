# 第10回 Webエンジニアリング演習 レポート

## 学籍番号
4724129

## URLとファイルの対応
Next.jsのApp Routerでは、`app` 内のフォルダ名がURLのパスになり、そのフォルダの `page.tsx` がページの入口になる。

| URLのパス | 表示されるファイル |
|---|---|
| `/` | `app/page.tsx` |
| `/about` | `app/about/page.tsx` |
| `/todos` | `app/todos/page.tsx` |

課題で追加した `app/todos/page.tsx` は次のとおりである。

```tsx
export default function TodosPage() {
  return (
    <main>
      <h1>TODO</h1>
      <p>ここに今後、TODOの一覧を作る。</p>
    </main>
  );
}
```

**確認結果：**
- `/todos` を開くと、見出し「TODO」が表示された。



## layoutとchildrenの役割
`app/layout.tsx` は全ページに共通する外枠で、ナビゲーションを持つ。`children` は内側に入れる表示を受け取るPropsで、`{children}` を書いた位置に、URLに応じて選ばれた `page.tsx` の表示が入る。

```tsx
import type { ReactNode } from "react";
import Link from "next/link";
import "./globals.css";

type LayoutProps = { children: ReactNode };

export default function RootLayout({ children }: LayoutProps) {
  return (
    <html lang="ja">
      <body>
        <header>
          <nav>
            <Link href="/">Home</Link>
            <Link href="/about">About</Link>
            <Link href="/todos">TODO</Link>
          </nav>
        </header>
        {children}
      </body>
    </html>
  );
}
```

**確認結果：**
- トップと `/todos` で、上部のナビ（Home・About・TODO）は同じ表示のまま、見出しと本文だけが切り替わった。
- `/about` を開くと、見出し「このアプリについて」が表示された。

## 3ページの動作確認
- `/` を開くと、見出し「Web Engineering TODO」とTODOページへのLinkが表示された。
- トップの「TODOページへ」をクリックすると、`/todos` に移動した。
- Home・About・TODOのナビでの往復：- Home・About・TODOのナビで往復し、3ページとも表示が切り替わった。上部のナビは共通のままで、中身だけが変わった。
## アプリのリポジトリ
https://github.com/4724129/web-eng-todo-app
