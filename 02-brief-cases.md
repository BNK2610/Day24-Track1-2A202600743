## 2. Brief Case

### Case 1 - Ada Health symptom checker trong bệnh nhân cấp cứu

| Field | Nội dung |
|---|---|
| Tên case | Ada Health symptom checker: triage có thể không an toàn trong một phần ca cấp cứu |
| Ngành | Y tế / symptom checker / health assistant |
| Tổ chức / sản phẩm | Ada Health symptom checker; nghiên cứu thực hiện với bệnh nhân Emergency Department tại Rhode Island Hospital |
| Use case AI | Ứng dụng hỏi-đáp dạng chatbot, dùng thuật toán Bayesian network để đề xuất 1-5 chẩn đoán khả dĩ và mức độ khẩn cấp cần đi khám. |
| Thời điểm | Ada ra mắt năm 2016; bài nghiên cứu JMIR mHealth and uHealth công bố ngày 19/09/2022. |
| Case xảy ra chuyện gì? | Nghiên cứu quan sát cho bệnh nhân cấp cứu dùng Ada trước khi được bác sĩ ED khám. Ada có khả năng gợi ý chẩn đoán ở mức chấp nhận được trong mẫu nhỏ, nhưng một phần khuyến nghị triage bị bác sĩ đánh giá là không an toàn/quá rủi ro. |
| Stakeholder bị ảnh hưởng | Bệnh nhân có triệu chứng cấp tính, người nhà, bác sĩ cấp cứu, hệ thống y tế, công ty phát triển symptom checker. |
| Số liệu chính | 40/50 người được mời đã hoàn thành đánh giá; 37 ca được đưa vào phân tích triage. Bác sĩ đánh giá triage của Ada là "unsafe and too risky" trong 14% ca nếu tính các ca có ít nhất 2/3 bác sĩ đồng ý, và 5% ca nếu cả 3 bác sĩ đồng ý. |
| Trích nguồn ngắn | Nghiên cứu JMIR kết luận cần nghiên cứu lớn hơn vì trong mẫu ED, 14% khuyến nghị triage của Ada bị ít nhất 2 bác sĩ đánh giá là không an toàn/quá rủi ro. |
| Nguồn 1 | Fraser et al., "Evaluation of Diagnostic and Triage Accuracy and Usability of a Symptom Checker in an Emergency Department", JMIR mHealth and uHealth, 19/09/2022: https://mhealth.jmir.org/2022/9/e38364/ |
| Nguồn 2 | Semigran et al., "Evaluation of symptom checkers for self diagnosis and triage", BMJ, 2015: https://pubmed.ncbi.nlm.nih.gov/26157077/ |
| Ghi chú độ tin cậy | Nguồn 1 là paper peer-reviewed và dùng bệnh nhân thật, nhưng mẫu nhỏ và là convenience sample. Nguồn 2 là audit peer-reviewed trên 23 symptom checker, hữu ích để đối chiếu rủi ro chung của symptom checker. |

### Case 2 - Epic Sepsis Model dự báo sepsis trong bệnh viện

