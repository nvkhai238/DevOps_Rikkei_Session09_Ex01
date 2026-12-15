# Bài tập 1: Khắc phục sự cố Pipeline CI/CD cơ bản (User Service)

- Giải thích lỗi: [analysis.md](analysis.md)
- File `.gitlab-ci.yml` đã sửa: [../.gitlab-ci.yml](../.gitlab-ci.yml) (đặt ở gốc repo vì GitLab chỉ đọc file ở gốc)
- File gốc bị lỗi, giữ lại để đối chiếu: [broken.gitlab-ci.yml](broken.gitlab-ci.yml)
- Bước trung gian (đã sửa `stages`, vẫn thiếu `image`): [no-image.gitlab-ci.yml](no-image.gitlab-ci.yml)
- Mã nguồn: [user-service](user-service) (Spring Boot 4.2, Gradle wrapper, Java 17)

## Cách chạy thật

Không có GitLab Runner riêng, nên pipeline chạy bằng [gitlab-ci-local](https://github.com/firecow/gitlab-ci-local) 4.78.0 trong lab Ubuntu 24.04. Công cụ này đọc `.gitlab-ci.yml`, kiểm tra theo JSON schema của GitLab và chạy từng job trong container Docker giống docker executor của GitLab Runner. Dùng `--shell-executor-no-image=false` để job không có `image` chạy bằng `ruby:3.1`, giống image mặc định của shared runner GitLab.com.

| Lần chạy | File | Kết quả |
|---|---|---|
| 1 | `broken.gitlab-ci.yml` | `stages: must be an array`, pipeline không chạy |
| 2 | `no-image.gitlab-ci.yml` | job FAIL: `JAVA_HOME is not set and no 'java' command could be found` |
| 3 | `.gitlab-ci.yml` | job PASS, `BUILD SUCCESSFUL in 1m 6s`, có file jar |

```bash
gitlab-ci-local --shell-executor-no-image=false --file ex01/broken.gitlab-ci.yml
gitlab-ci-local --shell-executor-no-image=false --file ex01/no-image.gitlab-ci.yml
gitlab-ci-local --shell-executor-no-image=false
```

## Bằng chứng

- `pipeline_fix.png`: ảnh terminal 3 lần chạy.
- `run-output.txt`: log thật.
