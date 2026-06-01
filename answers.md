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

#### Bài 0.2 — JSX là HTML "xịn hơn"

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
