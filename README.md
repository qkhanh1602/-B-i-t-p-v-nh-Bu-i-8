# 8-Puzzle Solver AI Search

Dự án này mô phỏng giải bài toán **8-Puzzle** bằng nhiều thuật toán tìm kiếm trong Trí tuệ nhân tạo. Chương trình được xây dựng bằng **Python Tkinter**, có giao diện trực quan để nhập trạng thái ban đầu, trạng thái đích, chọn thuật toán, xem thống kê và theo dõi quá trình tìm kiếm.

## 1. Giới thiệu bài toán

8-Puzzle là trò chơi gồm một bảng 3x3 có 8 ô số và 1 ô trống. Nhiệm vụ là di chuyển ô trống để đưa bảng từ trạng thái ban đầu về trạng thái đích.

Trong chương trình, ô trống được biểu diễn bằng số `0`.

Ví dụ:

```text
Start:
1 2 3
4 0 6
7 5 8

Goal:
1 2 3
4 5 6
7 8 0
```

Dạng chuỗi nhập vào:

```text
Start = 123406758
Goal  = 123456780
```

## 2. Chức năng chính

- Nhập trạng thái ban đầu và trạng thái đích.
- Kiểm tra trạng thái hợp lệ.
- Kiểm tra bài toán có thể giải được hay không.
- Trộn bảng bằng nút `Shuffle Puzzle`.
- Giải bài toán bằng nhiều thuật toán tìm kiếm.
- Mô phỏng đường đi từ Start đến Goal.
- Điều khiển từng bước bằng `Prev`, `Next`, `Stop`.
- Chế độ người chơi tự chơi thủ công `Manual Play`.
- Hiển thị thống kê thuật toán.
- Hiển thị Search Trace gồm:
  - Node đang xét
  - Frontier
  - Reached
  - Node con sinh ra

## 3. Các thuật toán được hỗ trợ

Chương trình hỗ trợ:

```text
BFS Cách 1
BFS Cách 2
UCS
Greedy Search
A*
IDA*
DFS
IDS
```

## 4. Các hàm đánh giá g(n) và h(n)

Với các thuật toán như Greedy, A* và IDA*, chương trình cho phép chọn cách tính riêng cho:

```text
g(n)
h(n)
```

Các lựa chọn gồm:

```text
Số ô sai
Manhattan
Dãy ngược
Swap
```

### 4.1. Số ô sai

Đếm số ô đang nằm sai vị trí so với trạng thái đích, không tính ô trống `0`.

Ví dụ:

```text
Current:
1 2 3
4 0 6
7 5 8

Goal:
1 2 3
4 5 6
7 8 0
```

Các ô sai là `5` và `8`, nên:

```text
Số ô sai = 2
```

### 4.2. Manhattan

Tính tổng khoảng cách ngang và dọc từ vị trí hiện tại của mỗi ô đến vị trí đúng trong Goal.

Công thức:

```text
Manhattan = |row_current - row_goal| + |col_current - col_goal|
```

Không tính ô trống `0`.

### 4.3. Dãy ngược

Đếm số cặp ô bị ngược thứ tự so với trạng thái đích.

Nếu một ô đáng lẽ đứng trước nhưng hiện tại lại đứng sau một ô khác thì tạo thành một cặp ngược.

### 4.4. Swap

Ước lượng số lần hoán đổi cần thiết để đưa các ô về đúng vị trí so với Goal.

## 5. Mô tả thuật toán

## 5.1. BFS Cách 1

BFS Cách 1 sử dụng Queue FIFO. Thuật toán sinh node con, kiểm tra node con đã có trong `reached` hay chưa. Nếu chưa có thì thêm vào `frontier` và `reached`.

Quy trình:

```text
1. Đưa Start vào frontier.
2. Đưa Start vào reached.
3. Lấy node đầu tiên trong frontier ra xét.
4. Nếu node là Goal thì trả về lời giải.
5. Nếu chưa phải Goal thì sinh node con.
6. Nếu node con chưa có trong reached thì thêm vào frontier và reached.
7. Lặp lại cho đến khi tìm thấy Goal hoặc frontier rỗng.
```

## 5.2. BFS Cách 2

BFS Cách 2 cũng dùng Queue FIFO, nhưng khác ở chỗ node được đưa vào frontier trước, sau đó khi lấy ra mới kiểm tra đã có trong reached hay chưa.

Quy trình:

```text
1. Đưa Start vào frontier.
2. Lấy node đầu tiên ra khỏi frontier.
3. Nếu node đã có trong reached thì bỏ qua.
4. Nếu chưa có thì thêm vào reached.
5. Nếu node là Goal thì trả về lời giải.
6. Nếu chưa phải Goal thì sinh node con và đưa vào frontier.
```

## 5.3. UCS - Uniform Cost Search

UCS dùng Priority Queue. Thuật toán luôn chọn node có chi phí nhỏ nhất để xét trước.

Trong chương trình này, UCS dùng công thức:

```text
g(child) = g(parent) + số ô sai vị trí của child
```

Node nào có `g(n)` nhỏ hơn sẽ được ưu tiên xét trước.

## 5.4. Greedy Search

Greedy Search chọn node dựa trên heuristic `h(n)`.

Công thức chọn node:

```text
Chọn node có h(n) nhỏ nhất
```

Greedy không quan tâm chi phí đã đi từ Start đến node hiện tại, mà chỉ quan tâm node nào nhìn có vẻ gần Goal nhất.

## 5.5. A*

A* kết hợp ý tưởng của UCS và Greedy.

