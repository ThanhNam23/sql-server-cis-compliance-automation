# NT542 - Database Scanner Based on CIS Benchmark

Dự án xây dựng công cụ kiểm tra cấu hình bảo mật Microsoft SQL Server 2022 dựa trên các nhóm tiêu chí trong CIS Benchmark. Công cụ có thể chạy scan trực tiếp bằng Python hoặc chạy tự động qua Ansible/WinRM để triển khai scanner, scan nhiều SQL Server host, thu thập kết quả, remediation và re-scan sau khi khắc phục.

## Mục Tiêu Dự Án

Trong môi trường vận hành thực tế, việc kiểm tra cấu hình bảo mật SQL Server thủ công thường mất thời gian, khó lặp lại và dễ bỏ sót. Dự án này giải quyết vấn đề đó bằng cách tự động hóa quy trình:

1. Kết nối tới SQL Server.
2. Kiểm tra các cấu hình bảo mật quan trọng.
3. Phân loại từng rule là `Compliance` hoặc `Violate`.
4. Xuất kết quả ra JSON để dễ đọc, lưu trữ và xử lý tiếp.
5. Dùng Ansible để chạy scan/remediation trên một hoặc nhiều thiết bị trong inventory.
6. Re-scan để xác nhận trạng thái sau khi khắc phục.

## Kiến Trúc Hệ Thống

![System Architecture](docs/images/system-architecture.png)

Luồng xử lý tổng quát:

```text
User / Interviewer
        |
        v
Ansible Control Node
        |
        |-- Host 1: Windows + SQL Server
        |-- Host 2: Windows + SQL Server
        `-- Host N: Windows + SQL Server
                |
                v
        Python Scanner (db_scan.py)
        |
        v
Scanner Modules
        |
        |-- Surface Area Reduction
        |-- Authentication & Authorization
        |-- Password Policies
        |-- Auditing & Logging
        |-- Application Development
        `-- Encryption
        |
        v
Microsoft SQL Server 2022 Targets
        |
        v
JSON Results per Host
        |
        v
Ansible Remediation + Re-scan
```

## Điểm Nổi Bật Khi Demo / Phỏng Vấn

- Scanner được tách module rõ ràng theo từng nhóm kiểm tra bảo mật.
- Kết quả scan có cấu trúc JSON, dễ đọc và dễ tích hợp với pipeline khác.
- Có thể chạy trực tiếp bằng Python hoặc tự động hóa qua Ansible để scan nhiều thiết bị.
- Có workflow remediation và re-scan để chứng minh cấu hình đã được cải thiện.
- Phù hợp để trình bày tư duy DevSecOps: scan, detect, remediate, validate.

## Công Nghệ Sử Dụng

| Thành phần | Vai trò |
| --- | --- |
| Python | Xây dựng scanner và xử lý kết quả |
| pyodbc | Kết nối tới Microsoft SQL Server |
| Microsoft ODBC Driver 18 | Driver kết nối SQL Server |
| Ansible | Tự động triển khai, scan nhiều host và remediation |
| WinRM | Kết nối từ Ansible tới các Windows host |
| JSON | Định dạng lưu kết quả scan |
| Microsoft SQL Server 2022 | Hệ quản trị cơ sở dữ liệu mục tiêu |

## Chức Năng Chính

- Scan cấu hình bảo mật Microsoft SQL Server 2022.
- Chạy toàn bộ rule hoặc chọn từng module riêng.
- Xuất kết quả theo từng nhóm kiểm tra.
- Triển khai scanner lên một hoặc nhiều Windows SQL Server host bằng Ansible.
- Chạy scan từ xa trên nhiều thiết bị thông qua WinRM và Ansible inventory.
- Thực thi remediation playbook cho các nhóm cấu hình.
- Re-scan sau remediation để kiểm chứng kết quả.

## Các Nhóm Kiểm Tra

