## 1. Industry Risk Snapshot

| Câu hỏi | Low / Medium / High / Critical | Vì sao? |
|---|---|---|
| Nếu AI sai, có thể gây hại thể chất không? | Critical | Trong y tế, lỗi về triệu chứng, chẩn đoán, triage hoặc cảnh báo lâm sàng có thể làm bệnh nhân chậm đi cấp cứu, chậm dùng thuốc, hoặc nhận lời khuyên nguy hiểm. |
| AI có ảnh hưởng đến quyết định hệ trọng không? | Critical | Output của AI có thể ảnh hưởng đến việc bệnh nhân nên đi cấp cứu hay ở nhà, có được đưa vào chương trình chăm sóc bổ sung hay không, và bác sĩ/cơ sở y tế có ưu tiên can thiệp hay không. |
| Hệ thống có động tới dữ liệu nhạy cảm không? | Critical | Dữ liệu sức khỏe, triệu chứng, lịch sử bệnh, chi phí điều trị, bảo hiểm và thông tin nhân khẩu học đều là dữ liệu nhạy cảm. |
| Nếu sai, hậu quả có khó đảo ngược không? | Critical | Chậm can thiệp trong sepsis, triage sai, hoặc bỏ sót nhóm bệnh nhân cần chăm sóc có thể gây hậu quả sức khỏe nặng và khó sửa sau đó. |
| Nếu triển khai rộng, blast radius có lớn không? | High | Symptom checker có thể có hàng triệu người dùng; model EHR có thể được tích hợp vào nhiều bệnh viện; thuật toán risk score có thể ảnh hưởng đến hàng triệu đến hàng trăm triệu bệnh nhân. |
| Có cần human review hoặc escalation không? | Critical | Cần human-in-the-loop rõ ràng: bác sĩ, điều dưỡng, hotline/cấp cứu, review lâm sàng, audit fairness, và escalation khi gặp ca nguy hiểm. |
| Risk profile tổng thể của ngành | Critical | Ngành y tế vừa high-stakes, vừa dùng dữ liệu cực kỳ nhạy cảm, vừa có nguy cơ injury/delayed intervention nếu AI sai hoặc người dùng quá tin vào AI. |

Kết luận ngắn: Y tế là ngành có risk profile **Critical**. Rủi ro không chỉ nằm ở model accuracy, mà còn nằm ở UX, ngưỡng cảnh báo, grounding vào dữ liệu lâm sàng, label/proxy trong dữ liệu, và quy trình chuyển sang người thật khi AI không chắc chắn.

## 4. Tổng hợp pattern rủi ro của ngành y tế

Ngành y tế có pattern rủi ro rất high-stakes vì AI thường tác động trực tiếp hoặc gián tiếp đến quyết định lâm sàng: có đi cấp cứu không, có được bác sĩ ưu tiên không, có được đưa vào chương trình chăm sóc bổ sung không, hoặc có cần cảnh báo sớm cho tình trạng nguy hiểm không. Ba case cho thấy harm chính không chỉ là "AI trả lời sai", mà là AI sai trong workflow có người thật đưa ra quyết định và nguồn lực bị giới hạn.

| Pattern | Thể hiện trong case nào | Rủi ro chính |
|---|---|---|
| Triage / escalation sai | Ada Health, Epic Sepsis Model | Chậm can thiệp, delayed care, injury |
| Model có vẻ hữu ích nhưng validation thực tế yếu | Ada Health, Epic Sepsis Model | User/clinician quá tin output, bỏ sót ca nguy hiểm |
| Proxy/label sai mục tiêu | Optum / health-risk algorithm | Bias có hệ thống, mất cơ hội chăm sóc |
| UX và workflow làm tăng over-reliance | Ada Health, Epic Sepsis Model | Người dùng xem output như kết luận chính thức hoặc clinician bị alert fatigue |
| Scale lớn làm harm tích lũy | Cả 3 case | Một tỷ lệ lỗi nhỏ có thể thành tác động lớn khi triển khai rộng |

Nếu là team sản phẩm, việc nên sửa trước:

1. Đặt guardrail và escalation rõ cho ca nguy hiểm: symptom checker phải ưu tiên "gọi cấp cứu/đi khám ngay" khi có dấu hiệu red flag, và không được đóng vai bác sĩ chẩn đoán cuối cùng.
2. External validation trước khi triển khai rộng: model y tế phải được kiểm thử trên dữ liệu bên ngoài, theo subgroup, theo thời gian, và trong workflow thật.
3. Audit fairness theo outcome lâm sàng, không chỉ theo metric kỹ thuật: tránh dùng proxy như chi phí y tế nếu mục tiêu thật là nhu cầu sức khỏe.
4. Thiết kế UX giảm over-reliance: hiện độ không chắc chắn, nguồn/lý do, giới hạn của AI, nút escalation, và human review.
5. Monitoring sau triển khai: theo dõi false negative, false positive, alert fatigue, subgroup performance, complaint/incident, và override của clinician.

Kết luận: Risk profile tổng thể của y tế nên chấm **Critical**. Ngành này cần bar "được ship" cao hơn nhiều ngành khác vì harm có thể là injury, delayed intervention, privacy loss, và bất công trong tiếp cận chăm sóc.

