# Mini SOC trên AWS – Wazuh SIEM & Detection Engineering

> Dự án thực hành xây dựng hệ thống giám sát an ninh tập trung trên AWS sử dụng Wazuh SIEM, mô phỏng các hành vi tấn công có kiểm soát và phát triển quy tắc phát hiện tùy chỉnh (Custom Detection Rules).

## 1. Tổng quan dự án

Dự án triển khai môi trường **Cloud Security Monitoring** quy mô phòng thí nghiệm, sử dụng **Wazuh SIEM** trên AWS để thu thập, phân tích và giám sát sự kiện bảo mật từ máy chủ Linux và môi trường AWS.

Các nội dung thực hiện chính:

- Triển khai Wazuh SIEM trên AWS EC2.
- Cài đặt và kết nối Wazuh Agent trên máy chủ Ubuntu.
- Thu thập và phân tích log hệ thống, SSH và hoạt động ứng dụng.
- Tích hợp AWS CloudTrail thông qua dữ liệu lưu trữ trên Amazon S3.
- Mô phỏng các hành vi tấn công bằng Nmap và Hydra.
- Xây dựng Custom Detection Rules và kiểm tra tương quan sự kiện.
- Phân tích cảnh báo và đánh giá hiệu quả phát hiện trên Wazuh Dashboard.

## 2. Kiến trúc hệ thống

Mô hình gồm nền tảng Wazuh SIEM triển khai trên AWS EC2, máy chủ Web Ubuntu được giám sát và máy Kali Linux phục vụ mô phỏng tấn công.

### Sơ đồ kiến trúc

```text
                 ┌─────────────────────┐
                 │     Kali Linux      │
                 │    Nmap / Hydra     │
                 └──────────┬──────────┘
                            │
                     Attack Simulation
                            │
                            ▼
                 ┌─────────────────────┐
                 │   Victim Web EC2    │
                 │    Ubuntu 24.04     │
                 │    Wazuh Agent      │
                 │    Web / SSH        │
                 └──────────┬──────────┘
                            │
                       Security Logs
                            │
                            ▼
       ┌──────────────────────────────────────┐
       │           Wazuh Platform             │
       │                                      │
       │  ┌──────────────┐                    │
       │  │ Wazuh Manager│                    │
       │  └──────┬───────┘                    │
       │         │                            │
       │  ┌──────▼───────┐                    │
       │  │Wazuh Indexer │                    │
       │  └──────┬───────┘                    │
       │         │                            │
       │  ┌──────▼───────┐                    │
       │  │Wazuh Dashboard│                   │
       │  └──────────────┘                    │
       └──────────────────┬───────────────────┘
                          │
             ┌────────────┴────────────┐
             ▼                         ▼
      ┌──────────────┐          ┌──────────────┐
      │ AWS CloudTrail│         │ AWS CloudWatch│
      │  API Activity │         │  Monitoring   │
      └──────────────┘          └──────────────┘
```

### Thành phần triển khai

| Thành phần | Vai trò |
|---|---|
| AWS EC2 – Wazuh | Máy chủ triển khai Wazuh SIEM |
| Wazuh Manager | Tiếp nhận, phân tích sự kiện và tạo cảnh báo |
| Wazuh Indexer | Lưu trữ và lập chỉ mục dữ liệu bảo mật |
| Wazuh Dashboard | Giám sát và điều tra cảnh báo |
| Wazuh Agent | Thu thập log trên máy chủ được giám sát |
| Victim Web EC2 | Máy chủ Ubuntu chạy dịch vụ Web và SSH |
| AWS CloudTrail | Ghi nhận hoạt động API và tài khoản AWS |
| Amazon S3 | Lưu trữ dữ liệu CloudTrail phục vụ tích hợp |
| Kali Linux | Nguồn thực hiện các kịch bản kiểm thử |

### Cấu hình môi trường Lab

| Máy chủ | Hệ điều hành | CPU | RAM |
|---|---|---:|---:|
| Wazuh EC2 | Ubuntu 24.04 | 2 vCPU | 8 GB |
| Web EC2 | Ubuntu 24.04 | 2 vCPU | 2 GB |

