- [はじめに](#anchor0)
- [100GB以上ある内蔵SSD/HDD領域の確保](#anchorA)
- [512GB以上ある外付けSSDの準備とNTFSフォーマット](#anchorB)
- [FreeSurfer ライセンスの入手](#anchorC)
- [Docker Desktop のインストール](#anchorD)
- [ランチャーの入手](#anchorE)
- [コンテナイメージの削除](#anchorF)

<a id="anchor0"></a>

## はじめに

- **チュートリアルで使用するソフトウェアのダウンロードや設定には、４〜５時間かかる場合があります。その後、講座ごとの事前準備もありますので、時間に十分に余裕をもって作業を進めて下さい。なお、準備が終わった方にのみ当日のPumbleのリンクおよびZoomのリンクが表示されますので、必ず準備を行ってください。準備なしの参加はできません**。

- チュートリアルは完全オンライン開催ですが、ここに示す Docker + Lin4Neuro の組み合わせで参加することで、チューターや講師による手厚いサポートが受けることができます。脳画像解析の初心者の方々は記載されている通りに事前準備を行いチュートリアルへ参加することを強く推奨します。

- 準備ができた方は、2026年12月、2027年1月、2月のデータ入手をしていただきますので、そちらのページに移動してください。

- Lin4Neuroのダウンロードで約20GBダウンロードします。Pocket Wi-Fiなどでは契約の上限に達してしまう可能性もありますので、職場やご自宅のLAN環境から作業してください。


<a id="anchorA"></a>

## 100GB以上ある内蔵SSD/HDD領域の確保

- チュートリアルで使う Lin4Neuro のコンテナイメージは、ダウンロード後に展開すると約38GBになります。ダウンロード中は一時的にさらに約20GBが必要です。また、Docker Desktopは約3GB使用します。Windows自体の動作にも空き領域が必要なため、WindowsのCドライブが**100GB以上**あいていることをご確認ください。
- 後述のランチャーの `0_Check_Environment.bat` でも、Cドライブの空きが100GB以上あるかを確認できます。

<a id="anchorB"></a>

## 512GB以上ある外付けSSDの準備とNTFSフォーマット

- チュートリアルはすべてコンテナ内で作業しますが、テキストなどはすべて外付けのSSDに保存することを想定しております。そのようにすることで、テキストや画像などをWindowsからも見ることができます。空き領域が512GB以上ある外付けSSDを準備することをお勧めします。もちろん十分な容量のある内蔵ハードディスクをお使いの方はそちらで構いません。なお、外付けデバイスは若干ですが速度が落ちます。速度の観点からは USB3.0接続の外付けSSDを推奨します。USBメモリでは動作しません。
- **外付けSSDを "NTFS" 形式でフォーマットしてください。** そうしないと、Dockerコンテナからアクセスできません。exFATでもだめです。
- 外付けSSDの中に "share" フォルダを作成してください。

    <img src="img/docker-win-01.svg" >

<a id="anchorC"></a>

## FreeSurferのライセンスの入手

- 以下のリンクに必要事項を記載すると、メールアドレスに license.txt が送付されます。

    - https://surfer.nmr.mgh.harvard.edu/registration.html

- 送付された license.txt を外付けドライブの share の中に保存してください。


<a id="anchorD"></a>

## Docker Desktop のインストール

- Docker Desktopのインストーラーを下記から入手します。

    - https://desktop.docker.com/win/main/amd64/Docker%20Desktop%20Installer.exe

- インストーラーを実行し、通常のプログラムのようにインストールします。

<a id="anchorE"></a>

## ランチャーの入手

- Lin4Neuro の準備・起動・終了は、ランチャーをダブルクリックして行います。
- ランチャーは**PowerShell から入手してください**。この方法なら、ランチャーを開くときに「Windows によって PC が保護されました」という警告が出ません。

### 手順

1. **PowerShell を開きます。**
   スタートメニューを開いて `powershell` と入力し、「Windows PowerShell」をクリックします。
   （「コマンド プロンプト」ではなく **PowerShell** を開いてください。管理者として実行する必要はありません。）

2. **次の 1 行をコピーして PowerShell に貼り付け、`Enter` を押します。**
   貼り付けは右クリックまたは `Ctrl` + `V` です。

    ```
    curl.exe -fsSL -o "$env:TEMP\abis-2027-launcher-windows.zip" https://github.com/kytk/abis-web-2027/releases/latest/download/abis-2027-launcher-windows.zip; if ($?) { New-Item -ItemType Directory -Force "$HOME\abis-2027-launcher-windows" | Out-Null; tar.exe -xf "$env:TEMP\abis-2027-launcher-windows.zip" -C "$HOME\abis-2027-launcher-windows"; if ($?) { explorer.exe "$HOME\abis-2027-launcher-windows" } }
    ```

    ユーザーフォルダ（`C:\Users\<ユーザー名>`）に `abis-2027-launcher-windows` フォルダができ、エクスプローラーで開きます。

3. **エクスプローラーに表示されたファイルをダブルクリックして使います。**

    | ファイル | 使うとき |
    |---|---|
    | `0_Check_Environment.bat` | 講習の前に、PC が条件を満たしているか確認する |
    | `1_Download_Image.bat` | 講習の前に、解析環境をダウンロードする（約 20 GB） |
    | `2_Start_Lin4Neuro.bat` | 講習のたびに、解析環境を起動する |
    | `3_Stop_Lin4Neuro.bat` | 講習のたびに、解析環境を終了する |
    | `4_Configure_WSL.bat` | 環境チェックで「メモリが足りない」と出たときに、Docker が使えるメモリを増やす（もう一度実行すると元に戻せます） |

    PowerShell はもう閉じてかまいません。

- **フォルダを見つけやすくするには**：エクスプローラーで `abis-2027-launcher-windows` フォルダを右クリックし、「クイック アクセスにピン留めする」を選んでおくと便利です。

### ランチャーを新しくするとき

- 同じ 1 行をもう一度実行してください。ランチャーのファイルが上書きされます。
- いま使っている版は、フォルダの中の `README.txt` の「版」の行で確認できます。
- `abis_check_result.txt`（環境チェックの結果）はそのまま残ります。

### うまくいかないとき

#### 赤い文字で `Invoke-WebRequest` や `パラメーター` のエラーが出る

- コマンドの一部が欠けているか、`curl.exe` の `.exe` が抜けている可能性があります。1 行全体をもう一度コピーして貼り付けてください。

#### `curl: (6) Could not resolve host` と表示される

- インターネットにつながっていません。接続を確認してからもう一度実行してください。

#### `The requested URL returned error: 404` と表示される

- コマンドの一部が欠けている可能性があります。1 行全体をもう一度コピーして貼り付けてください。それでも同じ表示が出る場合は、講師に連絡してください。

#### `'curl.exe' は認識されていません` と表示される

- Windows が古い（Windows 10 の 2018 年春より前の版）可能性があります。下の「ブラウザで入手する方法」を使ってください。

#### PowerShell を使わずに入手したい（ブラウザで入手する方法）

1. ブラウザで次のアドレスを開き、zip ファイルをダウンロードします。
   `https://github.com/kytk/abis-web-2027/releases/latest/download/abis-2027-launcher-windows.zip`
2. ダウンロードした zip を右クリック →「プロパティ」を開き、下のほうにある **「許可する」**（Windows 10 では「ブロックの解除」）にチェックを入れて「OK」を押します。**展開する前に**行ってください。
3. zip を右クリック →「すべて展開」で展開します。

- 手順 2 を飛ばすと、ランチャーを開くたびに警告が出ます。その場合は展開したフォルダを削除し、手順 2 からやり直してください。

----

- ここまで準備ができた方は、2026年12月、2027年1月、2月のデータ入手をしていただきますので、そちらのページに移動してください。

----

<a id="anchorF"></a>

## コンテナイメージの削除

- コンテナが不要になったら停止して削除します。
- Docker desktop のメニューの "Images" から削除します。なお、チュートリアルが終わるまでは削除しないでください。

