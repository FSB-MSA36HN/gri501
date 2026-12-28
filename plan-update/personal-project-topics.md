# 15 đề tài project cá nhân gắn với Ngày Lành

## Mục đích và cách chọn

Danh sách này gợi ý các project cá nhân có thể được đánh giá độc lập, đồng thời đóng góp thành phần hoặc bằng chứng cho project nhóm Ngày Lành. Mỗi đề tài cần có một câu hỏi riêng, đầu ra cá nhân xác định được và tiêu chí đánh giá có thể kiểm tra. Việc cùng dùng dữ liệu, API hoặc code nền của nhóm không thay thế phần thiết kế, triển khai và phân tích riêng của từng sinh viên.

Các đề tài dưới đây là đề xuất, chưa phải kết quả đã làm. Thành viên cần thống nhất với giảng viên về phạm vi, dữ liệu, tiêu chí chấm và phần nào được tính là đóng góp cá nhân trước khi bắt đầu. Nên chọn đề tài có thể hoàn thành trong thời lượng môn học, không phụ thuộc vào user study lớn hoặc dữ liệu nhạy cảm.

### Nguyên tắc để vừa có điểm cá nhân vừa hỗ trợ project nhóm

1. Mỗi người có một repository branch hoặc thư mục làm việc riêng, ghi rõ tác giả và commit/phiên bản.
2. Nêu rõ baseline, câu hỏi nghiên cứu, dữ liệu đầu vào, metric và đầu ra trước khi chạy thử nghiệm.
3. Chia sẻ với project chung qua interface hoặc artifact có thể tích hợp: module, test suite, dataset, benchmark report, design spec hoặc usability report.
4. Không lấy kết quả từ project chung rồi trình bày như kết quả cá nhân. Phân biệt phần nền có sẵn với phần do cá nhân thiết kế/thực hiện.
5. Nếu có người tham gia khảo sát, phỏng vấn hoặc usability test, xin hướng dẫn và chấp thuận cần thiết trước khi thu thập dữ liệu.

## Bảng tổng quan

| ID | Đề tài cá nhân | Trọng tâm | Đóng góp nổi bật cho project chung | Độ khó |
|---|---|---|---|---|
| P01 | Đánh giá semantic parsing tiếng Việt cho DateSpec | NLP, benchmark | Bộ test parser độc lập và phân tích lỗi | Trung bình |
| P02 | Hỏi lại để xử lý yêu cầu mơ hồ | Conversational UX, NLP | Quy tắc clarification và test cases | Trung bình |
| P03 | Sinh giải thích xung đột MUS/MCS dễ hiểu | XAI, HCI | Cải thiện nội dung giải thích và kiểm tra faithfulness | Trung bình–cao |
| P04 | So sánh hồ sơ phong tục và độ nhạy kết quả | Rule engineering, explainability | Công cụ giải thích vì sao profile đổi ngày | Trung bình |
| P05 | Kiểm chứng độc lập lịch âm Việt Nam | Calendar, testing | Tăng độ tin cậy và độ phủ kiểm thử | Trung bình–cao |
| P06 | Kiểm thử property-based cho luật và solver | Software testing | Bộ test tự động tìm lỗi biên | Trung bình |
| P07 | Benchmark robustness cho tiếng Việt không dấu/nhiễu | NLP evaluation | Split robustness và báo cáo khả năng chịu lỗi | Trung bình |
| P08 | Tối ưu tốc độ và chi phí parser | Performance, systems | Cấu hình inference thực dụng hơn | Trung bình |
| P09 | So sánh model/API/local model cho parsing | LLM evaluation | Ma trận chất lượng–độ trễ–chi phí | Trung bình |
| P10 | Thiết kế UI cho xem ngày và giải thích quyết định | HCI, frontend | Prototype hoặc cải thiện luồng giao diện | Trung bình |
| P11 | Khả năng tiếp cận và responsive của Ngày Lành | Accessibility, frontend | Audit và sửa lỗi tiếp cận | Thấp–trung bình |
| P12 | Datasheet và kiểm toán chất lượng VietDateBench | Data quality, research methods | Bộ dữ liệu minh bạch, có kiểm tra độc lập | Trung bình |
| P13 | API security, privacy và threat model | Security, privacy | Báo cáo rủi ro và hardening API | Trung bình–cao |
| P14 | Đánh giá người dùng về giải thích có cấu trúc | HCI, mixed methods | Evidence về khả năng hiểu và sử dụng explanation | Cao |
| P15 | Thiết kế kiến trúc triển khai và observability | DevOps, software architecture | Deployment runbook, metrics và reliability tests | Trung bình |

