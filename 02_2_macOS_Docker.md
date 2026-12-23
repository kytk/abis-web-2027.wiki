- [はじめに](#anchor0)
- [100GB以上ある内蔵SSD/HDD領域の確保](#anchorA)
- [512GB以上ある外付けSSDの準備](#anchorB)
- [FreeSurfer ライセンスの入手](#anchorC)
- [Docker Desktop のインストール](#anchorD)
- [Docker Desktop の設定](#anchorE)
- [ランチャーの入手](#anchorF)
- [トラブルシューティング](#anchorX)

**告知(2026/12/23)**: Dockerコンテナをアップデートしました。 **ランチャーを再びダウンロード** していただき、 `1_Download_Image.bat` をダブルクリックしていただくことで最新版を入手できます。その際、26.12 は削除してもらってかまいません。最新版は日本語入力ができるようになり、コンテナへの日本語コピー＆ペーストにも対応しました。

**注意**: **macOSで「フルキーボードアクセス」がオンになっていると、Dockerのコンテナ内でスペースの入力ができません。** フルキーボードアクセスをオフにしていただけたらと思います。


<a id="anchor0"></a>

## はじめに

- **チュートリアルで使用するソフトウェアのダウンロードや設定には、４〜５時間かかる場合があります。その後、講座ごとの事前準備もありますので、時間に十分に余裕をもって作業を進めて下さい。なお、準備が終わった方にのみ当日のPumbleのリンクおよびZoomのリンクが表示されますので、必ず準備を行ってください。準備なしの参加はできません**。

- チュートリアルは完全オンライン開催ですが、ここに示す Docker + Lin4Neuro の組み合わせで参加することで、チューターや講師による手厚いサポートが受けることができます。脳画像解析の初心者の方々は記載されている通りに事前準備を行いチュートリアルへ参加することを強く推奨します。

- 準備ができた方は、2026年12月、2027年1月、2月のデータ入手をしていただきますので、そちらのページに移動してください。

- Lin4Neuroのダウンロードで約20GBダウンロードします。Pocket Wi-Fiなどでは契約の上限に達してしまう可能性もありますので、職場やご自宅のLAN環境から作業してください。


<a id="anchorA"></a>

## 100GB以上ある内蔵SSD/HDD領域の確保

- チュートリアルで使う Lin4Neuro のコンテナイメージは、ダウンロード後に展開すると約38GBになります。ダウンロード中は一時的にさらに約20GBが必要です。また、Docker Desktopは約3GB使用します。macOS自体の動作にも空き領域が必要なため、お使いのMacの内蔵ディスクが**100GB以上**あいていることをご確認ください。
- 後述のランチャーの `0_Check_Environment.command` でも、内蔵ディスクの空きが100GB以上あるかを確認できます。

<a id="anchorB"></a>

## 512GB以上ある外付けSSDの準備

- チュートリアルはすべてコンテナ内で作業しますが、テキストなどはすべて外付けのSSDに保存することを想定しております。そのようにすることで、テキストや画像などをmacOSからも見ることができます。空き領域が512GB以上ある外付けSSDを準備することをお勧めします。もちろん十分な容量のある内蔵ハードディスクをお使いの方はそちらで構いません。なお、外付けデバイスは若干ですが速度が落ちます。速度の観点からは USB3.0接続の外付けSSDを推奨します。

- 外付けSSDの中に "share" フォルダを作成してください。

    <img src="img/docker-mac-01.svg" >

<a id="anchorC"></a>

## FreeSurferのライセンスの入手 (1月のチュートリアルに必要となります)

- 以下のリンクに必要事項を記載すると、メールアドレスに license.txt が送付されます。

    - https://surfer.nmr.mgh.harvard.edu/registration.html

- 送付された license.txt を外付けドライブの share の中に保存してください。

- なお、12月のチュートリアルにはこちらのライセンスは必要ありません。ときにFreeSurferのサイトが不安定でライセンスが入手できないことがありますので、その場合は、まずは以下の準備を進め、別の日にライセンスの入手を試みてください。

<a id="anchorD"></a>

## Docker Desktop のインストール

- Docker Desktopのインストーラーを下記から入手します。

    - Apple silicon
        - https://desktop.docker.com/mac/main/arm64/Docker.dmg

    - Intel mac
        - https://desktop.docker.com/mac/main/amd64/Docker.dmg

- もし、macOSが12.xのように古い場合は最新のバージョンがインストールできません。その場合は、以下のリンクから ver.4.39をインストールしてください。

    - https://docs.docker.com/desktop/release-notes/#4390

- インストーラーを実行し、通常のプログラムのようにインストールします。

- Apple siliconの方は、以下の画面のように、Rosettaのインストール画面が出ることがあります。その場合は、インストールしてください。

    <img src="img/docker-mac-02.svg" >

- もし、出ない場合は、ターミナルから以下のコマンドを実行し、Rossetta をインストールしてください。(インストールできなかったとしても大きな問題はないので、 `Installing Rosetta 2 on this system is not supported.` と出た場合は気にされないでください)

    ```
    softwareupdate --install-rosetta --agree-to-license
    ```

<a id="anchorE"></a>

## Docker Desktop の設定

- macOS の Docker Desktop は、イメージを「仮想ディスク」の中に保存します。仮想ディスクの上限が小さいと、Lin4Neuro のイメージ（約38GB）をダウンロードできません。
- Docker Desktop を起動し、 Settings → Resources → Advanced → **Virtual disk limit** を **100GB 程度**に設定し、 "Apply & restart" をクリックしてください。すでに100GB以上になっている場合は変更不要です。
- **上限を今より小さくすると、Docker 内のイメージがすべて消えます。** 増やす方向にのみ変更してください。
- メモリやRosettaの設定は、後述のランチャーの `0_Check_Environment.command` で確認し、必要に応じて `4_Configure_Docker.command` で変更できます。

<a id="anchorF"></a>

## ランチャーの入手

- Lin4Neuro の準備・起動・終了は、ランチャーをダブルクリックして行います。
- ランチャーは**ターミナルから入手してください**。ブラウザでダウンロードすると、macOS のセキュリティ機能（Gatekeeper）によってランチャーを開くのに工夫がいるようになります。

### 手順

1. **ターミナルを開きます。**
   `command` + `space` で Spotlight を開き、「ターミナル」または `terminal` と入力して `return` を押します。

2. **次の 1 行をコピーしてターミナルに貼り付け、`return` を押します。**

    ```
    cd ~/Desktop; set -o pipefail; curl -fsSL https://github.com/kytk/abis-web-2027/releases/latest/download/abis-2027-launcher-macos.tar.gz | tar xz && open ~/Desktop/abis-2027-launcher-macos
    ```

    デスクトップに `abis-2027-launcher-macos` フォルダができ、Finder で開きます。

- このコマンドは長いですが簡単に解説しておきます。本質は「ダウンロードして、解凍して、開く」というシンプルな作業です。

    - **ディレクトリの移動**

        - `cd ~/Desktop; set -o pipefail`
        - デスクトップに移動し、`set -o pipefail` でその後のスクリプトがエラーになったらきちんとエラーで終わるようにします。

    - **ファイルのダウンロード**

        - `curl -fsSL リンク`
        - リンク先から abis-2027-launcher-macos.tar.gz ファイルをダウンロードします。

    - **ファイルの展開**

        - `tar xz`
        - ダウンロードした abis-2027-launcher-macos.tar.gz ファイルを展開します。

    - **フォルダを自動で開く**

        - `open ~/Desktop/abis-2027-launcher-macos`
        - ファインダーで abis-2027-launcher-macos フォルダを開きます。
        

3. **Finder でファイルを確認します。**

    | ファイル | 使うとき |
    |---|---|
    | `0_Check_Environment.command` | 講習の前に、PC が条件を満たしているか確認する |
    | `1_Download_Image.command` | 講習の前に、解析環境をダウンロードする（約 20 GB） |
    | `2_Start_Lin4Neuro.command` | 講習のたびに、解析環境を起動する |
    | `3_Stop_Lin4Neuro.command` | 講習のたびに、解析環境を終了する |
    | `4_Configure_Docker.command` | 環境チェックで「メモリが足りない」「Rosetta が使われていない」と出たときに、Docker の設定を変更する（もう一度実行すると元に戻せます） |

    ターミナルはもう閉じてかまいません。

- **フォルダを見つけやすくするには**：Finder のサイドバーの「よく使う項目」に `abis-2027-launcher-macos` フォルダをドラッグしておくと便利です。

4. **コンテナイメージを準備します。**

    - `0_Check_Environment.command` をダブルクリックします。
    - 要件を満たしていることが確認できたら、 `1_Download_Image.command` をダブルクリックします。Lin4Neuro のコンテナイメージのダウンロードが開始されます。

5. **コンテナを実行します。**

    - `2_Start_Lin4Neuro.command` をダブルクリックします。最初に共有フォルダを確認されますので、SSDドライブに作成した `share` フォルダを指定してください。
    - コンテナ内で日本語を入力したいときは、 "Ctrl + Shift" を押してください。日本語モードと英語モードが切り替わります。

6. **コンテナを終了します。**

    - `3_Stop_Lin4Neuro.command` をダブルクリックします。すると、コンテナの終了処理がなされます。


### ランチャーを新しくするとき

- 2026/12/23 にランチャーをアップデートしました。
- 上の `cd ~/Desktop` から始まるコマンドをターミナルにコピペしてもう一度実行してください。ランチャーのファイルが上書きされます。
- いま使っている版は、フォルダの中の `VERSION.txt` で確認できます。現在の最新版は `version: 2026.12.23` です。
- `abis_check_result.txt`（環境チェックの結果）はそのまま残ります。

----

- ここまで準備ができた方は、2026年12月、2027年1月、2月のデータ入手をしていただきますので、そちらのページに移動してください。

----

<a id="anchorX"></a>

## トラブルシューティング

### ランチャーの入手・起動がうまくいかないとき

#### 「開けません」「Apple は検証できませんでした」と表示される

- ブラウザでダウンロードしたファイルを使っている可能性があります。ターミナルで次の 1 行を実行してから、もう一度ダブルクリックしてください。

    ```
    xattr -dr com.apple.quarantine ~/Desktop/abis-2027-launcher-macos
    ```

- フォルダをデスクトップ以外の場所（ダウンロード フォルダなど）に置いている場合は、`~/Desktop/abis-2027-launcher-macos` の部分をそのフォルダに置き換えてください。ターミナルに `xattr -dr com.apple.quarantine ` まで入力し（最後に半角スペース）、Finder からフォルダをターミナルにドラッグすると、場所が自動で入力されます。

#### `curl: (6) Could not resolve host` と表示される

- インターネットにつながっていません。接続を確認してからもう一度実行してください。

#### `The requested URL returned error: 404` と表示される

- コマンドの一部が欠けている可能性があります。1 行全体をもう一度コピーして貼り付けてください。それでも同じ表示が出る場合は、講師に連絡してください。

#### `Curl: (35) Recv failure: Connection was reset` と表示される

- この場合、プロキシサーバーの設定がある場合が多いです。個別にお問い合わせください。

#### 「別コンテナが起動中でポートが使われている」といったエラーが出て動かない

- 起動中のコンテナを停止してもう一度 `2_Start_Lin4Neuro.command` を実行してください。



### Docker Desktop がうまく動かないとき

- Docker Desktop は、様々な不具合があることがあります。もし、うまくいかないようでしたら、一度、しっかりアンインストールしてから再インストールした方がよいことが多いです。
- 再インストールは、他の macOS のアプリケーションのように、ただアプリケーションフォルダから削除するのではなく、以下のようにしてください。
    - コンテナをすべて停止します。
    - macOSの上のメニューから、Docker Desktop のアイコンを右クリックし、 "Troubleshoot" をクリックします。
    - Troubleshoot の画面で、 "Uninstall" をクリックします。

    <img src="img/docker-mac-25.svg" >

