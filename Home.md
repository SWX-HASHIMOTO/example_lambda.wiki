``` mermaid
sequenceDiagram

actor USER as 架電者
participant BC as Bell cloud
actor OP as オペレーター<br>（ベルシステム？） 
participant ZD as Zendesk
actor TP as TOPPAN<br>ご担当者様
actor FT as fine today<br>ご担当者様

USER ->> BC: 電話を架電
BC ->> BC: 適切なオペレータを検索
BC ->> OP: 適切なオペレータに接続
OP -->> BC: 切断
BC -->> USER: 切断
rect rgba(63, 167, 97, 0.3)
    Note over OP, ZD: 業務後作業？
    OP ->> ZD: コール内容を手動登録<br>※入力内容はオペレータによりまちまち 
end
ZD ->> TP: コール内容取得
TP ->> TP: レポート作成
TP ->> FT: レポート提出
```