---

## P01 — Đánh giá semantic parsing tiếng Việt sang DateSpec

**Ý tưởng.** Nghiên cứu mức độ chính xác khi hệ thống chuyển câu tiếng Việt tự nhiên thành DateSpec. Trọng tâm không chỉ là JSON hợp lệ mà là hiểu đúng event, date range, người liên quan, ngày bận và strength của từng điều kiện.

**Câu hỏi gợi ý.** Parser dựa trên luật, parser LLM và parser QLoRA khác nhau thế nào về exact match, field-level F1 và lỗi có ảnh hưởng đến quyết định cuối?

**Phần việc cá nhân.** Xác định schema annotation; tạo hoặc kiểm tra một tập mẫu mới không trùng train/dev; xây evaluator field-level; phân loại lỗi thành omission, hallucination, date normalization, role confusion và hard/soft confusion; so sánh ít nhất hai parser trên cùng split.

**Đầu ra cá nhân.** Dataset nhỏ có gold DateSpec và guideline; script đánh giá; bảng metric; error analysis; báo cáo 5–10 trang. Không dùng challenge DRAFT chưa review làm gold chuẩn duy nhất.

**Đánh giá.** Exact match, micro/macro field F1, schema validity, confusion matrix theo loại trường; báo cáo CI nếu sample size cho phép. Cần phân biệt kết quả trên template với câu độc lập.

**Đóng góp cho nhóm.** Cung cấp benchmark parser đáng tin hơn, chỉ ra field nào cần clarification hoặc cần sửa prompt/parser.

**Rủi ro/phạm vi.** Annotation tốn công và dễ chủ quan. Khóa guideline trước khi chấm; nếu chỉ có ít annotator, báo cáo bất đồng và không tuyên bố tổng quát hóa rộng.

## P02 — Hỏi lại để xử lý yêu cầu mơ hồ

**Ý tưởng.** Thiết kế cơ chế chọn câu hỏi làm rõ khi thiếu ngày, event, tuổi hoặc khi câu có nhiều cách hiểu. So sánh hỏi cố định theo field thiếu với hỏi theo độ bất định hoặc ảnh hưởng đến kết quả.

**Câu hỏi gợi ý.** Câu hỏi clarification nào giúp giảm lỗi quyết định nhiều nhất với số lượt hỏi ít nhất?

**Phần việc cá nhân.** Định nghĩa taxonomy ambiguity; viết bộ tình huống mơ hồ; xây policy chọn câu hỏi; mô phỏng câu trả lời người dùng; đo số lượt hỏi, tỷ lệ phục hồi đúng DateSpec và tỷ lệ hỏi không cần thiết.

**Đầu ra cá nhân.** Clarification policy/specification, test set, module hoặc prototype, evaluation report và ví dụ hội thoại.

**Đánh giá.** Recovery rate của gold fields, final spec exact match, số câu hỏi trung bình, unnecessary-question rate và số trường hợp hỏi sai.

**Đóng góp cho nhóm.** Giúp parser an toàn hơn khi input thiếu hoặc có ambiguity; đưa ra câu hỏi cụ thể thay vì đoán.

**Rủi ro/phạm vi.** Không nên tuyên bố đã cải thiện trải nghiệm người thật nếu chỉ dùng simulated user. Có thể giới hạn vào ba nhóm ambiguity thường gặp.

## P03 — Giải thích MUS/MCS dễ hiểu và faithful

**Ý tưởng.** Cải thiện cách chuyển MUS và MCS thành explanation tiếng Việt để người dùng hiểu điều kiện xung đột, điều kiện nào có thể nới và hệ quả của mỗi phương án.

**Câu hỏi gợi ý.** Cách trình bày nào giúp người đọc nhận diện conflict và chọn relaxation chính xác hơn mà không thêm claim ngoài solver trace?

**Phần việc cá nhân.** Thiết kế 2–3 dạng trình bày (danh sách, bảng, dạng từng bước); định nghĩa rubric faithfulness/readability; tạo các câu explanation từ cùng solver trace; kiểm tra mỗi claim với evidence record.

