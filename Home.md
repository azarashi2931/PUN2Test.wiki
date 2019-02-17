Welcome to the PUN2Test wiki!

# Scenes
## Title
最初に読み込まれる. マッチングボタンがあるだけ. 押すとMatchingシーンがロードされる.
## Matching
Photonのマスターサーバに接続してマッチングを行う. マッチング完了後はMainシーンをロードする.
## Main
マッチング後にロードされ, Player(Cube)が生成される.

# Scripts
## SceneAsyncLoder.cs
Startで指定されたシーンの読み込みを開始し, ChangeScene関数が呼ばれると指定されたシーンをアクティブにするコンポーネント.  
Sceneはインスペクターで文字列で指定するが, OnValidateでBuildSettingsに設定されたシーンの名前以外が入力されると警告を発する(入力中にも警告が出るのでちょっとうざい).  
## MatchMaker.cs
Startが呼ばれるとPhotonのMasterServerに接続し, 接続完了後にマッチングを行うコンポーネント.  
マッチングが行われるルーム名は"DefaultRoom"で固定.
## GameInitializer.cs
Startが呼ばれるとPlayer(Cube)を生成するコンポーネント.  
PlayerのPrefabはPhotonの仕様の関係で文字列で指定しているので固定("NetworkPlayer"という名前).  
