# 岸 道大 | Michihiro Kishi

大阪大学大学院 基礎工学研究科で触覚を研究しています。UnityとC#を使い、手でつかむ、空中に字を書くといった動作をゲームの操作に取り入れています。

[制作物と研究のポートフォリオ（PDF）](https://github.com/michi3153/michi3153/blob/main/Michihiro_Kishi_Portfolio.pdf) ・ [Burger Grab Rush! 動画](https://www.youtube.com/watch?v=gNRoj5X1xLU) ・ [Unityの実装を見る](https://github.com/michi3153/Burger-Grab-Rush-_Scripts/tree/main/Scripts)

## Burger Grab Rush! ｜ Unity・C#・Leap Motion

素手で食材をつかみ、制限時間内に注文どおりのハンバーガーを作るゲームです。企画から実装まで個人で担当し、ゲーム制作コンペ「WelcomeRace」で最優秀賞を受賞しました。

手際よく注文をさばくことに集中できるよう、食材を運ぶところは手の動きに任せ、最後の位置合わせを自動化しました。

- [食材を離した位置と把持状態から整列を制御する](https://github.com/michi3153/Burger-Grab-Rush-_Scripts/blob/main/Scripts/BurgerSnapZoneCustom.cs)
- [積み重なった順に食材を読み取り、注文と照合する](https://github.com/michi3153/Burger-Grab-Rush-_Scripts/blob/main/Scripts/BurgerJudgeSystem.cs)

## 漢字るリズム ｜ Unity・C#・Joy-Con

[漢字るリズムの紹介動画](https://youtu.be/jGATUQH2Vmg)

音楽に合わせて空中に漢字を書き、筆順を覚えるゲームです。3人で2か月かけて制作し、チームのリーダーとして企画・進行管理・漢字監修・仕様調整・UI実装を担当しました。次の一画を薄い輪郭で示し、今の一画を書きながら次の動きに備えられるようにしました。画面と判定の改善例はPDFの5〜7ページに掲載しています。

## 研究 ｜ 仮想物体の操作と触覚提示

- **つかみやすさの評価**　ゲームの展示で、初めて遊ぶ人が食材をつかめないことがありました。それをきっかけに、PC画面とVRヘッドセットで仮想物体をつかんで運ぶ成功率と所要時間を比較しました。電気学会関西支部 若手研究発表会奨励賞を受賞しました。
- **重さの感じ方を変えるデバイス**　指の腹で直接物に触れられるよう、爪に振動子を取り付けました。KiCadで制御基板を設計し、手首に装着できる大きさまで小型化しました。ハプティクス研究委員会研究発表賞を受賞し、AsiaHaptics 2026でデモ発表しました。

## その他の開発

[動画の自動字幕生成・背景に合わせた文字色の選択](https://github.com/michi3153/hackason_Kanazawa_mywork) ｜ Python・Flask・Whisper・OpenCV