**Đầu ra cá nhân.** Explanation format/spec, renderer hoặc mockup, bộ test trace-to-text và báo cáo so sánh.

**Đánh giá.** Unsupported-claim rate, coverage of MUS/MCS evidence, task comprehension trên câu hỏi kiểm tra, thời gian hoàn thành và rating readability. User test cần xin chấp thuận nếu thu thập dữ liệu người tham gia.

**Đóng góp cho nhóm.** Giữ nguyên tính đúng của MUS/MCS nhưng làm kết quả dễ đọc và hữu ích hơn trên giao diện.

**Rủi ro/phạm vi.** Không coi điểm hài lòng là bằng chứng correctness. Tách đo faithfulness tự động và hiểu được của người đọc.

## P04 — So sánh hồ sơ phong tục và độ nhạy của khuyến nghị

**Ý tưởng.** Phân tích việc lựa chọn profile làm thay đổi tập ngày hợp lệ, top-ranked date và explanation như thế nào.

**Câu hỏi gợi ý.** Những loại quy tắc/profile nào thường làm thay đổi kết quả nhiều nhất, và làm sao giải thích thay đổi đó cho người dùng?

**Phần việc cá nhân.** Xây report/script so sánh hai hoặc nhiều profiles trên cùng benchmark; tính status flip, top-1 flip, feasible-set overlap và rule-level attribution; đề xuất cách hiển thị thay đổi.

**Đầu ra cá nhân.** Profile comparison module hoặc notebook/script, biểu đồ, test cases và phân tích kết quả.

**Đánh giá.** Tính đúng của set comparison; tỷ lệ request đổi status/top-1; tỷ lệ thay đổi giải thích được bằng rules đã đổi.

**Đóng góp cho nhóm.** Giúp sản phẩm minh bạch về việc quy ước khác nhau có thể cho ngày khác nhau.

**Rủi ro/phạm vi.** Không xếp hạng profile nào là “đúng” về văn hóa. Nghiên cứu chỉ mô tả hệ quả của cấu hình rule.

## P05 — Kiểm chứng độc lập lịch âm Việt Nam

**Ý tưởng.** Rà soát calendar engine bằng một bộ nguồn tham chiếu độc lập, tập trung vào ngày giáp ranh, leap month, solar-term boundary và khác biệt UTC+7.

**Câu hỏi gợi ý.** Những trường hợp biên nào có nguy cơ gây lệch ngày âm hoặc Can Chi, và test strategy nào phát hiện chúng tốt nhất?

**Phần việc cá nhân.** Xây reference fixtures; so sánh conversion qua nhiều năm; kiểm tra round-trip solar↔lunar; phân tích mismatch; viết test cho boundary dates.

**Đầu ra cá nhân.** Bộ fixtures có provenance, test suite, mismatch report và đề xuất sửa nếu tìm thấy lỗi.

**Đánh giá.** Exact agreement với reference trên tập đã xác định; round-trip consistency; số lỗi biên tìm được và regression tests.

**Đóng góp cho nhóm.** Tăng độ tin cậy cho nền tảng mà mọi rule và recommendation phụ thuộc vào.

**Rủi ro/phạm vi.** Nguồn lịch tham chiếu cũng có thể sai hoặc dùng convention khác. Ghi rõ nguồn, timezone, edition và quy tắc đối chiếu.

## P06 — Property-based testing cho rule engine và solver

**Ý tưởng.** Dùng invariant và generated inputs để tìm lỗi mà các ví dụ cố định bỏ sót trong rule evaluation, profile expansion, ranking, MUS/MCS và checker.

**Câu hỏi gợi ý.** Những invariant nào có thể đảm bảo mọi kết quả hợp lệ trên các cấu hình rule và date range khác nhau?

**Phần việc cá nhân.** Viết properties như: checker không chấp nhận ngày vi phạm hard rule; tăng thêm hard constraint không thể làm feasible set rộng hơn; tắt rule không làm feasible set hẹp hơn; mỗi MUS là unsat và mọi subset bỏ một constraint đều sat; MCS không đụng protected constraints.

**Đầu ra cá nhân.** Property-based test suite, seed reproduction report, bug fixes/PR và tài liệu invariant.

**Đánh giá.** Số properties, generated cases, mutation score hoặc seeded bug detection; reproducibility của failure.

