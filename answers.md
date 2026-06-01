## Tier 0 — Component đầu tiên

### Bài 0.1

#### 1. File `.jsx` khác gì file `.js`?

* **Về mặt cú pháp:** File `.js` (JavaScript thuần) thông thường chỉ chứa mã logic điều khiển. Trong khi đó, file `.jsx` (JavaScript XML) là một cú pháp mở rộng đặc trưng của React, cho phép chúng ta viết trực tiếp các thẻ giao diện giống hệt HTML (`<div>`, `<h1>`, `<ul>`...) lồng vào bên trong mã JavaScript một cách trực quan.
* **Về mặt biên dịch:** Trình duyệt web không thể đọc và hiểu trực tiếp file `.jsx`. Khi ứng dụng chạy, công cụ build (nhũ Vite/ESBuild) sẽ tự động biên dịch (compile) các thẻ HTML giả lập này về dạng các hàm JavaScript thuần (`React.createElement()`) trước khi gửi xuống trình duyệt.
* **Quy ước lập trình:** Việc sử dụng đuôi `.jsx` giúp các công cụ lập trình (nhũ VS Code) và lập trình viên nhận biết được ngay file nào có chứa giao diện (UI) để kích hoạt các tính năng gợi ý mã (IntelliSense) chính xác hơn.

---

#### 2. Tại sao phải `export default App;`?

* Trong kiến trúc mô-đun của JavaScript (ES Modules), mỗi file được coi là một "ốc đảo" khép kín. Toàn bộ các biến, hàm hay component viết trong file đó mặc định sẽ được giấu kín, không file nào bên ngoài có thể nhìn thấy hay gọi tới được.
* Câu lệnh `export default App;` dùng để **công khai thành phần đại diện chính** (Component App) của file này ra bên ngoài hệ thống.
* Nhờ dòng này, file chạy chính của dự án (nhũ `main.jsx`) mới có thể thực hiện lệnh `import App from './App.jsx'` để bốc toàn bộ giao diện của Component App đi render (dán) vào cây DOM thực tế trên trình duyệt của người dùng.

---

#### 3. Thử xóa `export default` ➔ Chuyện gì xảy ra?

* **Hiện tượng xảy ra:** Ngay sau khi xóa dòng `export default App;`, ứng dụng sẽ lập tức sập nguồn, màn hình trình duyệt biến thành màu trắng xóa (White Screen).
* **Lỗi hiển thị trong tab Console:** Trình duyệt sẽ báo một lỗi nghiêm trọng dạng: `Uncaught SyntaxError: The requested module '/src/App.jsx' does not provide an export named 'default'`.
* **Nguyên nhân cốt lõi:** File khởi chạy hệ thống (`main.jsx`) vẫn đang giữ lệnh `import App from './App.jsx'`. Khi chúng ta xóa lệnh export đi, `main.jsx` sẽ bị rơi vào trạng thái "yêu cầu tìm hàng nhưng đối tác không giao", dẫn đến việc toàn bộ luồng render giao diện của React bị gãy và dừng hoạt động ngay lập tức.

### Bài 0.2 — JSX là HTML "xịn hơn"

#### 1. Tại sao không được dùng thuộc tính `class` mà phải đổi thành `className` trong JSX?
* **Bản chất của JSX:** JSX không phải là HTML thực sự, bản chất của nó là một cú pháp mở rộng sẽ bị biên dịch ngược về JavaScript thuần.
* **Xung đột từ khóa:** Trong JavaScript, từ khóa `class` là một "từ khóa đặc biệt" (Reserved Keyword) đã được hệ thống chiếm dụng trước để phục vụ cho việc khai báo Lớp (Class-based OOP). 
* **Giải pháp:** Để tránh việc trình duyệt bị hiểu nhầm giữa "Lớp trong lập trình" và "Lớp CSS để định dạng giao diện", React bắt buộc chúng ta phải đổi tên thuộc tính này thành `className`.

---

#### 2. Tại sao các thẻ như `<img>` hoặc `<input>` trong JSX bắt buộc phải có dấu gạch chéo tự đóng (`/>`)?
* **Quy tắc nghiêm ngặt của JSX:** Khác với HTML thuần vốn khá "dễ dãi" (bạn có thể viết thiếu thẻ đóng trình duyệt vẫn cố hiểu được), JSX tuân thủ tuyệt đối theo quy tắc cấu trúc dữ liệu XML (nghiêm ngặt và chặt chẽ).
* **Bắt buộc đóng thẻ:** Trong JSX, mọi phần tử (Element) xuất hiện đều phải được đóng lại một cách tường minh để trình biên dịch có thể xác định chính xác điểm kết thúc của phần tử đó. 
* **Cú pháp tự đóng:** Với các thẻ đơn không có nội dung kẹp ở giữa như `<img>`, `<input>`, `<br>`, `<hr>`, chúng ta không cần viết lặp lại kiểu `<input></input>` mà phải thêm một dấu gạch chéo ở cuối thành `<img />` hoặc `<input />` (gọi là Self-Closing Tag). Nếu thiếu dấu này, toàn bộ dự án sẽ báo lỗi biên dịch ngay lập tức.

---

#### 3. Tại sao thuộc tính `for` trong thẻ `<label>` lại phải đổi thành `htmlFor`?
* **Lý do tương tự `class`:** Thuộc tính `for` trong HTML thuần dùng để liên kết thẻ `<label>` với `id` của một ô `<input>`. Tuy nhiên, trong ngôn ngữ JavaScript, từ khóa `for` cũng là một từ khóa đặc biệt đã được chiếm dụng từ trước để phục vụ cho các vòng lặp (vòng lặp `for`).
* **Giải pháp:** Để không làm rối trí trình biên dịch, React quy ước đổi tên thuộc tính này thành `htmlFor` (viết theo quy tắc Lạc Đà - camelCase) khi viết trong môi trường JSX.

#### Bài 0.2 (Bài 1) — Thực hành viết component UserProfile

```jsx
// JSX (Viết lại từ HTML gốc):
function UserProfile() {
    return (
        <div className="profile">
            <h1>Hồ sơ cá nhân</h1>
            <img src="photo.jpg" alt="Ảnh đại diện" />
            <table>
                <tbody>
                    <tr>
                        <td>Họ tên:</td>
                        <td>Minh</td>
                    </tr>
                    <tr>
                        <td>Email:</td>
                        <td>minh@example.com</td>
                    </tr>
                </tbody>
            </table>
        </div>
    );
}

export default UserProfile;
```
#### Bài 0.2 (Bài 2) — Thực hành viết component ProductInfo

```jsx
// JSX (Viết lại từ HTML gốc):
function ProductInfo() {
    return (
        <div className="product">
            <h2>iPhone 15</h2>
            <p className="price">25.000.000đ</p>
            <ul>
                <li>Màn hình: 6.1 inch</li>
                <li>Camera: 48MP</li>
                <li>Pin: 3349 mAh</li>
            </ul>
            <button>Mua ngay</button>
        </div>
    );
}

export default ProductInfo;
```
## Tier 1 — Hiểu luồng hoạt động của React

### Bài 1.1 — Component render lần đầu

* **Lý do render 1 lần:** Do component `LifecycleDemo` hiện tại chỉ chứa các thẻ giao diện tĩnh, chữ cố định và không có bất kỳ dữ liệu nào thay đổi. Nên khi ứng dụng chạy, React chỉ cần gọi hàm này đúng **1 lần duy nhất** (quá trình Initial Render) để lấy cấu trúc JSX hiển thị lên màn hình là xong nhiệm vụ.
* **Điều kiện để render lại (Re-render):** Component sẽ chỉ được React gọi lại và tính toán lại giao diện khi:
  1. **State thay đổi:** Giá trị biến trạng thái nội bộ (được tạo bởi `useState`) bị cập nhật.
  2. **Props thay đổi:** Dữ liệu từ component cha truyền vào cho nó bị thay đổi.
  3. **Component cha re-render:** Khi component cha chứa nó bị render lại, mặc định component con cũng sẽ bị re-render theo.

