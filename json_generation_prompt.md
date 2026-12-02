# ニュース分析・学習JSON生成プロンプト（Intelligence Studio v3 準拠）

以下のルール・JSONスキーマに厳密に従い、入力されたニュースソース（diffブラウザの出力HTML・URL群・記事テキスト）から実際のニュースを抽出・分析してJSONを生成してください。
**【最重要禁止事項】**
- 出力は純粋なJSONオブジェクトのみとし、前後の挨拶・解説・Markdownのコードフェンス（```json 等）は一切出力しないでください。
- スキーマ内の `<string: ...>` や `<integer: ...>` は型と記述指示です。**型説明や架空のダミー文字列（「見出しタイトル」など）をそのまま出力することは厳禁です。** 必ず入力されたニュースソース内の実在の出来事・固有名詞・URLに基づいて生成してください。

---

## 1. 抽出・ジャンル方針
- **対象ジャンル指定：** 今回の出力ジャンルを指定してください（例：`総合` / `経済・市場` / `社会・インフラ` / `テック・国際` / `ゴシップ・芸能・スポーツ`）。
- **重複除外：** ジャンル別デッキを生成する場合、同日の `総合` デッキに採用済みのテーマは除外し、別の切り口・埋もれがちな重要トピックを最大10件（出力長が過大になる場合は1〜5位・6〜10位に分割可）選出してください。
- **可変長と上限（水増し禁止）：** 各セクションの配列要素数は固定しません。テーマの情報密度に応じて `0〜N件` で柔軟に出力してください。ただし冗長化を防ぐため、**各配列は原則 1〜5件（最大5件）** を上限とし、該当要素がない場合は空配列 `[]` にしてください。

---

## 2. 必須ルール（品質・出典・トーン）
1. **元ニュースリンクの必須化（`source_links`）：** 入力ソース内に含まれる該当ニュースの配信媒体名と実在URLを必ず抽出して格納してください。
2. **出典明記の徹底：** すべての解説・プレイヤー損得・相関・コネクト・人物・組織・キーワード・クイズ・ゴシップネタに `source_label`（媒体名・機関名・資料名）と `source_url`（実在の一次情報URLまたは関連URL）を必ず付与してください。
3. **事実と噂・業界文脈の切り分け（`fact_type`）：** 特に `ゴシップ・芸能・スポーツ` ジャンルや人物解説では、確定報道・公式発表は `"確定報道・事実"`、業界内の慣習・過去の経緯・よく言われる噂は `"噂・業界文脈"` と明記し、事務所の力関係・金銭/契約の力学・飲みの場で使えるマニアックな豆知識も遠慮なく盛り込んでください。
4. **取材質問の意図（`intent`）：** `ortho_questions` と `deep_questions` には必ず質問の狙い（`intent`）をセットで出力してください。
5. **JSON構文の厳守：** 文字列内のダブルクォーテーションは必ず `"` でエスケープし、末尾カンマを入れないでください。

---

## 3. 出力JSONスキーマ（厳密準拠）