**Đóng góp cho nhóm.** Bảo vệ core solver trước regression và tăng bằng chứng correctness ngoài benchmark hiện có.

**Rủi ro/phạm vi.** Generated test không tự chứng minh correctness tuyệt đối. Chọn properties có oracle rõ, giữ seed và lưu failing examples.

## P07 — Robustness với tiếng Việt không dấu và input nhiễu

**Ý tưởng.** Đánh giá ảnh hưởng của bỏ dấu, viết tắt, typo, đảo trật tự câu và cách gọi vai trò đến việc parse request.

**Câu hỏi gợi ý.** Loại perturbation nào làm giảm parser accuracy nhiều nhất, và parser nào suy giảm ít nhất?

**Phần việc cá nhân.** Xây transformation set bảo toàn nghĩa; kiểm tra thủ công một phần mẫu; tạo test split; chạy parser thống nhất; phân tích lỗi theo perturbation.

**Đầu ra cá nhân.** Robustness dataset, transformation script, bảng kết quả theo loại nhiễu và khuyến nghị normalization.

**Đánh giá.** Relative drop so với clean input, exact match/field F1, status accuracy và semantic invariance.

**Đóng góp cho nhóm.** Giúp Ngày Lành dùng được với cách gõ đời thường và ưu tiên sửa normalization có tác động lớn.

**Rủi ro/phạm vi.** Perturbation tự động có thể đổi nghĩa tiếng Việt. Mỗi loại transformation cần ví dụ kiểm tra và loại bỏ trường hợp không bảo toàn nghĩa.

## P08 — Tối ưu tốc độ và chi phí parser

**Ý tưởng.** Đo và giảm latency/cost của pipeline bằng caching, model selection, batching, clarification policy hoặc fallback parser.

**Câu hỏi gợi ý.** Có thể giảm thời gian hoặc chi phí bao nhiêu mà vẫn giữ chất lượng parse trong ngưỡng đã định?

**Phần việc cá nhân.** Thiết lập workload, đo cold/warm latency, tách parse/solver/network time; thử ít nhất hai cấu hình tối ưu; ghi model, hardware và concurrency.

**Đầu ra cá nhân.** Benchmark harness, cấu hình tối ưu, latency/cost report và đề xuất deployment.

**Đánh giá.** p50/p95, throughput, token/API cost hoặc energy proxy; kèm parser accuracy để tránh tối ưu tốc độ bằng cách hy sinh chất lượng.

**Đóng góp cho nhóm.** Cho biết cấu hình nào phù hợp demo hoặc deployment với tài nguyên có hạn.

**Rủi ro/phạm vi.** Kết quả latency phụ thuộc thiết bị và thời điểm. Ghi đầy đủ môi trường; không suy rộng số đo laptop thành SLA cloud.

## P09 — So sánh model cho semantic parsing

**Ý tưởng.** So sánh model hosted và local trong cùng điều kiện, trên cùng request và schema, theo chất lượng, latency, chi phí và khả năng chạy offline.

**Câu hỏi gợi ý.** Model nào có trade-off tốt nhất cho DateSpec parsing ở quy mô project này?

**Phần việc cá nhân.** Chốt model/version/prompt/decoding settings; cache raw outputs; chạy cùng test split; tính metrics và cost; phân loại lỗi.

**Đầu ra cá nhân.** Model comparison table, reproducible configs, error analysis và deployment recommendation.

**Đánh giá.** Exact match, field F1, schema validity, status/top-1 validity, p50/p95 latency và chi phí mỗi request.

**Đóng góp cho nhóm.** Có căn cứ chọn parser model thay vì chọn theo cảm tính.

**Rủi ro/phạm vi.** Model endpoint có thể thay đổi. Khóa version/date, lưu prompt và raw output, không kết luận về model family rộng từ một model.

## P10 — Thiết kế UI cho quyết định và giải thích

**Ý tưởng.** Thiết kế lại hoặc thử nghiệm một flow giúp người dùng hiểu request đã parse, xem ngày đề xuất, đọc lý do và áp dụng relaxation.

**Câu hỏi gợi ý.** Cách trình bày nào giúp người dùng phát hiện parser hiểu sai hoặc chọn relaxation phù hợp hơn?