### Bài 1.2 — Biến "bình thường" vs useState

* **Khi chạy `BadCounter` (Biến thường):** Khi nhấn nút, giá trị của biến `count` trong bộ nhớ và trên tab Console vẫn tăng lên (`1, 2, 3...`), nhưng con số hiển thị trên giao diện màn hình (UI) vẫn giữ nguyên là `0`.
* **Khi chạy `GoodCounter` (`useState`):** Khi nhấn nút, con số trên giao diện màn hình ngay lập tức nhảy số tăng dần (`1, 2, 3...`) đồng bộ hoàn toàn với mỗi cú click chuột.
* **Số lần log "render" xuất hiện trong Console:** * Với `BadCounter`: Log render chỉ xuất hiện **1 lần duy nhất** lúc mở máy (Initial Render), dù bấm nút bao nhiêu lần đi nữa thì không có thêm log render nào.
  * Với `GoodCounter`: Mỗi lần bấm nút tăng số, log render sẽ **xuất hiện thêm 1 lần** (Bấm 5 lần thì xuất hiện thêm 5 lần re-render).
* **Bản chất cốt lõi:** Biến bình thường (`let count = 0`) khi thay đổi giá trị sẽ không có cơ chế nào để báo cho React biết. Ngược lại, khi dùng `useState`, hàm thay đổi trạng thái (`setCount`) có một đặc quyền tối cao là **ra lệnh cho React ép Component phải chạy lại (Re-render)** để vẽ lại giao diện mới với giá trị vừa cập nhật.
### Bài 1.3 — Luồng hoạt động (Flow)

* **Phân tích vòng lặp hoạt động (React Lifecycle Flow):**
  1. **Khởi tạo ban đầu (Render):** Khi ứng dụng chạy, hàm `FlowDemo()` được gọi lần đầu ➔ Trả về cấu trúc JSX với giá trị `step = 1` ➔ React hiển thị giao diện lên màn hình và in dòng chữ `🔄 Component render!` lần thứ nhất.
  2. **Người dùng tương tác (Trigger):** Khi click vào nút "Bước tiếp theo →", sự kiện `onClick` kích hoạt hàm nặc danh gọi đến `setStep(step + 1)`.
  3. **Kích hoạt Re-render (Update):** Hàm `setStep` thông báo cho React biết trạng thái đã thay đổi. Ngay lập tức, React gọi lại hàm `FlowDemo()` lần thứ hai. Dòng chữ `🔄 Component render!` tiếp tục được in ra trong Console.
  4. **Cập nhật thông minh (Commit):** Ở lần chạy này, giá trị `step` đã là `2`. React lấy ra cấu trúc JSX mới, so sánh với giao diện cũ và **chỉ cập nhật duy nhất** những phần có sự thay đổi trên màn hình (con số bước hiện tại thay đổi từ `1` thành `2` và dòng chữ chuyển từ "Xin chào!" sang "Đang học React").
  5. **Vòng lặp tiếp diễn:** Quá trình này sẽ lặp đi lặp lại liên tục từ bước 2 đến bước 4 mỗi khi người dùng tương tác với các nút bấm trên giao diện.

## Tier 2 — Biến trong JSX (Đưa dữ liệu vào giao diện)

### Bài 2.1 — Hiển thị biến đơn giản

#### (UserProfileBMI.jsx)
```jsx
function UserProfileBMI() {
    // 1. Khai báo thông tin cá nhân
    const ten = "Nguyễn Văn Minh";
    const tuoi = 20;
    const queQuan = "Hà Nội";

    // 2. Tính toán Chào buổi sáng/chiều/tối dựa vào giờ hiện tại
    const gioHienTai = new Date().getHours();
    let loiChao = "Chào buổi tối 🌙";
    if (gioHienTai < 12) {
        loiChao = "Chào buổi sáng ☀️";
    } else if (gioHienTai < 18) {
        loiChao = "Chào buổi chiều ⛅";
    }

    // 3. Tính chỉ số BMI (Công thức: Cân nặng / Chiều cao bình phương)
    const canNangKg = 65;
    const chieuCaoMet = 1.70;
    const chiSoBMI = (canNangKg / (chieuCaoMet * chieuCaoMet)).toFixed(2);

    return (
        <div style={{ padding: "20px", fontFamily: "Arial, sans-serif" }}>
            <h2>{loiChao}</h2>
            
            <fieldset style={{ marginBottom: "15px", padding: "15px" }}>
                <legend>Thông tin cá nhân</legend>
                <p><strong>Họ và tên:</strong> {ten}</p>
                <p><strong>Tuổi:</strong> {tuoi}</p>
                <p><strong>Quê quán:</strong> {queQuan}</p>
            </fieldset>

            <fieldset style={{ padding: "15px" }}>
                <legend>Chỉ số sức khỏe</legend>
                <p><strong>Cân nặng:</strong> {canNangKg} kg</p>
                <p><strong>Chiều cao:</strong> {chieuCaoMet} m</p>
                <p><strong>Chỉ số BMI của bạn:</strong> <span style={{ color: "blue", fontWeight: "bold" }}>{chiSoBMI}</span></p>
                <p><strong>Đánh giá nhanh:</strong> {chiSoBMI < 18.5 ? "Hơi gầy" : chiSoBMI < 23 ? "Bình thường" : "Thừa cân"}</p>
            </fieldset>
        </div>
    );
}

export default UserProfileBMI;

### Bài 2.2 — Conditional Rendering (Hiển thị có điều kiện)

#### 💻 Code giải bài tập Thử thách (SmartStatus.jsx)
```jsx
function SmartStatus() {
    // 1. Trạng thái hoạt động (online/offline)
    const isOnline = true;

    // 2. Trạng thái đăng nhập để hiển thị Menu
    const isLoggedIn = true;

    // 3. Số lượng hàng hóa trong kho
    const stock = 0;

    return (
        <div style={{ padding: "20px", fontFamily: "Arial, sans-serif" }}>
            {/* Thử thách 1: Hiển thị icon trạng thái online/offline */}
            <div style={{ marginBottom: "20px" }}>
                <strong>Trạng thái hệ thống:</strong>{" "}
                {isOnline ? <span>🟢 Đang hoạt động</span> : <span>🔴 Ngoại tuyến</span>}
            </div>

            {/* Thử thách 2: Hiện/ẩn menu dựa vào isLoggedIn */}
            <div style={{ marginBottom: "20px", padding: "10px", background: "#f5f5f5" }}>
                <h3>Thanh điều hướng</h3>
                {isLoggedIn && (
                    <nav>
                        <ul style={{ listStyle: "none", padding: 0, display: "flex", gap: "15px" }}>
                            <li><a href="#profile">Trang cá nhân</a></li>
                            <li><a href="#settings">Cài đặt</a></li>
                            <li><a href="#logout">Đăng xuất</a></li>
                        </ul>
                    </nav>
                )}
                {!isLoggedIn && <button>Đăng nhập ngay</button>}
            </div>

            {/* Thử thách 3: Hiển thị "Hết hàng" khi stock = 0 */}
            <div>
                <h3>Sản phẩm: Tai nghe Bluetooth</h3>
                <p>Số lượng còn lại: {stock}</p>
                {stock === 0 ? (
                    <span style={{ color: "red", fontWeight: "bold", padding: "5px", border: "1px solid red" }}>
                        ❌ Hết hàng
                    </span>
                ) : (
                    <button style={{ background: "green", color: "white" }}>Thêm vào giỏ hàng</button>
                )}
            </div>
        </div>
    );
}

