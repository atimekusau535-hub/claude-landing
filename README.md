# Claude Landing Page — Design Study

Anthropic「Claude」をテーマにしたランディングページのデザイン習作です。
単一HTMLファイルで、WebGL2の流体シミュレーション(墨)とスクロール演出を実装しています。

> **Note**: This is an unofficial design exercise and is not affiliated with Anthropic.
> 本ページは非公式のデザイン習作であり、Anthropic社とは関係ありません。

- 墨がヒーローの見出し「思考を、読める形に。」を自筆する WebGL2 流体シム(curl-noise、Three.js不使用)
- The Flood: インクが画面を飲み込み、昼→夜にページ全体が反転するスクロール演出
- GSAP ScrollTrigger + Lenis / しっぽり明朝 B1 × Fraunces
- reduced-motion・WebGL非対応・CDN遮断すべてに静的フォールバック
