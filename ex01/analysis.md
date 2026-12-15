# Phân tích lỗi file .gitlab-ci.yml của User Service

File gốc ([broken.gitlab-ci.yml](broken.gitlab-ci.yml)):

```yaml
stages:
  build_app

build_job:
  stage: build_app
  script:
    - ./gradlew clean build -x test
```

## Lỗi 1: `stages` khai báo sai kiểu (cú pháp YAML / schema GitLab)

`build_app` nằm ở dòng dưới, thụt lề nhưng không có dấu `- `. YAML hiểu đây là giá trị chuỗi nối tiếp, tức `stages: "build_app"`, không phải danh sách.
GitLab yêu cầu `stages` là mảng chuỗi, nên pipeline bị từ chối ngay khi kiểm tra cấu hình, chưa job nào chạy.
Kết quả chạy thật: `stages: must be an array` (GitLab báo tương tự: `stages config should be an array of strings`).

Sửa:

```yaml
stages:
  - build_app
```

## Lỗi 2: không khai báo `image` chứa JDK/Gradle

Job không có `image`, nên runner dùng môi trường mặc định:

- Shared runner trên GitLab.com (docker executor) dùng image mặc định `ruby:3.1`: có Ruby, không có Java.
- Runner shell executor chạy thẳng trên máy chủ runner, thường không cài JDK.

`./gradlew` là script shell, việc đầu tiên nó làm là tìm `java`. Không có Java thì dừng với:
`ERROR: JAVA_HOME is not set and no 'java' command could be found in your PATH.`
Trên runner tối giản hơn còn có thể báo `command not found` (thiếu `java`/`gradle`) ngay từ bước khởi tạo, đúng như sự cố trong đề.

Sửa: khai báo `image: gradle:7.6-jdk17` (có JDK 17). Gradle wrapper của dự án tự tải đúng phiên bản Gradle nó cần (9.9.3), chỉ cần JDK để chạy.

## Thiếu sót phụ

- Quyền thực thi của `gradlew`: nếu file được commit từ Windows, bit thực thi có thể mất và job báo `Permission denied`. Thêm `chmod +x gradlew` trước khi gọi.
- Đường dẫn: trong repo này mã nguồn nằm ở `ex01/user-service`, nên job phải `cd` vào đó trước.

## File đã sửa

[../.gitlab-ci.yml](../.gitlab-ci.yml):

```yaml
stages:
  - build_app

build_job:
  stage: build_app
  image: gradle:7.6-jdk17
  script:
    - cd ex01/user-service
    - chmod +x gradlew
    - ./gradlew clean build -x test
    - ls -l build/libs
```

Chạy thật: `BUILD SUCCESSFUL`, tạo `user-service-0.0.1-SNAPSHOT.jar`, job `PASS`.
