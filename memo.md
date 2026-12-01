# Teardown: ELSA Speak

- **Họ tên:** Trịnh Gia Huy
- **Mã học viên:** 03924
- **Sản phẩm:** ELSA Speak · [trang chủ](https://vn.elsaspeak.com/)
- **Vì sao chọn sản phẩm này:** ELSA Speak tự làm model riêng thì có thoát được phận wrapper không, có bị lép vế khi các provider chuyển lên application

> Điều gì khẳng định đều có link, hoặc ghi rõ *(giả định)*.

---

## §1 Timeline

| Thời điểm | Nước đi | Bối cảnh lúc đó | Vì sao là nước đi lớn | Link |
|---|---|---|---|---|
| 02/2019 | Gọi vốn Series A 7 triệu USD do Gradient Ventures (quỹ AI của Google) dẫn, dùng để mở rộng công nghệ AI giọng nói và tuyển thêm kỹ sư AI | Chưa có LLM. Nhóm sáng lập từng cân nhắc dùng speech API của Google nhưng bỏ, vì API đó được làm để *hiểu ý* người nói dù phát âm sai, còn ELSA cần *bắt lỗi* phát âm ([CNBC](https://www.cnbc.com/2020/10/15/how-artificial-intelligence-app-elsa-founder-won-googles-investment.html)) | ELSA chọn tự xây model chấm phát âm thay vì đi thuê, và có một quỹ AI lớn đứng sau xác nhận hướng đi này | [TechCrunch](https://techcrunch.com/2019/02/26/gradient-ventures-elsa-7-million/) · [Blog ELSA](https://blog.elsaspeak.com/elsa-raises-7-million-in-series-a-funding-bringing-the-worlds-most-advanced-ai-for-pronunciation-to-more-language-learners-around-the-globe/) |
| 01/2021 | Series B 15 triệu USD để mở rộng ra quốc tế và làm nền tảng **B2B**: trường ngôn ngữ (IMAP, Speak Up), nền tảng học online (YOLA), doanh nghiệp (Intel, Kimberly Clark) | Covid đẩy việc học lên online; Bloomberg ghi doanh thu ELSA năm 2020 tăng gần 300% | Khách hàng không còn chỉ là người học tự trả tiền, mà thêm trường học và doanh nghiệp mua cho người học | [TechCrunch](https://techcrunch.com/2021/01/31/english-learning-app-elsa-lands-15-million-series-b-for-international-growth-and-its-b2b-platform/) · [Bloomberg](https://www.bloomberg.com/news/articles/2021-01-30/google-backed-app-by-vietnamese-founder-gets-15-million-funding) |
| 01/2022 | Mở **API** cho các nền tảng giáo dục khác nhúng model chấm phát âm của ELSA (đối tác ở Brazil, Ấn Độ, Nhật) | Model được huấn luyện trên kho giọng nói có accent không bản xứ, bắt được lỗi nhịp và ngữ điệu (theo Voicebot.ai) | ELSA không chỉ bán app mà bán chính model, tức là từ "app dùng AI" chuyển thành "nhà cung cấp AI" cho bên khác | [Voicebot.ai](https://voicebot.ai/2022/01/31/elsa-releases-api-for-english-tutor-voice-ai/) · [Trang API](https://elsaspeak.com/en/elsa-api) |
| 05–09/2023 | Ra **ELSA AI**: hội thoại nhập vai bằng generative AI, có chấm phát âm, từ vựng, ngữ pháp sau mỗi lượt (early access 5/2023, ra toàn cầu 9/2023), cùng lúc gọi Series C 23 triệu USD | Duolingo ra Duolingo Max chạy GPT-4 có Roleplay ([14/03/2023](https://techcrunch.com/2023/03/14/duolingo-launches-new-subscription-tier-with-access-to-ai-tutor-powered-by-gpt-4)); ChatGPT thêm giọng nói ([25/09/2023](https://openai.com/index/chatgpt-can-now-see-hear-and-speak)) | Lần đầu ELSA bước ra khỏi "chấm phát âm" sang "luyện hội thoại", đúng vào mảng mà model nền làm tốt | [TechCrunch](https://techcrunch.com/2023/09/12/elsa-series-c) · [FAQ ELSA AI](https://elsaspeak.com/en/faqs/elsa-ai-feature) · [Blog ELSA](https://blog.elsaspeak.com/en/announcing-global-launch-elsa-ai) |
| 02/2025 | Ra "AI communication agent" thế hệ mới, lộ trình học cá nhân hoá theo sở thích, nghề và mục tiêu của từng người | GPT-4o ([13/05/2024](https://openai.com/index/hello-gpt-4o/)) cho phép nói chuyện bằng giọng nói gần như tức thì; Speak, app học tiếng được OpenAI đầu tư, gọi 78 triệu USD ([12/2024](https://techcrunch.com/2024/12/10/openai-backed-speak-raises-78m-at-1b-valuation-to-help-users-learn-languages-by-talking-out-loud)) | ELSA định vị lại từ "app sửa phát âm" thành "trợ lý giao tiếp" cá nhân hoá, để không bị so thẳng với ô chat giọng nói miễn phí | [PRWeb (thông cáo của ELSA)](https://www.prweb.com/releases/elsa-unveils-next-gen-ai-features-to-empower-english-learners-worldwide-302371024.html) |

## §2 JTBD và bốn lực

**Người dùng cụ thể:** sinh viên Việt Nam đang ôn IELTS Speaking, đọc và viết khá nhưng phát âm chưa chuẩn, tự học là chính vì không có điều kiện thuê gia sư bản xứ đều đặn *(nhóm do mình chọn để phân tích)*.

**JTBD:** "Khi sắp thi IELTS Speaking mà tự nói thì không biết mình đang sai ở âm nào, tôi muốn được chỉ ra chính xác chỗ sai và luyện lại ngay, mỗi ngày vài phút, không phải hẹn ai, để phát âm không còn kéo điểm Speaking xuống trước ngày thi."

**Cách cũ:** bắt chước giọng trên YouTube và phim; tự thu âm rồi nghe lại; tra phiên âm IPA trong từ điển; học trung tâm hoặc thuê gia sư. Tự học thì **không ai chỉ ra mình sai âm nào**. Có người chỉ ra thì tốn tiền và phải hẹn lịch. Chính nhà sáng lập ELSA cũng gặp cảnh này: nói trôi chảy nhưng vẫn phát âm sai mà không biết ([CNBC](https://www.cnbc.com/2020/10/15/how-artificial-intelligence-app-elsa-founder-won-googles-investment.html)).

| Lực | Cụ thể với sản phẩm này | Nguồn |
|---|---|---|
| **Đẩy:** cách cũ phiền ở đâu | Tự luyện thì không biết mình sai, nhiều người phát âm sai một từ nhiều năm mà không hay. Gia sư thì đắt, phải hẹn lịch, và nhiều người ngại nói sai trước người khác | Người viết review trên FluentU bất ngờ khi app chỉ ra họ đọc sai một từ ([FluentU](https://www.fluentu.com/blog/reviews/elsa-speak/)). Phần gia sư đắt và ngại nói: *(giả định)* |
| **Kéo:** sản phẩm hút ở điểm nào | Chấm tới **từng âm**, chỉ ra sai ở đâu ngay sau khi nói, luyện một mình lúc nào cũng được | Reviewer G2: không app nào khác ghi âm rồi phân tích như vậy ([G2](https://www.g2.com/products/elsa-speak)). Bài so sánh: ELSA phân tích tới mức âm, ChatGPT voice thì không sửa phát âm ([TalkDrill](https://www.talkdrill.com/blog/compare/elsa-speak-vs-chatgpt-english/), bài do app đối thủ viết) |
| **Thói quen:** điều gì giữ ở cách cũ | Đã quen dùng đồ miễn phí (YouTube, ChatGPT voice); đã quen học theo lớp ở trung tâm, có người kèm và có lịch cố định | ChatGPT voice miễn phí, nói chuyện tự nhiên ([SpeakShark](https://speakshark.com/blog/speak-vs-chatgpt-voice), bài do app đối thủ viết). Thói quen học ở trung tâm: *(giả định)* |
| **Nỗi lo:** lo gì khi đổi | (1) App chấm sai hoặc không nhận giọng. (2) Hết thời gian dùng thử thì bị tự trừ tiền gói năm, khó hoàn tiền. (3) App chủ yếu luyện phát âm, không dạy từ vựng và ngữ pháp | Trustpilot UK 2.5/5, nhiều review than bị trừ tiền gói năm, có người bị trừ 174 USD ([Trustpilot](https://uk.trustpilot.com/review/elsaspeak.com)). Capterra có review than chấm sai, không nhận giọng, phạm vi hẹp ([Capterra](https://www.capterra.com/p/240698/ELSA-Speak/reviews/)) |

**Lực mạnh nhất: Kéo.** Việc "biết chính xác mình sai ở âm nào" là điều cả cách cũ lẫn ChatGPT voice đều chưa làm được. Nhưng lực kéo này nằm đúng ở model chấm phát âm mà ELSA tự xây (§1, 02/2019 và 01/2022). Vì vậy câu hỏi ở §3 là: khi model nền nghe và sửa phát âm được, lực kéo này còn lại bao nhiêu.

## §3 Wrapper hay moat

### Bậc 1 · Bóc lớp

| Lớp | Có? | Bằng chứng (link / ảnh / điều thấy khi dùng thử) |
|---|---|---|
| Model nền | … | … |
| Giao diện và prompt | … | … |
| Quy trình | … | … |
| Tích hợp vào việc hằng ngày | … | … |
| Dữ liệu riêng của khách | … | … |
| Cách đánh giá chất lượng | … | … |
| Kênh và lòng tin | … | … |
| Phụ thuộc model | … | … |

**Nối với §2:** lớp giúp làm JTBD tốt hơn là …; lớp tạo lực giữ mạnh nhất là …

### Bậc 2 và 3 · "Model ngày mai" và "chép trong 6 tháng"

| Lớp (chỉ lớp có) | Model ngày mai: bù model yếu / bền, vì sao | Chép trong 6 tháng: cần gì, hãng model đã bước vào chưa (link), ghép với lớp nào |
|---|---|---|
| … | … | … |
| … | … | … |
| … | … | … |

### Bậc 4 · Kết luận

**Độ dày:** mỏng / vừa / dày

> Lớp bọc của [sản phẩm] [mỏng / vừa / dày], vì [lý do]. Kết luận này sai nếu [điều gì xảy ra].

## §4 Dự đoán (6–12 tháng tới)

- **Dự đoán:** …
- **Dựa trên lớp nào ở §3:** …
- **Lập luận (trỏ về nước đi ở §1 hoặc lực ở §2):** …

## §5 AI log

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Dựng khung tiêu đề và bảng trống cho memo.md, sửa README sang UTF-8 | AI (Claude Code) | Không tạo nội dung bài; tự đối chiếu khung với đề |
| Chọn sản phẩm và câu hỏi muốn đào | AI gợi ý 3 sản phẩm (Cursor, ELSA Speak, Perplexity); Huy chọn ELSA Speak và tự đặt câu hỏi | n/a |
| §1: tìm nguồn trên web, đề xuất 7 mốc, viết bảng 5 mốc (bối cảnh, vì sao lớn) | AI (Claude Code, có tìm web) | ⏳ Huy mở lại từng link, kiểm ngày và nội dung từng mốc |
| §2: chọn nhóm người dùng, viết JTBD, bốn lực, lực mạnh nhất, kèm review thật (G2, Capterra, Trustpilot) | AI viết theo yêu cầu của Huy | ⏳ Huy kiểm lại các trích dẫn review; bổ sung review 1–2 sao tiếng Việt và trải nghiệm dùng thử |
