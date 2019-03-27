パッケージ構成について

以下のルールでパッケージを作成する

【ルートパッケージ（※1）】.【ライブラリ分類（※2）】.【機能識別子（※3）】

※1　jp.iface.example（固定値）

※2　java標準ライブラリ：java

     Apache Software Foundationのライブラリ：asf

※3　サンプルとなるライブラリのパッケージの最下層を指定

     例）java.io.BufferedReader⇒io

     　  org.apache.logging.log4j.LogManager⇒log4j
