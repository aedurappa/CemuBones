# Cemu Bones

**한국어** · [English](#english) · [日本語](#japanese) · [Tiếng Việt](#tieng-viet)

<a id="korean"></a>
## 한국어

Cemu Bones는 Wii U 에뮬레이터 [Cemu](https://github.com/cemu-project/Cemu)를 바탕으로 만든 안드로이드용 에뮬레이터입니다.
AYN Thor 같은 듀얼 스크린 안드로이드 휴대용 게임기에 맞춰 다듬었습니다. 위 화면에는 TV 화면, 아래 화면에는 게임패드 화면이 나옵니다.
태블릿이나 폴드처럼 화면이 하나인 기기에서도 한 화면에 TV 화면과 게임패드 화면을 나눠 띄울 수 있습니다.

### 왜 Cemu Bones인가

**저전력, 고성능**
- 앱과 드라이버 모두 최적화 작업을 거쳐, 같은 게임을 더 적은 전력으로 더 빠르게 돌리는 것을 목표로 만들었습니다.
- 이 최적화는 스냅드래곤 8 Gen 2에서 가장 큰 효율을 볼 수 있습니다.
- 전원 모드를 두 가지로 나눴습니다.
  - **최고:** 가장 높은 속도. 무거운 게임용입니다.
  - **절약:** 발열과 전력 소모를 줄입니다. 30·60fps로 고정된 게임에 알맞습니다.
- 전원 모드는 설정에서도, 게임 중 메뉴에서도 바꿀 수 있습니다.

**Bones Driver 내장**
- Adreno GPU용 Mesa Turnip 드라이버를 최적화해서 빌드한 뒤 앱에 넣어 두었습니다. 따로 받지 않아도 바로 쓸 수 있습니다. (안드로이드 13 이상, Adreno GPU)
- Stable과 Nightly 두 가지 중에서 고를 수 있습니다.
- 새 드라이버가 나오면 앱 안에서 바로 받아 업데이트합니다.
- 게임별 프로필에서 게임마다 다른 드라이버를 지정할 수 있습니다.

**프레임 생성**
- 진짜 프레임 사이에 만들어 낸 프레임을 끼워 넣어 화면을 더 부드럽게 보여 줍니다.
- 엔진은 두 가지 중에서 고릅니다.
  - **Bones (lsfg-vk):** 앱에 들어 있습니다. 위/아래 화면에 따로 적용할 수 있습니다.
  - **Cemu Plus (Eden):** 위 화면 전용입니다. 플러그인을 앱 안에서 바로 다운로드하고, 새 버전이 나오면 앱 안에서 업데이트할 수 있습니다.
- 배수를 고정하는 방식(2배, 3배, 4배)과 목표 프레임(60, 90, 120)에 맞춰 배수를 자동으로 조절하는 방식이 있습니다.
- 아래 화면은 30프레임 유지(전력 절약)와 60프레임 중에서 고를 수 있습니다.
- 두 엔진 모두 Lossless.dll이 필요합니다. 이 파일은 앱에 들어 있지 않습니다. 직접 구입한 Lossless Scaling의 설치 폴더에서 Lossless.dll을 가져와 앱에서 선택해 주세요. 셰이더를 읽어 오는 데만 쓰고 실행하지는 않습니다.

**업스케일링**
- AMD FSR 1, Snapdragon GSR, Snapdragon GSR EdgeDir 업스케일 필터를 지원합니다.
- FSR/GSR 선명도도 조절할 수 있습니다.

**태블릿·폴드 등 한 화면 기기에서도 두 화면 (0.98)**
- 화면이 하나인 기기에서는 한 화면에 TV 화면과 GamePad 화면을 함께 띄웁니다.
- GamePad 화면 위치를 위 / 아래 / 왼쪽 / 오른쪽 중에서 고를 수 있습니다. 게임 메뉴에서 바로 바꿀 수 있습니다.
- 두 화면 사이의 막대를 끌어서 크기를 조절합니다. 한쪽이 커지는 만큼 다른 쪽이 작아지고, 두 번 탭하면 반반으로 돌아갑니다.
- 화면 전체를 왼쪽이나 오른쪽으로 90도 돌릴 수 있습니다. 세로로 들고 위아래로 두 화면을 띄울 수 있습니다.
- 컨트롤러 없이도 화면 입력 오버레이가 표시되고 편집됩니다.
- 폴드를 접거나 펼쳐도 게임이 꺼지지 않습니다.

**게임 중 메뉴와 성능 표시**
- 게임 중 아래 화면 빈 공간에 메뉴가 뜹니다. 여기서 프레임 생성, 전원 모드, 화면 바꾸기, 게임 메뉴를 바로 다룹니다.
- FPS, 프레임 시간, 기기 전체 소비 전력을 화면에 표시할 수 있습니다.

**쓰기 편한 홈 화면**
- 아이콘 보기와 리스트 보기를 제공하고, 아이콘 크기를 조절할 수 있습니다.
- 아이콘 보기에서는 L/R 버튼이나 터치로 페이지를 넘깁니다.
- 리스트 보기에서는 전체 게임, 즐겨찾기, 최근 실행으로 나눠 볼 수 있습니다.
- 게임을 길게 누르면 게임 프로필, 셰이더 캐시 삭제, 세이브 폴더 열기, 바로가기 만들기를 쓸 수 있습니다.

**설정 마법사와 가져오기**
- 처음 실행하면 게임 폴더 지정과 기본 설정을 차례로 안내합니다.
- Cemu나 Cemu Plus가 설치되어 있으면 세이브, 그래픽 팩, 설정, 셰이더 캐시를 그대로 가져올 수 있습니다.

**앱 업데이트**
- 홈 화면의 업데이트 버튼으로 이 저장소에 올라온 새 버전을 받아 바로 설치합니다.

### 성능 팁: 전원 모드는 한 단계씩 올리세요

대부분의 게임은 **토르 Standard 모드 + Bones 절약 모드**만으로도 전력을 아끼면서 최고의 성능이 나옵니다. 이 조합으로 시작하세요.

프레임이 만족스럽지 않으면 아래 순서로 한 단계씩만 올립니다.

1. **토르 Standard + Bones 절약** (기본, 대부분의 게임)
2. **토르 Standard + Bones 최고**: Bones를 최고 모드로 바꿉니다.
3. **토르 Performance + Bones 최고**: 그래도 부족하면 토르를 Performance 모드로 바꿉니다.
4. **토르 High Performance + Bones 최고**: 마지막 단계입니다.

- Bones 전원 모드는 설정 › 성능 › 전원 모드에서 바꿉니다.
- 아래 단계로 갈수록 발열과 배터리 소모가 늘어나니, 필요한 만큼만 올리는 것이 좋습니다.
- 토르가 아닌 기기에서는 기기의 성능 모드를 같은 순서로 올리면 됩니다.

### 필요한 환경

| | 앱 (Cemu Bones) | Bones Driver |
|---|---|---|
| 안드로이드 | 11 이상 | **13 이상** |
| GPU | Vulkan 1.1 이상 지원 GPU | Adreno 6xx / 7xx / 8xx |

- 앱 자체는 안드로이드 11부터 실행됩니다.
- 최적화된 Bones Driver를 쓰려면 **안드로이드 13 이상**과 Adreno GPU가 필요합니다. 조건이 맞지 않으면 Bones Driver를 선택할 수 없고, 기기에 들어 있는 기본 드라이버로 실행됩니다.
- 성능을 제대로 내려면 안드로이드 13 이상, Adreno 7xx 기기를 권장합니다. Adreno 7xx에서는 Bones Driver가 처음부터 기본으로 선택됩니다.

### 설치

1. [Releases](https://github.com/aedurappa/CemuBones/releases)에서 최신 `CemuBones-x.x.apk`를 받아 설치합니다.
2. 앱을 실행하고 설정 마법사를 따라 게임 폴더를 지정합니다.
3. 프레임 생성을 쓰려면 설정 › 그래픽 › 프레임 생성에서 엔진을 고르고, 1단계 Lossless.dll(필요하면 2단계 Eden 플러그인)을 설치합니다.

### 관련 저장소

- Bones Driver: https://github.com/aedurappa/BonesTurnipDriver
- Eden 프레임 생성 플러그인: 이 저장소의 Releases (`eden-plugin-x.x`)

### 라이선스

- Cemu Bones는 Cemu와 같은 MPL-2.0 라이선스를 따릅니다.
- Eden 플러그인은 GPL-3.0 라이선스이며 앱과 따로 배포합니다.
- 게임, 시스템 파일, Lossless.dll은 포함되어 있지 않습니다. 직접 가지고 있는 것만 사용해 주세요.
- 이 프로젝트는 Nintendo, Cemu 개발팀, Lossless Scaling 개발자와 관련이 없습니다.

### 만든 사람

aedurappa

Cemu 개발자들과 Mesa, lsfg-vk, Eden 프로젝트에 감사드립니다.

---

<a id="english"></a>
## English

Cemu Bones is an Android emulator based on the Wii U emulator [Cemu](https://github.com/cemu-project/Cemu).
It is tuned for dual-screen Android handhelds such as the AYN Thor: the TV image goes to the top screen and the GamePad image to the bottom screen.
On single-display devices such as tablets and foldables, both images can share one screen.

### Why Cemu Bones

**Low power, high performance**
- Both the app and the driver went through optimization work, aiming to run the same game faster on less power.
- These optimizations give the biggest gains on the Snapdragon 8 Gen 2.
- Two power modes:
  - **Max:** the highest speed, for demanding games.
  - **Saving:** less heat and power, for games capped at 30 or 60 fps.
- The power mode can be changed in Settings and in the in-game menu.

**Bones Driver built in**
- An optimized build of the Mesa Turnip driver for Adreno GPUs ships inside the app, ready to use without a separate download. (Android 13 or later, Adreno GPU)
- Choose between Stable and Nightly.
- New driver versions are downloaded and updated right in the app.
- Game profiles can set a different driver for each game.

**Frame generation**
- Inserts generated frames between real ones for smoother motion.
- Two engines to choose from:
  - **Bones (lsfg-vk):** built into the app. Works on the top and bottom screens separately.
  - **Cemu Plus (Eden):** top screen only. The plugin is downloaded in the app, and new versions can be updated in the app.
- Fixed multiplier (2x, 3x, 4x) or a target frame rate (60, 90, 120) that adjusts the multiplier automatically.
- The bottom screen can stay at 30 fps (saves power) or run at 60 fps.
- Both engines need Lossless.dll, which is not included. Take Lossless.dll from the install folder of your own copy of Lossless Scaling and pick it in the app. It is only read for its shaders, never run.

**Upscaling**
- AMD FSR 1, Snapdragon GSR and Snapdragon GSR EdgeDir upscale filters.
- Adjustable FSR/GSR sharpness.

**Both screens on tablets, foldables and other single-display devices (0.98)**
- On a device with one display, the TV and GamePad images share the screen.
- Place the GamePad image above, below, left or right of the TV image, also from the in-game menu.
- Drag the bar between the two images to resize them; double tap it to split evenly.
- Rotate the whole game screen 90° left or right, to stack both images on an upright screen.
- The on-screen input overlay shows and can be edited without a controller set up.
- Folding or unfolding the device does not stop the game.

**In-game menu and performance display**
- While playing, a menu appears in the free space of the bottom screen: frame generation, power mode, swap screens and the game menu.
- FPS, frame time and the power draw of the whole device can be shown on screen.

**Easy home screen**
- Icon view and list view, with adjustable icon size.
- In icon view, turn pages with the L/R buttons or by touch.
- In list view, browse all games, favorites or recently played.
- Long-press a game for its game profile, removing shader caches, opening its save folder and creating a shortcut.

**Setup wizard and import**
- On first start, a wizard walks through choosing the game folder and the basic settings.
- If Cemu or Cemu Plus is installed, saves, graphic packs, settings and shader caches can be imported.

**App updates**
- The Update button on the home screen downloads and installs new versions from this repository.

### Performance tip: raise power modes one step at a time

Most games run at their best while saving power with just **Thor Standard mode + Bones Saving mode**. Start with this combination.

If the frame rate is not good enough, go up one step at a time in this order.

1. **Thor Standard + Bones Saving** (default, most games)
2. **Thor Standard + Bones Max**: switch Bones to Max.
3. **Thor Performance + Bones Max**: if it is still not enough, switch the Thor to Performance.
4. **Thor High Performance + Bones Max**: the last step.

- Change the Bones power mode in Settings › Performance › Power mode.
- Each step adds heat and battery drain, so only go as far as you need.
- On devices other than the Thor, raise the device's own performance mode in the same order.

### Requirements

| | App (Cemu Bones) | Bones Driver |
|---|---|---|
| Android | 11 or later | **13 or later** |
| GPU | GPU with Vulkan 1.1 or later | Adreno 6xx / 7xx / 8xx |

- The app itself runs from Android 11.
- The optimized Bones Driver needs **Android 13 or later** and an Adreno GPU. Otherwise Bones Driver can't be selected and the device's own driver is used.
- For full performance, Android 13 or later with an Adreno 7xx is recommended. On Adreno 7xx, Bones Driver is selected by default.

### Installation

1. Download the latest `CemuBones-x.x.apk` from [Releases](https://github.com/aedurappa/CemuBones/releases) and install it.
2. Start the app and follow the setup wizard to choose your game folder.
3. For frame generation, go to Settings › Graphics › Frame generation, choose an engine, then install Lossless.dll in step 1 (and the Eden plugin in step 2 if needed).

### Related repositories

- Bones Driver: https://github.com/aedurappa/BonesTurnipDriver
- Eden frame generation plugin: Releases of this repository (`eden-plugin-x.x`)

### License

- Cemu Bones is licensed under MPL-2.0, like Cemu.
- The Eden plugin is licensed under GPL-3.0 and distributed separately from the app.
- Games, system files and Lossless.dll are not included. Only use what you own.
- This project is not affiliated with Nintendo, the Cemu team or the developer of Lossless Scaling.

### Author

aedurappa

Thanks to the Cemu developers and the Mesa, lsfg-vk and Eden projects.

---

<a id="japanese"></a>
## 日本語

Cemu Bones は、Wii U エミュレーター [Cemu](https://github.com/cemu-project/Cemu) をもとにした Android 用エミュレーターです。
AYN Thor のようなデュアルスクリーンの Android 携帯ゲーム機向けに調整しています。上の画面に TV の映像、下の画面に GamePad の映像を表示します。
タブレットや折りたたみスマホのように画面が1つの機器でも、1つの画面に TV と GamePad の映像を並べて表示できます。

### Cemu Bones の特長

**低消費電力・高性能**
- アプリとドライバーの両方を最適化し、同じゲームをより少ない電力でより速く動かすことを目指しています。
- この最適化は Snapdragon 8 Gen 2 で最も大きな効果が得られます。
- 電源モードは 2 種類です。
  - **最高:** 最も高い速度。重いゲーム向けです。
  - **省電力:** 発熱と消費電力を抑えます。30・60fps 固定のゲーム向けです。
- 電源モードは設定からも、ゲーム中のメニューからも切り替えられます。

**Bones Driver を内蔵**
- Adreno GPU 向けの Mesa Turnip ドライバーを最適化してビルドし、アプリに同梱しています。別途ダウンロードしなくてもすぐ使えます。（Android 13 以降、Adreno GPU）
- Stable と Nightly から選べます。
- 新しいドライバーはアプリ内でそのまま更新できます。
- ゲームプロファイルで、ゲームごとに別のドライバーを指定できます。

**フレーム生成**
- 実際のフレームの間に生成したフレームを挟み、動きをなめらかにします。
- エンジンは 2 つから選べます。
  - **Bones (lsfg-vk):** アプリに内蔵。上下の画面に別々に適用できます。
  - **Cemu Plus (Eden):** 上の画面専用。プラグインはアプリ内でダウンロードでき、新しいバージョンもアプリ内で更新できます。
- 倍率固定（2倍・3倍・4倍）と、目標フレームレート（60・90・120）に合わせて倍率を自動調整する方式があります。
- 下の画面は 30fps のまま（省電力）か 60fps を選べます。
- どちらのエンジンにも Lossless.dll が必要です。このファイルは同梱していません。ご自身で購入した Lossless Scaling のインストールフォルダーから Lossless.dll を取り出し、アプリで選択してください。シェーダーの読み込みにだけ使い、実行はしません。

**アップスケーリング**
- AMD FSR 1、Snapdragon GSR、Snapdragon GSR EdgeDir のアップスケールフィルターに対応しています。
- FSR/GSR のシャープネスも調整できます。

**タブレット・折りたたみなど画面が1つの機器でも2画面 (0.98)**
- 画面が1つの機器では、1つの画面に TV と GamePad の映像を一緒に表示します。
- GamePad の映像の位置を上 / 下 / 左 / 右から選べます。ゲーム中のメニューからもすぐ変えられます。
- 2つの映像の間のバーをドラッグして大きさを調整します。片方が大きくなった分もう片方が小さくなり、ダブルタップで半分ずつに戻ります。
- ゲーム画面全体を左右に90度回転できます。縦に持って上下に2つの映像を表示できます。
- コントローラーがなくても、画面上の入力オーバーレイが表示され、編集できます。
- 折りたたみ機を折ったり開いたりしてもゲームが終了しません。

**ゲーム中のメニューとパフォーマンス表示**
- ゲーム中、下の画面の空きスペースにメニューが表示されます。フレーム生成、電源モード、画面の入れ替え、ゲームメニューをすぐに操作できます。
- FPS、フレーム時間、端末全体の消費電力を画面に表示できます。

**使いやすいホーム画面**
- アイコン表示とリスト表示があり、アイコンの大きさを変えられます。
- アイコン表示では L/R ボタンやタッチでページを切り替えます。
- リスト表示では、すべてのゲーム・お気に入り・最近プレイで分けて見られます。
- ゲームを長押しすると、ゲームプロファイル、シェーダーキャッシュの削除、セーブフォルダーを開く、ショートカット作成が使えます。

**セットアップウィザードと引き継ぎ**
- 初回起動時に、ゲームフォルダーの指定と基本設定を順番に案内します。
- Cemu や Cemu Plus がインストールされていれば、セーブ、グラフィックパック、設定、シェーダーキャッシュを引き継げます。

**アプリの更新**
- ホーム画面の更新ボタンから、このリポジトリに公開された新しいバージョンをダウンロードしてインストールします。

### パフォーマンスのコツ：電源モードは 1 段階ずつ上げる

ほとんどのゲームは **Thor の Standard モード + Bones の省電力モード** だけで、電力を抑えながら最高の性能が出ます。まずはこの組み合わせから始めてください。

フレームレートに満足できない場合は、次の順番で 1 段階ずつ上げます。

1. **Thor Standard + Bones 省電力**（基本、ほとんどのゲーム）
2. **Thor Standard + Bones 最高**：Bones を最高モードに切り替えます。
3. **Thor Performance + Bones 最高**：それでも足りなければ、Thor を Performance モードにします。
4. **Thor High Performance + Bones 最高**：最後の段階です。

- Bones の電源モードは 設定 › 性能 › 電源モード で切り替えます。
- 段階を上げるほど発熱とバッテリー消費が増えるので、必要なところまでにしてください。
- Thor 以外の端末では、端末のパフォーマンスモードを同じ順番で上げてください。

### 動作環境

| | アプリ (Cemu Bones) | Bones Driver |
|---|---|---|
| Android | 11 以降 | **13 以降** |
| GPU | Vulkan 1.1 以降に対応した GPU | Adreno 6xx / 7xx / 8xx |

- アプリ自体は Android 11 から動作します。
- 最適化された Bones Driver を使うには **Android 13 以降** と Adreno GPU が必要です。条件を満たさない場合は Bones Driver を選択できず、端末標準のドライバーで動作します。
- 本来の性能を出すには、Android 13 以降・Adreno 7xx の端末をおすすめします。Adreno 7xx では最初から Bones Driver が選択されます。

### インストール

1. [Releases](https://github.com/aedurappa/CemuBones/releases) から最新の `CemuBones-x.x.apk` をダウンロードしてインストールします。
2. アプリを起動し、セットアップウィザードに従ってゲームフォルダーを指定します。
3. フレーム生成を使う場合は、設定 › グラフィック › フレーム生成でエンジンを選び、ステップ 1 で Lossless.dll（必要ならステップ 2 で Eden プラグイン）をインストールします。

### 関連リポジトリ

- Bones Driver: https://github.com/aedurappa/BonesTurnipDriver
- Eden フレーム生成プラグイン: このリポジトリの Releases（`eden-plugin-x.x`）

### ライセンス

- Cemu Bones は Cemu と同じ MPL-2.0 ライセンスです。
- Eden プラグインは GPL-3.0 ライセンスで、アプリとは別に配布しています。
- ゲーム、システムファイル、Lossless.dll は含まれていません。ご自身で所有しているものだけを使ってください。
- 本プロジェクトは Nintendo、Cemu 開発チーム、Lossless Scaling の開発者とは関係ありません。

### 作者

aedurappa

Cemu の開発者の皆さん、そして Mesa、lsfg-vk、Eden の各プロジェクトに感謝します。

---

<a id="tieng-viet"></a>
## Tiếng Việt

Cemu Bones là trình giả lập Android dựa trên trình giả lập Wii U [Cemu](https://github.com/cemu-project/Cemu).
Ứng dụng được tinh chỉnh cho các máy chơi game cầm tay Android hai màn hình như AYN Thor: hình ảnh TV hiển thị ở màn hình trên, hình ảnh GamePad ở màn hình dưới.
Trên thiết bị một màn hình như máy tính bảng hay điện thoại gập, cả hai hình có thể hiển thị chung trên một màn hình.

### Vì sao chọn Cemu Bones

**Tiết kiệm điện, hiệu năng cao**
- Cả ứng dụng và driver đều đã được tối ưu, hướng tới chạy cùng một game nhanh hơn với ít điện năng hơn.
- Các tối ưu này mang lại hiệu quả lớn nhất trên Snapdragon 8 Gen 2.
- Hai chế độ năng lượng:
  - **Tối đa:** tốc độ cao nhất, cho các game nặng.
  - **Tiết kiệm:** ít nóng và ít điện hơn, cho các game giới hạn 30 hoặc 60 fps.
- Có thể đổi chế độ năng lượng trong Cài đặt và trong menu khi đang chơi.

**Tích hợp Bones Driver**
- Bản build tối ưu của driver Mesa Turnip cho GPU Adreno được đóng gói sẵn trong ứng dụng, dùng được ngay mà không cần tải riêng. (Android 13 trở lên, GPU Adreno)
- Chọn giữa Stable và Nightly.
- Phiên bản driver mới được tải và cập nhật ngay trong ứng dụng.
- Hồ sơ game cho phép chọn driver riêng cho từng game.

**Tạo khung hình (frame generation)**
- Chèn các khung hình được tạo ra vào giữa các khung hình thật để chuyển động mượt hơn.
- Có hai engine để chọn:
  - **Bones (lsfg-vk):** tích hợp trong ứng dụng. Áp dụng riêng cho màn hình trên và dưới.
  - **Cemu Plus (Eden):** chỉ màn hình trên. Plugin được tải trong ứng dụng và có thể cập nhật phiên bản mới ngay trong ứng dụng.
- Hệ số nhân cố định (2x, 3x, 4x) hoặc mục tiêu khung hình (60, 90, 120) tự điều chỉnh hệ số nhân.
- Màn hình dưới có thể giữ 30 fps (tiết kiệm điện) hoặc chạy 60 fps.
- Cả hai engine đều cần Lossless.dll, tệp này không được kèm theo. Hãy lấy Lossless.dll từ thư mục cài đặt Lossless Scaling mà bạn đã mua và chọn nó trong ứng dụng. Tệp chỉ được đọc để lấy shader, không bao giờ được chạy.

**Upscaling**
- Hỗ trợ các bộ lọc upscale AMD FSR 1, Snapdragon GSR và Snapdragon GSR EdgeDir.
- Có thể chỉnh độ sắc nét FSR/GSR.

**Hai màn hình trên máy tính bảng, điện thoại gập và thiết bị một màn hình (0.98)**
- Trên thiết bị một màn hình, hình TV và hình GamePad hiển thị chung trên một màn hình.
- Chọn vị trí hình GamePad: trên / dưới / trái / phải hình TV, đổi được ngay trong menu game.
- Kéo thanh giữa hai hình để đổi kích thước: hình này to lên thì hình kia nhỏ đi; chạm hai lần để chia đôi lại.
- Xoay toàn bộ màn hình game 90° sang trái hoặc phải để xếp hai hình trên dưới khi cầm máy theo chiều dọc.
- Lớp phủ điều khiển trên màn hình hiển thị và chỉnh sửa được mà không cần thiết lập tay cầm.
- Gập hoặc mở máy gập không làm tắt game.

**Menu trong game và hiển thị hiệu năng**
- Khi chơi, một menu hiện ở khoảng trống của màn hình dưới: tạo khung hình, chế độ năng lượng, đổi màn hình và menu game.
- Có thể hiển thị FPS, thời gian khung hình và điện năng tiêu thụ của toàn máy.

**Màn hình chính dễ dùng**
- Chế độ xem biểu tượng và danh sách, có thể chỉnh kích thước biểu tượng.
- Ở chế độ biểu tượng, chuyển trang bằng nút L/R hoặc chạm.
- Ở chế độ danh sách, xem theo tất cả game, yêu thích hoặc chơi gần đây.
- Nhấn giữ một game để mở hồ sơ game, xóa shader cache, mở thư mục lưu và tạo lối tắt.

**Trình hướng dẫn cài đặt và nhập dữ liệu**
- Lần chạy đầu tiên, trình hướng dẫn sẽ giúp chọn thư mục game và các cài đặt cơ bản.
- Nếu đã cài Cemu hoặc Cemu Plus, có thể nhập dữ liệu lưu, graphic pack, cài đặt và shader cache.

**Cập nhật ứng dụng**
- Nút Cập nhật trên màn hình chính tải và cài đặt phiên bản mới từ kho này.

### Mẹo hiệu năng: tăng chế độ năng lượng từng bước một

Hầu hết game đều chạy tốt nhất mà vẫn tiết kiệm điện chỉ với **Thor ở chế độ Standard + Bones ở chế độ Tiết kiệm**. Hãy bắt đầu với tổ hợp này.

Nếu khung hình chưa như ý, hãy tăng từng bước theo thứ tự sau.

1. **Thor Standard + Bones Tiết kiệm** (mặc định, hầu hết game)
2. **Thor Standard + Bones Tối đa**: chuyển Bones sang chế độ Tối đa.
3. **Thor Performance + Bones Tối đa**: nếu vẫn chưa đủ, chuyển Thor sang chế độ Performance.
4. **Thor High Performance + Bones Tối đa**: bước cuối cùng.

- Đổi chế độ năng lượng của Bones trong Cài đặt › Hiệu năng › Chế độ năng lượng.
- Càng lên bước sau, máy càng nóng và tốn pin hơn, nên chỉ tăng đến mức cần thiết.
- Với máy khác ngoài Thor, hãy tăng chế độ hiệu năng của máy theo cùng thứ tự.

### Yêu cầu

| | Ứng dụng (Cemu Bones) | Bones Driver |
|---|---|---|
| Android | 11 trở lên | **13 trở lên** |
| GPU | GPU hỗ trợ Vulkan 1.1 trở lên | Adreno 6xx / 7xx / 8xx |

- Bản thân ứng dụng chạy từ Android 11.
- Bones Driver đã tối ưu cần **Android 13 trở lên** và GPU Adreno. Nếu không đủ điều kiện, không thể chọn Bones Driver và máy sẽ dùng driver có sẵn.
- Để có hiệu năng tốt nhất, nên dùng máy Android 13 trở lên với Adreno 7xx. Trên Adreno 7xx, Bones Driver được chọn mặc định.

### Cài đặt

1. Tải `CemuBones-x.x.apk` mới nhất từ [Releases](https://github.com/aedurappa/CemuBones/releases) và cài đặt.
2. Mở ứng dụng và làm theo trình hướng dẫn để chọn thư mục game.
3. Để dùng tạo khung hình, vào Cài đặt › Đồ họa › Tạo khung hình, chọn engine, rồi cài Lossless.dll ở bước 1 (và plugin Eden ở bước 2 nếu cần).

### Kho liên quan

- Bones Driver: https://github.com/aedurappa/BonesTurnipDriver
- Plugin tạo khung hình Eden: mục Releases của kho này (`eden-plugin-x.x`)

### Giấy phép

- Cemu Bones dùng giấy phép MPL-2.0, giống Cemu.
- Plugin Eden dùng giấy phép GPL-3.0 và được phát hành riêng với ứng dụng.
- Không kèm theo game, tệp hệ thống và Lossless.dll. Chỉ sử dụng những gì bạn sở hữu.
- Dự án này không liên quan đến Nintendo, nhóm phát triển Cemu hay nhà phát triển Lossless Scaling.

### Tác giả

aedurappa

Cảm ơn các nhà phát triển Cemu cùng các dự án Mesa, lsfg-vk và Eden.
