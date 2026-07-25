# 🎨 Cấu Hình Tailwind CSS & Fonts (Liquidglass Theme)

Tài liệu này hướng dẫn cách cài đặt phông chữ retro-future và cấu hình mở rộng Tailwind CSS Tokens để hỗ trợ giao diện phong cách **Liquidglass**.

---

## 1. Nạp Font chữ (Google Fonts Imports)

Cấu hình nạp các phông chữ Retro-Future trong Next.js `@import` trong file CSS toàn cục (`globals.css`) hoặc thông qua `next/font/google`:

*   **Press Start 2P** (Heading Arcade): 
    ```css
    @import url('https://fonts.googleapis.com/css2?family=Press+Start+2P&display=swap');
    ```
*   **Orbitron** (Subheading / Tech metrics): 
    ```css
    @import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700&display=swap');
    ```
*   **Outfit** (Body text): 
    ```css
    @import url('https://fonts.googleapis.com/css2?family=Outfit:wght@300;400;600&display=swap');
    ```

---

## 2. Cấu hình Tailwind CSS Extended Tokens (`tailwind.config.ts`)

File cấu hình này mở rộng các biến CSS có sẵn của Tailwind để hỗ trợ các class lồng kính và đổ bóng phản xạ ánh sáng (neon):

```typescript
import type { Config } from 'tailwindcss'

const config: Config = {
  content: [
    './src/**/*.{js,ts,jsx,tsx,mdx}',
  ],
  theme: {
    extend: {
      fontFamily: {
        pressStart: ['"Press Start 2P"', 'monospace'],
        orbitron: ['"Orbitron"', 'sans-serif'],
        outfit: ['"Outfit"', 'sans-serif'],
      },
      colors: {
        // Tông màu tối sâu thẳm của retro-dark
        retroDark: '#0F0F23',
        retroBlack: '#070714',
        // Màu sắc chủ đạo phát sáng
        retroPurple: '#7C3AED',
        retroRose: '#F43F5E',
      },
      backdropBlur: {
        xs: '2px',
        md: '12px',
        lg: '24px',
      },
      boxShadow: {
        // Đổ bóng neon cho nút và viền
        neonPurple: '0 0 15px rgba(124, 58, 237, 0.3)',
        neonRose: '0 0 15px rgba(244, 63, 94, 0.45)',
        // Bóng đổ viền trong tạo cảm giác nổi 3D của tấm kính
        glassInner: 'inset 0 1px 1px rgba(255, 255, 255, 0.1)',
      }
    },
  },
  plugins: [],
}
export default config
```