export default SmartStatus;
```
### Bài 2.3 — Render danh sách (List Rendering)

#### (ProductListSummary.jsx)
```jsx
function ProductListSummary() {
    // 1. Khai báo danh sách 5 sản phẩm (Tên, Giá dạng số để dễ tính toán)
    const danhSachSanPham = [
        { id: "sp01", ten: "Ốp lưng iPhone 15", gia: 250000 },
        { id: "sp02", ten: "Sạc dự phòng Anker 20000mAh", gia: 850000 },
        { id: "sp03", ten: "Tai nghe Marshall Major IV", gia: 3500000 },
        { id: "sp04", ten: "Củ sạc nhanh Apple 20W", gia: 550000 },
        { id: "sp05", ten: "Bàn phím cơ Keychron K2", gia: 1850000 }
    ];

    // 2. Tính tổng giá của tất cả các sản phẩm bằng hàm reduce (hoặc dùng vòng lặp)
    const tongTien = danhSachSanPham.reduce((sum, item) => sum + item.gia, 0);

    return (
        <div style={{ padding: "20px", fontFamily: "Arial, sans-serif" }}>
            <h2>Danh sách sản phẩm hiện có</h2>
            <ul style={{ lineHeight: "2" }}>
                {danhSachSanPham.map((sanPham) => {
                    // Kiểm tra nếu giá > 1.000.000đ thì đổi màu chữ thành đỏ
                    const laGiaCao = sanPham.gia > 1000000;
                    
                    return (
                        <li key={sanPham.id}>
                            <span>{sanPham.ten}</span> -{" "}
                            <span style={{ color: laGiaCao ? "red" : "black", fontWeight: laGiaCao ? "bold" : "normal" }}>
                                {sanPham.gia.toLocaleString("vi-VN")}đ
                            </span>
                        </li>
                    );
                })}
            </ul>

            <hr style={{ border: "1px dashed #ccc", margin: "20px 0" }} />

            {/* 3. Hiển thị tổng giá trị giỏ hàng */}
            <div style={{ fontSize: "18px" }}>
                <strong>Tổng giá trị tất cả sản phẩm:</strong>{" "}
                <span style={{ color: "green", fontWeight: "bold" }}>
                    {tongTien.toLocaleString("vi-VN")}đ
                </span>
            </div>
        </div>
    );
}

export default ProductListSummary;
``` 
## Tier 3 — Chia Component (Tư duy tổ chức giao diện)

### Bài 3.1 — Tại sao phải chia?

* **Hệ quả của việc gom tất cả vào một file (Monolithic Component):** Khi dự án phình to, một file chứa toàn bộ giao diện từ Đầu trang (Header), Thân trang (Content) cho đến Chân trang (Footer) có thể dài lên tới hàng trăm, hàng ngàn dòng code. Điều này gây ra cực kỳ nhiều khó khăn: code bị rối, rất khó để tìm và sửa lỗi, các đoạn giao diện giống nhau phải sao chép - dán (copy-paste) lặp đi lặp lại, và khi làm việc nhóm thì nhiều người rất dễ sửa đè code lên nhau gây ra xung đột (Conflict).
* **Lợi ích cốt lõi của việc chia nhỏ Component:**
  1. **Tái sử dụng mã nguồn (Reusability):** Thay vì phải viết đi viết lại cấu trúc thẻ cho từng sản phẩm, ta chỉ cần viết duy nhất một Component `<ProductCard />` rồi gọi nó ra bao nhiêu lần tùy thích.
  2. **Dễ bảo trì và nâng cấp (Maintainability):** Mỗi file chỉ quản lý khoảng 20-30 dòng code tập trung vào một nhiệm vụ duy nhất (Ví dụ: File `Header.jsx` chỉ lo giao diện thanh điều hướng). Khi giao diện lỗi ở đâu, ta chỉ cần tìm đúng file đó để sửa mà không sợ làm ảnh hưởng đến các phần khác.
  3. **Tối ưu hóa làm việc nhóm (Teamwork):** Các thành viên trong đội có thể chia nhau ra: người lo làm component Header, người lo làm component Footer một cách độc lập, không ai đụng chạm vào file của ai, giúp tăng tốc độ hoàn thiện dự án lên rất nhiều lần.
  ### Bài 3.2 — Bài tập chia component

#### Bài 1: Phân tích cấu trúc luồng dữ liệu (Props Flow) giữa Cha và Con

* **Mối quan hệ Cha - Con:** * `App.jsx` đóng vai trò là **Component Cha**. Nơi này nắm giữ mảng dữ liệu gốc `products` chứa thông tin của cả 3 chiếc điện thoại.
  * `ProductCard.jsx` đóng vai trò là **Component Con**. Bản chất của nó giống như một chiếc "khuôn đúc" rỗng, chỉ lo phần định dạng giao diện (CSS, bố cục thẻ HTML) chứ không có dữ liệu cố định nào cả.
* **Cơ chế truyền nhận dữ liệu (`Props`):** * Tại component cha (`App.jsx`), chúng ta dùng hàm `.map()` để duyệt qua từng sản phẩm. Cứ mỗi sản phẩm, cha sẽ gọi một chiếc khuôn `<ProductCard />` và "gửi chuyển phát nhanh" các gói dữ liệu đi kèm bao gồm: `name`, `price`, và `image`.
  * Tại component con (`ProductCard.jsx`), hàm nhận các gói dữ liệu này thông qua tham số đầu vào dạng bóc tách dữ liệu: `function ProductCard({ name, price, image })`. Sau đó, con chỉ việc quăng các biến này vào đúng cặp dấu ngoặc nhọn `{}` trên giao diện để hiển thị ra cho người dùng.
* **Tối ưu hóa mã nguồn:** Nhờ cách tổ chức này, nếu sau này cửa hàng có tăng lên 100 sản phẩm, chúng ta chỉ cần cập nhật thêm data vào mảng `products` ở file cha, còn file con `ProductCard.jsx` vẫn giữ nguyên vẹn 20 dòng code ban đầu mà không cần phải viết thêm một dòng nào, giúp tối ưu hiệu năng và quản lý mã nguồn cực kỳ đỉnh cao.

#### Bài 2
##### Header.jsx
```
function Header() {
    return (
        <header style={{
            background: "#2c3e50",
            color: "white",
            padding: "15px 20px",
            display: "flex",
            justifyContent: "space-between",
            alignItems: "center"
        }}>
            <h1 style={{ margin: 0, fontSize: "20px" }}>Cửa hàng điện thoại</h1>
            <nav>
                <a href="/" style={{ color: "white", marginRight: "15px", textDecoration: "none" }}>Trang chủ</a>
                <a href="/products" style={{ color: "white", marginRight: "15px", textDecoration: "none" }}>Sản phẩm</a>
                <a href="/contact" style={{ color: "white", textDecoration: "none" }}>Liên hệ</a>
            </nav>
        </header>
    );
}

export default Header;
```
##### Footer.jsx
```
function Footer() {
    return (
        <footer style={{
            background: "#f8f9fa",
            color: "#6c757d",
            textAlign: "center",
            padding: "15px",
            marginTop: "30px",
            borderTop: "1px solid #dee2e6"
        }}>
            <p style={{ margin: 0 }}>© 2026 Cửa hàng điện thoại. All rights reserved.</p>
        </footer>
    );
}

export default Footer;
```
##### App.jsx
```
import Header from "./components/Header";
import Footer from "./components/Footer";
import ProductCard from "./components/ProductCard";

