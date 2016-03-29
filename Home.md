### 【命名規則】
**クラス：パスカル<br>
メソッド：パスカル<br>
ファイル名：パスカル<br>
変数：キャメル<br>
プロパティ：キャメル<br>
定数：大文字スネーク(SerializeFieldで値を変更しない場合も適用される)<br>**

---

### 【宣言の仕方】
**≪SerializeField≫<br>
≪定数≫<br>
≪publicなプロパティ、メソッド≫<br>
プロパティ->メソッド<br>
≪-------------------------------------------------------------------------------------------------≫<br>
≪変数≫<br>
配列->string->構造体->クラス(GameObject->Component)->double,float,int->char<br>
≪privateなプロパティ、メソッド≫<br>
プロパティ->メソッド<br>**
~~~
メソッドの宣言
Update()
{
     Move();
     Rotate();
}
Move()
{
}
Rotate
{
}
~~~

---
### 【フォルダの構成】
**Resources：Prefabや素材を入れる<br>**
**Scripts：スクリプトを入れる<br>**
**Plugins：dllを入れる<br>**
**Editor：UnityEditorを拡張するスクリプト、dllを入れる<br>**
**Scenes：シーンを入れる<br>**
**<br>**
**Resources<br>**
 **-Bird(シーンの名前でなく、オブジェクト名でフォルダを作成する)<br>**
  　**-Prefabs：プレハブを入れる<br>**
  　**-Model：fbxを入れる<br>**
  　**-Animations：アニメーションを入れる<br>**
  　**-Materials：マテリアルを入れる<br>**