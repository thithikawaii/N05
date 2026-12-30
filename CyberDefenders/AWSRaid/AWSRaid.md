# AWSRaid

**Nguồn:** `N05 (1).pdf`  
**Người thực hiện:** Nhóm N05

> Bản chuyển đổi từ PDF; ảnh minh chứng được giữ trong `images/`.

---

<!-- Trang 27 của N05 (1).pdf -->

 Bài tập 3: AWSRaid Lab - CYBERDEFENDER: Blue team CTF Challenges | AWSRaid

**Scenario:** Your organization utilizes AWS to host critical data and applications. An  incident has been reported that involves unauthorized access to data and potential  exfiltration. The security team has detected unusual activities and needs to investigate  the incident to determine the scope of the attack.

## Câu 1:

![Minh chứng trang 27, ảnh 1](images/page-27-image-001.png)

**Cách làm:** Sử dụng Splunk để tìm các sự kiện đăng nhập thất bại từ AWS Sign-In và  thống kê theo username. Nhập vào: : index=”aws_cloudtrail”  eventSource="signin.amazonaws.com" errorMessage=”Failed authentication” | stats  count by userIdentity.userName | sort -count để tìm. Ta thấy helpdesk.luke có tới 10 lần  cố gắng đăng nhập vào hệ thống.


<!-- Trang 28 của N05 (1).pdf -->

![Minh chứng trang 28, ảnh 2](images/page-28-image-002.png)

## Câu 2:

![Minh chứng trang 28, ảnh 3](images/page-28-image-003.png)

**Cách làm:** Sau khi xác định compromised account là helpdesk.luke, lọc các hoạt động  của tài khoản này đối với dịch vụ S3. Sử dụng lệnh search index="aws_cloudtrail"  userIdentity.userName="helpdesk.luke" eventSource="s3.amazonaws.com"  eventName="GetObject" | table _time, eventName, requestParameters.bucketName,  requestParameters.key với event name là Get Object


<!-- Trang 29 của N05 (1).pdf -->

![Minh chứng trang 29, ảnh 4](images/page-29-image-004.png)

GetObject là AWS S3 API dùng để đọc/tải nội dung một object. Vì vậy event GetObject  đầu tiên của compromised account được dùng để xác định thời điểm attacker bắt đầu  truy cập dữ liệu trong S3.

## Câu 3:

![Minh chứng trang 29, ảnh 5](images/page-29-image-005.png)

**Cách làm:** Sử dụng kết quả của câu 2,tìm phần mở rộng dwg ở 2 field  requestParameters.bucketName và requestParameters.key. Ta thấy xuất hiện:  requestParameters.key = Product2_CAD_Designs.dwg. Việc liên kết  requestParameters.key với requestParameters.bucketName cho phép xác định chính xác  object nào được attacker đọc và object đó thuộc bucket nào.


<!-- Trang 30 của N05 (1).pdf -->

![Minh chứng trang 30, ảnh 6](images/page-30-image-006.png)

## Câu 4:

![Minh chứng trang 30, ảnh 7](images/page-30-image-007.png)

**Cách làm:** Sử dụng index=“aws_cloudtrail” “userIdentity.userName”=“helpdesk.luke”  eventName=“PutBucketPublicAccessBlock” | table _time,  requestParameters.bucketName, userIdentity.arn

![Minh chứng trang 30, ảnh 8](images/page-30-image-008.png)

## Câu 5:


<!-- Trang 31 của N05 (1).pdf -->

**Cách làm:** phân tích các sự kiện AWS IAM trong CloudTrail để xác định attacker có  thiết lập thêm tài khoản nhằm duy trì quyền truy cập hay không. Bằng cách lọc các  event có eventSource=“iam.amazonaws.com” và eventName=“CreateLoginProfile”, sau  đó kiểm tra trường requestParameters.userName, nhóm xác định tài khoản được  attacker thiết lập là marketing.mark. Event này cho thấy attacker đã tạo thông tin đăng  nhập cho một IAM user mới, qua đó hình thành một cơ chế persistence trong môi  trường AWS.

![Minh chứng trang 31, ảnh 9](images/page-31-image-009.png)

## Câu 6

![Minh chứng trang 31, ảnh 10](images/page-31-image-010.png)


<!-- Trang 32 của N05 (1).pdf -->

**Cách làm:** Sau khi xác định tài khoản mới là marketing.mark, tiếp tục tìm các sự kiện  thêm user vào IAM group bằng cách lọc CloudTrail với  eventName=“AddUserToGroup”và kiểm tra hai trường requestParameters.userName  và requestParameters.groupName. Kết quả cho thấy marketing.mark đã được thêm vào  group Admins, chứng minh attacker không chỉ tạo tài khoản mới mà còn gán account  này vào một nhóm có quyền cao hơn để duy trì và mở rộng quyền truy cập trong môi  trường AWS.

![Minh chứng trang 32, ảnh 11](images/page-32-image-011.png)

HẾT
