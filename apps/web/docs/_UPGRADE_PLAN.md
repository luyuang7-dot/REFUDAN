# 前端交互体验升级计划 (REFUDAN web)

## 方针（确认済み）
- framer-motion を追加（アニメ素材3件の前提）
- 现行の青系パレット / フレーム枠 / Space Grotesk を维持し、素材の「交互作用」だけ取���込む
- Dock メニューは workspace 下部の固定ドックとして新设

## 素材 → 适用先マッピング
1. 登陆、注册页设计.txt (AuthForm)       → /login・/register を刷新（タブ切替・パスワード强度・表示切替・段階アニメ）
2. 菜单设计.txt (Dock)                    → workspace 下部固定ドック（role別主要导线）
3. 重要按钮の効果.txt (ParticleButton)    → 重要CTA（登录/创建/开始提取/发起A2A等）にパーティクル効果
4. 用户详情与头像切换.txt (AvatarPicker)  → 头像切替（localStorage保存）+ topbar 表示

## 実装ステップ
### Phase 0: 基盤
- apps/web/package.json に framer-motion 追加 → install
- globals.css に素材用の keyframes（fade-in / slide-in / dock）と .dock 系ユーティリティ追加
- lib/avatars.tsx: SVG アバターセット + useAvatar フック（localStorage）

### Phase 1: 认证页刷新（素材1）
- components/auth-forms.tsx を全面改修：青系トークンで AuthForm 相当のUXへ
  - login/signup タブ、パスワード表示切替、强度インジケータ、リアルタイム検証
  - 既存 /api/auth/login・/register の呼び出しは维持
- login/page.tsx・register/page.tsx の aside を微调整（新フォームに合わせる）

### Phase 2: Dock メニュー（素材2）
- components/ui/dock.tsx: framer-motion 版 Dock（青系トークン化）
- components/workspace-dock.tsx: role別ナビ項目 + アイコン、现在地ハイライト
- WorkspaceShell 下部に固定配置。既存トップの「导航」ドロップダウンは残す（补助）

### Phase 3: パーティクルボタン（素材3）
- components/ui/particle-button.tsx: 既存 Button 上に framer-motion パーティクル
- 主要CTAへ适用（登录/创建账号/开始提取/发起A2A/进入広场 等 数箇所）

### Phase 4: 头像切替（素材4）
- components/avatar-picker.tsx: 青系トークンの AvatarPicker（回転アニメ）
- WorkspaceShell topbar のユーザーチップを头像付きに。クリックでピッカー（popover/dialog）
- 选択は useAvatar 経由で localStorage 保存・全画面反映

### Phase 5: 検証
- pnpm/npm build（next-safe 経由）で型・ビルド确认
- 主要ページ目视（可能なら dev ログ）

## 非目标 / 留意
- バックエンド schema 変更なし（头像は表示设定のみ）
- 既存 API・认证フロー・ルーティングは変更しない
- 大規模レイアウト再编はせず、交互作用の底上げに集中