**Phần việc cá nhân.** Audit flow hiện tại; tạo wireframe/prototype; viết task scenarios; thiết kế interaction cho confirm DateSpec, profile selection, MUS và MCS; thực hiện expert walkthrough hoặc usability test được duyệt.

**Đầu ra cá nhân.** Figma/prototype hoặc frontend component, design rationale, task script và findings report.

**Đánh giá.** Task success, time, critical errors, comprehension questions và accessibility heuristics. Báo rõ nếu test chỉ là expert review.

**Đóng góp cho nhóm.** Giảm khả năng người dùng chấp nhận một DateSpec sai hoặc không hiểu đề xuất nới.

**Rủi ro/phạm vi.** Đừng thay đổi semantics solver trong project UI. Scope vào một flow và vài task đại diện.

## P11 — Accessibility và responsive design

**Ý tưởng.** Kiểm tra liệu planner dùng được với keyboard, screen reader cơ bản, contrast tốt và màn hình nhỏ hay không.

**Câu hỏi gợi ý.** Những lỗi accessibility nào đang cản trở hoàn thành các task chính trong Ngày Lành?

**Phần việc cá nhân.** Audit WCAG-oriented heuristics; kiểm tra keyboard navigation, labels, focus order, contrast và responsive layouts; sửa một tập lỗi ưu tiên; thêm regression checks.

**Đầu ra cá nhân.** Accessibility audit, danh sách issue có severity, các thay đổi frontend và regression test.

**Đánh giá.** Số lỗi theo severity trước/sau, test keyboard completion, automated accessibility scan kèm manual checks.

**Đóng góp cho nhóm.** Cải thiện khả năng dùng thật và chất lượng sản phẩm, đặc biệt trên mobile browser.

**Rủi ro/phạm vi.** Automated scan không đủ chứng minh accessibility. Không tuyên bố tuân thủ đầy đủ nếu chưa có audit phù hợp.

## P12 — Datasheet và kiểm toán chất lượng VietDateBench

**Ý tưởng.** Kiểm tra provenance, phân bố, leakage, label consistency, template bias và giới hạn sử dụng của VietDateBench.

**Câu hỏi gợi ý.** Benchmark đại diện cho loại câu nào, loại câu nào còn thiếu, và điểm số có thể bị thổi phồng bởi quy trình sinh dữ liệu ra sao?

**Phần việc cá nhân.** Audit schema/duplicate; kiểm tra train-dev-test separation; lấy mẫu review theo strata; kiểm tra gold fields; cập nhật datasheet và bias statement.

**Đầu ra cá nhân.** Audit script, sampling log, datasheet phiên bản mới, duplicate/leakage report và đề xuất benchmark policy.

**Đánh giá.** Duplicate rate, schema error rate, label disagreement, coverage theo tags/split và reproducibility.

**Đóng góp cho nhóm.** Tăng độ minh bạch và giúp đọc đúng kết quả benchmark, nhất là phần template và AI-drafted challenge.

**Rủi ro/phạm vi.** Không gọi challenge set là “independent” nếu người tạo/annotator không độc lập. Ghi nguồn gốc chính xác từng split.

## P13 — API security, privacy và threat model

**Ý tưởng.** Rà soát bề mặt rủi ro của API/web app: input validation, request size, rate limiting, secrets, logs, CORS, model-provider data flow và denial-of-service.

**Câu hỏi gợi ý.** Những rủi ro bảo mật và riêng tư nào có thể ảnh hưởng đến bản demo/deployment của Ngày Lành, và biện pháp nào giảm rủi ro với chi phí thấp?

**Phần việc cá nhân.** Vẽ data-flow/threat model; review config và endpoints; chạy kiểm thử được phép; đề xuất và triển khai mitigations; xác minh không log dữ liệu nhạy cảm.

**Đầu ra cá nhân.** Threat model, security checklist/report, config/code changes và test evidence.

**Đánh giá.** Coverage của threat scenarios, số issue được tái hiện/sửa, negative tests và kiểm tra secrets/logging.

**Đóng góp cho nhóm.** Giúp nhóm demo/deploy an toàn và mô tả privacy chính xác.

**Rủi ro/phạm vi.** Chỉ test hệ thống nhóm sở hữu hoặc được phép test. Không tuyên bố “secure” chỉ dựa trên scan tự động.

## P14 — User study về khả năng hiểu explanation

