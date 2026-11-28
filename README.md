https://youtu.be/LcgpDKe9Fig
<img width="1917" height="1021" alt="image" src="https://github.com/user-attachments/assets/56312be4-3753-4e5c-af97-c6f599cd5490" />

一、製作流程
建立 3D 專案與九宮格舞台（Stage_3x3）

使用 Unity 6（6000.6.4f1）建立 3D 專案，並以 9 個 Cube 排列成緊密貼合的 3×3 棋盤舞台。

將 9 個舞台方塊的 Box Collider 勾選 Is Trigger，使未接到的掉落物能直接穿過舞台並落出畫面外銷毀；同時將 Main Camera 調整為斜前方俯視角度，搭配 Directional Light 呈現立體陰影。

製作藤籃與控制器:

在舞台上放置藤籃模型並將 Tag 設為 Basket，掛載 Rigidbody（勾選 Is Kinematic 並凍結三軸旋轉）與 Box Collider（勾選 Is Trigger），防止掉落物碰撞時推擠或撞歪籃子。

寫 BasketController.cs，利用虛擬水平面射線檢測（Plane.Raycast）將滑鼠游標位置即時轉換為 3D 舞台座標，並透過 Mathf.Clamp 限制藤籃僅能在九宮格範圍內移動。

建立掉落物預製物與掉落腳本（Apple、Bomb & FallItem.cs）

建立紅色球體（Apple）與深色球體（Bomb），分別設定對應 Tag、將 Layer 設為 Ignore Raycast（避免干擾滑鼠射線判定），並在 Rigidbody 中開啟重力（Use Gravity）與凍結 X、Z 軸水平位移
，最後製作成 Prefab。

寫 FallItem.cs 設定物品下墜初速（linearVelocity），當物品掉落超出畫面底部（Y < -2）時自動執行 Destroy 釋放記憶體；當透過 OnTriggerEnter 偵測進入 Basket 範圍時
，通知導演腳本更新分數並銷毀自身。

建置物件產生器（ItemSpawner.cs）

建立空物件 Spawner 並掛載 ItemSpawner.cs，在九宮格的 9 個中心點隨機生成 Apple 或 Bomb Prefab。

於 Inspector 開放 Interval（產生間隔）、Speed（掉落速度）與 BombRate（炸彈機率）參數，方便進行關卡測試與難度調整。

整合 UI 介面與導演腳本（Canvas & GameDirector.cs）

建立 Canvas 與 TextMeshPro 文字物件（ScoreText、TimerText），於畫面顯示即時得分與 60 秒倒數計時。

撰寫 GameDirector.cs 負責接收藤籃接物事件並更新分數（接到蘋果 +10 分、接到炸彈 -20 分），在倒數歸零時將 Time.timeScale 設為 0 停止遊戲
，並於倒數後半段動態調整 ItemSpawner 參數以提升遊戲刺激感。

二、相關操作
啟動遊戲系統會自動開始 60 秒倒數並從上方隨機掉落物件。

移動藤籃：在遊戲視窗內移動滑鼠游標（或於觸控裝置滑動），藤籃會即時跟隨游標位置在 3×3九宮格舞台範圍內前後左右移動。

計分與判定規則：

接住蘋果（Apple）：分數 +10 分，蘋果隨即消失。

誤接炸彈（Bomb）：分數 -20 分（最低扣至 0 分），炸彈隨即消失。

未接住物件：漏接的蘋果與炸彈會直接穿過九宮格舞台並於畫面底部自動清除，不額外扣分。

遊戲結束：當計時器（Time）倒數至 0s 時，畫面自動凍結並結算最終得分。
