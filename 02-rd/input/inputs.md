# 📡 Ô Nhập Liệu Thủy Tinh (Glass Form Inputs Presets)

Tài liệu này chứa mã nguồn Tailwind CSS mẫu cho các ô nhập liệu lồng kính tích hợp nhãn nổi tương tác (floating labels).

---

## 1. Mẫu Code HTML & Tailwind CSS

```html
<div class="relative">
  <input 
    type="text" 
    id="username" 
    placeholder=" " 
    class="peer w-full px-4 py-3 bg-white/[0.02] border border-white/15 rounded-xl text-white font-outfit focus:outline-none focus:border-purple-500 focus:bg-white/[0.05] focus:shadow-neonPurple transition-all duration-200" 
  />
  <label 
    for="username" 
    class="absolute left-4 top-3.5 text-slate-500 font-outfit text-sm pointer-events-none transform -translate-y-0 scale-100 peer-placeholder-shown:-translate-y-0 peer-placeholder-shown:scale-100 peer-focus:-translate-y-7 peer-focus:scale-85 peer-focus:text-purple-400 transition-all duration-200"
  >
    Tên tài khoản
  </label>
</div>
```

---

## 2. Giải thích cơ chế hoạt động (UX Flow)

*   `peer`: Cho phép các phần tử anh em (sibling - ở đây là thẻ `label`) thay đổi kiểu dáng dựa trên trạng thái của ô `input`.
*   `placeholder=" "`: Một khoảng trắng giả lập để trigger bộ chọn CSS `:placeholder-shown` khi ô nhập liệu trống.
*   `peer-focus:-translate-y-7`: Đưa nhãn chữ bay lên phía trên viền kính khi người dùng đang nhập liệu hoặc chọn ô.
*   `peer-focus:text-purple-400`: Đổi màu nhãn sang màu tím neon để tạo độ phản hồi trực quan tốt nhất.