**Ý tưởng.** So sánh cách người dùng hiểu explanation có cấu trúc từ MUS/MCS với một baseline explanation khác, tập trung vào hiểu conflict và chọn sửa phù hợp.

**Câu hỏi gợi ý.** Người tham gia có xác định đúng điều kiện xung đột và hệ quả relaxation không?

**Phần việc cá nhân.** Viết protocol, task, consent/information sheet, randomization plan, rubric và analysis plan; chỉ tuyển người sau khi được duyệt; ẩn danh dữ liệu.

**Đầu ra cá nhân.** Approved study materials, anonymized dataset, analysis script và report. Nếu không kịp duyệt/thu thập, deliverable là protocol và pilot plan, không giả làm kết quả study.

**Đánh giá.** Task accuracy, completion time, comprehension, explanation satisfaction và SUS nếu phù hợp; báo CI và giới hạn sample.

**Đóng góp cho nhóm.** Bổ sung bằng chứng về giá trị sử dụng của explanations, phần mà kiểm thử tự động không trả lời được.

**Rủi ro/phạm vi.** Cần tuân thủ yêu cầu đạo đức/nghiên cứu của trường. Đây là đề tài rủi ro cao hơn vì phụ thuộc chấp thuận và recruitment.

## P15 — Deployment architecture và observability

**Ý tưởng.** Thiết kế và đánh giá quy trình triển khai lặp lại, health checks, request tracing, error reporting và monitoring latency mà không lưu nội dung yêu cầu cá nhân.

**Câu hỏi gợi ý.** Có thể triển khai Ngày Lành theo cách tái lập và phát hiện lỗi nhanh mà vẫn hạn chế dữ liệu được ghi log không?

**Phần việc cá nhân.** Review Docker/deploy files; viết runbook; thêm health/readiness checks và metrics phù hợp; định nghĩa retention/log policy; thử deploy trên môi trường được phép.

**Đầu ra cá nhân.** Deployment runbook, observability configuration, reliability test results và architecture note.

**Đánh giá.** Clean deployment success, recovery behavior, health-check correctness, latency measurement consistency và xác minh log không chứa request body.

**Đóng góp cho nhóm.** Làm demo và deployment dễ tái lập hơn, đồng thời giúp phát hiện sự cố.

**Rủi ro/phạm vi.** Không ghi secrets hoặc dữ liệu đầu vào vào artifact/log. Chốt môi trường test; không đưa claim về production availability nếu chỉ chạy demo.

---

## Gợi ý ghép đề tài theo thế mạnh thành viên

Đây chỉ là gợi ý ban đầu; nhóm nên chọn sau khi kiểm tra yêu cầu chấm cá nhân và thời lượng thực tế.

| Thành viên | Hướng phù hợp để cân nhắc | Lý do |
|---|---|---|
| Tô Thanh Hải | P01, P07 hoặc P12 | Gắn với literature, language evaluation và chất lượng benchmark. |
| Phạm Ngọc Hòa | P04 hoặc P14 | Có thể nghiên cứu tác động của profile hoặc điều phối study; P14 phụ thuộc phê duyệt. |
| Đỗ Quang Hiệp | P05, P06 hoặc P10 | Gắn với core engine, test engineering hoặc frontend interaction. |
| Trịnh Đức Dương | P08, P13 hoặc P15 | Gắn với performance, security hoặc deployment/reliability. |
| Ngô Anh Đức | P03, P09 hoặc P11 | Gắn với explanation evaluation, model comparison hoặc accessibility. |

Mỗi thành viên nên chọn **một đề tài chính**. Có thể phối hợp review dữ liệu hoặc API, nhưng báo cáo cá nhân phải nêu rõ phần tự thiết kế, tự triển khai, tự đánh giá và artifact riêng.

## Mẫu one-page đề cương cá nhân

Trước khi bắt đầu, mỗi thành viên điền mẫu này và xin giảng viên chốt phạm vi:

```text
Personal project title:
Student:
Problem and motivation:
Research question:
What exists in the group project already:
My individual contribution:
Input data and provenance:
Method and baseline:
Metrics / acceptance criteria:
Expected artifact:
Integration point with Ngày Lành:
Risks and ethics requirements:
Timeline and checkpoints:
How I will distinguish my work from shared team work:
Supervisor/lecturer approval date:
```

