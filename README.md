# Tuong Tac FB - Giao diện tương tác Facebook

Một giao diện web hiện đại và responsive cho ứng dụng tương tác Facebook tự động, được thiết kế dựa trên Figma prototype.

## 🚀 Tính năng

### Thiết kế hiện đại
- **Responsive Design**: Tương thích với mọi thiết bị (desktop, tablet, mobile)
- **Modern UI/UX**: Giao diện đẹp mắt với animations mượt mà
- **Facebook Theme**: Sử dụng màu sắc và thiết kế phù hợp với Facebook

### Tương tác
- **Smooth Scrolling**: Cuộn mượt mà giữa các section
- **Hover Effects**: Hiệu ứng hover cho buttons và cards
- **Ripple Effects**: Hiệu ứng gợn sóng khi click buttons
- **Parallax Scrolling**: Hiệu ứng parallax cho hero section

### Animations
- **Fade-in Animations**: Các element xuất hiện với animation
- **Counter Animation**: Số liệu thống kê tăng dần
- **Phone Mockup**: Mockup điện thoại với Facebook app
- **Interactive Elements**: Các element tương tác với user

## 📁 Cấu trúc dự án

```
├── index.html          # File HTML chính
├── styles.css          # File CSS với styling
├── script.js           # File JavaScript với interactions
└── README.md           # Tài liệu dự án
```

## 🎨 Các section chính

### 1. Header
- Logo và navigation menu
- Fixed header với blur effect
- Responsive mobile menu

### 2. Hero Section
- Tiêu đề chính với gradient text
- Mô tả sản phẩm
- Call-to-action buttons
- Phone mockup với Facebook app

### 3. Features Section
- 4 tính năng chính với icons
- Hover effects và animations
- Grid layout responsive

### 4. Stats Section
- Thống kê với counter animation
- Gradient background
- Responsive grid

### 5. CTA Section
- Call-to-action cuối trang
- Background gradient
- Centered layout

### 6. Footer
- Thông tin công ty
- Links navigation
- Social media links

## 🛠️ Công nghệ sử dụng

- **HTML5**: Semantic markup
- **CSS3**: Modern styling với Flexbox và Grid
- **JavaScript (ES6+)**: Interactive features
- **Font Awesome**: Icons
- **Google Fonts**: Inter font family

## 📱 Responsive Breakpoints

- **Desktop**: > 768px
- **Tablet**: 768px - 480px
- **Mobile**: < 480px

## 🎯 Tính năng JavaScript

### Smooth Scrolling
```javascript
// Smooth scroll cho navigation links
navLinks.forEach(link => {
    link.addEventListener('click', function(e) {
        e.preventDefault();
        const targetSection = document.querySelector(this.getAttribute('href'));
        targetSection.scrollIntoView({ behavior: 'smooth' });
    });
});
```

### Intersection Observer
```javascript
// Animation cho elements khi scroll
const observer = new IntersectionObserver(function(entries) {
    entries.forEach(entry => {
        if (entry.isIntersecting) {
            entry.target.style.opacity = '1';
            entry.target.style.transform = 'translateY(0)';
        }
    });
});
```

### Counter Animation
```javascript
// Animate số liệu thống kê
const timer = setInterval(() => {
    current += increment;
    if (current >= target) {
        current = target;
        clearInterval(timer);
    }
    stat.textContent = Math.floor(current) + suffix;
}, 30);
```

## 🎨 CSS Features

### Modern Layout
- CSS Grid và Flexbox
- Responsive design
- Mobile-first approach

### Animations
- Keyframe animations
- CSS transitions
- Transform effects

### Visual Effects
- Box shadows
- Gradients
- Blur effects
- Border radius

## 🚀 Cách sử dụng

1. **Clone hoặc download** các file về máy
2. **Mở file `index.html`** trong trình duyệt
3. **Hoặc chạy local server**:
   ```bash
   # Sử dụng Python
   python -m http.server 8000
   
   # Sử dụng Node.js
   npx serve .
   ```

## 📝 Tùy chỉnh

### Thay đổi màu sắc
Trong file `styles.css`, tìm và thay đổi các biến màu:
```css
/* Facebook Blue */
--primary-color: #1877f2;
--secondary-color: #0d6efd;
```

### Thay đổi nội dung
Chỉnh sửa nội dung trong file `index.html`:
- Tiêu đề và mô tả
- Tính năng và thống kê
- Links và thông tin liên hệ

### Thêm animations
Thêm CSS animations trong `styles.css`:
```css
@keyframes yourAnimation {
    from { /* initial state */ }
    to { /* final state */ }
}
```

## 🔧 Browser Support

- ✅ Chrome (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)
- ✅ Mobile browsers

## 📄 License

Dự án này được tạo ra cho mục đích học tập và demo. Bạn có thể sử dụng tự do cho các dự án cá nhân.

## 🤝 Đóng góp

Nếu bạn muốn đóng góp cho dự án:
1. Fork repository
2. Tạo feature branch
3. Commit changes
4. Push to branch
5. Tạo Pull Request

## 📞 Liên hệ

Nếu có câu hỏi hoặc góp ý, vui lòng liên hệ qua:
- Email: [your-email@example.com]
- GitHub: [your-github-username]

---

**Made with ❤️ for Facebook interaction automation**