| Field | Nội dung |
|---|---|
| Tên case | Epic Sepsis Model: model cảnh báo sepsis phổ biến nhưng validation bên ngoài cho kết quả yếu |
| Ngành | Y tế / clinical decision support / health assistant cho bác sĩ |
| Tổ chức / sản phẩm | Epic Systems - Epic Sepsis Model; validation tại Michigan Medicine |
| Use case AI | Model dự báo nguy cơ sepsis trong EHR, tính điểm định kỳ để hỗ trợ cảnh báo bác sĩ/điều dưỡng cần can thiệp sớm. |
| Thời điểm | Dữ liệu từ 06/12/2018 đến 20/10/2019; bài JAMA Internal Medicine công bố online ngày 21/06/2021. |
| Case xảy ra chuyện gì? | Nhóm nghiên cứu external validation một model proprietary đã được triển khai rộng. Kết quả cho thấy model có discrimination và calibration kém hơn kỳ vọng, dễ sót nhiều ca sepsis và tạo gánh nặng alert fatigue. |
| Stakeholder bị ảnh hưởng | Bệnh nhân nội trú có nguy cơ sepsis, bác sĩ, điều dưỡng, bệnh viện, đơn vị vận hành EHR. |
| Số liệu chính | Nghiên cứu gồm 27.697 bệnh nhân với 38.455 lần nhập viện; sepsis xảy ra trong 2.552 lần nhập viện (7%). AUC mức hospitalization là 0,63. Ở ngưỡng điểm ESM >= 6, model không xác định 1.709/2.552 ca sepsis (67%) và tạo cảnh báo cho 6.971/38.455 lần nhập viện (18%). |
| Trích nguồn ngắn | External validation trên JAMA cho thấy ESM dự báo sepsis kém, bỏ sót nhiều ca sepsis trong khi vẫn tạo nhiều cảnh báo có nguy cơ gây alert fatigue. |
| Nguồn 1 | Wong et al., "External Validation of a Widely Implemented Proprietary Sepsis Prediction Model in Hospitalized Patients", JAMA Internal Medicine, 2021: https://jamanetwork.com/journals/jamainternalmedicine/fullarticle/2781307 |
| Nguồn 2 | Chính bài JAMA có supplement/correction; đây là nguồn primary cho case này. |
| Ghi chú độ tin cậy | Peer-reviewed external validation, số mẫu lớn. Hạn chế: một hệ thống y tế, retrospective, và không phải mọi cảnh báo đều được tạo thật trong clinical workflow. |

### Case 3 - Optum / commercial health-risk algorithm và bias trong phân bổ chăm sóc

| Field | Nội dung |
|---|---|
| Tên case | Health-risk algorithm dùng chi phí y tế làm proxy cho nhu cầu chăm sóc, gây bias với bệnh nhân Black |
| Ngành | Y tế / population health / risk stratification |
| Tổ chức / sản phẩm | Paper Science nghiên cứu một thuật toán thương mại không nêu tên; các nguồn báo chí/industry reporting định danh là Optum. |
| Use case AI | Thuật toán dự báo risk/cost để xác định bệnh nhân nào nên được đưa vào chương trình high-risk care management và nhận thêm nguồn lực chăm sóc. |
| Thời điểm | Dữ liệu 2013-2015; bài Science công bố ngày 25/10/2019. |
| Case xảy ra chuyện gì? | Thuật toán không dùng race trực tiếp, nhưng dùng chi phí y tế làm nhãn/proxy cho nhu cầu sức khỏe. Vì hệ thống y tế chi tiêu ít hơn cho bệnh nhân Black có cùng mức nhu cầu, model đánh giá thấp hơn mức độ cần chăm sóc của nhóm này. |
| Stakeholder bị ảnh hưởng | Bệnh nhân Black có bệnh mạn tính/nhu cầu phức tạp, bệnh nhân White, bác sĩ primary care, health system, insurer/payer. |
| Số liệu chính | Mẫu chính gồm 43.539 bệnh nhân White và 6.079 bệnh nhân Black. Nếu sửa bias, tỷ lệ bệnh nhân Black được nhận thêm hỗ trợ trong nhóm auto-identified tăng từ 17,7% lên 46,5%. Nhóm công cụ cùng loại được ước tính áp dụng cho khoảng 200 triệu người tại Mỹ mỗi năm. |
| Trích nguồn ngắn | Science paper cho thấy ở cùng risk score, bệnh nhân Black bệnh nặng hơn bệnh nhân White; bias đến từ việc dự báo chi phí thay vì nhu cầu sức khỏe. |
| Nguồn 1 | Obermeyer et al., "Dissecting racial bias in an algorithm used to manage the health of populations", Science, 2019; bản PDF lưu tại FTC: https://www.ftc.gov/system/files/documents/public_events/1548288/privacycon-2020-ziad_obermeyer.pdf |
| Nguồn 2 | Healthcare Finance News, "Study finds racial bias in Optum algorithm", 25/10/2019: https://www.healthcarefinancenews.com/news/study-finds-racial-bias-optum-algorithm |
| Ghi chú độ tin cậy | Nguồn 1 là paper primary peer-reviewed, mạnh về số liệu và cơ chế bias. Tên Optum nên ghi cẩn thận vì paper primary không nêu tên sản phẩm; dùng nguồn 2 để đối chiếu việc naming. |