function App() {
    const products = [
        { id: 1, name: "iPhone 15", price: "25.000.000", image: "[https://via.placeholder.com/200](https://via.placeholder.com/200)" },
        { id: 2, name: "Samsung S24", price: "22.000.000", image: "[https://via.placeholder.com/200](https://via.placeholder.com/200)" },
        { id: 3, name: "Xiaomi 14", price: "15.000.000", image: "[https://via.placeholder.com/200](https://via.placeholder.com/200)" }
    ];

    return (
        <div style={{ display: "flex", flexDirection: "column", minHeight: "100vh" }}>
            {/* 1. Phần Đầu Trang */}
            <Header />
            
            {/* 2. Phần Thân Trang chứa danh sách sản phẩm */}
            <main style={{ flex: 1, padding: "20px" }}>
                <h2 style={{ textAlign: "center", marginBottom: "20px" }}>Sản phẩm nổi bật</h2>
                <div style={{ display: "flex", justifyContent: "center", flexWrap: "wrap" }}>
                    {products.map(product => (
                        <ProductCard 
                            key={product.id}
                            name={product.name}
                            price={product.price}
                            image={product.image}
                        />
                    ))}
                </div>
            </main>
            
            {/* 3. Phần Chân Trang */}
            <Footer />
        </div>
    );
}

export default App;
```
### Bài 3.3 — Props: Truyền dữ liệu từ cha → con

#### (PropsMaster.jsx)
```jsx
// 1. Component UserCard (Nhận props: name, email, avatar)
function UserCard({ name, email, avatar }) {
    return (
        <div style={{
            border: "1px solid #e0e0e0",
            borderRadius: "10px",
            padding: "15px",
            margin: "10px",
            textAlign: "center",
            boxShadow: "0 2px 5px rgba(0,0,0,0.05)",
            width: "200px"
        }}>
            <img src={avatar} alt={name} style={{ width: "80px", height: "80px", borderRadius: "50%", objectFit: "cover" }} />
            <h3 style={{ margin: "10px 0 5px 0" }}>{name}</h3>
            <p style={{ color: "#7f8c8d", fontSize: "14px", margin: 0 }}>{email}</p>
        </div>
    );
}

// 2. Component PriceTag (Nhận props: originalPrice, salePrice)
function PriceTag({ originalPrice, salePrice }) {
    // Tính số phần trăm giảm giá nếu có salePrice
    const phanTramGiam = salePrice ? Math.round(((originalPrice - salePrice) / originalPrice) * 100) : 0;

    return (
        <div style={{ padding: "10px", fontFamily: "Arial" }}>
            {salePrice ? (
                <div>
                    {/* Nếu có giá sale: Hiện giá mới màu đỏ, giá cũ gạch ngang */}
                    <span style={{ color: "#e74c3c", fontSize: "20px", fontWeight: "bold", marginRight: "10px" }}>
                        {salePrice.toLocaleString("vi-VN")}đ
                    </span>
                    <span style={{ color: "#95a5a6", textDecoration: "line-through", fontSize: "14px" }}>
                        {originalPrice.toLocaleString("vi-VN")}đ
                    </span>
                    <span style={{ marginLeft: "10px", background: "#2ecc71", color: "white", padding: "2px 6px", borderRadius: "4px", fontSize: "12px" }}>
                        -{phanTramGiam}%
                    </span>
                </div>
            ) : (
                /* Nếu không sale: Chỉ hiện giá gốc màu đen */
                <span style={{ color: "#2c3e50", fontSize: "20px", fontWeight: "bold" }}>
                    {originalPrice.toLocaleString("vi-VN")}đ
                </span>
            )}
        </div>
    );
}

// 3. Component Cha lắp ráp và hiển thị 3 UserCard khác nhau
function PropsMaster() {
    return (
        <div style={{ padding: "20px" }}>
            <h2>Thử thách 1 & 3: Danh sách thành viên (UserCard)</h2>
            <div style={{ display: "flex", flexWrap: "wrap" }}>
                <UserCard name="Nguyễn Văn Minh" email="minh@gmail.com" avatar="[https://i.pravatar.cc/150?img=11](https://i.pravatar.cc/150?img=11)" />
                <UserCard name="Trần Thị An" email="an.tt@gmail.com" avatar="[https://i.pravatar.cc/150?img=5](https://i.pravatar.cc/150?img=5)" />
                <UserCard name="Lê Hoàng Linh" email="linhlh@gmail.com" avatar="[https://i.pravatar.cc/150?img=12](https://i.pravatar.cc/150?img=12)" />
            </div>

            <hr style={{ border: "1px dashed #ccc", margin: "30px 0" }} />

            <h2>Thử thách 2: Hiển thị nhãn giá (PriceTag)</h2>
            <div style={{ display: "flex", gap: "30px" }}>
                <div>
                    <p>Sản phẩm A (Đang giảm giá):</p>
                    <PriceTag originalPrice={500000} salePrice={350000} />
                </div>
                <div>
                    <p>Sản phẩm B (Giá gốc, không sale):</p>
                    <PriceTag originalPrice={1200000} />
                </div>
            </div>
        </div>
    );
}

export default PropsMaster;
```
## Tier 4 — useState cơ bản

### Bài 4.1 — useState với số (Đếm)

####  (AdvancedCounter.jsx)
```jsx
import { useState } from "react";

function AdvancedCounter() {
    // Khai báo state lưu trữ số đếm, mặc định ban đầu là 0
    const [count, setCount] = useState(0);

    // Xác định trạng thái âm/dương/bằng không
    let trangThaiSo = "Số không";
    if (count > 0) {
        trangThaiSo = "Số dương 📈";
    } else if (count < 0) {
        trangThaiSo = "Số âm 📉";
    }

    // Xác định màu sắc động dựa vào giá trị của count
    let mauChu = "black";
    if (count > 0) {
        mauChu = "green";
    } else if (count < 0) {
        mauChu = "red";
    }

    return (
        <div style={{ textAlign: "center", padding: "20px", fontFamily: "Arial" }}>
            {/* Hiển thị số đếm kèm màu sắc thay đổi động */}
            <h2>
                Bộ đếm:{" "}
                <span style={{ color: mauChu, fontSize: "32px", fontWeight: "bold" }}>
                    {count}
                </span>
            </h2>

            {/* Thử thách: Hiển thị trạng thái số */}
            <p style={{ fontSize: "18px", fontStyle: "italic" }}>
                Trạng thái: <strong>{trangThaiSo}</strong>
            </p>

            <div style={{ display: "flex", gap: "10px", justifyContent: "center", marginTop: "20px" }}>
                <button onClick={() => setCount(count + 1)} style={{ padding: "8px 15px" }}>
                    Tăng (+1)
                </button>
                
                {/* Thử thách: Thêm nút Tăng 5 */}
                <button onClick={() => setCount(count + 5)} style={{ padding: "8px 15px", background: "#2ecc71", color: "white", border: "none", borderRadius: "4px" }}>
                    Tăng (+5)
                </button>

                <button onClick={() => setCount(count - 1)} style={{ padding: "8px 15px" }}>
                    Giảm (-1)
                </button>

                <button onClick={() => setCount(count * 2)} style={{ padding: "8px 15px" }}>
                    Nhân đôi
                </button>

                <button onClick={() => setCount(0)} style={{ padding: "8px 15px", background: "#7f8c8d", color: "white", border: "none", borderRadius: "4px" }}>
                    Reset
                </button>
            </div>
        </div>
    );
}

export default AdvancedCounter;
```
### Bài 4.2 — useState với chuỗi (Input)

#### (SmartForm.jsx)
```jsx
import { useState } from "react";