| Module | Nhóm kiểm tra | File kết quả |
| --- | --- | --- |
| `surface_area` | Surface Area Reduction | `results/surface_area_result.json` |
| `auth_and_authz` | Authentication & Authorization | `results/auth_and_authz_result.json` |
| `password_policies` | Password Policies | `results/password_policies_result.json` |
| `auditing_logging` | Auditing & Logging | `results/auditing_logging_result.json` |
| `application_development` | Application Development | `results/application_development_result.json` |
| `encryption` | Encryption | `results/encryption_result.json` |
| `all` | Full Scan | `results/full_scan_result.json` |

## Cấu Trúc Thư Mục

```text
.
|-- ansible-lab/
|   |-- inventory.ini
|   |-- deploy_scanner.yml
|   |-- scan_all.yml
|   |-- remediation_*.yml
|   |-- insecure/
|   `-- config/
|-- scanner/
|   |-- surface_area.py
|   |-- auth_and_authz.py
|   |-- password_policies.py
|   |-- auditing_logging.py
|   |-- application_development.py
|   `-- encryption.py
|-- results/
|-- db_scan.py
|-- pipeline.py
|-- report_generator.py
|-- requirements.txt
`-- README.md
```

## Yêu Cầu Môi Trường

### Máy chạy scanner

- Python 3.10 trở lên
- `pyodbc`
- Microsoft ODBC Driver 18 for SQL Server
- Có network access tới SQL Server target

### Máy chạy Ansible

- Ansible
- WinRM tới một hoặc nhiều Windows SQL Server host
- Tài khoản Windows hợp lệ
- SQL Server login có quyền đọc cấu hình server, metadata database, audit metadata và một số cấu hình registry-backed của SQL Server

## Cài Đặt

```bash
pip install -r requirements.txt
```

Đảm bảo Microsoft ODBC Driver 18 for SQL Server đã được cài trên máy chạy `db_scan.py`.

## Cấu Hình

Với Ansible workflow, cập nhật file `ansible-lab/inventory.ini`:

```ini
[sqlservers]
sqlserver01 ansible_host=<WINDOWS_HOST_1_IP>
sqlserver02 ansible_host=<WINDOWS_HOST_2_IP>
sqlserver03 ansible_host=<WINDOWS_HOST_3_IP>

[sqlservers:vars]
ansible_user=<WINDOWS_USERNAME>
ansible_password=<WINDOWS_PASSWORD>
ansible_connection=winrm
ansible_port=5985
ansible_winrm_transport=ntlm
ansible_winrm_server_cert_validation=ignore

sql_port=1433
sql_username=<SQL_LOGIN>
sql_password=<SQL_PASSWORD>
```

Khi cần scan thêm thiết bị, chỉ cần thêm host mới vào group `[sqlservers]`. Các playbook như `deploy_scanner.yml`, `scan_all.yml` và remediation playbook sẽ chạy trên toàn bộ host thuộc group này.

Không nên commit credential thật lên Git. Khi chia sẻ hoặc demo, nên thay bằng placeholder hoặc dùng Ansible Vault.

## Cách Chạy Scanner Trực Tiếp

Chạy full scan:

```bash
python db_scan.py \
  --server <SQL_SERVER_HOST> \
  --port 1433 \
  --database master \
  --username <SQL_LOGIN> \
  --password <SQL_PASSWORD> \
  --module all
```

Chạy một module cụ thể:

```bash
python db_scan.py \
  --server <SQL_SERVER_HOST> \
  --port 1433 \
  --database master \
  --username <SQL_LOGIN> \
  --password <SQL_PASSWORD> \
  --module encryption
```

Các giá trị `--module` hợp lệ:

```text
surface_area
auth_and_authz
password_policies
auditing_logging
application_development
encryption
all
```

Xuất kết quả ra file tùy chọn:

```bash
python db_scan.py \
  --server <SQL_SERVER_HOST> \
  --username <SQL_LOGIN> \
  --password <SQL_PASSWORD> \
  --module all \
  --output results/custom_scan_result.json
