# 金寶貝健康整合平台

## 1. UML 類別圖（Class Diagram）

本作業延續作業三的健康問卷模組（M04），以問卷派發、動態填答、自動計分、結果查詢與回覆追蹤為設計範圍。以下為分析設計模型，並非實際程式碼或資料庫結構的逆向工程結果。

```mermaid
classDiagram
    class User {
        <<abstract>>
        +int userId
        +string name
    }
    class Parent {
        +viewPendingQuestionnaires()
        +fillQuestionnaire()
        +submitQuestionnaire()
    }
    class CaseManager {
        +dispatchQuestionnaire()
        +viewResults()
        +trackStatus()
    }
    class CareRecipient {
        +int recipientId
        +string name
    }
    class Questionnaire {
        +int questionnaireId
        +string title
        +getApplicableQuestions()
    }
    class Question {
        +int questionId
        +string content
        +bool required
        +string skipRule
    }
    class Dispatch {
        +int dispatchId
        +datetime dispatchedAt
        +string status
        +markResponded()
    }
    class Response {
        +int responseId
        +datetime submittedAt
        +float score
    }
    class Answer {
        +int answerId
        +string value
    }
    class ScoringEngine {
        +validateAnswers()
        +calculateScore()
    }
    User <|-- Parent
    User <|-- CaseManager
    Parent "0..*" -- "0..*" CareRecipient : authorized
    CaseManager "0..*" -- "0..*" CareRecipient : assigned
    CaseManager "1" -- "0..*" Dispatch : creates
    Parent "1" -- "0..*" Dispatch : receives
    CareRecipient "1" -- "0..*" Dispatch : concerns
    Questionnaire "1" -- "0..*" Dispatch : assigned
    Questionnaire "1" *-- "1..*" Question : contains
    Dispatch "1" -- "0..1" Response : receives
    Response "1" *-- "0..*" Answer : contains
    Question "1" -- "0..*" Answer : answered by
    ScoringEngine ..> Questionnaire : uses rules
    ScoringEngine ..> Answer : validates
    ScoringEngine ..> Response : computes score
```

| 類別 | 主要職責 |
| :--- | :--- |
| User、Parent、CaseManager | 共用使用者資料，區分家長與個案管理師的操作。 |
| CareRecipient | 保存個案基本識別資料，建立管理及家長授權關聯。 |
| Questionnaire、Question | 定義問卷、題目、必填條件與跳題規則。 |
| Dispatch | 記錄個案、派發者、接收家長、問卷與回覆狀態。 |
| Response、Answer | 保存正式提交的回覆、分數及各題答案。 |
| ScoringEngine | 驗證適用題目答案並依問卷規則計分。 |

- 空心三角箭頭代表繼承，實心菱形代表組合，虛線箭頭代表依賴。
- 每筆派發紀錄最多對應一筆正式回覆，以避免重複提交；同一份問卷可以多次派發。
- 家長及個案管理師的個案關聯均須經授權檢查。

---

## 2. UC-01 派發健康問卷

主要參與者：個案管理師。對應需求：FR-01、FR-05。

### 2.1 循序圖（Sequence Diagram）

```mermaid
sequenceDiagram
    actor C as 個案管理師
    participant UI as 問卷派發介面
    participant API as 問卷服務
    participant DB as 資料庫
    C->>UI: 開啟派發頁面
    UI->>API: 查詢授權個案與適用問卷
    API->>DB: 讀取授權範圍及問卷
    DB-->>API: 回傳清單
    API-->>UI: 顯示可選項目
    C->>UI: 選擇個案與問卷
    C->>UI: 確認派發
    UI->>API: 送出派發請求
    API->>DB: 檢查管理權限、家長授權及問卷適用性
    DB-->>API: 回傳檢查結果
    alt 檢查通過
        API->>DB: 建立待回覆派發紀錄
        DB-->>API: 儲存成功
        API-->>UI: 派發成功
        UI-->>C: 顯示成功訊息
    else 檢查失敗
        API-->>UI: 拒絕派發並回傳原因
        UI-->>C: 顯示錯誤訊息
    end
```

### 2.2 活動圖（Activity Diagram）

```mermaid
graph TD
    A((開始)) --> B[開啟問卷派發頁面]
    B --> C[選擇授權個案及適用問卷]
    C --> D[確認派發]
    D --> E{權限與問卷適用性檢查通過?}
    E -->|否| F[顯示拒絕原因]
    E -->|是| G[建立派發紀錄]
    G --> H[設定狀態為待回覆]
    H --> I[顯示派發成功]
    F --> Z((結束))
    I --> Z
```

---

## 3. UC-02 填寫健康問卷

主要參與者：家長。對應需求：FR-02。

### 3.1 循序圖（Sequence Diagram）