*Đây là cấu hình môi trường lab, không phải cấu hình sizing khuyến nghị cho hệ thống production.*

## 3. Mô phỏng tấn công và kiểm thử

Dự án xây dựng chuỗi kịch bản kiểm thử nhằm đánh giá khả năng phát hiện của Wazuh.

### Chuỗi hành vi tấn công

```text
Reconnaissance
      ↓
SSH Brute Force
      ↓
Successful SSH Login
      ↓
Privilege Escalation
```

| Giai đoạn | Công cụ / Hoạt động | Mục tiêu |
|---|---|---|
| Reconnaissance | Nmap | Mô phỏng hoạt động dò quét dịch vụ |
| SSH Brute Force | Hydra | Tạo nhiều lần xác thực SSH thất bại |
| Successful Login | SSH | Kiểm tra đăng nhập thành công sau chuỗi thất bại |
| Privilege Escalation | sudo | Kiểm thử phát hiện hoạt động nâng quyền |

Ví dụ lệnh kiểm thử Nmap:

```bash
nmap -Pn -sS -sV <TARGET_IP>
```

Quy trình thực hiện theo hướng Purple Team:

1. Mô phỏng hành vi tấn công.
2. Thu thập sự kiện trên máy chủ đích.
3. Kiểm tra cảnh báo trên Wazuh.
4. Phân tích log và điều kiện phát hiện.
5. Tinh chỉnh Detection Rules.
6. Kiểm thử lại kết quả.

## 4. Xây dựng Custom Detection Rules

Dự án phát triển bốn Wazuh Detection Rules tùy chỉnh nhằm phát hiện các hành vi đáng ngờ trong quá trình kiểm thử.

### Danh sách Detection Rules

| Rule ID | Chức năng phát hiện | Level |
|---|---|---:|
| `100010` | Phát hiện SSH Brute Force | 10 |
| `100011` | Phát hiện đăng nhập SSH thành công sau các lần thất bại | 12 |
| `100012` | Phát hiện hoạt động Port Scanning / Nmap | 7 |
| `100013` | Phát hiện hoạt động nâng quyền đáng ngờ thông qua sudo | 13 |

### Logic phát hiện

- **Rule 100010:** Sử dụng cơ chế đếm tần suất sự kiện để phát hiện nhiều lần xác thực SSH thất bại trong khoảng thời gian xác định.
- **Rule 100011:** Nhận diện đăng nhập SSH thành công sau chuỗi sự kiện xác thực thất bại.
- **Rule 100012:** Được thiết kế nhằm nhận diện hoạt động reconnaissance / port scanning liên quan đến Nmap.
- **Rule 100013:** Phát hiện hoạt động sudo đáng ngờ và hỗ trợ tương quan với các sự kiện đăng nhập trước đó.

### Minh chứng cấu hình Rules

**Rule 100010 – SSH Brute Force**

![Rule 100010](./images/Rule_100010.png)

**Rule 100011 – Successful SSH Login**

![Rule 100011](./images/Rule_100011.png)

**Rule 100012 – Port Scanning / Nmap**

![Rule 100012](./images/Rule_100012.png)

**Rule 100013 – Privilege Escalation**

![Rule 100013](./images/Rule_100013.png)

> **Lưu ý kỹ thuật:** Cần đối chiếu nguồn log và điều kiện match trong XML của Rule 100012 trước khi khẳng định khả năng phát hiện trực tiếp hoạt động Nmap. Tài liệu cấu hình ban đầu có sự chưa thống nhất giữa nguồn Web log và mục tiêu Port Scanning.

## 5. Giám sát và phân tích cảnh báo

Wazuh Dashboard được sử dụng để theo dõi các sự kiện bảo mật, hỗ trợ phân tích và điều tra hoạt động đáng ngờ.

Các nội dung giám sát:

- Thống kê cảnh báo theo mức độ nghiêm trọng.
- Theo dõi hoạt động đăng nhập SSH.
- Phân tích các sự kiện xác thực thất bại và thành công.
- Theo dõi cảnh báo từ Custom Detection Rules.
- Kiểm tra chi tiết sự kiện và Raw Log.
- Hỗ trợ ánh xạ kỹ thuật MITRE ATT&CK khi có dữ liệu tương ứng.

