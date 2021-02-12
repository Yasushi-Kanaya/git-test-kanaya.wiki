Welcome to the git-test-kanaya wiki!

```
@startuml

activate develop

activate topicXXX
develop -> topicXXX : 開発1
activate topicYYY
develop -> topicYYY : 開発2

activate 開発環境
topicXXX -> develop : 開発1 マージ
deactivate topicXXX
develop -> 開発環境 : デプロイ（任意）

topicYYY -> develop : 開発2 マージ
deactivate topicYYY
develop -> 開発環境 : デプロイ（任意）
deactivate 開発環境

activate staging
develop -> staging : 検証へマージ(Rebase)

activate 検証環境
staging -> 検証環境 : デプロイ（任意）
検証環境 -> 検証環境 : QAテスト
deactivate 検証環境

activate main
staging -> main : マージPR作成
main -> main : PRマージ
deactivate staging
deactivate main

activate 本番環境
main -> 本番環境 : リリース(YYYYMMDD)
deactivate 本番環境

@enduml
```