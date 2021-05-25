# mmd_tools

_このドキュメントは[[Documentation]]の日本語版です。Wikiから誰もが修正することが出来ます_

<!--
**MMD Tools** is a blender addon for importing and exporting model or motion data related to MikuMikuDance.  As it is under ongoing development as of writing (8 November 2016), it is recommended that you download the dev_branch of mmd_tools, available at https://github.com/powroupi/blender_mmd_tools/archive/dev_test.zip .
-->

**MMD Tools** はMikuMikuDance関連のモデルとモーションデータをインポート/エクスポートするためのBlenderアドオンです。このアドンは開発中であり、現在(2016/11/08)も開発は進んでいます。mmd_toolsの開発ブランチからのダウンロードを推奨します。
以下のURLから利用できます。
https://github.com/powroupi/blender_mmd_tools/archive/dev_test.zip 

# Installation / インストール

<!--
To install MMD Tools to Blender 2.78, copy the "mmd_tools" folder, contained inside the blender_mmd_tools folder, to **<Blender installation path>\2.78\scripts\addons**, then enable MMD Tools in Blender from the Add-ons tab of the User Preferences dialog. For other versions the version number directory will vary according to that version (E.g. in 2.73 the path will be **<Blender installation path>\2.73\scripts\addons**)

On installation, mmd\_tools and mmd\_utils tabs will become available from the Tool panel, MMD Display and MMD Shading subsections will appear on the Properties shelf, MMD Material and MMD Texture subsections will open for the Materials section of the Properties window, and a MMD Model Information subsection will open for the Object section of the Properties window.  When a joint or rigid body is selected, additional subsections will open in the Object tab of the Properties window.
-->

