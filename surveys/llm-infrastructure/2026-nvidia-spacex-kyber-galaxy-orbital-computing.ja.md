**日本語** | [English](2026-nvidia-spacex-kyber-galaxy-orbital-computing.md)

# NVIDIAとSpaceXの軌道上計算基盤Kyber Galaxy

## 概要

- NVIDIAとSpaceXは低軌道データセンター向けに、Vera Rubin NVL72を小型化したKyber Galaxyを共同設計。
- NVIDIAの発表と技術解説はRubin GPU 72基・Vera CPU 36基としている。記事のCPU数は32基で、資料間に差がある。
- 打ち上げは2027年の計画。NVIDIAが示す衛星当たり最大3.6エクサFLOPSはNVFP4推論の設計上の値。

## 実務向け6行

- 発表、打ち上げ、軌道上の稼働実績を別々の節目として追う。
- CPU数など資料間で異なる仕様は、値と出典を併記する。
- 演算性能を比較する際は、数値精度と衛星当たりの集計範囲を確認する。
- 太陽光発電と放熱器の設計を、軌道上での連続稼働条件と照合する。
- 放射線耐性や一過性エラーからの回復について実機の検証結果を確認する。
- 地上処理との比較では、センサーから処理・通信・配信までの時間と費用を測る。

## 書誌・確認範囲

- The Next Platform、2026-12-02 UTC。2026-12-04 JSTに記事をNVIDIAの発表、技術解説、基調講演報告と照合。軌道上の稼働や性能は独立に確認していない。
- [The Next Platformの報道](https://www.nextplatform.com/compute/2026/12/02/nvidia-partners-with-spacex-to-launch-datacenters-into-space/5313880)
- [NVIDIAの公式発表](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Launches-Vera-Rubin-NVL72-Space-Computing-Platform-in-Partnership-With-SpaceX/default.aspx)
- [NVIDIAの技術解説](https://developer.nvidia.com/blog/nvidia-space-computing-platform-expands-computing-in-orbit-and-accelerates-geospatial-agents)
- [NVIDIAの基調講演報告](https://blogs.nvidia.com/blog/ian-buck-gtc-dc-26/)

## 結果・発表の読み方

記事とNVIDIA文書は72 Rubin GPUで一致する。Vera CPU数は記事の32基とNVIDIAの36基で異なるため、設計値として公式資料の数を採用した。NVIDIAは太陽電池、液冷ループ、展開式放熱器を説明している。

## 関連ノート

[地球観測エージェント向けのNVIDIA GeoNeMo](2026-nvidia-geonemo-earth-observation.ja.md)
