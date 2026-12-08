# kihi-kk

個人開発・学習プロジェクトと技術記事をまとめています。

[![Qiita](https://img.shields.io/badge/Qiita-kawa--dev-55C500?style=flat-square&logo=qiita&logoColor=white)](https://qiita.com/kawa-dev)

---

## Projects & Contributions

### [おトクに！家計簿](https://github.com/mathatomo57/Indoor)（チーム開発）
- **概要:** 農林水産省が公開する食品の価格動向データと購入価格を比較し、お得に買い物できたかを可視化する家計簿Webアプリ（CODEGYM Academy 2022秋 チーム開発）
- **使用技術:** Python (Flask), HTML, CSS
- **主な担当内容:**
  - UI部分の設計および実装
  - 製品リスト管理・データ登録機能の実装
- **実績リンク:**
  - [自分のコミット一覧（71 commits / 旧アカウント `kawa-kk`）](https://github.com/mathatomo57/Indoor/commits?author=kawa-kk)
  - [自分のPR一覧](https://github.com/mathatomo57/Indoor/pulls?q=author:kawa-kk)

### [少数画素による高速化テンプレートマッチング](https://github.com/kihi-kk/fast-template-matching)（研究室アルゴリズムコンテスト）
- **概要:** 部分的隠蔽・類似物体・明るさ変動を含む5種類の外乱パターンに対し、検出精度と処理速度の両立を目指して設計・実装したC++テンプレートマッチングアルゴリズム（3人チーム）
- **使用技術:** C++, OpenCV（画像読み込みのみ・マッチング処理は自前実装）
- **主な工夫:**
  - 遮蔽なしパターン向けに、中心付近の小領域参照と早期打ち切り・適応的しきい値制御を実装
  - 遮蔽ありパターン向けに、6ライン間引きサンプリングと連続一致数によるペナルティ評価を設計

### [Kinectを用いたジェスチャー認識によるラジコン制御](https://github.com/kihi-kk/kinect-rc-tank-controller)（研究室デモコンテスト 2位）
- **概要:** ラジコンのリモコンの物理ボタンをリレーで制御できるようにハードウエアを改造し、3Dセンサ（Kinect）によるジェスチャー認識で戦車ラジコンを操作できるシステムを制作（研究室内2位）
- **使用技術:** C++, Kinect SDK, Gainer mini, 自作4chリレー回路（リモコン改造）
- **デモ動画:** [YouTube（Kinectを用いたジェスチャー認識によるラジコン制御）](https://www.youtube.com/watch?v=lKte1SGv_C4)

### [PCで簡単！楽譜を見ないピアノ練習](https://github.com/kihi-kk/piano-practice-game)（Harvard CS50 最終課題）
- **概要:** キーボード操作と音ゲー風のノーツを組み合わせ、ピアノ本体や楽譜がなくても曲の演奏を練習できるデスクトップアプリ（CSV形式の楽曲データ指定に対応）
- **使用技術:** Python, Pygame
- **デモ動画:** [YouTube（Video Demo）](https://youtu.be/d25EzS6KMro)
- **関連リポジトリ:** [CS50 課題アーカイブ（`cs50-archive`）](https://github.com/kihi-kk/cs50-archive)

---

## Tech Stack（個人開発・学習）

| Category | Technologies |
| --- | --- |
| **Languages** | C++, Python, HTML, CSS, Shell Script |
| **Libraries / Frameworks** | Flask, Pygame, OpenCV, Kinect SDK |
| **Dev Tools / CI** | Git, GitHub, GitHub Actions, uv, Ruff, Pyright, GNU Stow |
| **OS / Environment** | Ubuntu 24.04, Docker / Docker Compose, zsh, tmux, SSH, Tailscale |
| **Hardware** | 自作PC, Kinect, Gainer mini, リレー回路（電子工作） |

---

## Technical Writing ([Qiita](https://qiita.com/kawa-dev))

開発環境の再現性やコード品質管理を中心に、個人で検証・学習した知見をまとめています。

### コード品質・Python開発環境
- [Pythonのフォーマッタ・リンター・型チェッカーの違いと、Ruff + Pyrightの構成](https://qiita.com/kawa-dev/items/3756c059300d3fd7598f)
- [【Ubuntu 24.04 自作PC】uvでローカルPython環境を構築する](https://qiita.com/kawa-dev/items/35f8d310b6b7c5427105)

### コンテナ・Linux開発環境構築
- [【Ubuntu 24.04 自作PC】Docker & Docker Composeで開発環境を構築する](https://qiita.com/kawa-dev/items/5cbc00baff3056b7eec4)
- [~/.ssh/configを書いてSSH接続を1単語にする最小設定](https://qiita.com/kawa-dev/items/ed2249ad377fc3f45a43)
- [隣の部屋の開発用デスクトップPCにSSHしてノートPCからソファで開発する](https://qiita.com/kawa-dev/items/a421f129fd3ee6cd805d)
- [[環境構築] Ubuntu 24.04でbashからzshに乗り換える](https://qiita.com/kawa-dev/items/9aca7baa620bfc752596)

### Git / GitHub運用
- [「入門」個人開発のGitHub最小構成](https://qiita.com/kawa-dev/items/adb272a3c666a73917aa)
- [【入門】Git・GitHubの初期設定と、エンジニアのポートフォリオ（草）](https://qiita.com/kawa-dev/items/9cca059ecdf78b754a56)