MMD ToolsをBlender 2.78にインストールするには、blender\_mmd\_toolsの下にある`mmd_tools`フォルダを **<Blender installation path>\2.78\scripts\addons**フォルダにコピーしてください。その後、Blenderのユーザー設定ダイアログにあるアドオンタブからMMD Toolsを有効にしてください。他のBlenderのバージョンでは、バージョン番号のディレクトリ名はそのバージョによって異なります。(例えば、2.73では **<Blender installation path>\2.73\scripts\addons**になるでしょう。

- インストールの注意事項
  - **複数の`mmd_tools`のバージョンをインストールしないで下さい**。それらは互いに競合します。
  - **`mmd_tools`フォルダの名前をリネームしないで下さい**。それ以外では動作しません。
  - ダウンロードしたzipファイルを直接インストールしないで下さい。展開して含まれている`mmd_tools`フォルダーをBlenderのアドオンパスコピーします。(参照: [3rd Party Add-ons](https://docs.blender.org/manual/en/latest/editors/preferences/addons.html#rd-party-add-ons) & [Add-on Directory](https://docs.blender.org/manual/en/latest/advanced/blender_directory_layout.html))

インストールに成功すると、ツールパネルにMMDタブが表示され、MMD DisplayとMMD Shardingサブセクションがプロパティシェルフ画面に表示され、MMD MaterialとMMD Textureサブセクションがプロパティウィンドウのマテリアルタブに表示されます。またMMD Model Informationサブセクションがプロパティウィンドウのオブジェクトタブに表示されます。ジョイントまたは剛体を選択したときには、追加のサブセクションがプロパティウィンドウのオブジェクトタブに表示されます。

# MMD Tab

## 操作
	
### Create Model / 新規モデルを作成

<!--
This creates the heirarchy structure necessary to the successful export of an MMD-style model, as well as the root bone MMD requires.  Along with *Import Model* (below), it is one of two ways to create a model understood by mmd_tools to be an MMD-style model.  It does not create any meshes.  To attach meshes to this structure, use *Attach Meshes to Model* (below).
-->

このボタンは、MMD形式のモデルを正常にエクスポートするのに必要な階層構造、MMDで必須となる全ての親ボーンを作成します。Import Model(下記)とともにこれはmmd\_toolsが認識できるMMD形式のモデルを作成する方法のひとつです。この機能ではメッシュは作成されません。この構造にメッシュを追加するには、Attach Meshes to Model(下記)を使用します。

### Convert Model / モデル変換

mmd_tools外で作られた既存のBlenderモデルをmmd_toolsで扱える形式に変換します。（実験的）

(アーマチュアｰ>Create MMD Model以外の方法で作ったモデルに使用します。
 モデルがこの方法で作られていない場合、エクスポートボタンが無効になっています。)

### Convert Materials for Cycles / Cycles用にマテリアルを変換

<!--
Cycles is an alternate renderer for Blender that handles materials differently than the default Blender Internal rendering engine.  *Convert Materials for Cycles* will convert the material settings of a selected MMD-style model to a format appropriate to Blender Cycles.
-->

Cyclesは、Blenderの内部レンダリングエンジンとは異なるマテリアルを扱える代替のレンダリングエンジンです。*Convert Materials for Cycles*ボタンは、選択中のMMD形式モデルの材質設定をCyclesで扱える形式に変換します。

訳注: 左下に表示されるオプションで`Convert to Principled BSDF`を選択するとUV,Texture,Principled BSDFのみの構成に変換されます（Blenderでレンダリングする場合や他の形式でエクスポートする場合などPMXにエクスポートする予定がない場合に使用します）。

### Separate By Materials / 材質で分割

<!--
Imported models are stored as a single object by default.  To rapidly separate each material in a model into a separate object, select the model, then *Separate By Materials*.  By default, shapekeys will be removed from any meshes no longer affected by those shapekeys in order to prevent some issues with Blender's corruption of vertex morph data.
-->

インポートされたモデルは、初期状態ではひとつのオブジェクトになっています。モデルの材質ごとにオブジェクトに分割するには、モデルを選択し*Separate By Materials*を実行します。
デフォルトでは、Blenderの頂点モーフデータが壊れる問題を防ぐために、シェイプキー（モーフ）は、シェイプキーの影響を受けなくなったメッシュからは削除されます。

### Join Meshes / メッシュを統合

<!--
*Join Meshes* is the reverse of *Separate By Materials*.  To rejoin all objects making up an imported model, select any object belonging to that model, then *Join Meshes*.  The model will recover all objects that have ever been a part of it and join them into a single object.
-->

*Join Meshes*は*Separate By Materials*と逆の操作です。インポートされたモデルを構成するすべてのオブジェクトを再統合するには、モデルに属するどれかのオブジェクトを選択し、*Join Meshes*を実行します。
モデルに存在していたすべてのオブジェクトをひとつのオブジェクトに統合します。

### Attach Meshes to Model / モデルにメッシュを取り付け

<!--
This will locate any meshes not part of an MMD-style model and attach them to the last material in the selected imported model.  To use this, select any part of any MMD-style model and *Attach Meshes to Model*.  There's no need to select any of the new meshes you wish to attach.  Meshes already part of an MMD-style model will not be affected (for instance, if you have imported two separate models into a single Blender scene.)

If you are attaching to an MMD-style model that contains meshes, you may instead select the mesh you wish to attach and the model to which you desire it attached, then join those objects (ctrl-J).
-->

この機能は、MMD形式モデルに属していないメッシュを選択中のインポートされたモデルに最後尾の材質として追加します。この機能を使うには、任意のMMD形式モデルの任意の部分を選択して、*Attach Meshes to Model*します。取り付けたいメッシュを選択する必要はありません。メッシュがすでにMMD形式モデルのどれかに属している場合は、なにもしません。(例えば、ひとつのシーンにふたつの異なるインポートされたモデルが存在する場合)

メッシュを含むMMD形式モデルに取り付けたい場合は、取り付けたいオブジェクトと対象モデルのオブジェクトを順に選択し、オブジェクトを統合(ctrl-J)することも出来ます。

### Apply and Clean Bone Constraints / ボーンコンストレイントの適用と解除

<!--
MMD and Blender handle bone appends in different ways.  To translate between these, use *Apply* to translate appends into a form usable by Blender or *Clean* to translate appends into a form usable by MMD.  Bones will be cleaned automatically upon export.
-->

MMDとBlenderは異なる方法でボーンによる動きを処理します。これらの相互変換を行うために、**Apply**でBlenderで扱えるようにボーンコンストレントを付加、または**Clean**でMMDで扱えるように付加されたボーンコンストレントを解除します。エクスポート時には、自動で解除されます。

### Build and Clean Rigid Body / 剛体の構築とクリーン

<!--
Just as with bones, physics are handled differently by MMD and Blender.  Use *Build* to translate physics information into a form usable by Blender and *Clean* to translate physics information into a form usable by MMD.  Built physics can reduce performance significantly.  It's recommended to only build rigids when necessary-- generally, immediately prior to rendering.
-->

ボーンと同様に、物理演算もMMDとBlenderで異なります。物理演算の情報をBlenderで扱える形式に変換するには**Build**を使用します。またMMDで扱える形式に変換するには**Clean**を使用します。剛体を構築して物理演算が行われるようになるとパフォーマンスはかなり低下します。このため、剛体は必要な場合だけ構築することを推奨します。一般的には、レンダリングの直前に行います。

### Import Model / モデルをインポート

<!--
Imports a model intended for use with MMD (.pmx or .pmd) into Blender.
-->

MMD用に作成されたモデル(.pmxまたは.pmd)をBlenderにインポートします。

#### Mesh/Armature/Physics/Display/Morphs / メッシュ/アーマチュア/物理演算/表示/モーフ

<!--
By disabling any of these buttons you can limit which elements of a model are imported into Blender.  By default, all elements are imported.
-->

これらのボタンを無効に設定することで、Blenderにインポートする要素を制限できます。デフォルトでは、全ての要素がインポートされます。

#### Scale / 拡大縮小

<!--
Applies a scale (centered on the origin) to all elements of the model.  Smaller numbers lead to smaller imported models.  Default value is 1.0.
-->

指定された拡大率をモデルの全ての要素に適用します(原点を中心)。小さな値を指定するとインポートされるモデルは小さくなります。デフォルト値は1.0です。

#### Clean Model / クリーンモデル

<!--
When checked, mmd_tools will attempt to repair invalid faces and vertices upon import.  It is nevertheless recommended that you validate and, if necessary, repair any model prior to importing into Blender.
-->

チェックすると、mmd\_toolsは、不正な面や頂点をインポート前に修復します。Blenderへのインポート前にモデルを検証し、必要に応じて修復することを推奨します。

#### Remove Doubles / 重複頂点の削除

<!--
When checked, vertices in the same location will be merged, duplicated faces will be removed.
-->

チェックすると、同じ位置にある頂点がマージされ、重複した面が削除されます。


_(訳注: モーフに使用されている頂点はモーフが壊れないように対象外になります)_

#### Fix IK Links / IKリンクを修正

<!--
When checked, the bone's tail of IK links will be corrected.
-->

チェックすると、IKリンクのボーンのテールが修正されます。

#### Rename Bones / ボーンをリネーム

<!--
This will rename bones that use the standard MMD right/left nomenclature into a system that Blender can recognize, permitting appropriate mirroring.  (The export script will automatically revert names from saved versions.)
-->

これはボーン名をMMD標準の右/左の命名規約からBlenderで認識可能な形式(.L/.R)にリネームします。適切なミラーリングが可能になります。(エクスポートスクリプトでは保存された名称に自動で戻します)

#### Use MIP maps for UV textures / UVテクスチャのミップマップを使う
			
<!--
When checked, mmd_tools will generate mip-maps for the model's main texture.  The method for generating mip-maps can lead to artifacts, and so you may wish to disable this.
-->

チェックすると、mmd\_toolsはモデルのメインテクスチャのミップマップを生成します。ミップマップを生成する方法では、アーティファクトが発生する可能性があるため、無効にしたい場合があるでしょう。

#### Influence of .sph and .spa textures / .sph,spaテクスチャの影響

<!--
These will reduce the influence of attached sphere textures, lightening multiplicative spheres and darkening additive spheres as the influence is reduced.  This is the same as reducing the diffuse color under the influence subsection of the specific texture in the Properties window.  This will not affect exports of the imported model.
-->

スフィアテクスチャの影響を減らします。影響を減らすと、除算スフィアを明るくし、加算スフィアを暗くします。これはプロパティウィンドウの指定テクスチャの影響サブセクションでディフューズ色を減らすのと同じです。インポートされたモデルのエクスポートには影響しません。


_(訳注: ここ動作確認できていません)_

#### Log level and create log file / ログレベルとログファイル作成

<!--			
Specifies the verbosity of feedback from importing.  If enabled, the log file will be written to the same directory as the model being imported, in the format *[model file name]*.mmd_tools.import.log .
-->

インポート時のフィードバックの詳細度を指定します。有効にすると、ログファイルがインポートされるモデルと同じディレクトリに *[model file name]*.mmd\_tools.import.log の形式で書き出されます。

### Export Model / モデルをエスクポート
		
#### Scale / 拡大縮小
			
<!--
Applies a scale (centered on the origin) to all elements of the model.  Smaller numbers lead to smaller exported models.  Default value is 1.0.
-->

指定された拡大率をモデルの全ての要素に適用します(原点を中心)。小さな値を指定するとエクスポートされるモデルは小さくなります。デフォルト値は1.0です。


訳注: インポート時に1より小さな値で取り込んだ場合は、元のサイズでエクスポートするには大きな値を指定する必要があります。0.2でインポートした場合、エクスポートでは1/0.2を指定します。

#### Copy Textures / テクスチャをコピー
			
<!--
If enabled, any texture images referenced by the model will be written to the appropriate directory, relative to the exported model.  Existing files will be overwritten.  Even if a *Base Texture Folder* has been specified (below), textures will never be written to that folder, but only to the appropriate directory for the model based on its export path.
-->

有効にすると、モデルから参照されるテクスチャ画像がエクスポートされたモデルに関連付けられて適切なディレクトリに書き込まれます。すでに存在するファイルは上書きされます。 *Base Texture Folder*が指定されていても(下記)、テクスチャはそのフォルダには書き込まれません。エクスポートパスに基づいてモデルの適切なディレクトリにのみ書き込まれます。

#### Sort Materials / 材質をソート
	
<!--
When *Sort Materials* is enabled, mmd_tools will attempt to re-order your materials in a way least likely to cause transparency problems.  It does not take vertex or material morphs into account, and is less reliable than specifying a particular order via the *Material Sorter* (below).
-->

*Sort Materials*が有効な場合、mmd\_toolsは透過の問題を起こしにくい方法でマテリアルの並べ替えを試みます。
これは、頂点モーフや材質モーフを考慮してないので、*Material Sorter*(下記)で順序を指定するよりも信頼性が低くなります。

#### Visible Meshes Only / 可視メッシュのみ

<!--
When checked, the hidden/invisible meshes will not be exported.
-->

チェックを付けると、非表示のメッシュはエクスポートされません。

#### Sort Vertices / 頂点をソート
			
<!--
By default, mmd_tools does not pay attention to vertex order, and may export vertices in any order that it deems fit.  This may affect some effects used via MME.  To write vertices in the original order from an imported file, enable *Custom*.  To write vertices in an order sorted by Blender, enable *Blender*.
-->

デフォルトでは、mmd\_toolsは、頂点の順序に注意を払わず、適当な順で頂点をエクスポートすることがあります。これは、MMEで使用される一部のエフェクトに影響することがあります。インポートしたファイルからの元の順序で頂点を書き出すには、*Custom*を有効にします。Blenerによってソートされた順で頂点を書き出すには*Blender*を有効にします。

#### Log Level / ログレベル
			
<!--
As with importing a model.  If enabled, a log file will be written to the destination directory.
-->

モデルをインポートする場合と同様です。有効にするとログファイルが出力ディレクトリに書き出されます。

#### IKのエクスポート

IKはMMDのIKの仕様上、チェーンの先(子)ボーンが必要なようです。エクスポートできなかった場合、ログファイルかコンソールにメッセージが出ています。

## Import Motion / モーションをインポート
	
<!--
Allows you to load a **.vmd** file as a set of animation keyframes into Blender.  To load an animation, begin by selecting a valid MMD model, such as one that has been imported, by selecting the base parent object from the Outliner (see below).  Then *Import Motion*.

Motions can also be imported onto Camera objects.  This will convert them to MMD Camera objects.  Select a Camera object (the main parent), then *Import Motion*, selecting an appropriate **.vmd**.  Import options are the same as when importing an animation onto a model.
-->

**.vmd**ファイルを一連のアニメーションキーフレームとしてBlenderに読み込むことが出来ます。 
アニメーションを読み込むには、まずにインポートされたモデルなど有効なMMDモデルをアウトライナーからベース親オブジェクトを選択する(下記)などで選択します。次に*Import Motion*をクリックし、適切な **.vmd**を選択します。


_(訳注: ボーンアニメーションはアーマチュアを選択してインポート、モーフはメッシュを選択してインポートできます。表情がボーンモーフで作られている場合は、Morph Tool→▼→Bindでドライバを作ってから、.placeholderを選択してインポートできます）_

#### Scale / 拡大縮小

<!--			
*Scale* will be applied to any bone movement.  Smaller numbers create smaller movements.  It's recommended to use the same scale with which a model has been imported.
-->

*Scale*はポーンの移動量に適用されます。小さな値を指定すると動きが小さくなります。モデルをインポートしたときのScaleと同じ値を使用することを推奨します。

#### Margin / マージン
	
<!--
If a *Margin* is specified, a number of empty frames (equal to the *Margin*) will be inserted at the beginning of the animation, before the initial, imported keyframe.
-->

*Margin*を指定した場合、(*Margin*と同じ数の)空フレームがインポートしたキーフレームの前に追加されます。

#### Bone Map / ボーンマップ
	
<!--
*Bone Map* determines how bones specified in a **.vmd** will be mapped onto an armature.  With *Renamed Bones*, the motions bone identifiers will be renamed on import in the same manner as for models imported with *Rename Bones* (above), then applied based on the model's bone names in Blender.  With *PMX*, the motion's bone names will be checked against the model's stored bone names, rather than Blender's displayed bone names.  With *Blender*, the motion's bone names will be checked against the actual names of bones used in Blender.
-->

*Bone Map*は、**.vmd**のボーンをどのようにアーマチュアにマッピングするかを決定します。
*Renamed Bones* では、モーションのボーン名は*Rename Bones*を指定してモデルをインポートしたとき(上記)と同じ方法でリネームされ、Blender上でのボーン名に基づいて適用されます。
*PMX*では、モーションのボーン名は、Blender上のボーン名ではなく、モデルに保存されているボーン名と照合されます_(訳注: モデルに保存されているボーン名 = MMD Bone Tools / Name)_。
*Blender*では、モーションのボーン名は、Blender上でのボーンの実際の名称と照合されます。

#### Treat Current Pose as Rest Pose / 現在のポーズをレストポーズとして扱う

<!--
If enabled, current model pose will be treated as its rest pose. Useful for importing T-pose based motion to A-pose based model, etc.
-->

有効にした場合、現在のポーズがレストポーズとして扱われます。TスタンスのモーションをAスタンスのモデルにインポートするのに便利です。

#### Mirror Motion / モーションの左右反転

<!--
If enabled, the motion will be imported by using X-Axis mirror.
-->
有効にすると、モーションはX軸で反転されます。

#### Update Scene Settings / シーン設定を更新
	
<!--
If enabled, this will tell Blender to use 30 frames per second.  The frame range will also be expanded as necessary to include the complete imported motion.
-->

有効にした場合、Blenderに30FPSを使うように指示します。フレーム範囲もインポートするすべてのモーションを含むのに必要なだけ拡張されます。

### Export Motion / モーションをエクスポート

<!--
Basic support for exporting motions is now available. Currently, it can export bone animation, shape key animation, and camera/lamp animation, but self shadow, and other vmd specific animations are not supported yet. Also keep in mind these notes/issues:

* Support f-curves only, drivers or NLA tracks are not supported. You may bake the animation to a new action if you want to export a final animation.
* The interpolations of bone rotation and camera rotation may not look right, since MMD use the same interpolation for all channels of rotation (x, y, z, w).
* In blender, select root empty object to export model animation (bone and shape key), select armature object to export bone animation only, select mesh object to export shape key animation only, select MMD camera object to export camera animation. And only active object's animation will be exported.
* Bone names are limited to 15 bytes (about 7 words of unicode character), there is no error message, just remember to keep bone names short.
-->

モーションをエクスポートする基本的な機能が利用可能になりました。現在は、ボーンアニメーション、シェイプキーアニメーション、カメラ/ランプアニメーションをエクスポートできますが、セルフシャドウやその他VMD固有のアニメーションはまだサポートされていません。また以下のノートと問題を念頭に置いてください。

* Fカーブのみサポートされます。ドライバやNLAトラックはサポートされていません。完成したアニメーションを書き出したい場合は、新規アクションにベイクできます。
* ボーンの回転の補完とカメラの回転は正しくないかもしれません。MMDはすべての回転成分(x, y, z, w)に対して同じ補完を使用するためです。
* Blender上で、モデルアニメーション(ボーンとシェイプキー)をエクスポートするにはルートのエンプティを選択、ボーンアニメーションのみをエクスポートするにはアーマチュアを選択、シェイプキーアニメーションのみをエクスポートするにはメッシュオブジェクトを選択、カメラアニメーションをエクスポートするにはMMD Cameraオブジェクトを選択。またアクティブなオブジェクトのアニメーションのみがエクスポートされます。
* ボーン名は15バイト(Unicode文字で約7文字)の制限がありますがエラーメッセージはありません。ボーン名を短くすることを忘れないでください。

## Display Items / 表示枠
	

<!--
*Display Items* allows you to edit the display panel necessary for MMD's handling of animation.  The top panel allows the selection or creation of display groups that may be selected, edited, reordered, deleted, or created.  The bottom panel shows the elements of that group, which may be similarly selected or edited.  Note that selecting, for instance, a bone and changing its type to Morph will lead to problems with MMD.

When a bone entry has been selected, its corresponding bone can be rapidly selected from the *Display Items* subsection through the *Select* button.
-->

*Display Items*は、MMDのアニメーション処理に必要な表示枠を編集できます。
上のパネルでは、表示枠のグループの選択または作成が可能で、選択、編集、順序変更、削除作成ができます。下のパネルには、そのグループの要素が表示され、同様に選択、編集ができます。

ボーンを選択して、そのタイプをモーフに変更するとMMDで問題が起きることに注意してください。

ボーンエントリを選択して、*Display Items*サブセクションの*Select*ボタンをクリックすると対応するボーンを素速く選択できます。

_(訳注: Display Items -> Display Panelに名称が変更されています)_

## Morph Tools / モーフツール
	
<!--
Morph Tools allows you to edit the MMD specific paramters of morphs.  Blender respects only vertex morphs, in the form of shape keys (see below).  However, morph parameters should be preserved through import-export cycles, and can be edited from this panel.  If a morph is not yet placed in the display panel, an **i** icon will be displayed to the right of the morph in the topmost panel of *Morph Tools*.
-->

Morph Toolsでは、モーフのMMD固有のパラメータを編集できます。
Blenderは、シェイプキーの形式で頂点モーフのみを維持します。しかし、MMDモーフのパラメータはインポートエクスポートのサイクルで維持するべきで、このパネルで編集できます。

モーフがまだ表示枠に登録されていない場合は、*Morph Tools*の一番上のパネルのモーフの右に**i**アイコンが表示されます。

## Rigid Bodies / 剛体
	
<!--
This subsection provides a list of rigid bodies contained in the selected model.  They can be rapidly selected from this panel.
-->

このサブセクションは、選択したモデルに含まれる剛体のリストを提供します。それらはこのパネルから素速く選択できます。

_(訳注: ドキュメント未ですがモデルに剛体を追加できます)_

## Joints / ジョイント
	
<!--
This subsection provides a list of joints contained in the selected model.  They can be rapidly selected from this panel.
-->

このサブセクションは、選択したモデルに含まれるジョイントのリストを提供します。それらはこのパネルから素速く選択できます。

## Material Sorter / 材質順序変更
	
<!--
For situations where it is important (generally having to do with transparency), *Material Sorter* allows specification of material order.  It will allow sorting of any materials contained within a single object, and so is no longer of use once a model has been separated by materials.
-->

材質の順序が重要な場合は（一般的に透過材質と関連しています）、材質の順序を指定できます。
これはひとつのオブジェクト内の材質をソートできます。なので、モデルを材質ごとに分割(**Separate By Material**)した場合は使用できなくなります。

## Meshes Sorter / メッシュ順序変更
	
<!--
*Meshes Sorter* allows rapid selection of any of the sub-objects of an MMD model, for use after it has been separated by materials.  Changes to the order of the meshes will be maintained through exports or *Join Meshes* (above).
-->

*Meshes Sorter*では、モデルを材質ごとに分割(**Separate by Material**)したあとのMMDモデルのサブオブジェクトを素早く選択できます。
メッシュ順序の変更は、エクスポートやメッシュ統合(**Join Meshes**)を通して維持されます。

_(訳注: ここで指定する分割後のオブジェクトの順序が統合後の材質の順序に適用されます)_

# Properties Window / プロパティウィンドウ
## Materials / 材質
### MMD Material / MMD材質
	
<!--
Using the information in the *MMD Material* subsection of the Material tab of the Properties window, you may alter any of the material parameters used by MMD.  Note that while changing any of these will affect both the Blender render and any exported model, changing Blender specific alternatives will affect only the Blender render, but not any exported model.  For example, changing the *Specular Color* field of *MMD Material* will change Blender's specular highlights (in the Specular field of the Specular subsection), but changing Blender's Specular will not change the *Specular Color* in *MMD Material*.  *Edge Line* is not implemented in Blender rendering by mmd_tools, but edge related changes made in the *MMD Material* subsection will affect exported models.
-->

プロパティウィンドウのマテリアルタブ内の*MMD Material*サブセクションの情報を使用して、MMDで使用される材質のパラメータを変更できます。
注意として、このセクション内のいずれかのパラメータを変更すると、Blenderレンダーとエクスポートされたモデルの両方に影響しますが、Blender固有のパラメータを変更するとBlenderレンダーに影響しますが、エクスポートされるモデルには影響しません。例えば、*MMD Material*の*Specular Color*フィールドを変更するとBlenderのスペキュラー色（スペキュラーサブセクションのスペキュラー色フィールド）が変更されますが、Blenderのスペキュラー色を変更しても*MMD Material*の*Specular Color*は変更されません。
*Edge Line*は、mmd\_toolsによるBlenderレンダリングでは実装されていませんが、*MMD Material*サブセクションで行われたエッジ関連の変更は、エクスポートされたモデルに影響します。

訳注: エッジ(輪郭線)は、MMDタブのEdge preview > Createで確認できるようになっています。頂点ごとのエッジ倍率はmmd_edge_scale頂点グループを使用します。

### MMD Texture / MMDテクスチャ
	
<!--
The *MMD Texture* subsection of Materials allows specification of the fields and flags used for texturing MMD models.  As with *MMD Material* settings above, mmd_tools will propagate changes made in this subsection to other elements of Blender, but not vice versa.  That is to say, changing the *sphere blend mode* in *MMD Texture* will affect Blender's render, but changing Blender's render by changing the blend mode in Texture/influence will not affect *MMD Texture* settings, nor any exported models.
-->

Materialsの*MMD Texture*サブセクションでは、MMDモデルのテクスチャに使用されるフィールドとフラグを指定できます。
上記の*MMD Material*設定と同じように、mmd\_toolsはこのサブセクションで行った変更をBlenderの他の要素に伝播しますが、その逆はありません。
つまり、*MMD Texture*の*Shere blend mode*を変更するとBlenderのレンダリングに影響しますが、テクスチャタブ/影響のブレンドモードを変更してBlenderのレンダリングを変更しても、*MMD Texture*設定やエクスポートされたモデルには影響しません。

訳注: Use shared Toon Textureは、MMDの標準Toonを使います。この画像はmmd_toolsには含まれていないので、テクスチャなし(紫色)になる場合は、アドオン設定の[Shared Toon Texture Folder](#shared-toon-texture-folder--共通toonマップフォルダ)を設定して下さい。

## Object / オブジェクト

### MMD Model Information / MMDモデル情報
	
<!--
This allows one to edit the various model-specific fields used by MMD models.  *Change MMD IK Loop Factor* applies a multiplier to the Blender iterations of all IK bones (not just those selected), and is only accessible when a bone or armature has been selected.  It will affect only animation in Blender, and not any exported model.
-->

MMDモデルで使用されるさまざまなモデル固有のフィールドを編集できます。

*Change MMD IK Loop Factor*は、BlenderのすべてのIKボーン(選択されたものだけではありません)の反復に乗数を適用します。ボーンまたはアーマチュアが選択されている場合にのみアクセスできます。 これは、エクスポートされるモデルではなく、Blenderのアニメーションにのみ影響します。

### MMD Rigid Body / MMD剛体

<!--
Contains information regarding rigid body objects, built or unbuilt.  As with *MMD Materials*, changes made in this subsection will affect Blender's physics, but changes made in Blender's physics elsewhere will not affect this subsection, and will not export with a model.  Some changes will take effect regardless of whether rigid bodies have been built, but some will not.  It's recommended to rebuild rigid bodies after making any changes to this subsection.
-->

Build済みまたは未Buildの剛体オブジェクトの情報が含まれます。
*MMD Materials*と同様に、このサブセクションの変更はBlenderの物理演算に影響しますが、Blenderの物理演算の変更はこのサブセクションには影響せず、モデルとともにエクスポートされません。

一部の変更は剛体がBuildされているかに関わらず有効ですが、変更されないものもあります。このサブセクションを変更した後は、剛体を再Buildすることをお勧めします。

訳注: 剛体コリジョンはBlenderとMMDで仕組みが異なります。Blenderでは衝突する剛体のグループ(Collision Group)を定義しますが、MMDでは衝突しない剛体のグループ(Collision Group Mask)を定義します。mmd\_toolsはMMDの剛体コリジョンをシミュレートするために剛体ごとにtemporary/ncc\*の剛体コンストレイントにより衝突の無効化を行います。この設定は剛体ごとに行われるため、通常のBlender上での剛体シミュレーションよりも処理が重くなります。この理由で剛体の距離がある程度離れていると非衝突処理を行わないようになっています。この距離は、アドオン設定の`Non-Collision Threshold`にあります。ここを適当に大きくして剛体Buildするとすべて処理されるようになります。PMXに出力する予定がある場合は、Blenderのコリジョングループは触らずに、MMD Rigid BodyのCollision Group Maskを変更してください。

### MMD Joint / MMDジョイント
	
<!--
Contains information regarding joint objects.  As with *MMD Materials*, changes made in this subsection will affect Blender's physics, but changes made in Blender's physics elsewhere will not affect this subsection, and will not export with a model.
-->

ジョイントオブジェクトの情報が含まれます。
*MMD Materials*と同様に、このサブセクションの変更はBlenderの物理演算に影響しますが、Blenderの物理演算の変更はこのサブセクションには影響せず、モデルとともにエクスポートされません。

## Modifiers and Vertex Groups / モディファイアと頂点グループ

### mmd_bone_order_override / ボーン順序再定義
	
<!--
Due to the different ways that Blender and MMD handle bones, bone order is of little importance to Blender but of potentially large importance to MMD.  In order to preserve bone order through import/export cycles, imported models are generated with the *mmd_bone_order_override* modifier.  So long as this modifier exists unapplied on even a single object contained in the model, mmd_tools will use this on export to restore bone order, to the extent allowed by edits made in Blender.

If bone order is unimportant for your model, you may safely delete or apply this modifier.
-->

BlenderとMMDのボーンの実装の違いを扱うために、ボーンの順序はBlenderではあまり重要ではありませんが、MMDではとても重要な可能性があります。
ボーンの順序をインポート/エクスポートのサイクルで維持するために、インポートされたモデルは*mmd_bone_order_override*モディファイアを使用して生成されます。
このモディファイアがモデルに含まれるいずれかのオブジェクトに未適用で存在する場合は、mmd\_toolsはBlenderで行われた変更が許す範囲でボーンの順序を復元するために、これをエクスポート時に使用します。

モデルでボーンの順序が重要でない場合は、このモディファイアを安全に削除または適用することができます。

訳注: エクスポートされるボーンの順序は、Meshes Sorterの順でオブジェクトを順に見て最初に `mmd_bone_order_override`という名前のモディファイヤがあるオブジェクトの頂点グループの順になります。PMXでは、親のボーン順序が子より後になると問題があることがあるので、Blender頂点グループメニューの`ボーン階層でソート`で頂点グループをソートしておきます。またIKはターゲットより上にないと正しく動作しないので、例えば足IKの階層が下半身の階層より上になるようにソートします。頂点グループがないボーンは、ボーン順の一番下に追加されるのでエクスポートするボーンについては空ウェイトでも全て頂点グループを作ってソートしておかないとPMX Editorでの状態検証をパスできません。

### mmd_edge_scale / 輪郭線(エッジ)サイズ
	
<!--
mmd_tools keeps track of the edge scale vertex attribute used by MMD models through the *mmd_edge_scale* vertex group.  If a vertex is deleted from this group-- or the entire group itself is deleted-- mmd_tools will provide the default edge scale of 1 on export.  If your model does not take advantage of per-vertex edge scale, you may safely delete this vertex group.  Be aware of how this vertex group may affect weight normalization and Limit Total vertex groups actions (below).
-->

mmd\_toolsは、*mmd_edge_scale*頂点グループを使ってMMDモデルで使用されるエッジ(輪郭線)サイズの頂点属性を追跡します。
この頂点グループから頂点が削除された場合、または頂点グループ全体が削除された場合、mmd\_toolsはエクスポート時にデフォルトのエッジサイズとして1を設定します。 モデルが頂点ごとのエッジサイズを利用しない場合は、この頂点グループを安全に削除できます。

### mmd_vertex_order / 頂点順序
	
<!--
mmd_tools keeps track of imported vertex order via the *mmd_vertex_order* vertex group.  As with *mmd_edge_scale* above, this vertex group is safe to delete if you are not concerned with vertex order, and as above, be aware of its effects on editing weights within Blender.
-->

mmd\_toolsは、*mmd_vertex_order*頂点グループを使ってMMDモデルで使用される頂点の順序を追跡します。
上記の*mmd_edge_scale*と同様に、頂点の順序に関心がなく、Blender内のウェイトの編集に与える影響を認識している場合は、この頂点グループは安全に削除することができます。

## Shape keys and morphs / シェイプキーとモーフ

<!--
MMD's vertex morphs are represented by Blender's shape keys.  New shape keys that are created within Blender will be exported as vertex morphs.  These morphs will be exported to morph group 4 (lower right).  Newly created shapekeys will not be available as morphs to functions like *Display Items* (above) until they have been exported to an MMD format and then re-imported.

All models require a **Basis** shapekey to properly export into the .pmx format.  If your mesh does not possess a Basis, one can easily be created from the Shape Keys subsection of the Data tab of the Properties window, with a mesh selected.  Hit the **+** button to create a new shape key; if none yet exist, this will be created as the Basis key.  (This is most frequently necessary when shape keys have been deleted in order to apply modifiers.)

There are 3 shape keys created by mmd_tools to preserve SDEF information.  While Blender does not respect SDEF deformation itself, mmd_tools will use these shape keys to preserve SDEF through import/export cycles.  Any bones moved in Blender will not update SDEF information; you will need to update SDEF centers in an application like PMXE instead.

At this time, the only support mmd_tools provides for other kinds of morphs (bone morphs, material morphs, etc.) is through the editing panels on the toolbar.  These morphs are not linked to the appropriate properties for imported models, and imported animations will not create registrations for any morphs other than vertex morphs.
-->

MMDの頂点モーフは、Blenderではシェイプキーで表現されます。Blender内で作成された新しいシェイプキーは、頂点モーフとしてエクスポートされます。これらのモーフはモーフグループ4(右下)にエクスポートされます。
新しく作成されたシェイプキーは、MMD形式にエクスポートされてから再インポートされるまで、*Display Items*(上記)のような機能からモーフとしては使用できません。

.pmx形式に適切にエクスポートするには、すべてのモデルで**ベース**シェイプキーが必要です。メッシュにベースシェイプキーがない場合、メッシュを選択した状態で、プロパティウィンドウのデータタブのシェイプキーサブセクションから簡単に作成できます。+ボタンを押して新しいシェイプキーを作成します。ベースが存在しない場合、これはベースとして作成されます。 （これは、モディファイアを適用するためにシェイプキーが削除されたときに頻繁に必要になります）

mmd\_toolsがSDEF情報を保存するために作成する3つのシェイプキーが存在します_(訳注: mmd\_sdef\_c,mmd\_sdef\_r0,mmd\_sdef\_r1)_。
BlenderはSDEF変形には対応していませんが(訳注: 対応しました [#sdef](#sdef))、mmd\_toolsはこれらのシェイプキーを使用してインポート/エクスポートのサイクルを通してSDEF情報を維持します。
Blenderで移動したボーンはSDEF情報を更新しません。代わりにPMXEのようなアプリケーションでSDEFの重心を更新する必要があります。

現時点では、mmd\_toolsは他の種類のモーフ（ボーンモーフ、材質モーフなど）は、ツールバーの編集パネルでの使用のみサポートされています。これらのモーフはインポートされたモデルの適切なプロパティにリンクされず、インポートされたアニメーションでは頂点モーフ以外のモーフはキーフレームに登録しません。

# Outliner / アウトライナー

<!--
Understanding the hierarchy with which mmd_tools imports and creates models can be important.  Models with an improper hierarchy may not export or animate properly.

Each model consists of a single base parent object which contains *[modelname]*_arm, joints, rigidbodies, and sometimes temporary children.  Joints and rigidbodies contain children holding MMD relevant (unbuilt) data for each.  When rigid bodies are built (above), the main parent and the temporary child are populated with Blender-friendly objects that enable physics.  By default, joints and rigidbodies groups are not displayed in the preview; these objects can be viewed by clicking the eye (preview) icon to the right of each on the Outliner panel.

*[Modelname]*_arm contains mesh, bone, modifier, and vertex group data.  By default, *[modelname]*_arm is hidden, while its child *[modelname]*_mesh is displayed in the preview.  Bones can be viewed by unhiding *[modelname]*_arm, and are contained in a nested hierarchy within the Pose child of *[modelname]*_arm.  *[Modelname]*_mesh is another child of *[modelname]*_arm which contains object modifiers, vertex groups, and all meshes, organized by material.  These meshes are in the *[modelname]* child of *[modelname]*_mesh.  Each mesh (material) also has texture image data as a child.
-->

mmd\_toolsがモデルをインポートおよび作成する階層を理解することが重要になります。不適切な階層を持つモデルは、適切にエクスポートまたはアニメーションできません。

各モデルは、*[modelname]*\_arm、joints、rigidbodiesと、ときおりtemporaryを子に持つひとつのベース親オブジェクトとして構成されます。
jointsとrigidbodiesには、MMDと関連する(未構築の)データを保持する子要素が含まれます。
剛体をBuildする場合(上記)、メインの親とtemporaryの子要素には、物理演算が有効になったBlenderに適したオブジェクトが配置されます。
デフォルトでは、ジョイントと剛体のグループはプレビューに表示されません。 これらのオブジェクトは、アウトライナーパネルの右にある目アイコンをクリックすると表示できます。

*[Modelname]*\_armは、メッシュ、ボーン、モディファイアと頂点グループのデータを含みます。
デフォルトでは、*[modelname]*\_armは非表示になっていますが、子要素の*[modelname]*\_meshはプレビューに表示されます。

ボーンは、*[modelname]*\_armを非表示解除することで表示でき、*[modelname]*\_armのポーズのネストした階層に含まれます。
*[Modelname]*\_meshは、*[modelname]*\_armの別の子要素で、オブジェクトモディファイア、頂点グループとすべての材質をまとめたメッシュを含みます。
これらのメッシュは、*[modelname]*_meshの子要素*[modelname]*にあります。各メッシュ(材質)はまたテクスチャ画像データを子要素に持っています。

# Properties Shelf / プロパティシェルフ
## MMD Display / MMD表示

<!--
When an MMD-style model is selected, the *MMD Display* subsection of the Properties shelf allows rapidly hiding or revealing elements of the model, including the mesh, armature, rigid bodies, joints, temporary objects, and names.  Rendering of toon textures or sphere texture can be enabled or disabled as well.  This is on a model-by-model basis, and only the selected MMD-style model will be affected.
-->

MMD形式のモデルを選択すると、プロパティシェルフの*MMD Display*サブセクションで、メッシュ、アーマチュア、剛体、ジョイント(関節)、一時オブジェクト、および各名称表示を含む、モデルの要素をすばやく非表示または表示にすることができます。
Toonマップまたはスフィアマップのレンダリングも有効または無効にすることができます。これはモデルごとに行われ、選択されたMMD形式のモデルのみが影響を受けます。

## MMD Shading / MMDシェーディング

<!--
*MMD Shading* allows you to choose two alternate shading styles for your MMD models.  *GLSL* uses the same system as Blender's GLSL shading and adds a hemispheric light to the scene to more closely resemble default MMD lighting.  *Shadeless* is a style that ignores shadowing, shading only via any Toon texture.  *Reset* will reset shading to default Blender shading and return Viewport Shading to Solid.  Unlike *MMD Display*, *MMD Shading* options will affect the entire scene, and not just a selected model.  Note that missing texture images under either of these shading modes will create a magenta warning, when they won't under the default Blender shader.
-->

*MMD Shading*では、MMDモデルにふたつの代替シェーディングスタイルを選択できます。

*GLSL*は、BlenderのGLSLシェーディングと同じシステムを使用し、デフォルトのMMDライティングと近くなるように、半球状のライトをシーンに追加します。

*Shadeless*は、陰影を無視するスタイルで、Toonテクスチャでのみシェーディングされます。

*Reset*はシェーディングをデフォルトのBlenderシェーディングにリセットし、3D Viewのシェーディングをソリッドに戻します。

*MMD Display*とは違い、*MMD Shading*オプションは選択されたモデルだけでなく、シーン全体に影響します。注意として、これらのシェーディングモードともに、テクスチャ画像がBlenderシェーディング下でも見つからない場合は、ピンク(紫)の警告になります。

# Add-on Preferences / アドオン環境設定

<!--
By clicking the triangle to the left of mmd_tools's entry in the Add-ons tab of the User Preferences dialog, you may access version information and preferences.
-->

Blenderユーザー設定のアドオンタブにあるmmd\_toolsエントリの左の三角をクリックすると、バージョン情報と環境設定にアクセスできます。

## Shared Toon Texture Folder / 共通Toonマップフォルダ
	
<!--
This allows you to specify the folder where shared toons are stored so that they may be properly rendered by Blender.  Typically this should be a folder like MikMikuDanceE_*[version]*\Data.
-->

共有Toonマップが格納されるフォルダを指定してBlenderによって適切にレンダリングされるようにできます。通常これはMikMikuDance_*[version]*/Dataのようなフォルダにする必要があります。

## Base Texture Folder / ベーステクスチャフォルダ
	
<!--
When a *Base Texture Folder* has been specified, mmd_tools will be used to determine the relative path of the textures of the exported models (the base folder part will be removed from the path).  For example, if C:\texture has been specified as the Base Texture Folder, C:\texture\sphere\starry.spa will be exported as sphere\starry.spa, relative to the model and export directory. This allows you to customize the directory layout of the textures.
-->

*Base Texture Folder*を指定すると、mmd\_toolsは、これをエクスポートされるモデルのテクスチャの相対パスを決めるのに使用します(ベースフォルダ部分はパスから削除されます)。
例えば、C:\\textureがベーステクスチャフォルダとして指定されている場合、C:\\texture\\sphere\\starry.spaは、モデルとエクスポートディレクトリの相対パスとしてsphere\\starry.spaにエクスポートされます。これにより、テクスチャのディレクトリレイアウトをカスタマイズできます。

## Dictionary Folder / 辞書フォルダ

<!--
This allows you to specify the folder where csv dictionaries are located so that you can use custom dictionary instead of internal dictionary to translate names.
-->

内部辞書の代わりにカスタム辞書を使用して名称を変換できるようにCSV辞書があるフォルダを指定できます。

_(訳注: インポート時にボーンなどの名称を定義したルールで置換するのに使用します)_

## SDEF

メッシュを選択して3D Viewの右のプロパティシェルフにある`MMD SDEF Driver`から`バインド`をクリックすると、SDEF変形を行うドライバが追加されます。この機能を使うには`ユーザー設定>ファイル>Pythonスクリプトの自動実行`を有効にする必要があります。`バインド解除`をクリックとドライバは削除され元の状態に戻ります。

# Known Issues and Common Problems / 既知の問題と一般的な問題

## Texture Export / テクスチャのエスクポート
	
<!--
Some objects that can be generated or imported into Blender have integrated images.  These images will not always be exported in an MMD-friendly file format.  This can cause display errors in MMD or other editing applications.  If you are encountering errors after generating a new MMD model with texture export, please verify that these textures are in MMD compatible file formats and convert them as necessary, or delete the textures from the impacted materials.
-->

Blenderで生成またはインポートされたいくつかのオブジェクトは統合(パック)された画像を持ちます。
これらの画像は、常にMMDに適したファイル形式でエクスポートされるとは限りません。これにより、MMDやその他の編集アプリケーションで表示エラーが発生する可能性があります。

## Bones and Posing / ボーンとポージング
	
<!--
Blender and MMD sometimes handle bones in very different manners.  While most basic bone structures are handled properly in Blender with mmd_tools (i.e., identically to MMD), some more complicated structures may not be.

mmd_tools defaults to a posed model.  When IK bones are not placed in default locations identical to their IK targets, or differences in Blender's handling of bones leads to disagreement with the default pose, models may become deformed when there was no intention to do so.  In order to prevent this issue and guarantee that your mesh isn't suffering any unexpected deformation, you may want to place your model in rest position.  The easiest way to do this is to select your armature from the outliner by clicking on *[modelname]*_arm, then switch to the Data tab of the Properties window.  Under the Skeleton subsection, click the Rest Position button to prevent any accidental pose.
-->

BlenderとMMDはときどきかなり異なる方法でボーンを扱います。ほとんどの基本的なボーン構造は、Blender上のmmd\_toolsで適切に扱えますが(すなわちMMDと同じ)、もっと複雑な構造ではそうではないかもしれません。

mmd\_toolsのデフォルトはポージング状態です。IKボーンがIKターゲットと同じデフォルトの位置に配置されていないか、またはBlenderのボーンの扱い方がデフォルトのポーズと一致しない場合、モデルは意図しない変形をする可能性があります。
この問題を回避し、メッシュが予期しない変形を起こさないようにするには、モデルをレスト位置に設定してください。
これを行うもっとも簡単な方法は、*[modelname]*\_armをクリックしてアウトライナーからアーマチュアを選択し、次にプロパティウィンドウのデータタブに切り替えます。 スケルトンサブセクションの下にあるレスト位置ボタンをクリックして、予期しないポーズを防止します。

## Custom Normals / カスタム法線
	
<!--
MMD models can contain custom normal data for each vertex.  mmd_tools handles this via Blender's Custom Split Normals Data.  Unfortunately, Blender's handling of this data can easily lead to difficult-to-fix artifacts when vertices are merged, leading to Blender adopting one or the other custom normal rather than averaging them.  Prior to merging vertices, it's advised that you clear custom split normal data.  You can do this by selecting one or more vertices then, on the Geometry Data subsection of the data tab of the Properties Window, clicking the Clear Custom Split Normals Data.
-->

MMDモデルには、各頂点のカスタム法線データを含めることができます。
mmd\_toolsはBlenderのカスタム分割法線データを使ってこれを扱います。

残念なことに、Blenderのこのデータの扱いは、頂点がマージされたときに簡単には修正できないアーティファクトを発生させることにつながります。Blenderはそれらを平均化せずにひとつまたは他のカスタム法線を採択します。頂点をマージする前に、カスタム分割法線データをクリアすることをお勧めします。

## Precision and Mirroring / 精度とミラーリング
	
<!--
Blender and MMD do not use the same precision for their data.  This can lead to slight shifts in position.  These shifts are normally far too small to be meaningful.  However, they can be enough to break mirroring.
-->

BlenderとMMDはデータに同じ精度を使用しません_(訳注: 座標やサイズなどの数値型の精度のこと)_。
これは位置のわずかなズレにつながる可能性があります。これらのズレは通常小さすぎて意味を持ちませんが、ミラーリング(対称性)を壊すのには十分です。

## Export as previewed / プレビューと同じようにエクスポート
	
<!--
In general, mmd_tools will attempt to export a model as it is displayed in the preview.  Shapekeys and modifiers that are previewed, but not necessarily applied, may affect an exported mesh.  However, in some situations, unapplied modifiers may not export properly.  If you find this to be the case, you may need to apply the modifier.  Unfortunately, this will require deleting all shape keys from the relevant object, and then recreating a Basis shapekey after the modifier application to enable export.
-->

一般に、mmd\_toolsはプレビューに表示されているままのモデルをエクスポートしようとします。 シェイプキーやモディファイアもです。それらは適用する必要はなく、エクスポートされるメッシュに影響します。
しかし、いくつかのケースでは、適用されてないモディファイアが適切にエクスポートされないことがあります。このケースに出会った場合は、モディファイアを適用する必要があります。
残念なことに、これには関連オブジェクトからすべてのシェイプキーを削除し、モディファイアを適用した後にベースシェイプキーを再作成してエクスポートできるようにする必要があります。

## Texture Seams / テクスチャシーム
	
<!--
mmd_tools exports materials with UV seams by duplicating vertices that lay along those seams.  If autosmooth is enabled, Blender can easily create inappropriate normals for these vertices.  If you are having this problem, you may wish to disable autosmooth, or merge these vertices any time Blender separates them; mmd_tools will handle their separation at time of export, when it will preserve their (merged) normals.  Alternatively, these normals can be fixed relatively easily in an application like PMXE through the Join Near Normals operation.
-->

mmd\_toolsは、シームに沿って配置された頂点を複製することで、UVシーム付きの材質をエクスポートします。
自動スムーズが有効な場合、Blenderは簡単にこれらの頂点の不適切な法線を生成します。
この問題が発生している場合は、自動スムーズを無効にするか、Blenderがそれらを切り裂くたびに頂点をマージします。
（マージされた）法線が維持されている場合は、mmd\_toolsはエクスポート時にそれらの分離処理をします。

_(訳注: エクスポート時にメッシュはシームで切られますが、オリジナルのメッシュは変更されないため、おそらく再インポートを繰り返すときの問題です。インポート時にRemove Doublesを指定するとモーフを壊さない方法でシームの切り目をマージして取り込めます)_

## Weight Painting and Vertex Groups / ウェイトペイントと頂点グループ
	
<!--
One of the major advantages of editing MMD models in Blender is the ease with which BDEF4 weights can be created and edited.  However, there are a number of pitfalls of which to be wary.

It is easy to create a vertex in Blender that is weighted to more than four bones, but MMD is limited to BDEF4.  When mmd_tools encounters a vertex weighted to more than four bones, it drops the least influential, then renormalizes, but this renormalization may lead to problems.  Before exporting, it's recommended that you use the Limit Total tool from the Weight Tools subsection of the Tools tab of the Weight Painting toolbar, limiting yourself to 6 vertex groups.  Keep in mind the additional vertex groups of *mmd_edge_scale* and *mmd_vertex_order*.  The default locking of these groups will not prevent them from counting toward the limited total.  If you have deleted one or both of these vertex groups, adjust your limit appropriately.

It's also easy to create weights that are not normalized in Blender.  Although mmd_tools should now renormalize these weights properly, provided that vertex groups are appropriately limited, you may wish to normalize them manually.  Unfortunately, the default locking of *mmd_edge_scale* and *mmd_vertex_order* will not prevent them from factoring into the Normalize All tool (accessed from Weight Tools subsection of the Tools tab in Weight Painting mode) in Blender 2.77.  If you need to normalize weights in Blender, you will need to delete these two vertex groups.
-->

BlenderでMMDモデルを編集する主な利点のひとつは、BDEF4のウェイトを作成・編集するのが簡単なことです。しかし、注意すべきいくつかの落とし穴があります。

Blenderでは4つ以上のボーンに対してウェイトが塗られた頂点を作成するのは簡単ですが、MMDではBDEF4に制限されます。
mmd\_toolsが4つ以上のボーンにウェイトが塗られた頂点に遭遇すると、影響力の最も小さいものを落としてから再正規化しますが、この再正規化は問題につながる可能性があります。
エクスポートする前に、ウェイトペインティング/ツールバー/ツールタブのウェイトツールサブセクションから合計を制限を使用し、6つの頂点グループに限定することをお勧めします。
*mmd_edge_scale*と*mmd_vertex_order*の追加の頂点グループがあることを覚えておいてください。これらの頂点グループのデフォルトロックは、制限された合計数にカウントされないようにしなければなりません。
これらの頂点グループのひとつまたは両方を削除した場合は、その制限数を適切に調整します。

また、Blenderでは正規化されていないウェイトも簡単に作成できます。
頂点グループ数が適切に制限されていれば、mmd\_toolsはこれらの重みを適切に再正規化しますが、手動で正規化することをお勧めします。
残念なことに、*mmd_edge_scale*と*mmd_vertex_order*のデフォルトロックは、Blender 2.77のすべてを正規化ツール(ウェイトペイントツール/ツールタブ/ウェイトツールからアクセスできます）に加えて処理することを防ぎません。Blenderでウェイトを正規化する必要がある場合は、これらふたつの頂点グループを削除する必要があります。

## Rigid Body Animation / 剛体アニメーション

<!--
Rigid bodies that are generated in Blender may need some time to adapt to an imported motion.  This is especially true when the origin of the imported motion differs significantly from the origin of the model onto which the motion is imported.  Use of the *Margin* import parameter can be used to give physical bodies a chance to relax before the main animation begins.
-->

Blenderで生成された剛体は、インポートされたモーションに適応するのにいくらか時間が必要になることがあります。
これは、とりわけインポートされたモーションの原点がモーションがインポートされるモデルの原点と大きく異なる場合に当てはまります。
インポート時のパラメータ**Margin**を使用すると、メインのアニメーションが始まる前に剛体にゆとりを与えることが出来ます。


_(訳注: 物理演算がレスト位置から始まるため、全ての親ボーンを1フレーム目で動かすモーションなど、初期のポーズに大きな動きがあるモーションでは、初期ポーズになるまでの間に剛体が高速に動き過ぎて破綻します。Marginを広めにして初期ポーズまでゆっくり移動させると防げます)_

## Pasting Flipped Poses / ポーズの反転ペースト

<!--	
Pasting flipped poses in Blender may lead to inappropriately renamed bones.  For now, you are advised to avoid pasting flipped poses.  If this is unacceptable, you may find that importing models and motions with Renamed Bones enabled solves the issue.
-->

Blenderでポーズを反転して貼り付けると、ボーンの名称が不適切にリネームされることにつながります。
今のところ、ポーズを反転して貼り付けるのは避けてください。
これが受け入れがたい場合は、Renamed Bonesをチェックしてモーションをインポートすると問題が解決されることがあります。

_(訳注: ここでのボーンの名称はBlenderのボーン名ではなくMMDボーン名です。mmd\_toolsはポーズボーンにこれらの情報を持っているためポーズを反転コピー(Shift+Ctrl+V)するとMMDボーンの情報が反対側へ移動して壊れます。モデルをエクスポートする予定がない場合は、気にせずモーションのインポート時にRenamed Bonesを使えば問題ありません)_

(訳注: 3DView下のヘッダーにある<=>ボタンをクリックすると、問題を起こさずにポーズの反転ができるようになりました)

## ボーンモーフに使用されているボーンのコピーとマテリアルモーフに使用されているマテリアルのコピー

ボーンモーフでは、mmd_tools内部のIDでボーンが識別されています。すでにIDが割り当てられているボーンをBlender上でコピーするとIDもコピーされ重複します。IDが重複している場合、Morph ToolsのBone Offsetsでボーンが選択できなくなります。またMMD Bone ToolsのIDフィールドに警告アイコンが表示されます。

IDの重複を解消するにはMMD Bone Tools上でコピー側のボーンのIDを-1に設定して下さい。IDが-1の場合は、ボーンモーフ等で使用される際に重複しないIDが新たに割り当てられます。

またマテリアルモーフとマテリアルにも同様の問題があります。


## Lat models / Lat式モデル
	
<!--
Lat models are designed for a very cartoonish look through the use of multiple transparent layers.  With default settings, they won't look right in Blender.  Good effects have been realized through enabling Backface Culling on the Shading subsection of the Properties shelf and *Shadeless* on the *MMD subsection* of the Properties shelf.
-->

Lat式モデルは、複数の透過レイヤーを使用して非常に漫画的な外観に設計されています。
デフォルト設定では、Blenderで正しく表示されません。
プロパティシェルフのシェーディングサブセクションで裏面の非表示を有効にし、プロパティシェルフの*MMD subsection*の*Shadeless*を有効にすることで、好ましい結果が得られました。

## Shared Toons / 共有Toonマップ

<!--	
In order to properly render shared toons (represented by **Toon01.bmp** through **Toon09.bmp** in typical MMD models), it's necessary to make changes to User Preferences.
-->

共有Toonマップ(典型的なMMDモデルでは、**Toon01.bmp**から**Toon09.bmp**)を適切にレンダリングするには、ユーザー設定を変更する必要があります。


_(訳注: 上記のアドオン環境設定を参照)_

## Improper display of Japanese language / 不適切な日本語表示
	
<!--
mmd_tools currently uses Japanese names for elements of MMD models, but you may need to make changes to Blender's preferences in order to properly display Japanese characters.  In order to do so, navigate to the System tab of the User Preferences dialog and enable International Fonts.
-->

mmd\_toolsは現在、MMDモデルの各要素に日本語の名前を使用していますが、日本語の文字を適切に表示するには、Blenderの設定を変更する必要があります。
これを行うには、ユーザー設定ダイアログのシステムタブに移動し、国際フォント(ローカライズ)を有効にします。

## UV Morphs / UVモーフ

<!--
mmd_tools stores UV morph offset data in Vertex Groups with the names in the form of UV_[morph name][axis], axis is one of {'+X', '-X', '+Y', '-Y', '+Z', '-Z', '+W', '-W'}.  To edit UV morphs via mmd_tools in normal way, see tutorial [How-to-create-and-edit-Material-morphs,-Group-morphs,-Bone-morphs,-UV-morphs](https://github.com/powroupi/blender_mmd_tools/wiki/How-to-create-and-edit-Material-morphs,-Group-morphs,-Bone-morphs,-UV-morphs).
-->

mmd_toolsはUVモーフオフセットデータをUV_[モーフ名][軸]の頂点グループに格納します。軸は{'+X', '-X', '+Y', '-Y', '+Z', '-Z', '+W', '-W'}のいずれかです。
mmd_toolsで通常の方法でUVモーフを編集するには、チュートリアル[How-to-create-and-edit-Material-morphs,-Group-morphs,-Bone-morphs,-UV-morphs](https://github.com/powroupi/blender_mmd_tools/wiki/How-to-create-and-edit-Material-morphs,-Group-morphs,-Bone-morphs,-UV-morphs)を参照してください。

## Rigify

<!--
mmd_tools creates custom bone properties that can cause errors when generating a rig from a Metarig with the Rigify add-on.  To prevent errors, please click [Apply]/[Clean] Bone Constraints via mmd_tools Operator panel or disable mmd_tools whenever using Rigify.
-->

mmd\_toolsは、Rigifyアドオンを使用してMetarigからリグを生成するときにエラーを引き起こす原因となるカスタムボーンプロパティを作成します。
エラーを防ぐには、mmd_tools操作パネルでBone Constraintsの[適用]/[クリーン]をクリックするか、Rigifyを使用するたびにmmd_toolsを無効にしてください。

## Registering frames for morphs other than vertex morphs / 頂点モーフ以外のモーフのキーフレーム登録

<!--
mmd_tools will register frames for morphs from imported animation if and only if a shapekey named appropriately is present.  If you would like to register frames for other kinds of morphs and create your own drivers, consider creating appropriately named shapekeys-- perhaps just copies of the basis shapekey-- in order to capture these registrations.  For information on using shapekey registrations in drivers for other properties, see https://blender.stackexchange.com/questions/42390/how-can-i-set-a-shape-key-value-to-be-a-drivers-variable .
-->

mmd\_toolsは、適切に名前が付けられたシェイプキーが存在する場合にのみ、インポートされたアニメーションからモーフをフレームに登録します。
あらゆる種類のモーフをフレームに登録したい場合で独自のドライバを作成する場合は、それらの登録を捕捉ために適切な名前のシェイプキー（おそらくベースシェイプキーのただのコピー）を作成することを検討してください。

他のプロパティのためにドライバのシェイプキー登録を使う方法については、https://blender.stackexchange.com/questions/42390/how-can-i-set-a-shape-key-value-to-be-a-drivers-variable を参照してください。

# その他情報

issue等で出た話で必要そうなことがあれば追記します。

## いくつかのシェイプキー(頂点モーフ)がエクスポートされない

シェイプキーの値を0→1に変えたときにモディファイアの影響で頂点数が変わる場合にオリジナルのメッシュとの頂点数の不一致エラーによりエクスポートが失敗します。ベベルやサブディビジョンサーフェスなどによって頂点数が変わることは問題になりません。シェイプキーの状態によって頂点数が変わるという部分が問題になります。シェイプキーによる頂点の移動はモディファイアスタックよりも前に実行されるのでこの問題が発生することがあります。
例えば、ミラーモディファイアのマージオプションにチェックが付いている状態で中心の頂点がシェイプキーによって動くと、シェイプキーの値によって中心の頂点がマージされる場合とされない場合の2通りのメッシュが存在するなどです。
エクスポートに失敗したシェイプキーはログファイルで確認できます。

## 2.9系での剛体シミュレーション

2.9系では、リジッドボディワールドの設定が変更されたのが原因で、mmd_toolsでインポートした剛体がうまく動かないことがあるようです。
`シーンプロパティ > リジッドボディワールド > サブステップ/フレーム`を1か2にすると、2.8系に近い動きになります。

（2.8系では、`サブステップ/秒`だった設定項目が2.9以降で`サブステップ/フレーム`に変更されています。またデフォルト値が`サブステップ/秒=FPS (サブステップ/フレーム=1)`から`サブステップ/フレーム=10`に変更されています。）

## mmd_toolsで独自のシェーダーを使う（エクスポートにMMD Materialも使う）

独自のシェーダーをmmd_toolsで使う方法としてmmd_toolsがマテリアルに使用するMMDShaderDevとMMDTexUVグループノードを編集してスタートアップファイルに保存する方法とMMDShaderDevの出力をシェーダーミックスなどに接続してmmd_toolsがマテリアル出力を切り替えるのを防ぐ方法があります。

### MMDShaderDevを編集する

mmd_toolsはMMDShaderDev、MMDTexUVという名前のグループノードがあれば新規に作成せずそれを使用します。
mmd_toolsが使用するシェーダーの置き換えが出来ます。

まずMMDShaderDev、MMDTexUVを編集する用のプロジェクトを作りノードを編集します。

1. 新規作成
2. ノードの編集・確認に使うMMDモデルをインポート
3. シェーダーエディタを開きMMDShaderDev、MMDTexUVをタブキーで編集モードにして中身を編集
4. 保存

例としてMMDShaderDev内のディフューズBSDFを放射シェーダーに置き換えて、MMDTextUV内のマッピングノードの回転をY=-17 Z=37に置き換えました。

次にスタートアップファイルに作成したMMDShaderDevとMMDTextUVをアペンドとして上書き保存します。

1. 新規作成
2. ファイル > アペンド > 作成したプロジェクト > NodeTree > MMDShaderDevとMMDTextUVを選択してアペンド
3. ファイル > デフォルト > スタートアップファイルの保存

この後で新規に作成したプロジェクトでは変更したMMDShaderDevとMMDTextUVが使われるようになります。
制限は、グループノードの入出力をMMDShaderDevと同じに保つことですが、MMDを目的にすると同じになるのではと思います(入力を増やすのは問題ないと思います)。

戻したい場合は、アウトライナーで独立データを表示してノードグループを削除してからスタートアップファイルを再保存します。

### MMDShaderDevの接続先を変える

MMD Materialを変更した時にMMDShaderDevの出力が他のノード(通常はマテリアル出力)に繋がっていなければマテリアル出力に再接続されますが、何らかのノードに繋がっていればマテリアル出力への接続は変更されません。
MMDShaderDevの出力をシェーダーミックスに接続し独自シェーダーとのスイッチに使うことでMMDShaderDevがマテリアル出力に再接続されるのを防げます。

この設定はマテリアル毎に行う必要があります。またBlender内でしか保持されないのでPMXするから再インポートするとデフォルトのノード構成に戻ります。