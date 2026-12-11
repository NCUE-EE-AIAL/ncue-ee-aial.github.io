---
title: "機械手臂控制"
summary: "機械手臂控制與視覺導引操作，先在模擬環境中開發與測試，再移到實體手臂。"
icon: arm
order: 6
keywords: ["機械手臂", "運動控制", "模擬", "視覺導引操作", "RM-501", "KUKA"]
image: ./rm-501-movemaster.jpg
imageAlt: "紅色的 Mitsubishi RM-501 Movemaster II 機械手臂，手腕上裝著一台工業相機，關節貼著標示軸號與方向的便條。"
showcaseTitle: "實驗室設備"
showcase:
  - title: "Mitsubishi RM-501 Movemaster II：視覺導引夾取"
    image: ./rm-501-vision-cell.jpg
    alt: "鋁擠型框架上方吊著一台俯視相機，框架後方是紅色的 RM-501 機械手臂，手腕上也有一台相機；桌面棋盤格校正板上放著紅、黃、藍、綠四個方塊。"
    text: "五軸的小型機械手臂。框架上方的俯視相機與手腕上的相機一起找出棋盤格上的彩色方塊，再由手臂夾取。"
  - title: "KUKA 六軸機械手臂與線性滑軌"
    image: ./kuka-arm.jpg
    alt: "白色、帶橘色線條的 KUKA 六軸機械手臂裝在橘色線性滑軌上，夾爪夾著一隻穿紅色唐裝的小熊玩偶，一位戴口罩的同學在旁邊操作控制器。"
    text: "民國 95 年（2006 年）購入，裝在線性滑軌上。目前只能以開迴路方式操作，正在檢修。"
  - title: "警衛機器人（已封存）"
    image: ./guard-robot.jpg
    alt: "鋁製雲台裝在圓筒底座上，側面以皮帶與滑輪驅動俯仰，頂端架著一把 BB 槍模型。"
    text: "以馬達、皮帶與滑輪驅動的雙軸雲台，頂端架的是 BB 槍模型。這個專案已經封存。"
clip:
  src: "/videos/kuka-open-loop.mp4"
  poster: "/videos/kuka-open-loop.webp"
  title:
    en: "The KUKA arm moving a plush toy under open-loop control"
    zh: "以開迴路方式操作 KUKA 手臂移動小熊玩偶"
  credit: "AI Application Laboratory, NCUE"
---

要讓機械手臂穩定地夾取與放置物體，需要精確的運動控制，以及對場景的良好理解。小型手臂尤其必須面對感測雜訊、齒隙與回授有限等問題，而在實體手臂上每一次失敗的嘗試，都要花時間，也可能造成損壞。

因此我們先在模擬環境中開發手臂控制：建立手臂與工作空間的模型，在其中推導運動學、規劃軌跡並調整控制器，確認可行後再移到實體手臂上執行，並比較兩者的差異。相機負責找出目標位置，控制器再規劃並執行到達目標的動作。

實驗室有兩支手臂。Mitsubishi RM-501 Movemaster II 是五軸的小型手臂，搭配一台俯視相機與一台手腕相機，用來做視覺導引夾取；KUKA 六軸手臂裝在線性滑軌上，目前只能以開迴路方式操作，正在檢修（下方有操作影片）。

![白色 KUKA 機械手臂與橘色線性滑軌的側面，夾爪夾著小熊玩偶，後方兩位同學在白板與電腦前工作。](./kuka-track.jpg)

這個方向與實驗室其他研究相連：[立體三維視覺](../stereo-3d-vision/)取得的深度資訊可以提供目標位置；PatrolBot 等嵌入式專案以慣性感測器搭配 PID 控制維持車體方向，這些回授控制經驗也能用在手臂關節上。

**歷屆碩士論文。** 學生研究過[多關節機械手臂在電壓變動時的誤動作](https://hdl.handle.net/11296/njk98b)，以及[單軸水平式（SCARA）機械手臂的暫態行為控制](https://hdl.handle.net/11296/f2un7h)。