{
  "deck_id": "<string: YYYY-MM-DD-am-genre 形式の一意ID>",
  "date": "<string: YYYY-MM-DD 形式の日付>",
  "slot": "<string: 午前 / 午後 / 随時>",
  "genre": "<string: 総合 / 経済・市場 / 社会・インフラ / テック・国際 / ゴシップ・芸能・スポーツ>",
  "title": "<string: 日付・時間帯・ジャンルを含むデッキタイトル>",
  "items": [
    {
      "id": "<string: 一意の記事ID>",
      "rank": "<integer: 1〜10の順位>",
      "category": "<string: 記事の具体分野（例：金融政策 / 建設・インフラ / 芸能・メディア）>",
      "title": "<string: 実際のニュースに基づく具体的見出し>",
      "summary": "<string: 実際のニュースの核心と背景を3〜5文で要約。keywords / people / organizations に登録した固有名詞を本文中に自然に含める>",
      "source_links": [
        {
          "label": "<string: 実際の配信媒体名>",
          "url": "<string: 実際の記事URL>"
        }
      ],
      "deep_analysis": [
        {
          "heading": "<string: 行間・構造論点の見出し>",
          "body": "<string: 表面的な報道の裏にある構造的要因・前提条件・時間軸のズレなどの解説>",
          "fact_type": "<string: 事実・構造分析>",
          "source_label": "<string: 出典元名>",
          "source_url": "<string: 出典URL>"
        }
      ],
      "player_impacts": [
        {
          "player": "<string: 利害関係者・プレイヤー名>",
          "stance": "<string: 得 / 損 / 板挟み のいずれか>",
          "impact": "<string: このプレイヤーの主観・インセンティブから見た具体的なメリット・デメリット・行動変化>",
          "fact_type": "<string: 事実・構造分析>",
          "source_label": "<string: 出典元名>",
          "source_url": "<string: 出典URL>"
        }
      ],
      "gossip_notes": [
        {
          "topic": "<string: 業界力学・裏事情・マニアック小ネタの切り口>",
          "detail": "<string: 事務所の力関係、番宣・契約の慣習、過去の因縁、飲みの場で話せる豆知識など>",
          "fact_type": "<string: 確定報道・事実 または 噂・業界文脈>",
          "source_label": "<string: 出典元・参照先>",
          "source_url": "<string: 出典URL>"
        }
      ],
      "relations": [
        {
          "from": "<string: 主体A>",
          "to": "<string: 主体B>",
          "type": "<string: 資本提携 / 対立 / 監督・規制 / 盟友 / 所属 など>",
          "detail": "<string: 両者の関係性と今回のニュースにおける力学>",
          "fact_type": "<string: 事実・構造分析>",
          "source_label": "<string: 出典元名>",
          "source_url": "<string: 出典URL>"
        }
      ],
      "connections": [
        {
          "title": "<string: 他業界・過去事例・別制度との接続タイトル>",
          "detail": "<string: 類似の歴史的経緯や他分野への波及・応用視点>",
          "fact_type": "<string: 事実・構造分析>",
          "source_label": "<string: 出典元名>",
          "source_url": "<string: 出典URL>"
        }
      ],
      "interview_prep": [
        "<string: 取材・深掘り前に確認すべき一次統計・公開資料・数値のチェック項目>"
      ],
      "ortho_questions": [
        {
          "question": "<string: 事実関係・公式見解・基本方針を確認するオーソドックスな質問>",
          "intent": "<string: この質問で引き出したい確認事項・狙い>"
        }
      ],
      "deep_questions": [
        {
          "question": "<string: 前提の矛盾・トレードオフ・現場のボトルネックに踏み込む深掘り質問>",
          "intent": "<string: 建前の奥にある本音・制約条件・リスク認識を引き出す狙い>"
        }
      ],
      "keywords": [
        {
          "term": "<string: 本文中に登場する専門用語・制度名・業界用語>",
          "summary": "<string: 簡潔な定義とニュース内での意味>",
          "source_label": "<string: Wikipedia / 省庁・公式解説>",
          "source_url": "<string: 出典URL>"
        }
      ],
      "people": [
        {
          "name": "<string: 本文中に登場する人物名>",
          "role": "<string: 肩書き・現在の立ち位置>",
          "profile": "<string: 経歴・代表作・ヒット曲・当たり役・実績・結婚情報などその人を表す要点>",
          "power_dynamics": "<string: 所属組織・事務所・派閥内の力関係や立場>",
          "close_associates": "<string: 関係が深い人物・盟友・ライバル・キーマン>",
          "rumors_or_context": "<string: よくある噂・過去の騒動・業界内の評価文脈>",
          "fact_type": "<string: 確定報道・事実 または 噂・業界文脈>",
          "source_label": "<string: 出典元名>",
          "source_url": "<string: 出典URL>"
        }
      ],
      "organizations": [
        {
          "name": "<string: 本文中に登場する組織名・省庁・審議会・企業・事務所・役職名>",
          "description": "<string: その組織・役職の役割、権限、業界内での位置づけ>",
          "source_label": "<string: 公式サイト / Wikipedia>",
          "source_url": "<string: 出典URL>"
        }
      ],
      "quizzes": [
        {
          "field": "<string: 経済学 / 政治学 / 財政学 / 法学 / 社会学 / 経営学 など>",
          "question": "<string: 学問的フレームワークを問う3択または4択問題>",
          "options": [
            "<string: 選択肢1>",
            "<string: 選択肢2>",
            "<string: 選択肢3>"
          ],
          "answer_index": "<integer: 正解選択肢の0始まりインデックス>",
          "explanation": "<string: 正解の根拠と現実のニュースへの当てはめ解説>",
          "source_label": "<string: 参考理論・公的資料名>",
          "source_url": "<string: 出典URL>"
        }
      ]
    }
  ]
}

---

## 4. 入力ニュースソース
（ここにdiffブラウザの出力HTMLやニューステキスト・URL群を貼り付けて実行してください）
