# So sánh Risk Profile các ngành

## Thành viên đã đóng góp

| Học viên | Ngành |
|---|---|
| Trần Đức Đăng Khôi (2A202600889) | HR / Tuyển dụng |
| Bùi Ngọc Khánh (2A202600743) | Y tế / symptom checker / health assistant |

## Bảng so sánh các ngành

| Ngành | Harm dễ gặp nhất | Failure mode hay lặp lại | Layer hay bắt đầu lỗi | Risk profile tổng thể | Vì sao? |
|---|---|---|---|---|---|
| HR / Tuyển dụng | Opportunity loss, Dignity loss | Bias / fairness, Escalation failure | Model: training data lịch sử thiên vị; UX: thiếu transparency và thiếu cơ chế appeal | High | Bias xuất hiện từ nhiều nguồn như dữ liệu lịch sử, hardcoded rule, biometric proxy nhưng cùng dẫn tới automated rejection thiếu human review. Một hệ thống có thể ảnh hưởng hàng triệu ứng viên, ví dụ HireVue phục vụ hơn 700 công ty. Hậu quả khó đảo ngược vì cơ hội việc làm đã mất thường không lấy lại được. |
| Giáo dục / AI tutor | Chưa có thành viên phụ trách |  |  |  |  |
| Y tế / symptom checker / health assistant | Injury, Opportunity loss trong tiếp cận chăm sóc | Escalation failure, Bias / fairness, Over-reliance | Model: validation yếu và proxy label sai mục tiêu; Safety: thiếu escalation; UX: over-reliance và alert fatigue | Critical | Harm có thể là injury hoặc chậm can thiệp đe dọa tính mạng. Ba case đều cho thấy AI tác động trực tiếp vào quyết định lâm sàng: triage sai trong Ada Health, bỏ sót 67% ca sepsis ở ngưỡng ESM >= 6, và lệch nguồn lực chăm sóc theo chủng tộc trong case Optum. Dữ liệu sức khỏe cực kỳ nhạy cảm, hậu quả khó hoặc không thể đảo ngược. |
| Mobility / autonomous driving | Chưa có thành viên phụ trách |  |  |  |  |
| Media / news / social / political assistant | Chưa có thành viên phụ trách |  |  |  |  |
| Content creator | Chưa có thành viên phụ trách |  |  |  |  |

## Câu hỏi thảo luận nhóm

| Câu hỏi | Ngành | Lý do |
|---|---|---|
| Ngành nào có Severity tiềm năng cao nhất? | Y tế | Harm có thể là injury, chậm can thiệp, hoặc tử vong; đây là hậu quả khó đảo ngược. HR nghiêm trọng nhưng harm chủ yếu là kinh tế, cơ hội và dignity. |
| Ngành nào có Scale tiềm năng lớn nhất? | Y tế / HR | Symptom checker và HR platform đều có thể triển khai cho hàng triệu người cùng lúc. Optum được ước tính ảnh hưởng khoảng 200 triệu người Mỹ mỗi năm; HireVue phục vụ hơn 700 công ty. |
| Ngành nào có Probability hoặc Frequency cao nhất? | HR | Bias có thể bị baked vào training data; mỗi lần hệ thống chạy là mỗi lần bias tái diễn. Y tế cũng có probability cao, nhưng ca lâm sàng thường đặc thù hơn. |
| Ngành nào xử lý dữ liệu nhạy cảm rõ nhất? | Y tế | Dữ liệu sức khỏe, triệu chứng và lịch sử bệnh là nhóm dữ liệu rất nhạy cảm. HR đứng sau vì có thể xử lý dữ liệu sinh trắc học như khuôn mặt hoặc giọng nói. |
| Ngành nào cần human-in-the-loop rõ nhất? | Y tế | Bác sĩ hoặc điều dưỡng phải là người ra quyết định cuối cùng trong tình huống lâm sàng. HR cũng cần human review, nhưng hậu quả thiếu human review ở y tế nguy hiểm hơn nhiều. |
| Ngành nào cần bar "được ship" cao nhất? | Y tế | Sai trong y tế có thể gây hại thể chất không đảo ngược. HR đứng thứ hai vì có hậu quả pháp lý và mất cơ hội sự nghiệp. |

## Tổng hợp ngắn của nhóm

Từ hai ngành đã phân tích, có thể thấy một pattern chung: harm nghiêm trọng nhất trong AI không chỉ đến từ việc model trả lời sai, mà đến từ automated decision-making thiếu human oversight trong các hệ thống có hậu quả thật với con người.

Y tế và HR là hai ngành có risk profile tương phản rõ nhất ở chiều Severity. HR gây opportunity loss và dignity loss ở quy mô lớn, nhưng hiếm khi gây hại thể chất. Y tế có thể gây injury, chậm can thiệp, hoặc tử vong, nên được đánh giá Critical thay vì High. Tuy nhiên, cả hai ngành đều chia sẻ ba failure pattern chung: Bias / fairness bắt nguồn từ dữ liệu lịch sử hoặc proxy label sai mục tiêu; Escalation failure vì không có mandatory human review trước khi automated decision tác động đến người dùng; và UX opacity khiến người bị ảnh hưởng không biết mình bị đánh giá bởi AI, không biết tiêu chí, và không có cơ chế kháng cáo.

Điểm quan trọng nhất để so sánh giữa các ngành không phải là ngành nào dùng AI nhiều hơn, mà là: khi AI sai, ai chịu hậu quả, hậu quả có thể đảo ngược không, và có người thật nào trong vòng lặp để dừng harm lại không. Đây là bộ ba câu hỏi nên trả lời trước khi ship bất kỳ AI-assisted decision system nào.

Hoàn thành bởi: Trần Đức Đăng Khôi (2A202600889) + Bùi Ngọc Khánh (2A202600743)

Ngày: 30/06/2026

