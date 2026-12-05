# 実写 PBR テクスチャ & CC0 HDRI 差し替えスロット

このフォルダおよび `public/assets/hdri/` に画像を配置すると、ビルド設定 (`vite.config.ts`) により自動でマニフェストが更新され、シーンへ適用されます（未配置時は高精細プロシージャル質感＋物理ベース環境マップへ自動フォールバックします）。

## 1. 地面・建物実写 PBR スロット (`public/assets/textures/pbr/`)
対応拡張子: `.jpg`, `.jpeg`, `.png`, `.webp`

- `asphalt_albedo.*` / `asphalt_normal.*` / `asphalt_roughness.*` — 車道アスファルト実写 PBR
- `sidewalk_albedo.*` / `sidewalk_normal.*` / `sidewalk_roughness.*` — 歩道インターロッキング実写 PBR
- `facade_office.*` — オフィスビル外壁（`patternMode == 0`）
- `facade_mansion.*` — マンション外壁（`patternMode == 1`）
- `facade_zakkyo.*` — 雑居ビル・商業店舗外壁（`patternMode == 2, 3`）

## 2. Poly Haven CC0 HDRI スロット (`public/assets/hdri/`)
Poly Haven (`https://polyhaven.com/hdris`, 1k/2k `.hdr`) 等から以下のファイル名で配置すると、時間帯別のリアルタイム IBL 反射へ即反映されます：
- `clear_day.hdr` (F3 快晴用)
- `golden_hour.hdr` (F1 夕暮れ用)
- `rainy_night.hdr` (F2 夜の雨上がり用)

## 3. Mapillary 実測標識・都市設備（任意）
無料の Mapillary Client Token (`https://www.mapillary.com/dashboard/developers`) を取得して以下を実行すると `public/assets/kokura_mapillary.json` が生成され、標識や電柱・消火栓が実測座標で配置されます：
```powershell
$env:MAPILLARY_ACCESS_TOKEN="MLY|YOUR_TOKEN"
node scripts/fetch-mapillary-features.mjs
```
