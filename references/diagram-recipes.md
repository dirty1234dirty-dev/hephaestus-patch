# 圖表配方

## 什麼時候讀

要畫架構圖、流程圖、時序圖、ER 圖、狀態圖，或要決定用 Mermaid、SVG 還是 draw.io 時讀。若只是要一張裝飾性插圖，不需要圖表語法與驗證流程。

## 讀完能產出什麼

- 選對格式的圖，必要時同一內容有兩種格式。
- 一張只講一件事、能對上程式碼的圖。
- 可渲染、可解析或可開啟的檔案與驗證紀錄。

## 1. 先選格式

| 格式 | 適合 | 不適合 | 驗證方式 |
|---|---|---|---|
| Mermaid | 版本控制、README、快速迭代、流程與時序 | 高度客製排版、複雜品牌視覺 | 實際渲染，檢查節點與箭頭 |
| SVG | 精確版面、可縮放、需嵌入文件 | 頻繁改結構、多人手改 | XML 解析、viewBox、文字可讀 |
| draw.io XML | 人工編排、跨團隊審閱、需要拖曳調整 | 純文字 diff、自動生成大量節點 | 用 draw.io 開啟，或解析 XML |

決策順序：

1. 圖要進 repo、常改 → Mermaid。
2. 圖要印刷、精準對位、嵌入 PDF → SVG。
3. 圖要給非工程角色拖曳編輯 → draw.io。
4. 兩者都要 → 先寫 Mermaid 當真相來源，再輸出 draw.io 給審閱。

不要同時維護三份手改版本；指定一份為準，其餘標明「由來源轉出」。

## 2. 一張圖只講一件事

- 流程圖講「控制流怎麼走」。
- 時序圖講「誰在什麼時候呼叫誰」。
- ER 圖講「資料實體與關聯」。
- 狀態圖講「一個物件有哪些狀態與轉移」。
- 架構圖講「系統邊界、元件與依賴方向」。

把部署、資料模型、使用者流程塞進同一張圖，讀者會找不到重點。需要多件事就拆多張，並用一致的命名。

## 3. 流程圖

```mermaid
flowchart LR
  A[收到請求] --> B{欄位完整?}
  B -- 否 --> C[回傳 422]
  B -- 是 --> D[寫入資料庫]
  D --> E{寫入成功?}
  E -- 否 --> F[重試一次]
  F --> G[記錄失敗事件]
  E -- 是 --> H[回傳 201]
```

要點：

- 決策節點用 `{}`，分支標籤寫條件，不寫「是／否」以外的模糊詞。
- 失敗路徑要畫出來；只畫 happy path 的流程圖會誤導實作。
- 節點動詞開頭，名詞放物件，例如「驗證 token」而不是「token 驗證階段」。
- 超過 12 個節點就分層或拆圖。

## 4. 時序圖

```mermaid
sequenceDiagram
  participant U as 使用者
  participant W as Web
  participant A as API
  participant Q as 佇列
  U->>W: 送出表單
  W->>A: POST /orders
  A->>A: 驗證與計價
  A->>Q: 發布 order.created
  A-->>W: 202 Accepted
  W-->>U: 顯示處理中
```

要點：

- 參與者用實際系統名，不用「系統一」。
- 非同步用訊息箭頭與佇列呈現，不要畫成同步等待。
- 標出失敗與重試：`alt`／`else` 或獨立圖。
- 不要把所有內部函式都畫成參與者；只留跨邊界呼叫。

## 5. ER 圖

```mermaid
erDiagram
  USER ||--o{ ORDER : places
  ORDER ||--|{ ORDER_ITEM : contains
  PRODUCT ||--o{ ORDER_ITEM : referenced_by
  USER {
    string id PK
    string email
  }
  ORDER {
    string id PK
    string user_id FK
    string status
  }
```

要點：

- 基數寫對：`||` 一、`o{` 零或多、`|{` 一或多。
- 只畫本次討論需要的欄位；完整 schema 交給 migration 或文件。
- 關聯動詞用主動語態，例如 `places`、`contains`。
- 軟刪除、多租戶、審計欄位若影響設計，要在圖旁註明。

## 6. 狀態圖

```mermaid
stateDiagram-v2
  [*] --> Draft
  Draft --> Review: 提交
  Review --> Published: 核准
  Review --> Draft: 退回
  Published --> Archived: 下架
  Archived --> [*]
```

要點：

- 每個狀態是名詞，轉移是動作。
- 畫出退回、取消、逾時等反向路徑。
- 狀態與資料庫欄位值要能對應；若不能，圖只是概念圖，要標明。
- 不確定是否存在的中間狀態，標為待確認，不要自行發明。

