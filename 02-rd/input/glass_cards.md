# 🛡️ Thẻ Kính Lồng Nền (Glass Card Presets)

Tài liệu này chứa mã nguồn Tailwind CSS mẫu cho các thẻ lồng kính (Glass Containers) với các cấp độ hiển thị khác nhau.

---

## 1. Thẻ Kính Cơ Bản (Base Glass Card)

Nền kính mỏng 3% mờ đục và làm nhòe nền xung quanh, phù hợp cho các layout tĩnh.

```html
<div class="bg-white/[0.03] backdrop-blur-md border border-white/10 rounded-2xl p-6 shadow-glassInner text-slate-200">
  <h3 class="font-orbitron text-lg font-bold text-white mb-2">Thẻ Kính Cơ Bản</h3>
  <p class="font-outfit text-sm text-slate-400">
    Nền kính mỏng 3% mờ đục và làm nhòe nền xung quanh.
  </p>
</div>
```

---

## 2. Thẻ Kính Tương Tác (Interactive Glass Card)

Tự động tăng độ sáng mờ đục và tỏa ánh hào quang tím neon khi di chuột qua.

```html
<div class="bg-white/[0.03] backdrop-blur-md border border-white/10 rounded-2xl p-6 shadow-glassInner text-slate-200 cursor-pointer hover:bg-white/[0.06] hover:border-purple-500/40 hover:shadow-neonPurple transition-all duration-200">
  <h3 class="font-orbitron text-lg font-bold text-white mb-2">Thẻ Tương Tác</h3>
  <p class="font-outfit text-sm text-slate-400">
    Rực sáng ánh tím neon rực rỡ khi di chuột qua.
  </p>
</div>
```