### Wazuh Security Monitoring Dashboard

![Wazuh Dashboard](./images/wazuh-dashboard.png)

### Kết quả phát hiện hoạt động tấn công

![Attack Detection](./images/attack-detection.png)

## 6. Đánh giá kết quả kiểm thử

Hiệu quả hệ thống được đánh giá thông qua các kịch bản kiểm thử có kiểm soát.

### Kết quả tổng hợp

| Chỉ số | Kết quả |
|---|---:|
| Detection Rate | 100% (4/4 hành vi dự kiến) |
| Độ trễ cảnh báo trung bình | 3,33 giây |
| Tỷ lệ cảnh báo sai trên tổng cảnh báo | 0,93% (1/108 cảnh báo) |

### Độ bao phủ phát hiện

Bốn hành vi dự kiến trong chuỗi kiểm thử đều có sự kiện/cảnh báo tương ứng theo kết quả benchmark ban đầu.

```text
Detection Rate = (4 / 4) × 100% = 100%
```

### Độ trễ cảnh báo

| Kịch bản | Thời điểm phát sinh | Thời điểm cảnh báo | Độ trễ |
|---|---|---|---:|
| SSH Brute Force #1 | 18:05:06 | 18:05:10 | 4 giây |
| SSH Brute Force #2 | 18:08:17 | 18:08:22 | 5 giây |
| SSH Successful Login | 18:10:23 | 18:10:24 | 1 giây |

Độ trễ cảnh báo trung bình:

```text
(4 + 5 + 1) / 3 = 3,33 giây
```

### Cảnh báo sai

Trong 108 cảnh báo được ghi nhận, có 1 cảnh báo sai liên quan đến sự kiện AWS CloudTrail `ConsoleLogin` hợp lệ.

```text
False Alert Ratio = (1 / 108) × 100% = 0,93%
```

*Lưu ý: Đây là tỷ lệ cảnh báo sai trên tổng số cảnh báo theo cách tính benchmark ban đầu, không phải False Positive Rate theo công thức phân loại nhị phân chuẩn.*

## 7. Công nghệ sử dụng và vai trò thực hiện

### Công nghệ

`Wazuh` · `AWS EC2` · `AWS CloudTrail` · `AWS CloudWatch` · `Amazon S3` · `Ubuntu 24.04` · `Kali Linux` · `Nmap` · `Hydra` · `SSH` · `Nginx` · `XML` · `MITRE ATT&CK`

### Vai trò thực hiện

**Purple Team – Attack Simulation & Detection Engineering**

- Triển khai và cấu hình nền tảng Wazuh SIEM trên AWS EC2.
- Cài đặt và kết nối Wazuh Agent với máy chủ được giám sát.
- Thực hiện mô phỏng các hành vi tấn công bằng Nmap và Hydra.
- Phân tích log và cảnh báo bảo mật.
- Xây dựng và tinh chỉnh Custom Detection Rules.
- Kiểm thử logic tương quan sự kiện giữa các giai đoạn tấn công.
- Đánh giá kết quả phát hiện và độ trễ cảnh báo.

## 8. Kết luận

Dự án thực hành quy trình giám sát an ninh tập trung trên nền tảng Cloud, từ triển khai SIEM, thu thập log, phân tích sự kiện đến phát triển Detection Rules và điều tra cảnh báo.

Thông qua việc kết hợp Attack Simulation và Detection Engineering, dự án giúp thực hành quy trình làm việc theo hướng Purple Team, đồng thời củng cố kiến thức về SOC Monitoring, Log Analysis và Threat Detection.

## 9. Phạm vi và an toàn

Đây là dự án phòng thí nghiệm phục vụ học tập và xây dựng hồ sơ năng lực. Các hoạt động mô phỏng tấn công chỉ được thực hiện trên hệ thống thuộc phạm vi kiểm soát hoặc được cho phép.

Không sử dụng các kỹ thuật kiểm thử để truy cập hoặc gây ảnh hưởng đến hệ thống của bên thứ ba khi chưa được cấp phép.
