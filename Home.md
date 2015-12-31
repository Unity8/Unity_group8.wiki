# **Unity_group8**
## Julius-Client-for-Unityについて
### ホームページ
- [作者ホームページ](http://rift-world.tumblr.com/post/84010435851/unity%E5%88%9D%E5%BF%83%E8%80%85%E3%81%8Cjulius%E3%81%A7%E9%9F%B3%E5%A3%B0%E8%AA%8D%E8%AD%98%E3%81%97%E3%81%A6%E3%81%BF%E3%81%9F-ver14)
- [github](https://github.com/SavantCat/Julius-Client-for-Unity)

### インストール＆使用方法
- 1. [ダウンロード](https://www.dropbox.com/s/akqozkkjjmcg4nu/Julius-Client-for-Unity.unitypackage)
- 2. ダウンロードした「Julius-Client-for-Unity」を実行
- 3. 文字化け対策として, 
シーンのAssets\julius\scene\julius
→左上ビューのHierarchyのJulius_clientというGameObjectを選択
→右ビューのInspectorのJulius_Client(Script)にCommandという項目を変更
-C command.jconf -C am-gmm.jconf -input mic -48 -module -charconv **sjis** sjis
-C command.jconf -C am-gmm.jconf -input mic -48 -module -charconv **utf-8** sjis
- 4. Assert→Julius→Core→model→lang_m→command.htkdicに辞書が存在
- [参考](http://detail.chiebukuro.yahoo.co.jp/qa/question_detail/q11146358121)
- [参考](http://www.slideshare.net/hamayanhamayan/unity-54349052)