```mermaid
sequenceDiagram
    actor P as 家長
    participant UI as 問卷填答介面
    participant API as 問卷服務
    participant DB as 資料庫
    P->>UI: 開啟待填問卷清單
    UI->>API: 查詢待回覆問卷
    API->>DB: 查詢授權派發紀錄
    DB-->>API: 回傳待回覆清單
    API-->>UI: 顯示清單
    P->>UI: 選擇問卷
    UI->>API: 請求問卷內容
    API->>DB: 檢查填答權限及回覆狀態
    DB-->>API: 回傳檢查結果
    alt 可以填答
        API->>DB: 取得題目及跳題規則
        DB-->>API: 回傳問卷內容
        API-->>UI: 顯示適用題目
        loop 尚有適用題目待填
            P->>UI: 填寫答案
            UI->>UI: 依答案及跳題規則調整題目
            UI-->>P: 顯示後續適用題目
        end
        UI-->>P: 顯示可提交的填答內容
    else 無權限或已回覆
        API-->>UI: 拒絕填答
        UI-->>P: 顯示原因
    end
```

### 3.2 活動圖（Activity Diagram）

```mermaid
graph TD
    A((開始)) --> B[開啟待填問卷清單]
    B --> C[選擇健康問卷]
    C --> D{有填答權限且尚未回覆?}
    D -->|否| E[顯示拒絕原因]
    D -->|是| F[顯示適用題目]
    F --> G[家長填寫答案]
    G --> H{觸發跳題條件?}
    H -->|是| I[略過不適用題目]
    H -->|否| J{尚有適用題目待填?}
    I --> J
    J -->|是| F
    J -->|否| K[完成填答並準備提交]
    E --> Z((結束))
    K --> Z
```

---

## 4. UC-03 提交健康問卷

主要參與者：家長。對應需求：FR-03、FR-05。

### 4.1 循序圖（Sequence Diagram）

```mermaid
sequenceDiagram
    actor P as 家長
    participant UI as 問卷填答介面
    participant API as 問卷服務
    participant SE as 計分引擎
    participant DB as 資料庫
    P->>UI: 按下提交
    UI->>API: 傳送問卷答案
    API->>DB: 再次檢查授權及回覆狀態
    DB-->>API: 回傳檢查結果
    alt 無權限或已回覆
        API-->>UI: 拒絕提交或提示已回覆
        UI-->>P: 顯示原因
    else 可提交
        API->>SE: 驗證適用必填答案及格式
        SE-->>API: 回傳驗證結果
        alt 驗證失敗
            API-->>UI: 回傳缺漏或格式錯誤
            UI-->>P: 提示補填
        else 驗證通過
            API->>SE: 依規則計算分數
            SE-->>API: 回傳計分結果
            alt 計分成功
                API->>DB: 以交易一致儲存答案及分數並更新狀態
                Note over API,DB: 交易內再次確認待回覆狀態並防止重複紀錄
                alt 儲存成功
                    DB-->>API: 交易提交成功
                    API-->>UI: 提交成功
                    UI-->>P: 顯示完成訊息
                else 儲存失敗或重複提交
                    DB-->>API: 取消交易並回傳原因
                    API-->>UI: 回傳失敗或已回覆提示
                    UI-->>P: 顯示提示
                end
            else 計分失敗
                API-->>UI: 提交失敗且不更新狀態
                UI-->>P: 提示重新操作
            end
        end
    end
```

### 4.2 活動圖（Activity Diagram）

```mermaid
graph TD
    A((開始)) --> B[家長按下提交]
    B --> C{有權限且尚未回覆?}
    C -->|否| D[拒絕提交或提示已回覆]
    C -->|是| E[檢查適用必填答案及格式]
    E --> F{驗證通過?}
    F -->|否| G[提示家長補填]
    G --> H[家長修正答案]
    H --> B
    F -->|是| I[依規則自動計分]
    I --> J{計分成功?}
    J -->|否| K[提示失敗且不更新狀態]
    J -->|是| L[交易內確認狀態並儲存答案和分數]
    L --> M[同一交易更新狀態為已回覆]
    M --> N{交易提交成功?}
    N -->|否| O[回滾交易並提示失敗或已回覆]
    N -->|是| Q[顯示提交成功]
    D --> Z((結束))
    K --> Z
    O --> Z
    Q --> Z
```

---

## 5. 使用案例與圖表對應

| 使用案例 | 功能性需求 | 循序圖 | 活動圖 |
| :--- | :--- | :---: | :---: |
| UC-01 派發健康問卷 | FR-01、FR-05 | 2.1 | 2.2 |
| UC-02 填寫健康問卷 | FR-02 | 3.1 | 3.2 |
| UC-03 提交健康問卷 | FR-03、FR-05 | 4.1 | 4.2 |
