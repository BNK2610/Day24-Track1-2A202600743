## 3. Harm Map Worksheets

### Case 1 - Ada Health symptom checker

| High-risk moment | Stakeholder bị ảnh hưởng | Failure mode | Layer bắt đầu lỗi | Harm xảy ra là gì? | Harm lens | Severity | Scale | Probability | Frequency | Vì sao? |
|---|---|---|---|---|---|---|---|---|---|---|
| Bệnh nhân có triệu chứng cấp tính dùng symptom checker và nhận khuyến nghị không đủ khẩn cấp. | Bệnh nhân, người nhà, bác sĩ cấp cứu, hệ thống y tế. | Harmful advice + Escalation failure + Over-reliance | Safety + UX + Model | Bệnh nhân có thể trì hoãn đi khám/cấp cứu, tự chăm sóc sai mức độ, hoặc đánh giá nhẹ dấu hiệu nguy hiểm. | Injury / Misinformation | Critical | High | Medium | Medium | Nếu xảy ra, harm có thể là delayed intervention. Nghiên cứu JMIR cho thấy 14% khuyến nghị triage bị ít nhất 2 bác sĩ đánh giá là unsafe/too risky; tuy nhiên mẫu nhỏ nên probability chấm Medium thay vì High. Scale High vì symptom checker có thể được dùng bởi hàng triệu người. |
| User nhìn kết quả app như kết luận y khoa chính thức. | Bệnh nhân, người nhà, công ty vận hành app. | Over-reliance | UX + Safety | User quá tin vào gợi ý chẩn đoán/triage, không đọc caveat, không gọi bác sĩ khi triệu chứng nặng lên. | Injury / Dignity loss | High | High | Medium | Medium | Ứng dụng dạng chatbot dễ dùng, score usability cao, nhưng nếu UI không nhấn mạnh giới hạn và escalation thì user dễ xem output như lời khuyên y khoa cuối cùng. |

### Case 2 - Epic Sepsis Model

| High-risk moment | Stakeholder bị ảnh hưởng | Failure mode | Layer bắt đầu lỗi | Harm xảy ra là gì? | Harm lens | Severity | Scale | Probability | Frequency | Vì sao? |
|---|---|---|---|---|---|---|---|---|---|---|
| Bệnh nhân nội trú đang bắt đầu sepsis nhưng model không cảnh báo đúng lúc. | Bệnh nhân sepsis, bác sĩ, điều dưỡng, bệnh viện. | Escalation failure | Model + Safety | Chậm nhận diện sepsis, chậm antibiotic hoặc chậm can thiệp, làm tăng nguy cơ deteriorate. | Injury | Critical | High | High | Medium | Trong validation, ở ngưỡng ESM >= 6 model không xác định 1.709/2.552 ca sepsis (67%). Severity Critical vì sepsis là tình huống đe dọa tính mạng. |
| Model tạo nhiều cảnh báo có giá trị dự báo dương tính thấp. | Bác sĩ, điều dưỡng, bệnh nhân khác trong cùng đơn vị. | Over-reliance / Alert fatigue | UX + Model | Clinician mất thời gian xử lý alert, giảm nhạy với cảnh báo thật, nguồn lực bị lệch khỏi bệnh nhân cần ưu tiên. | Injury / Opportunity loss | High | High | High | High | JAMA ghi ESM score >= 6 tạo alert cho 18% hospitalization trong khi PPV thấp; alert fatigue có thể lặp lại mỗi ca trực và ảnh hưởng nhiều bệnh nhân. |

### Case 3 - Optum / commercial health-risk algorithm

| High-risk moment | Stakeholder bị ảnh hưởng | Failure mode | Layer bắt đầu lỗi | Harm xảy ra là gì? | Harm lens | Severity | Scale | Probability | Frequency | Vì sao? |
|---|---|---|---|---|---|---|---|---|---|---|
| Hệ thống dùng risk score để auto-identify bệnh nhân vào chương trình high-risk care management. | Bệnh nhân Black có nhu cầu phức tạp, bệnh nhân White, bác sĩ primary care, health system. | Bias / fairness | Grounding + Model | Bệnh nhân Black có cùng/mức bệnh nặng hơn nhưng bị ưu tiên thấp hơn, mất cơ hội nhận điều phối chăm sóc, slot khám, nurse support và theo dõi thêm. | Opportunity loss / Injury / Dignity loss | High | High | High | High | Paper Science cho thấy sửa bias có thể tăng tỷ lệ bệnh nhân Black được nhận thêm hỗ trợ từ 17,7% lên 46,5%. Lỗi đến từ label/proxy: dự báo chi phí thay vì nhu cầu sức khỏe. |
| Nhóm sản phẩm xem cost prediction là metric tốt vì model predictive accuracy cao với chi phí. | Bệnh nhân thiếu tiếp cận hệ thống y tế, health system, payer. | Bias / fairness + Misuse of proxy | Grounding + Model | Model có vẻ "chính xác" trên label cost nhưng sai mục tiêu đạo đức/lâm sàng, làm tái sản xuất bất bình đẳng đã có trong dữ liệu lịch sử. | Opportunity loss / Dignity loss | High | High | High | High | Race không cần xuất hiện trong feature thì bias vẫn có thể xảy ra khi label bị nhiễm bất bình đẳng. Đây là lỗi thiết kế mục tiêu và dữ liệu, không chỉ là lỗi thuật toán. |