```

## Ansible Workflow

Ansible workflow được thiết kế để chạy trên group `[sqlservers]`, vì vậy có thể dùng cho một máy lab hoặc nhiều SQL Server host cùng lúc.

### 1. Deploy scanner lên các Windows target

```bash
cd ansible-lab
ansible-playbook -i inventory.ini deploy_scanner.yml
```

Scanner được copy lên từng Windows host tại:

```text
C:\cis_scanner
```

### 2. Chạy scan từ xa trên nhiều host

```bash
ansible-playbook -i inventory.ini scan_all.yml
```

Kết quả full scan của từng host được fetch về:

```text
ansible-lab/results/<host>_full_scan_result.json
```

### 3. Chạy pipeline đầy đủ

Từ thư mục gốc của project:

```bash
python pipeline.py
```

Pipeline thực hiện:

1. Chạy full scan qua Ansible trên các host trong inventory.
2. Đọc kết quả và tách JSON theo từng module.
3. Sinh report nếu `report_generator.py` được hoàn thiện.
4. Hỏi người dùng có muốn remediation không.
5. Chạy các remediation playbook trên các host cần khắc phục.
6. Re-scan để kiểm tra trạng thái cuối cùng của từng host.
7. Xuất final result.

## Định Dạng Kết Quả

Mỗi rule được lưu theo cấu trúc:

```json
{
  "group": "Encryption",
  "rule_id": "7.4",
  "policy": "Ensure Network Encryption is Configured and Enabled",
  "status": "Compliance",
  "details": "Network encryption is enabled"
}
```

Ý nghĩa các trường:

| Trường | Ý nghĩa |
| --- | --- |
| `group` | Nhóm kiểm tra bảo mật |
| `rule_id` | Mã rule theo nhóm CIS được áp dụng trong scanner |
| `policy` | Mô tả chính sách cần kiểm tra |
| `status` | `Compliance` hoặc `Violate` |
| `details` | Bằng chứng hoặc mô tả trạng thái hiện tại |

## Remediation Playbooks

Các playbook remediation nằm trong `ansible-lab/`:

- `remediation_surface_area.yml`
- `remediation_auth_safe.yml`
- `remediation_auth_breaking.yml`
- `remediation_password_policies.yml`
- `remediation_auditing_logging.yml`
- `remediation_application_development.yml`
- `remediation_encryption.yml`

Lưu ý: cần review playbook trước khi chạy ngoài môi trường lab vì remediation có thể thay đổi authentication, permission, audit setting, encryption setting hoặc cấu hình SQL Server.

## Kịch Bản Demo Gợi Ý

1. Giới thiệu vấn đề: kiểm tra cấu hình bảo mật SQL Server thủ công khó lặp lại.
2. Mở phần kiến trúc hệ thống trong README để giải thích luồng scan.
3. Chạy `db_scan.py` với `--module all`.
4. Mở file `results/full_scan_result.json` để chỉ ra rule `Compliance` và `Violate`.
5. Mở `ansible-lab/inventory.ini` để giải thích cách mở rộng scan ra nhiều thiết bị.
6. Chạy Ansible workflow hoặc pipeline nếu muốn demo tự động hóa multi-host.
7. Chỉ ra bước remediation và re-scan để chứng minh cải thiện sau khắc phục.

## Lưu Ý Bảo Mật

- Nên chạy thử trong môi trường lab hoặc staging trước.
- Backup cấu hình SQL Server và database quan trọng trước remediation.
- Không commit credential thật lên Git.
- File `results/*.json` có thể chứa thông tin nhạy cảm về cấu hình server.
- Luôn re-scan sau remediation để xác nhận kết quả.

## Giới Hạn Hiện Tại

- Scanner tập trung vào một số nhóm rule quan trọng, chưa bao phủ toàn bộ CIS Benchmark.
- Một số rule phụ thuộc vào quyền của SQL login và khả năng đọc metadata/registry-backed settings.
- `report_generator.py` hiện đang là placeholder; JSON là định dạng báo cáo chính.
- Remediation cần được kiểm tra kỹ trước khi dùng trên môi trường production.

## Thông Tin Nhóm

- Môn học: NT542
- Đề tài: Database Scanner Based on CIS Benchmark
- Nhóm: 06