Công thức:

```text
f(n) = g(n) + h(n)
```

Trong đó:

```text
g(n): chi phí từ Start đến node hiện tại
h(n): chi phí ước lượng từ node hiện tại đến Goal
f(n): tổng chi phí dùng để chọn node
```

Thuật toán sẽ chọn node có `f(n)` nhỏ nhất trong frontier.

Trong chương trình, người dùng có thể chọn riêng cách tính cho `g(n)` và `h(n)`.

Ví dụ:

```text
g(n) = Manhattan
h(n) = Số ô sai
f(n) = g(n) + h(n)
```

## 5.6. IDA*

IDA* là thuật toán kết hợp giữa IDS và A*.

IDA* không dùng Priority Queue như A*, mà dùng DFS với ngưỡng chi phí `threshold`.

Công thức:

```text
f(n) = g(n) + h(n)
```

Ban đầu:

```text
threshold = f(Start)
```

Quy trình:

```text
1. Tính threshold = f(Start).
2. Chạy DFS.
3. Nếu f(n) > threshold thì cắt nhánh.
4. Nếu tìm thấy Goal thì trả về lời giải.
5. Nếu chưa tìm thấy, tăng threshold lên giá trị f(n) nhỏ nhất bị cắt.
6. Lặp lại cho đến khi tìm thấy Goal hoặc không còn node để xét.
```

## 5.7. DFS

DFS dùng Stack LIFO. Thuật toán đi sâu theo một nhánh trước, nếu không tìm thấy lời giải thì quay lui xét nhánh khác.

Quy trình:

```text
1. Đưa Start vào frontier.
2. Lấy node mới nhất ra khỏi frontier.
3. Nếu node là Goal thì trả về lời giải.
4. Nếu chưa phải Goal thì sinh node con.
5. Đưa node con vào Stack.
6. Lặp lại cho đến khi tìm thấy Goal hoặc frontier rỗng.
```

## 5.8. IDS

IDS là Iterative Deepening Search, tức tìm kiếm sâu dần.

IDS chạy DFS nhiều lần với giới hạn độ sâu tăng dần:

```text
limit = 0
limit = 1
limit = 2
limit = 3
...
```

Khi tìm thấy Goal thì dừng.

## 6. Cách chạy chương trình

Yêu cầu:

```text
Python 3.x
Tkinter
```

Tkinter thường được cài sẵn cùng Python. Nếu dùng Linux, có thể cần cài thêm:

```bash
sudo apt install python3-tk
```

Chạy chương trình:

```bash
python 8puzzle_astar_idastar_metrics.py
```

## 7. Cách nhập trạng thái

Trạng thái được nhập bằng chuỗi 9 ký tự gồm các số từ `0` đến `8`, không trùng nhau.

Ví dụ:

```text
123406758
```

Tương ứng với ma trận:

```text
1 2 3
4 0 6
7 5 8
```

## 8. Cấu trúc giao diện

### 8.1. Khung điều khiển

Gồm:

```text
Shuffle Puzzle
Initial state
Goal state
Search algorithm
g(n) metric
h(n) heuristic
Solve Puzzle
```

### 8.2. Bảng 8-Puzzle

Hiển thị trạng thái hiện tại của bài toán. Ô trống được biểu diễn bằng màu xám.

### 8.3. Bảng thống kê

Hiển thị:

```text
Runtime
Nodes expanded
Search depth
Path cost
Path to Goal
```

### 8.4. Search Trace

Hiển thị quá trình tìm kiếm:

```text
Node
Frontier
Reached
Node con sinh ra
```

Các trạng thái trong Frontier và Reached được hiển thị dạng ma trận 3x3 để dễ quan sát.

## 9. Ví dụ

Input:

```text
Start = 123406758
Goal  = 123456780
```

Start:

```text
1 2 3
4 0 6
7 5 8
```

Goal:

```text
1 2 3
4 5 6
7 8 0
```

Một lời giải:

```text
DOWN -> RIGHT
```

Các trạng thái:

```text
Start:
1 2 3
4 0 6
7 5 8

Move DOWN:
1 2 3
4 5 6
7 0 8

Move RIGHT:
1 2 3
4 5 6
7 8 0
```

## 10. Ý nghĩa các thông số kết quả

### Runtime

Thời gian chạy thuật toán, tính bằng mili giây.

### Nodes expanded

Số node đã được mở rộng trong quá trình tìm kiếm.

### Search depth

Độ sâu của lời giải, thường tương ứng số bước di chuyển từ Start đến Goal.

### Path cost

Chi phí đường đi. Tùy thuật toán, giá trị này có thể là số bước, `g(n)`, `h(n)` hoặc `f(n)`.

## 11. Ghi chú

- BFS tìm được lời giải ngắn nhất nếu mỗi bước có chi phí bằng nhau.
- UCS ưu tiên node có chi phí thấp nhất.
- Greedy chạy nhanh nhưng không luôn tối ưu.
- A* dùng cả `g(n)` và `h(n)` nên thường hiệu quả hơn Greedy.
- IDA* tiết kiệm bộ nhớ hơn A* nhưng có thể phải duyệt lại nhiều lần.
- DFS không đảm bảo lời giải ngắn nhất.
- IDS khắc phục việc DFS đi quá sâu bằng cách tăng giới hạn depth dần dần.

## 12. Tác giả

Dự án được thực hiện cho môn Trí tuệ nhân tạo, nhằm minh họa các thuật toán tìm kiếm trên bài toán 8-Puzzle.
