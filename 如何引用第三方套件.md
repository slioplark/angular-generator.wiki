## 安裝套件
```
npm install highlight.js --save
```

## 引用套件相關 css 與 js
在 `angular.json` 依據 node_modules 目錄下的路徑寫入設定檔。
```json
"styles": [
  "./node_modules/highlight.js/styles/vs2015.css"
],
"scripts": [
  "./node_modules/highlight.js/lib/highlight.js"
]
```

## 安裝模組定義檔
進入 [TypeSearch](https://microsoft.github.io/TypeSearch/)，輸入 highlight.js 關鍵字，尋找下載定義檔的方法
```
npm install --save @types/highlight.js
```

## 設定模組定義檔
設定完成後，Typescript 會自己去指定的目錄裡尋找模組定義檔
#### tsconfig.json
```json
{
  "compilerOptions": {
    "typeRoots": [
      "node_modules/@types"
    ]
  }
}

```

若設定檔中有 types 屬性，則 Typescript 只會載入有列在裡面的模組定義檔。
#### tsconfig.app.json
```json
{
  "compilerOptions": {
    "types": [
      "highlight.js"
    ]
  }
}
```

## 載入套件模組
```typescript
// 載入 highlight，並以 hljg 作為別名
import * as hljs from 'highlight.js';

// 使用 hljs 的方法，對參數值進行 highlight
ngOnInit() {
  hljs.highlightBlock('<h1>highlight</h1>');
}
```