# Welcome to the openpilot wiki!

openpilotへようこそ  
openpilotはオープンソースの駆動エージェントです。  

現在、HondasとAcurasのための適応型クルーズコントロール（ACC）とレーンキープアシストシステム（LKAS）の機能を実行しています。   
立ち上げ時のTesla Autopilotと同程度で、他のすべてのメーカーより優れています。  

オープンパイロットコードベースは簡潔に記述されており、迅速なプロトタイピングが可能です。  

# Hardware

現在、openpilotはEON Dashcam DevKitをサポートしています。 他のプラットフォームもサポートしたいと考えています。  

NEOSセットアップ中にhttps://openpilot.comma.aiと入力して、neoデバイスにopenpilotをインストールします。  

# Testing on PC

基本的なシミュレーションを実行し、さまざまなシナリオでオープンパイロットの動作のレポートを生成するための基本的なインフラストラクチャがあります。  

##作業ドッカーが必要です
```
./run_docker_tests.sh
```
結果のプロットは、`selfdrive/test/tests/plant/out/longitudinal/index.html`に表示されます。  