function SmartForm() {
    // 1. State quản lý ô nhập Tên và đếm ký tự
    const [name, setName] = useState("");

    // 2. State quản lý ô nhập Email và validate ký tự "@"
    const [email, setEmail] = useState("");
    const laEmailHopLe = email.includes("@");

    // 3. State quản lý ô nhập Mật khẩu và trạng thái Ẩn/Hiện
    const [password, setPassword] = useState("");
    const [hienMatKhau, setHienMatKhau] = useState(false);

    return (
        <div style={{ padding: "20px", fontFamily: "Arial, sans-serif", maxWidth: "400px" }}>
            <h2>Form đăng ký thông tin nâng cao</h2>
            
            {/* Thử thách 1: Ô nhập tên và Đếm số ký tự (X/100) */}
            <div style={{ marginBottom: "15px" }}>
                <label style={{ display: "block", marginBottom: "5px" }}>Họ và tên:</label>
                <input 
                    type="text"
                    value={name}
                    onChange={(e) => setName(e.target.value.slice(0, 100))} // Giới hạn tối đa 100 ký tự
                    placeholder="Nhập tên..."
                    style={{ width: "100%", padding: "8px", boxSizing: "border-box" }}
                />
                <div style={{ textAlign: "right", fontSize: "12px", color: name.length >= 100 ? "red" : "#7f8c8d", marginTop: "4px" }}>
                    {name.length}/100 ký tự
                </div>
            </div>

            {/* Thử thách 2: Ô nhập Email và kiểm tra tính hợp lệ (Realtime Validation) */}
            <div style={{ marginBottom: "15px" }}>
                <label style={{ display: "block", marginBottom: "5px" }}>Địa chỉ Email:</label>
                <input 
                    type="text"
                    value={email}
                    onChange={(e) => setEmail(e.target.value)}
                    placeholder="Nhập email..."
                    style={{ width: "100%", padding: "8px", boxSizing: "border-box" }}
                />
                {email && (
                    <div style={{ fontSize: "13px", marginTop: "5px", fontWeight: "bold", color: laEmailHopLe ? "green" : "red" }}>
                        {laEmailHopLe ? "✅ Email hợp lệ" : "❌ Email không hợp lệ (Thiếu ký tự @)"}
                    </div>
                )}
            </div>

            {/* Thử thách 3: Ô nhập mật khẩu với nút Ẩn/Hiện */}
            <div style={{ marginBottom: "20px" }}>
                <label style={{ display: "block", marginBottom: "5px" }}>Mật khẩu:</label>
                <div style={{ display: "flex", gap: "5px" }}>
                    <input 
                        type={hienMatKhau ? "text" : "password"} // Thay đổi type động dựa vào state boolean
                        value={password}
                        onChange={(e) => setPassword(e.target.value)}
                        placeholder="Nhập mật khẩu..."
                        style={{ flex: 1, padding: "8px" }}
                    />
                    <button 
                        type="button"
                        onClick={() => setHienMatKhau(!hienMatKhau)} // Đảo trạng thái true/false
                        style={{ padding: "8px 12px", cursor: "pointer" }}
                    >
                        {hienMatKhau ? "👁️ Ẩn" : "👁️ Hiện"}
                    </button>
                </div>
            </div>

            {/* Tóm tắt thông tin đã nhập */}
            <fieldset style={{ padding: "15px", background: "#f9f9f9", borderRadius: "6px" }}>
```
### Bài 4.3 — useState với boolean (Toggle)

#### (ToggleMaster.jsx)
```jsx
import { useState } from "react";

function ToggleMaster() {
    // Thử thách 1: Ẩn/Hiện mật khẩu
    const [isPasswordVisible, setIsPasswordVisible] = useState(false);
    const [password, setPassword] = useState("");

    // Thử thách 2: Accordion (Đóng/Mở nội dung câu hỏi)
    const [isAccordionOpen, setIsAccordionOpen] = useState(false);

    // Thử thách 3: Bật/Tắt bóng đèn
    const [isLightOn, setIsLightOn] = useState(false);

    return (
        <div style={{ padding: "20px", fontFamily: "Arial, sans-serif", maxWidth: "500px", margin: "0 auto" }}>
            <h2>Thử thách useState với Boolean (Toggle)</h2>
            <hr />

            {/* Thử thách 1: Ẩn/Hiện mật khẩu */}
            <div style={{ marginBottom: "25px" }}>
                <h4>1. Ô nhập mật khẩu bảo mật</h4>
                <div style={{ display: "flex", gap: "5px" }}>
                    <input 
                        type={isPasswordVisible ? "text" : "password"} 
                        value={password}
                        onChange={(e) => setPassword(e.target.value)}
                        placeholder="Nhập mật khẩu..."
                        style={{ flex: 1, padding: "8px" }}
                    />
                    <button onClick={() => setIsPasswordVisible(!isPasswordVisible)} style={{ cursor: "pointer" }}>
                        {isPasswordVisible ? "🙈 Ẩn" : "👁️ Hiện"}
                    </button>
                </div>
            </div>

            {/* Thử thách 2: Accordion (Click tiêu đề để mở/đóng) */}
            <div style={{ marginBottom: "25px" }}>
                <h4>2. Accordion Component (FAQ)</h4>
                <div 
                    onClick={() => setIsAccordionOpen(!isAccordionOpen)}
                    style={{
                        background: "#f1f2f6",
                        padding: "12px",
                        cursor: "pointer",
                        display: "flex",
                        justifyContent: "space-between",
                        alignItems: "center",
                        fontWeight: "bold",
                        border: "1px solid #ced6e0",
                        borderRadius: "4px"
                    }}
                >
                    <span>Học React có khó không bác?</span>
                    <span>{isAccordionOpen ? "▲" : "▼"}</span>
                </div>
                {isAccordionOpen && (
                    <div style={{ padding: "12px", border: "1px solid #ced6e0", borderTop: "none", background: "#fff", lineHeight: "1.5" }}>
                        Không khó đâu bác ơi! Cứ đi từng bước từ Tier 1 đến Tier 4 cùng tôi, hiểu rõ bản chất luồng dữ liệu là bao ngon lành cành đào nhé!
                    </div>
                )}
            </div>

            {/* Thử thách 3: Bật/Tắt bóng đèn với hiệu ứng màu sắc */}
            <div style={{ marginBottom: "25px", textAlign: "center", padding: "15px", background: isLightOn ? "#fef9e7" : "#f4f6f7", borderRadius: "8px" }}>
                <h4>3. Công tắc bóng đèn thông minh</h4>
                <div style={{ fontSize: "
```
### Bài 4.4 — Kết hợp nhiều useState

#### (SuperFormValidation.jsx)
```jsx
import { useState } from "react";

function SuperFormValidation() {
    // Khai báo các state độc lập để quản lý từng ô nhập liệu
    const [name, setName] = useState("");
    const [email, setEmail] = useState(""); // Thử thách 1: Thêm trường Email
    const [age, setAge] = useState("");
    const [isStudent, setIsStudent] = useState(false);
    const [submitted, setSubmitted] = useState(false);
    
    // Khai báo state lưu lỗi để hiển thị ra màn hình cho người dùng biết
    const [error, setError] = useState("");

    function handleSubmit() {
        // Kiểm tra xem đã điền đầy đủ các trường chưa
        if (name.trim() === "" || email.trim() === "" || age === "") {
            setError("⚠️ Vui lòng nhập đầy đủ thông tin, không được bỏ trống!");
            return;
        }

        // Thử thách 2: Validate tuổi phải lớn hơn 0 và nhỏ hơn 100
        const tuoiSo = Number(age);
        if (tuoiSo <= 0 || tuoiSo >= 100) {
            setError("⚠️ Tuổi nhập vào không hợp lệ! Tuổi phải lớn hơn 0 và nhỏ hơn 100.");
            return;
        }

        // Kiểm tra nhanh định dạng email đơn giản
        if (!email.includes("@")) {
            setError("⚠️ Định dạng email không đúng (Thiếu ký tự @).");
            return;
        }

        // Nếu tất cả điều kiện đều thỏa mãn, xóa lỗi và chuyển trạng thái thành công
        setError("");
        setSubmitted(true);
    }
    
    function handleReset() {
        setName("");
        setEmail("");
        setAge("");
        setIsStudent(false);
        setSubmitted(false);
        setError("");
    }
    
    return (
        <div style={{ padding: "20px", fontFamily: "Arial, sans-serif", maxWidth: "400px" }}>
            <h2>Form đăng ký thành viên nâng cao</h2>
            
            {/* Thử thách 3: Hiển thị lời chào realtime ngay khi người dùng gõ tên */}
            {name.trim() && (
                <p style={{ color: "#3498db", fontWeight: "bold", fontSize: "16px" }}>
                    👋 Xin chào: {name}!
                </p>
            )}

            {!submitted ? (
                <div>
                    {/* Hiển thị thông báo lỗi tập trung nếu có */}
                    {error && (
                        <div style={{ color: "red", background: "#fdf2f2", padding: "10px", borderRadius: "4px", marginBottom: "15px", fontSize: "14px", border: "1px solid red" }}>
                            {error}
                        </div>
                    )}

                    <div style={{ marginBottom: "10px" }}>
                        <label style={{ display: "block", marginBottom: "4px" }}>Họ và tên: </label>
                        <input 
                            value={name}
                            onChange={(e) => setName(e.target.value)}
                            style={{ width: "100%", padding: "6px" }}
                        />
                    </div>
                    
                    {/* Thử thách 1: Giao diện ô nhập Email */}
                    <div style={{ marginBottom: "10px" }}>
                        <label style={{ display: "block", marginBottom: "4px" }}>Địa chỉ Email: </label>
                        <input 
                            type="email"
                            value={email}
                            onChange={(e) => setEmail(e.target.value)}
                            style={{ width: "100%", padding: "6px" }}
                            placeholder="example@gmail.com"
                        />
                    </div>
                    
                    <div style={{ marginBottom: "10px" }}>
                        <label style={{ display: "block", marginBottom: "4px" }}>Tuổi: </label>
                        <input 
                            type="number"
                            value={age}
                            onChange={(e) => setAge(e.target.value)}
                            style={{ width: "100%", padding: "6px" }}
                        />
                    </div>
                    
                    <div style={{ marginBottom: "15px" }}>
                        <label style={{ cursor: "pointer" }}>
                            <input 
                                type="checkbox"
                                checked={isStudent}
                                onChange={(e) => setIsStudent(e.target.checked)}
                                style={{ marginRight: "6px" }}
                            />
                            Là sinh viên
                        </label>
                    </div>
                    
                    <button onClick={handleSubmit} style={{ padding: "8px 16px", background: "#3498db", color: "white", border: "none", borderRadius: "4px", cursor: "pointer", fontWeight: "bold" }}>
                        Đăng ký ngay
                    </button>
                </div>
            ) : (
                /* Giao diện khi đăng ký thành công */
                <div style={{ background: "#d4edda", color: "#155724", padding: "15px", borderRadius: "4px", border: "1px solid #c3e6cb" }}>
                    <h3>🎉 Đăng ký thành công!</h3>
                    <p><strong>Tên:</strong> {name}</p>
                    <p><strong>Email:</strong> {email}</p>
                    <p><strong>Tuổi:</strong> {age}</p>
                    <p><strong>Sinh viên:</strong> {isStudent ? "Có" : "Không"}</p>
                    <button onClick={handleReset} style={{ marginTop: "10px", padding: "6px 12px", background: "#155724", color: "white", border: "none", borderRadius: "4px", cursor: "pointer" }}>
                        Đăng ký lại
                    </button>
                </div>
            )}
        </div>
    );
}

export default SuperFormValidation;
```
## Tier 5 — Events cơ bản

### Bài 5.1 — Click Events

#### (EventPlayground.jsx)
```jsx
import { useState } from "react";

function EventPlayground() {
    // 1. State quản lý màu sắc ngẫu nhiên của hộp div
    const [bgColor, setBgColor] = useState("#3498db");

    // 2. State đếm số lần click riêng biệt cho 2 nút khác nhau
    const [btn1Count, setBtn1Count] = useState(0);
    const [btn2Count, setBtn2Count] = useState(0);

    // 3. State quản lý nút Like toggle ❤️/🤍
    const [isLiked, setIsLiked] = useState(false);

    // Hàm xử lý đổi màu ngẫu nhiên (Thử thách 1)
    function handleRandomColor() {
        const cacChuSo = "0123456789ABCDEF";
        let mauMoi = "#";
        for (let i = 0; i < 6; i++) {
            mauMoi += cacChuSo[Math.floor(Math.random() * 16)];
        }
        setBgColor(mauMoi);
    }

    return (
        <div style={{ padding: "20px", fontFamily: "Arial, sans-serif", maxWidth: "500px" }}>
            <h2>Thử thách Xử lý Sự kiện Click (Click Events)</h2>
            <hr />

            {/* Thử thách 1: Đổi màu ngẫu nhiên cho div */}
            <div style={{ marginBottom: "25px" }}>
                <h4>1. Hộp màu ma thuật</h4>
                <div style={{
                    width: "100%",
                    height: "100px",
                    backgroundColor: bgColor,
                    borderRadius: "8px",
                    display: "flex",
                    justifyContent: "center",
                    alignItems: "center",
                    color: "white",
                    fontWeight: "bold",
                    textShadow: "1px 1px 3px rgba(0,0,0,0.5)",
                    transition: "background-color 0.3s ease",
                    marginBottom: "10px"
                }}>
                    Mã màu hiện tại: {bgColor}
                </div>
                {/* Truyền tham chiếu hàm, KHÔNG thêm dấu () */}
                <button onClick={handleRandomColor} style={{ padding: "8px 16px", cursor: "pointer" }}>
                    🎨 Đổi màu ngẫu nhiên
                </button>
            </div>

            {/* Thử thách 2: Đếm số lần click vào từng nút riêng biệt */}
            <div style={{ marginBottom: "25px" }}>
                <h4>2. Bộ đếm click biệt lập</h4>
                <div style={{ display: "flex", gap: "15px" }}>
                    <button onClick={() => setBtn1Count(btn1Count + 1)} style={{ padding: "8px 12px" }}>
                        Nút Trái (Đã bấm: {btn1Count})
                    </button>
                    <button onClick={() => setBtn2Count(btn2Count + 1)} style={{ padding: "8px 12px" }}>
                        Nút Phải (Đã bấm: {btn2Count})
                    </button>
                </div>
            </div>

            {/* Thử thách 3: Nút Like với icon ❤️/🤍 toggle */}
            <div style={{ marginBottom: "25px" }}>
                <h4>3. Tương tác nút Like</h4>
                <button 
                    onClick={() => setIsLiked(!isLiked)}
                    style={{
                        padding: "10px 20px",
                        fontSize: "16px",
                        borderRadius: "20px",
                        border: "1px solid #ccc",
                        background: isLiked ? "#fff0f0" : "#fff",
                        color: isLiked ? "#e74c3c" : "#333",
                        cursor: "pointer",
                        display: "flex",
                        alignItems: "center",
                        gap: "8px",
                        fontWeight: "bold",
                        boxShadow: "0 2px 4px rgba(0,0,0,0.05)"
                    }}
                >
                    <span>{isLiked ? "❤️" : "🤍"}</span>
                    <span>{isLiked ? "Đã thích rồi bác" : "Bấm thích"}</span>
                </button>
            </div>
        </div>
    );
}

export default EventPlayground;
```
### Bài 5.2 — Input Events

#### (AdvancedInputEvents.jsx)
```jsx
import { useState } from "react";

function AdvancedInputEvents() {
    const [email, setEmail] = useState("");
    const [error, setError] = useState("");
    const [wordCount, setWordCount] = useState(0);

    // Hàm xử lý sự kiện khi người dùng gõ phím (onChange)
    function handleInputChange(event) {
        const value = event.target.value;
        setEmail(value);

        // Thử thách 3: Logic đếm số từ (Word Count)
        // Bẻ chuỗi thành mảng các từ dựa vào khoảng trắng, lọc bỏ các khoảng trắng thừa
        const mangTu = value.trim().split(/\s+/);
        // Nếu ô input trống rỗng thì số từ là 0, ngược lại bằng độ dài của mảng từ
        const soTu = value.trim() === "" ? 0 : mangTu.length;
        setWordCount(soTu);

        // Thử thách 1: Validation thời gian thực xem có ký tự "@" không
        if (value.trim() === "") {
            setError("");
        } else if (!value.includes("@")) {
            setError("❌ Email không hợp lệ (Phải chứa ký tự '@' bác ơi)");
        } else {
            setError("✅ Định dạng email có vẻ ổn rồi đấy bác!");
        }
    }

    return (
        <div style={{ padding: "20px", fontFamily: "Arial, sans-serif", maxWidth: "450px" }}>
            <h2>Thử thách Xử lý Sự kiện Ô nhập liệu (Input Events)</h2>
            <hr />

            <div style={{ marginBottom: "15px" }}>
                <label style={{ display: "block", marginBottom: "8px", fontWeight: "bold" }}>
                    Nhập địa chỉ Email của bác:
                </label>
                <input 
                    type="text"
                    value={email}
                    onChange={handleInputChange}
                    placeholder="vi_du_email@gmail.com..."
                    style={{ 
                        padding: "10px", 
                        width: "100%", 
                        boxSizing: "border-box",
                        borderRadius: "4px",
                        border: "1px solid #ccc" 
                    }}
                />
            </div>

            {/* Hiển thị kết quả kiểm tra Email (Thử thách 1) */}
            {email && (
                <p style={{ 
                    fontSize: "14px", 
                    fontWeight: "bold", 
                    color: error.startsWith("✅") ? "green" : "red" 
                }}>
                    {error}
                </p>
            )}

            {/* Hiển thị số từ đếm được (Thử thách 3) */}
            <p style={{ background: "#f1f2f6", padding: "8px", borderRadius: "4px", fontSize: "14px" }}>
                📊 Thống kê: <strong>{wordCount}</strong> từ đã nhập.
            </p>

            {/* Thử thách 2: Hiển thị giao diện xem trước (Realtime Preview) */}
            <div style={{ 
                marginTop: "20px", 
                padding: "15px", 
                background: "#e8f4fd", 
                borderRadius: "6px",
```
### Bài 5.3 — Keyboard Events (10 phút)
Code mẫu
import { useState } from "react";

function KeyboardEvents() {
    const [lastKey, setLastKey] = useState("");
    const [log, setLog] = useState([]);
    const [inputValue, setInputValue] = useState("");
    
    // Xử lý phím trên toàn trang
    function handleKeyDown(event) {
        setLastKey(event.key);
        
        // Thêm vào log
        setLog(prev => [...prev.slice(-4), event.key]); // Giữ 5 phím cuối
    }
    
    // Xử lý phím trong input
    function handleInputKeyDown(event) {
        if (event.key === "Enter") {
            if (inputValue.trim() !== "") {
                alert("Bạn nhập: " + inputValue);
                setInputValue("");
            }
        }
        
        if (event.key === "Escape") {
            setInputValue("");
        }
    }
    
    return (
        <div 
            style={{ padding: "20px" }}
            onKeyDown={handleKeyDown}
            tabIndex={0}  // Để div có thể nhận focus
        >
            <h2>Keyboard Events</h2>
            
            <p>Phím cuối cùng: <strong>{lastKey || "Chưa nhấn"}</strong></p>
            
            <p>Log: {log.join(" → ")}</p>
            
            <hr />
            
            <h3>Nhập và nhấn Enter:</h3>
            <input 
                value={inputValue}
                onChange={(e) => setInputValue(e.target.value)}
                onKeyDown={handleInputKeyDown}
                placeholder="Nhập rồi nhấn Enter..."
                style={{ padding: "8px", width: "300px" }}
            />
            
            <p style={{ fontSize: "12px", color: "#666" }}>
                Nhấn Escape để xóa
            </p>
        </div>
    );
}

export default KeyboardEvents;
Thử thách
Tạo "game" đoán phím: hiện phím ngẫu nhiên, nhấn đúng để thắng
Di chuyển một ô vuông bằng phím mũi tên (↑↓←→)
Tạo phím tắt Ctrl+D để đổi màu nền

### Bài 5.4 — Form Events (Quản lý Form nâng cao)

#### (ProfessionalForm.jsx)
```jsx
import { useState } from "react";

function ProfessionalForm() {
    // 1. Quản lý toàn bộ dữ liệu form trong 1 object duy nhất
    const [formData, setFormData] = useState({
        name: "",
        email: "",
        password: "",
        confirmPassword: ""
    });

    const [submitted, setSubmitted] = useState(false);
    const [errors, setErrors] = useState({}); // State riêng để quản lý lỗi

    // Hàm cập nhật dữ liệu khi người dùng gõ phím
    function handleChange(e) {
        const { name, value } = e.target;
        setFormData({ ...formData, [name]: value });

        // Logic Validate Realtime (Thử thách 3: Hiển thị lỗi realtime)
        let newErrors = { ...errors };
        if (name === "email" && !value.includes("@")) {
            newErrors.email = "❌ Email phải chứa ký tự '@'";
        } else if (name === "email") {
            delete newErrors.email;
        }

        if (name === "confirmPassword" && value !== formData.password) {
            newErrors.confirmPassword = "❌ Mật khẩu xác nhận không khớp";
        } else if (name === "confirmPassword") {
            delete newErrors.confirmPassword;
        }
        setErrors(newErrors);
    }

    // Hàm xử lý khi nhấn nút Gửi (Submit)
    function handleSubmit(e) {
        e.preventDefault(); // CHẶN RELOAD TRANG - QUAN TRỌNG NHẤT
        
        // Kiểm tra lỗi lần cuối trước khi submit
        if (Object.keys(errors).length === 0 && formData.name !== "") {
            setSubmitted(true);
        } else {
            alert("Form vẫn còn lỗi, bác kiểm tra lại nhé!");
        }
    }

    return (
        <div style={{ padding: "20px", maxWidth: "400px" }}>
            <h2>Đăng ký tài khoản</h2>
            
            {!submitted ? (
                <form onSubmit={handleSubmit}>
                    {/* Tên */}
                    <div style={{ marginBottom: "10px" }}>
                        <label>Tên: </label>
                        <input name="name" value={formData.name} onChange={handleChange} required style={{ width: "100%" }} />
                    </div>

                    {/* Email */}
                    <div style={{ marginBottom: "10px" }}>
                        <label>Email: </label>
                        <input name="email" value={formData.email} onChange={handleChange} required style={{ width: "100%" }} />
                        {errors.email && <p style={{ color: "red", fontSize: "12px" }}>{errors.email}</p>}
                    </div>

                    {/* Mật khẩu */}
                    <div style={{ marginBottom: "10px" }}>
                        <label>Mật khẩu: </label>
                        <input type="password" name="password" value={formData.password} onChange={handleChange} required style={{ width: "100%" }} />
                    </div>

                    {/* Xác nhận mật khẩu */}
                    <div style={{ marginBottom: "10px" }}>
                        <label>Xác nhận mật khẩu: </label>
                        <input type="password" name="confirmPassword" value={formData.confirmPassword} onChange={handleChange} required style={{ width: "100%" }} />
                        {errors.confirmPassword && <p style={{ color: "red", fontSize: "12px" }}>{errors.confirmPassword}</p>}
                    </div>
                    
                    <button type="submit" style={{ padding: "8px 16px" }}>Đăng ký</button>
                </form>
            ) : (
                <div style={{ background: "#d4edda", padding: "15px" }}>
                    <h3>✅ Chào mừng {formData.name}!</h3>
                    <button onClick={() => setSubmitted(false)}>Đăng ký tiếp</button>
                </div>
            )}
        </div>
    );
}

export default ProfessionalForm;
```
### Bài 6.1 — Render danh sách (List Rendering)

#### (StudentList.jsx)
```jsx
import { useState } from "react";

function StudentList() {
    const [students] = useState([
        { id: 1, name: "Minh", age: 20 },
        { id: 2, name: "An", age: 21 },
        { id: 3, name: "Linh", age: 19 },
        { id: 4, name: "Nam", age: 22 }
    ]);

    // Tính tuổi trung bình
    const tongTuoi = students.reduce((sum, s) => sum + s.age, 0);
    const tuoiTrungBinh = (tongTuoi / students.length).toFixed(1);

    return (
        <div style={{ padding: "20px", fontFamily: "Arial" }}>
            <h2>Danh sách sinh viên</h2>
            <p><strong>Tuổi trung bình:</strong> {tuoiTrungBinh}</p>
            
            {students.map((student, index) => (
                <div key={student.id} style={{ 
                    padding: "10px", 
                    margin: "5px 0",
                    border: "1px solid #ddd",
                    // Thử thách 2: Màu xanh nếu tuổi >= 20
                    color: student.age >= 20 ? "green" : "black",
                    fontWeight: student.age >= 20 ? "bold" : "normal"
                }}>
                    {/* Thử thách 1: Hiển thị STT (index + 1) */}
                    {index + 1}. {student.name} - {student.age} tuổi
                </div>
            ))}
        </div>
    );
}

export default StudentList;
```
### Bài 6.2 — Thêm phần tử (CREATE)

#### (ProfessionalCreate.jsx)
```jsx
import { useState, useRef } from "react";

function ProfessionalCreate() {
    const [items, setItems] = useState([
        { id: 1, name: "HTML" },
        { id: 2, name: "CSS" }
    ]);
    const [newName, setNewName] = useState("");
    const [message, setMessage] = useState(""); // Thử thách 2: Thông báo thành công
    
    // Thử thách 3: Sử dụng useRef để focus lại vào ô input
    const inputRef = useRef(null);

    function handleAdd() {
        // Thử thách 1: Validate trống
        if (newName.trim() === "") {
            setMessage("⚠️ Tên không được để trống!");
            return;
        }
        
        const newItem = { id: Date.now(), name: newName };
        setItems([...items, newItem]);
        
        // Cập nhật thông báo và focus lại input
        setMessage("✅ Đã thêm thành công!");
        setNewName("");
        inputRef.current.focus(); 
        
        // Tự ẩn thông báo sau 2 giây
        setTimeout(() => setMessage(""), 2000);
    }
    
    return (
        <div style={{ padding: "20px" }}>
            <h2>Thêm môn học nâng cao</h2>
            
            <div style={{ marginBottom: "15px" }}>
                <input 
                    ref={inputRef} // Gán ref vào đây để điều khiển
                    value={newName}
                    onChange={(e) => setNewName(e.target.value)}
                    placeholder="Nhập tên môn học..."
                    style={{ padding: "8px", marginRight: "10px" }}
                />
                <button onClick={handleAdd}>➕ Thêm</button>
            </div>
            
            {/* Hiển thị thông báo */}
            {message && <p style={{ color: message.startsWith("✅") ? "green" : "red" }}>{message}</p>}
            
            <h3>Danh sách:</h3>
            {items.map(item => (
                <div key={item.id} style={{ padding: "5px" }}>{item.name}</div>
            ))}
        </div>
    );
}

export default ProfessionalCreate;
```
### Bài 6.3 — Xóa phần tử (DELETE)

#### (ProfessionalDelete.jsx)
```jsx
import { useState } from "react";

function ProfessionalDelete() {
    const [items, setItems] = useState([
        { id: 1, name: "Minh" },
        { id: 2, name: "An" },
        { id: 3, name: "Linh" }
    ]);
    
    // State quản lý phần tử vừa xóa để thực hiện hoàn tác
    const [lastDeleted, setLastDeleted] = useState(null);
    const [msg, setMsg] = useState("");

    function handleDelete(item) {
        // Thử thách 3: Chỉ cho xóa khi confirm
        if (!window.confirm(`Bạn có chắc muốn xóa sinh viên ${item.name}?`)) return;

        // Lưu thông tin để có thể hoàn tác
        setLastDeleted(item);
        
        // Thực hiện xóa
        setItems(items.filter(i => i.id !== item.id));
        
        // Thử thách 1: Hiển thị tên đã xóa
        setMsg(`🗑️ Đã xóa: ${item.name}`);

        // Thử thách 2: Nút hoàn tác tồn tại trong 5 giây
        setTimeout(() => setLastDeleted(null), 5000);
        setTimeout(() => setMsg(""), 3000);
    }

    function handleUndo() {
        if (lastDeleted) {
            setItems([...items, lastDeleted]);
            setLastDeleted(null);
            setMsg("🔄 Đã khôi phục thành công!");
        }
    }

    return (
        <div style={{ padding: "20px" }}>
            <h2>Xóa sinh viên (Nâng cao)</h2>
            
            {msg && <p style={{ color: "blue", fontWeight: "bold" }}>{msg}</p>}
            
            {/* Nút Hoàn tác (chỉ hiện trong 5 giây sau khi xóa) */}
            {lastDeleted && (
                <button onClick={handleUndo} style={{ background: "#3498db", color: "white", marginBottom: "10px" }}>
                    🔄 Hoàn tác xóa {lastDeleted.name}
                </button>
            )}
            
            {items.map(item => (
                <div key={item.id} style={{ display: "flex", justifyContent: "space-between", padding: "10px", borderBottom: "1px solid #ccc" }}>
                    <span>{item.name}</span>
                    <button onClick={() => handleDelete(item)} style={{ background: "red", color: "white" }}>Xóa</button>
                </div>
            ))}
        </div>
    );
}

export default ProfessionalDelete;
```
### Bài 6.4 — Sửa phần tử (UPDATE)

#### (ProfessionalUpdate.jsx)
```jsx
import { useState } from "react";

function ProfessionalUpdate() {
    const [items, setItems] = useState([
        { id: 1, name: "Minh", age: 20 },
        { id: 2, name: "An", age: 21 }
    ]);
    
    const [editingId, setEditingId] = useState(null);
    const [editName, setEditName] = useState("");
    const [msg, setMsg] = useState(""); // Thử thách 3: Thông báo "Đã lưu"

    function startEdit(item) {
        setEditingId(item.id);
        setEditName(item.name);
    }
    
    function saveEdit() {
        // Thử thách 2: Không cho lưu nếu tên trống
        if (editName.trim() === "") {
            alert("Tên không được để trống!");
            return;
        }
        
        setItems(items.map(item => 
            item.id === editingId ? { ...item, name: editName } : item
        ));
        
        setEditingId(null);
        setMsg("✅ Đã lưu thành công!");
        setTimeout(() => setMsg(""), 2000); // Tự ẩn thông báo
    }
    
    return (
        <div style={{ padding: "20px" }}>
            <h2>Sửa thông tin sinh viên</h2>
            {msg && <p style={{ color: "green", fontWeight: "bold" }}>{msg}</p>}
            
            {items.map(item => (
                <div key={item.id} style={{ padding: "10px", borderBottom: "1px solid #eee" }}>
                    {editingId === item.id ? (
                        <div style={{ display: "flex", gap: "10px" }}>
                            {/* Thử thách 1: Highlight ô input (border đậm màu) */}
                            <input 
                                value={editName}
                                onChange={(e) => setEditName(e.target.value)}
                                style={{ 
                                    padding: "5px", 
                                    border: "2px solid #3498db", 
                                    borderRadius: "4px" 
                                }}
                            />
                            <button onClick={saveEdit}>Lưu</button>
                        </div>
                    ) : (
                        <div style={{ display: "flex", justifyContent: "space-between" }}>
                            <span>{item.name}</span>
                            <button onClick={() => startEdit(item)}>Sửa</button>
                        </div>
                    )}
                </div>
            ))}
        </div>
    );
}

export default ProfessionalUpdate;