## 7. 架構圖

```mermaid
flowchart TB
  subgraph Client[客戶端]
    Web[Web App]
    Mobile[行動版]
  end
  subgraph Edge[邊界層]
    GW[API Gateway]
  end
  subgraph Core[核心服務]
    Orders[訂單服務]
    Billing[計費服務]
  end
  DB[(PostgreSQL)]
  Queue[[訊息佇列]]
  Web --> GW
  Mobile --> GW
  GW --> Orders
  Orders --> Billing
  Orders --> DB
  Orders --> Queue
  Billing --> DB
```

要點：

- 依賴箭頭指向被依賴者，不畫雙向箭頭假裝同步。
- 外部系統用不同形狀或 `classDef` 標記。
- 每個元件旁可加一句責任，但不要寫成段落。
- 圖上的元件要能對到 repo 的目錄、服務名或部署單元。

## 8. draw.io XML 最小結構

draw.io 檔案是 XML；未壓縮的 `<mxfile>` 可直接 diff，也方便程式生成。

```xml
<mxfile host="app.diagrams.net" modified="2026-01-01T00:00:00.000Z" agent="hephaestus-patch" version="24.0.0" type="device">
  <diagram name="order-flow" id="order-flow">
    <mxGraphModel dx="800" dy="400" grid="0" page="1" pageScale="1" pageWidth="800" pageHeight="400">
      <root>
        <mxCell id="0" />
        <mxCell id="1" parent="0" visible="1" />
        <mxCell id="client" value="Client" vertex="1" parent="1">
          <mxGeometry x="40" y="40" width="120" height="60" as="geometry" />
        </mxCell>
        <mxCell id="api" value="API" vertex="1" parent="1">
          <mxGeometry x="240" y="40" width="120" height="60" as="geometry" />
        </mxCell>
        <mxCell id="edge1" edge="1" parent="1" source="client" target="api">
          <mxGeometry relative="1" as="geometry" x="0" y="0" />
        </mxCell>
      </root>
    </mxGraphModel>
  </diagram>
</mxfile>
```

要點：

- 每個 `mxCell` 的 `id` 唯一；`parent="1"` 是預設圖層。
- 邊用 `source`／`target` 指向節點 id，不要用座標硬拉。
- 不要手改壓縮後的 base64 內容；改來源或改用未壓縮格式。
- 大圖用 `mxCell` 的 `style` 控制樣式，但避免每個節點各自一套顏色。

## 9. 版面與標籤

- 方向：流程與資料流用 LR；階層與依賴用 TB。
- 對齊：同層節點同高、同寬；箭頭盡量正交。
- 標籤：動詞＋受詞，長度控制在一行；需要解釋就放圖說，不塞進節點。
- 色彩：只為分類上色，不為裝飾上色；灰階先確認可讀。
- 圖說：放在圖下方，寫這張圖的結論，不重複節點名稱。

## 10. 邊界情況

畫圖時主動問：

- 失敗與重試會走哪條路？
- 逾時、取消、重複送出怎麼處理？
- 權限不足時停在哪一層？
- 快取命中與未命中是否不同？
- 資源被刪除後，關聯怎麼顯示？
- 非同步事件遺失時，補償路徑是什麼？

沒有答案的項目在圖上用虛線或註記標「待確認」，不要讓讀者以為已設計完成。

## 11. 驗證

- **Mermaid**：實際渲染成 SVG 或預覽，檢查節點數量、箭頭方向、標籤是否被截斷。環境有 mermaid-cli 時可用 `mmdc -i flow.mmd -o flow.svg`；沒有就貼到支援 Mermaid 的預覽，並保留原始碼。
- **SVG**：用 XML 解析器開啟，例如 `python -c "import xml.etree.ElementTree as ET; ET.parse('arch.svg')"`；確認 `viewBox`、文字沒有變成亂碼、外部圖片沒有失效。
- **draw.io**：用 draw.io 實際開啟，確認沒有破損頁面與遺失連線；或在 CI 解析 XML 根節點與 diagram 數量。
- 三種格式都應避免絕對本機路徑與外部圖片連結，否則換機器就壞。

## 12. 完成檢查

- [ ] 圖的訊息一句話說得完。
- [ ] 節點與箭頭能對到程式碼、文件或部署單元。
- [ ] 失敗、重試、權限起碼各有一條路徑被考慮。
- [ ] 沒有雙向箭頭掩蓋非同步。
- [ ] 標籤沒有被截斷，色彩不依賴紅綠對比。
- [ ] 已實際渲染、解析或開啟，並留下驗證結果。
