# Hướng dẫn quy trình làm việc LTM: từ Git đến Jira

Tài liệu cho thành viên mới.

## Tổng quan và chuẩn bị

Mỗi việc bạn làm đi theo một vòng cố định: nhận issue trên Jira, code trên một nhánh riêng mang mã issue, mở Pull Request (PR), để CI kiểm tra rồi tự merge vào `main`, sau đó cập nhật và báo cáo trên Jira. Mã issue (ví dụ `LTM-12`) là sợi dây nối GitHub với Jira, nên nó phải có mặt ở tên nhánh, commit và tiêu đề PR.

Vòng làm việc của một issue:

1. Nhận issue trong Sprint, kéo thẻ sang **In Progress**.
2. Cập nhật `main`, tạo nhánh `LTM-12-ten-viec`.
3. Code, commit với message bắt đầu bằng `LTM-12`.
4. Push nhánh, mở PR có `LTM-12` trong tiêu đề, kéo thẻ sang **In Review**.
5. CI (job `build`) chạy; bật auto-merge để PR tự merge khi CI xanh và nhánh đã cập nhật theo `main`.
6. Sau khi merge, kéo thẻ sang **Done**, ghi comment và thời gian đã làm.

### Chuẩn bị một lần duy nhất

- [ ] Có tài khoản GitHub và đã được thêm làm collaborator của repo [youngtlee123/LTM](https://github.com/youngtlee123/LTM).
- [ ] Đã được mời vào Jira của nhóm, thấy được project **LTM** và board của nó.
- [ ] Đã cài Git ([git-scm.com/downloads](https://git-scm.com/downloads)). Kiểm tra bằng `git --version`.
- [ ] Đã khai báo tên và email cho Git. Dùng **cùng email** với tài khoản GitHub để commit hiện đúng người trên GitHub và Jira.
- [ ] Đã clone repo về máy.

Các lệnh cần chạy (chỉ làm một lần):

```bash
git config --global user.name "Ho Ten Cua Ban"
git config --global user.email "email-github-cua-ban@example.com"
git config --global pull.rebase false

git clone https://github.com/youngtlee123/LTM.git
cd LTM
```

Lần đầu push, Git sẽ hỏi đăng nhập. Mật khẩu GitHub không dùng được ở đây: hãy dùng [GitHub Desktop](https://desktop.github.com/), [GitHub CLI](https://cli.github.com/) (`gh auth login`) hoặc tạo Personal Access Token và dán vào ô mật khẩu.

## Nhận việc trên Jira và Sprint hằng tuần

Nhóm chạy Scrum với Sprint dài một tuần: bắt đầu thứ Hai, kết thúc Chủ nhật. Bạn chỉ làm những issue nằm trong Sprint đang chạy và được giao cho bạn (Assignee là bạn).

| Ngày | Sự kiện | Bạn cần làm |
| --- | --- | --- |
| Thứ Hai | Sprint Planning, Leader bấm **Start sprint** | Chọn hoặc nhận issue, ước lượng (Story Points hoặc Original Estimate) |
| Thứ Hai đến Thứ Bảy | Làm việc, Daily Standup ngắn | Comment tiến độ trên issue mỗi ngày có làm, báo ngay nếu bị chặn |
| Chủ nhật | Sprint Review và Retrospective, Leader bấm **Complete sprint** | Đưa thẻ về đúng cột, log đủ thời gian, góp ý cho Sprint sau |

Issue chưa xong khi đóng Sprint sẽ được chuyển sang Sprint tiếp theo hoặc về Backlog. Leader quyết định lúc bấm Complete sprint.

### Tìm việc của mình

1. Mở Jira, vào project **LTM**, chọn **Board** (hoặc **Active sprint**).
2. Bấm bộ lọc **Only my issues** (hoặc chọn avatar của bạn) để chỉ thấy việc của mình.
3. Mở issue, đọc mô tả và tiêu chí hoàn thành. Chưa rõ thì hỏi ngay bằng comment trong issue.
4. Ghi lại **mã issue** ở góc trên (ví dụ `LTM-12`). Bạn sẽ dùng nó ở mọi bước Git phía sau.
5. Kéo thẻ từ **To Do** sang **In Progress** trước khi bắt đầu code.

Chỉ cầm một đến hai issue ở cột In Progress cùng lúc. Việc quá lớn (hơn một ngày) thì nhờ Leader tách thành nhiều Sub-task.

## Tạo nhánh, commit và push

Không bao giờ commit thẳng vào `main`. Mỗi issue có một nhánh riêng, tên nhánh và mọi commit đều chứa mã issue viết HOA (`LTM-12`, không phải `ltm-12`), nếu không Jira sẽ không nhận ra.

### Quy ước đặt tên

| Thứ | Mẫu | Ví dụ |
| --- | --- | --- |
| Nhánh | `LTM-<số>-ten-viec-khong-dau` | `LTM-12-trang-dang-nhap` |
| Commit | `LTM-<số> <động từ> <mô tả ngắn>` | `LTM-12 Them form dang nhap` |
| Tiêu đề PR | `LTM-<số> <mô tả>` | `LTM-12 Trang dang nhap` |

Tên nhánh dùng chữ không dấu, nối bằng gạch ngang, không dấu cách. Message commit nên ngắn (dưới 72 ký tự) và nói rõ đã làm gì.

### Các bước với lệnh cụ thể

1. Cập nhật `main` mới nhất:

   ```bash
   git checkout main
   git pull origin main
   ```

2. Tạo nhánh mới từ `main` và chuyển sang nó:

   ```bash
   git checkout -b LTM-12-trang-dang-nhap
   ```

3. Code. Xem mình đã sửa gì:

   ```bash
   git status
   git diff
   ```

4. Chọn file và commit. Commit nhiều lần nhỏ, mỗi lần một ý:

   ```bash
   git add duong/dan/file1 duong/dan/file2   # hoặc: git add .
   git commit -m "LTM-12 Them form dang nhap"
   ```

5. Push nhánh lên GitHub. Lần đầu cần `-u`, các lần sau chỉ cần `git push`:

   ```bash
   git push -u origin LTM-12-trang-dang-nhap
   ```

6. Trước khi mở PR (hoặc khi PR báo nhánh đã cũ), kéo `main` mới nhất vào nhánh của bạn:

   ```bash
   git fetch origin
   git merge origin/main
   # sửa xung đột nếu có, rồi: git add . && git commit
   git push
   ```

### Commit thông minh (Smart Commits), tuỳ chọn

Khi GitHub đã nối với Jira và email Git của bạn trùng email Jira, bạn có thể ghi comment và log giờ ngay trong message commit:

```bash
git commit -m "LTM-12 Them validate mat khau #comment Da xong phan validate #time 1h 30m"
```

`#comment` thêm comment vào issue, `#time` ghi thời gian đã làm. Không dùng Smart Commit để chuyển trạng thái: việc kéo thẻ làm trên board cho rõ ràng.

## Mở Pull Request, CI và auto-merge

PR chỉ được merge vào `main` khi job CI `build` báo xanh và nhánh đã cập nhật theo `main` mới nhất. Bạn bật auto-merge một lần, GitHub tự merge khi đủ điều kiện.

```mermaid
flowchart LR
    A[Mở PR / push] --> B[CI chạy job build]
    B --> C{CI xanh?}
    C -- không --> D[Sửa lỗi, push lại] --> B
    C -- có --> E{Nhánh mới nhất?}
    E -- không --> F[Bấm Update branch] --> B
    E -- có --> G[GitHub tự merge vào main] --> H[Kéo thẻ Jira sang Done]
```

CI đỏ thì sửa và push lại; nhánh cũ thì bấm Update branch. Cả hai đường đều quay về chạy CI lần nữa.

### Mở PR

1. Sau khi push, vào [github.com/youngtlee123/LTM](https://github.com/youngtlee123/LTM). GitHub hiện dải vàng có nút **Compare & pull request**, bấm vào đó. Không thấy thì vào tab **Pull requests**, bấm **New pull request**, chọn `base: main` và `compare: LTM-12-trang-dang-nhap`.
2. Tiêu đề: `LTM-12 Trang dang nhap`.
3. Mô tả: đã làm gì, cách thử, và đường link tới issue Jira.
4. Bấm **Create pull request**.
5. Trên Jira, kéo thẻ `LTM-12` sang **In Review**.

### CI chạy tự động

Mỗi lần mở PR hoặc push thêm commit, GitHub Actions chạy workflow `CI` (file `.github/workflows/ci.yml`, job `build`). Kết quả hiện ở cuối trang PR:

- Dấu tick xanh: CI qua.
- Dấu X đỏ: bấm **Details** để xem log lỗi, sửa trên máy, commit và `git push` lại. CI tự chạy lại.
- Chấm vàng: CI đang chạy, đợi vài phút.

Hiện repo chưa có code nên job `build` chỉ là bước kiểm tra tạm. Khi nhóm chọn ngôn ngữ, bước này sẽ được thay bằng build và test thật.

### Bật auto-merge

1. Cuối trang PR, bấm mũi tên cạnh nút merge và chọn **Enable auto-merge** (nên chọn kiểu **Squash and merge**).
2. Bấm **Confirm auto-merge**.
3. Nếu GitHub báo *This branch is out-of-date with the base branch*, bấm **Update branch** (hoặc làm bước 6 ở phần trước). CI sẽ chạy lại.
4. Khi CI xanh, GitHub tự merge và bạn có thể bấm **Delete branch**.

Sau khi merge, dọn dẹp trên máy:

```bash
git checkout main
git pull origin main
git branch -d LTM-12-trang-dang-nhap
```

Nút **Enable auto-merge** chỉ hiện khi Leader đã bật *Allow auto-merge* trong Settings và đặt quy tắc bảo vệ nhánh `main` (bắt buộc check `build` và bắt buộc nhánh cập nhật). Không thấy nút thì báo Leader.

## Cập nhật và báo cáo trên Jira

Jira là nơi Leader và giảng viên xem tiến độ, nên việc xong trên GitHub mà thẻ Jira không cập nhật thì coi như chưa báo cáo. Mỗi issue cần: thẻ ở đúng cột, ít nhất một comment tiến độ, và thời gian đã log.

### GitHub hiện trên issue Jira

Khi Leader đã cài app **GitHub for Jira** (từ Atlassian Marketplace, trong Jira vào **Apps → Explore more apps**) và nối repo `youngtlee123/LTM`, mọi nhánh, commit và PR có mã `LTM-12` sẽ tự hiện ở mục **Development** bên phải issue `LTM-12`. Từ đó bạn cũng có thể bấm **Create branch** để GitHub tạo sẵn nhánh đúng tên.

Không thấy commit trong mục Development thì kiểm tra: mã issue viết hoa và đúng số, đã push lên GitHub, và đợi vài phút để Jira đồng bộ.

### Kéo thẻ trên board

| Cột | Kéo vào khi |
| --- | --- |
| To Do | Issue đã vào Sprint nhưng chưa ai bắt đầu |
| In Progress | Bạn đã tạo nhánh và đang code |
| In Review | PR đã mở, đang đợi CI hoặc review |
| Done | PR đã merge vào `main` |

Nếu board chưa có cột In Review, Leader thêm trong **Board settings → Columns**. Trong lúc chờ, để thẻ ở In Progress và ghi link PR vào comment.

### Comment tiến độ

Mỗi ngày có làm, viết một comment ngắn trong issue (ô **Add a comment** cuối issue). Dùng mẫu ba dòng:

```text
Đã làm: thêm form đăng nhập và validate mật khẩu
Tiếp theo: gọi API đăng nhập, viết test
Vướng: chưa có API từ @Tên-bạn-backend
```

Gõ `@` rồi chọn tên để nhắc đúng người. Nếu bị chặn hơn nửa ngày, bật cờ **Flag** cho issue (menu **… → Add flag**) và báo trong Daily Standup.

### Log thời gian

1. Mở issue, bấm menu **…** (hoặc ô **Time tracking**) và chọn **Log work**.
2. Nhập thời gian theo dạng `1h 30m`, chọn ngày đã làm, ghi một dòng mô tả.
3. Bấm **Save**.

Hoặc dùng `#time 1h 30m` trong message commit (xem phần Smart Commits). Log trước tối Chủ nhật để số liệu vào đúng Sprint.

### Báo cáo cuối Sprint (Chủ nhật)

- [ ] Mọi issue của bạn đã ở đúng cột; issue xong thì PR đã merge.
- [ ] Đã log đủ thời gian cho tuần.
- [ ] Issue chưa xong có comment nói còn thiếu gì và cần bao lâu.
- [ ] Chuẩn bị cho buổi Review: việc đã xong, việc chưa xong, khó khăn gặp phải, đề xuất cho Sprint sau.

Leader xem tổng hợp ở **Reports → Sprint report** và **Burndown chart** trên Jira, nên số liệu chỉ đúng khi mọi người cập nhật thẻ và log giờ đúng hạn.

## Sự cố thường gặp

| Tình huống | Cách xử lý |
| --- | --- |
| Lỡ commit vào `main` trên máy (chưa push) | `git branch LTM-12-ten-viec` rồi `git reset --hard origin/main`, sau đó `git checkout LTM-12-ten-viec`. Commit giờ nằm ở nhánh mới. |
| Quên mã Jira trong commit cuối (chưa push) | `git commit --amend -m "LTM-12 Noi dung dung"` |
| Quên mã Jira trong commit đã push | Không sửa lịch sử. Đảm bảo tiêu đề PR có `LTM-12`, Jira vẫn liên kết qua PR. |
| `git push` bị từ chối (rejected) | `git pull` để lấy commit mới của nhánh, sửa xung đột nếu có, rồi push lại. |
| Xung đột (conflict) khi merge `main` | Mở file có dấu `<<<<<<<`, giữ phần đúng, xoá các dấu, rồi `git add .`, `git commit`, `git push`. Không chắc thì hỏi người viết phần kia. |
| CI đỏ | Bấm **Details** trên PR, đọc dòng lỗi đầu tiên, sửa rồi push. Không tắt hoặc bỏ test để CI xanh. |
| PR đứng yên dù CI xanh | Nhánh đã cũ so với `main`: bấm **Update branch** và đợi CI chạy lại. |
| Commit không hiện trên Jira | Kiểm tra mã viết hoa, đã push, đợi 5 đến 10 phút. Vẫn không có thì báo Leader kiểm tra app GitHub for Jira. |

## Checklist nhanh cho mỗi issue

- [ ] Kéo thẻ sang In Progress
- [ ] `git checkout main && git pull origin main`
- [ ] `git checkout -b LTM-<số>-ten-viec`
- [ ] Commit với message bắt đầu bằng `LTM-<số>`
- [ ] `git push -u origin LTM-<số>-ten-viec`
- [ ] Mở PR có `LTM-<số>` trong tiêu đề, kéo thẻ sang In Review
- [ ] Bật auto-merge, cập nhật nhánh nếu bị cũ
- [ ] CI xanh, PR đã merge: kéo thẻ sang Done
- [ ] Comment kết quả và log thời gian trên Jira
