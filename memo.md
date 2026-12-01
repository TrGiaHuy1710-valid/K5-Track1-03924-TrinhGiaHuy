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
| 02/2019 | Gọi vốn Series A 7 triệu USD do Gradient Ventures (quỹ AI của Google) dẫn, dùng để mở rộng công nghệ AI giọng nói | Chưa có LLM đa năng. Các hệ nhận dạng giọng nói phổ biến được làm để *hiểu* lời nói, không phải để *chấm lỗi* phát âm *(giả định)* | ELSA đi theo hướng tự xây model chấm phát âm, và có một quỹ AI lớn đứng sau hướng đi này | [VnExpress](https://e.vnexpress.net/news/business/companies/english-learning-app-co-founded-by-vietnamese-raises-7-million-3887186.html) · [TechCrunch](https://techcrunch.com/2019/02/26/gradient-ventures-elsa-7-million/) |
| 01/2021 | Series B 15 triệu USD để mở rộng ra quốc tế và làm nền tảng **B2B**: trường ngôn ngữ (IMAP, Speak Up), nền tảng học online (YOLA), doanh nghiệp (Intel, Kimberly Clark) | Covid đẩy việc học lên online; Bloomberg ghi doanh thu ELSA năm 2020 tăng gần 300% | Khách hàng không còn chỉ là người học tự trả tiền, mà thêm trường học và doanh nghiệp mua cho người học | [TechCrunch](https://techcrunch.com/2021/01/31/english-learning-app-elsa-lands-15-million-series-b-for-international-growth-and-its-b2b-platform/) · [Bloomberg](https://www.bloomberg.com/news/articles/2021-01-30/google-backed-app-by-vietnamese-founder-gets-15-million-funding) |
| 01/2022 | Mở **API** cho các nền tảng giáo dục khác nhúng model chấm phát âm của ELSA (đối tác edtech ở Brazil, Ấn Độ, Nhật) | Model được huấn luyện trên kho giọng nói nhiều accent không bản xứ, bắt được lỗi nhịp và ngữ điệu (theo Voicebot.ai) | ELSA không chỉ bán app mà bán chính model, tức là từ "app dùng AI" chuyển thành "nhà cung cấp AI" cho bên khác | [Voicebot.ai](https://voicebot.ai/2022/01/31/elsa-releases-api-for-english-tutor-voice-ai/) · [Trang API](https://elsaspeak.com/en/elsa-api) |
| 09/2023 | Ra **ELSA AI**: bạn hội thoại nhập vai bằng generative AI theo tình huống đời thực, cùng lúc gọi Series C 23 triệu USD | Duolingo ra Duolingo Max chạy GPT-4 có Roleplay ([14/03/2023](https://techcrunch.com/2023/03/14/duolingo-launches-new-subscription-tier-with-access-to-ai-tutor-powered-by-gpt-4)); ChatGPT thêm giọng nói ([25/09/2023](https://openai.com/index/chatgpt-can-now-see-hear-and-speak)) | Lần đầu ELSA bước ra khỏi "chấm phát âm" sang "luyện hội thoại", đúng vào mảng mà model nền làm tốt | [FAQ ELSA AI](https://elsaspeak.com/en/faqs/elsa-ai-feature) · [Blog ELSA](https://blog.elsaspeak.com/en/announcing-global-launch-elsa-ai) · [TechCrunch](https://techcrunch.com/2023/09/12/elsa-series-c) |
| 02/2025 | Ra "AI communication agent" thế hệ mới, lộ trình học cá nhân hoá theo sở thích, nghề và mục tiêu của từng người | GPT-4o ([13/05/2024](https://openai.com/index/hello-gpt-4o/)) cho phép nói chuyện bằng giọng nói gần như tức thì; Speak, app học tiếng được OpenAI đầu tư, gọi 78 triệu USD ([12/2024](https://techcrunch.com/2024/12/10/openai-backed-speak-raises-78m-at-1b-valuation-to-help-users-learn-languages-by-talking-out-loud)) | ELSA định vị lại từ "app sửa phát âm" thành "trợ lý giao tiếp" cá nhân hoá, để không bị so thẳng với ô chat giọng nói miễn phí | [PRWeb (thông cáo của ELSA)](https://www.prweb.com/releases/elsa-unveils-next-gen-ai-features-to-empower-english-learners-worldwide-302371024.html) |

## §2 JTBD và bốn lực

**Người dùng cụ thể:** sinh viên Việt Nam đang ôn IELTS Speaking, đọc và viết khá nhưng phát âm chưa chuẩn, tự học là chính vì không có điều kiện thuê gia sư bản xứ đều đặn *(nhóm do mình chọn để phân tích)*.

**JTBD:** "Khi sắp thi IELTS Speaking mà tự nói thì không biết mình đang sai ở âm nào, tôi muốn được chỉ ra chính xác chỗ sai và luyện lại ngay, mỗi ngày vài phút, không phải hẹn ai, để phát âm không còn kéo điểm Speaking xuống trước ngày thi."

**Cách cũ:** bắt chước giọng trên YouTube và phim; tự thu âm rồi nghe lại; tra phiên âm IPA trong từ điển; học trung tâm hoặc thuê gia sư. Tự học thì **không ai chỉ ra mình sai âm nào**. Có người chỉ ra thì tốn tiền và phải hẹn lịch *(giả định)*. Chính nhà sáng lập ELSA nói tiếng Anh trôi chảy nhưng vẫn thường thiếu tự tin khi phải nói ([CNBC](https://www.cnbc.com/2020/10/15/how-artificial-intelligence-app-elsa-founder-won-googles-investment.html)).

| Lực | Cụ thể với sản phẩm này | Nguồn |
|---|---|---|
| **Đẩy:** cách cũ phiền ở đâu | Tự luyện thì không biết mình sai, nhiều người phát âm sai một từ nhiều năm mà không hay. Gia sư thì đắt, phải hẹn lịch, và nhiều người ngại nói sai trước người khác | Người viết review trên FluentU bất ngờ khi app chỉ ra họ đọc sai một từ ([FluentU](https://www.fluentu.com/blog/reviews/elsa-speak/)). Phần gia sư đắt và ngại nói: *(giả định)* |
| **Kéo:** sản phẩm hút ở điểm nào | Chấm tới **từng âm**, chỉ ra sai ở đâu ngay sau khi nói, luyện một mình lúc nào cũng được | Reviewer G2: không app nào khác ghi âm rồi phân tích như vậy ([G2](https://www.g2.com/products/elsa-speak)). Bài so sánh: ELSA phân tích tới mức âm, ChatGPT voice thì không sửa phát âm ([TalkDrill](https://www.talkdrill.com/blog/compare/elsa-speak-vs-chatgpt-english/), bài do app đối thủ viết) |
| **Thói quen:** điều gì giữ ở cách cũ | Đã quen dùng đồ miễn phí (YouTube, ChatGPT voice); đã quen học theo lớp ở trung tâm, có người kèm và có lịch cố định | ChatGPT voice miễn phí, nói chuyện tự nhiên ([SpeakShark](https://speakshark.com/blog/speak-vs-chatgpt-voice), bài do app đối thủ viết). Thói quen học ở trung tâm: *(giả định)* |
| **Nỗi lo:** lo gì khi đổi | (1) App chấm sai hoặc không nhận giọng. (2) Hết thời gian dùng thử thì bị tự trừ tiền gói năm, khó hoàn tiền. (3) App chủ yếu luyện phát âm, không dạy từ vựng và ngữ pháp | Trustpilot UK 2.5/5, nhiều review than bị trừ tiền gói năm, có người bị trừ 174 USD ([Trustpilot](https://uk.trustpilot.com/review/elsaspeak.com)). Capterra có review than chấm sai, không nhận giọng, phạm vi hẹp ([Capterra](https://www.capterra.com/p/240698/ELSA-Speak/reviews/)) |

**Lực mạnh nhất: Kéo.** Việc "biết chính xác mình sai ở âm nào" là điều cả cách cũ lẫn ChatGPT voice đều chưa làm được. Nhưng lực kéo này nằm đúng ở model chấm phát âm mà ELSA tự xây (§1, 02/2019 và 01/2022). Vì vậy câu hỏi ở §3 là: khi model nền nghe và sửa phát âm được, lực kéo này còn lại bao nhiêu.

## §3 Wrapper hay moat

### Bậc 1 · Bóc lớp

ELSA có **hai lõi AI khác nhau**: model chấm phát âm do ELSA tự xây, và phần hội thoại chạy trên LLM đi thuê. Hai lõi này phải tách ra mới đánh giá đúng được.

| Lớp | Có? | Bằng chứng |
|---|---|---|
| Model nền | **Có, nửa tự làm, nửa đi thuê.** Model nhận dạng và chấm phát âm do ELSA tự xây. Phần hội thoại nối với nhiều LLM, không công khai là của hãng nào | ELSA Efficacy: "ELSA's speech recognition is trained on both native and non-native voice data" và "ELSA connects to multiple LLMs but keeps its own control layer for pedagogy, style, and safety" ([ELSA Efficacy](https://elsaspeak.com/en/efficacy)). LLM cụ thể là gì: không tìm được nguồn |
| Giao diện và prompt | **Có.** Hội thoại nhập vai có phản hồi ngay, lộ trình cá nhân hoá, luyện nhiều accent, avatar và game; app chia 4 tab Coach, AI Chats, Discover, Progress (bản 01/2026) | [Blog ELSA 04/01/2026](https://blog.elsaspeak.com/en/discover-the-new-elsa-speak-experience/) · [FAQ ELSA AI](https://elsaspeak.com/en/faqs/elsa-ai-feature) |
| Quy trình | **Có, ở mảng B2B.** Trung tâm đưa ELSA vào giáo trình; ELSA mô tả bảng theo dõi để giáo viên và quản lý xem tiến độ từng học viên và cả trường. Với người học tự trả tiền thì chỉ có lộ trình học một người | IMAP đưa ELSA vào chương trình học (12/2020); cùng trang mô tả bảng theo dõi theo thời gian thực cho giáo viên ([ELSA × IMAP](https://vn.elsaspeak.com/en/elsa-partners-with-imap-to-educate-millions-in-vietnam/)). Trang không nói IMAP có dùng bảng này hay không |
| Tích hợp vào việc hằng ngày | **Yếu.** ELSA là app riêng, không nằm trong lịch, email hay công cụ học hằng ngày. Có API để bên khác nhúng vào nền tảng của họ | [Trang API](https://elsaspeak.com/en/elsa-api) · đối tác edtech ở Brazil, Ấn Độ, Nhật nhúng API ([Voicebot.ai](https://voicebot.ai/2022/01/31/elsa-releases-api-for-english-tutor-voice-ai/)). Không nằm trong công cụ hằng ngày: *(giả định)* |
| Dữ liệu riêng của khách | **Có, hai loại.** (1) Lịch sử ghi âm và tiến độ của từng người học (tab Progress), dùng để cá nhân hoá. (2) Kho giọng nói accent không bản xứ ELSA tích luỹ từ người dùng | [Blog ELSA 04/01/2026](https://blog.elsaspeak.com/en/discover-the-new-elsa-speak-experience/) · kho giọng nhiều accent không bản xứ ([Voicebot.ai](https://voicebot.ai/2022/01/31/elsa-releases-api-for-english-tutor-voice-ai/)). Quy mô kho: ELSA không công bố, chỉ tự nhận 90 triệu lượt tải ([Malay Mail](https://www.malaymail.com/news/money/mediaoutreach/2026/01/08/90-million-downloads-counting-elsa-speaks-ai-helps-hk-professionals-increase-market-value-and-unlock-global-opportunities/441170)) |
| Cách đánh giá chất lượng | **Có, nhưng do ELSA tự công bố.** ELSA nói điểm của mình khớp 93,88% với giám khảo người và được quy đổi theo CEFR, IELTS, dựa trên "internal studies". Không kèm nghiên cứu công khai. Nghiên cứu độc lập chỉ có vài nghiên cứu nhỏ ở trường học | [ELSA Efficacy](https://elsaspeak.com/en/efficacy) · ví dụ nghiên cứu độc lập: [CALL-EJ](https://callej.org/index.php/journal/article/download/519/439/2179). Không tìm thấy nghiên cứu bình duyệt nào kiểm định model của ELSA |
| Kênh và lòng tin | **Có.** Kênh B2B qua trung tâm, trường học, doanh nghiệp. Kênh luyện thi qua IDP, đơn vị đồng sở hữu IELTS (01/2022): học viên IELTS của IDP được giảm 40% gói ELSA Pro, IDP khuyên học viên luyện với ELSA. Quỹ AI của Google đứng tên nhà đầu tư. **Điểm trừ:** nhiều phàn nàn về tự gia hạn gói năm | [ELSA × IDP](https://vn.elsaspeak.com/announcing-idp-co-owner-of-ielts-partnership-2) · [TechCrunch 2021](https://techcrunch.com/2021/01/31/english-learning-app-elsa-lands-15-million-series-b-for-international-growth-and-its-b2b-platform/) · [Twinkl VN](https://vn.elsaspeak.com/twinkl-vietnam-partnered-with-elsa-speak). Điểm trừ: [Trustpilot 2.5/5](https://uk.trustpilot.com/review/elsaspeak.com) |
| Phụ thuộc model | **Thấp ở phần chấm phát âm** (tự xây). **Dễ đổi ở phần hội thoại**, vì đã nối nhiều LLM. Nhưng chính vì dễ đổi nên phần hội thoại không phải lợi thế riêng của ELSA | [ELSA Efficacy](https://elsaspeak.com/en/efficacy) |

**Nối với §2:** lớp giúp làm JTBD tốt nhất là **model chấm phát âm**: nó tạo ra lực Kéo ("biết chính xác sai âm nào"). Lớp tạo lực giữ mạnh nhất là **kênh B2B và kênh luyện thi**: khi trung tâm đưa ELSA vào giáo trình hay IDP khuyên học viên dùng, người học dùng vì lớp yêu cầu hoặc vì được giới thiệu, không hẳn tự chọn *(giả định)*. Lớp **Kênh và lòng tin** cũng gánh lực Nỗi lo ở §2: chuyện tự trừ tiền gói năm làm lòng tin giảm.

### Bậc 2 và 3 · "Model ngày mai" và "chép trong 6 tháng"

| Lớp (chỉ lớp có) | Model ngày mai: bù model yếu / bền, vì sao | Chép trong 6 tháng (chỉ lớp bền) |
|---|---|---|
| Model chấm phát âm tự xây | **Bù model yếu, nhưng co lại chậm hơn phần hội thoại.** LLM đa năng hiện còn kém xa: thử nghiệm của Microsoft cho GPT-4o chấm phát âm trên Speechocean762 chỉ đạt tương quan 0,47 với điểm người chấm, so với 0,71 của model chuyên dụng (GOPT, Azure) ([arXiv 2503.11229](https://arxiv.org/abs/2503.11229)). Nhưng chính các hãng model đã có công cụ chuyên dụng: Microsoft bán API chấm tới từng âm từ 02/2023, ai cũng thuê được ([Microsoft](https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/speech-pronunciation-assessment-is-generally-available/3740894)). Vậy lợi thế của ELSA không còn là "chỉ mình làm được" | n/a. Đã có hãng model làm đúng việc này cho người dùng cuối: Google Translate ra luyện phát âm bằng AI, chỉ ra phần nào của từ cần sửa (28/04/2026, Android, Mỹ và Ấn Độ, tiếng Anh, Tây Ban Nha, Hindi) ([Android Authority](https://www.androidauthority.com/translate-pronunciation-practice-3661548/), [9to5Google](https://9to5google.com/?p=713066)) |
| Hội thoại nhập vai bằng LLM và prompt | **Bù model yếu.** ChatGPT voice đã nói chuyện tự nhiên và miễn phí ([OpenAI 2023](https://openai.com/index/chatgpt-can-now-see-hear-and-speak), [GPT-4o 2024](https://openai.com/index/hello-gpt-4o/)). ELSA lại đi thuê chính các LLM này | n/a |
| Lộ trình cá nhân hoá, game, avatar | **Bù model yếu.** Xếp bài theo trình độ và mục tiêu là việc LLM làm được khi có lịch sử học. Lớp này chỉ còn giá trị nhờ phần dữ liệu tiến độ bên dưới | n/a |
| API chấm phát âm cho bên khác | **Bù model yếu.** Đối tác giáo dục có thể thuê API của Microsoft thay thế: Longman English Plus của Pearson đã dùng Azure ([Microsoft](https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/speech-pronunciation-assessment-is-generally-available/3740894)) | n/a |
| Dữ liệu giọng accent không bản xứ | **Bền, nhưng chưa kiểm chứng được.** Model đa năng học chủ yếu từ giọng nói *đúng*, còn dữ liệu giọng *sai* có gắn nhãn lỗi theo từng âm thì hiếm. Bộ dữ liệu công khai mà nghiên cứu trên dùng (Speechocean762) chỉ có 5.000 câu từ 250 người học ([arXiv](https://arxiv.org/html/2503.11229v1)). Quy mô kho của ELSA không công bố *(giả định)* | **Cần:** rất nhiều người học không bản xứ ghi âm trong nhiều năm, kèm nhãn lỗi. **Hãng model:** Google có đủ người dùng Translate để thu dữ liệu tương tự sau khi ra tính năng 04/2026 *(giả định)*. **Ghép:** dữ liệu này nuôi model chấm phát âm và cách chấm khớp giám khảo người. Nhưng lớp model đang co lại, nên lợi thế dữ liệu cũng co theo |
| Cách chấm khớp giám khảo người, quy đổi CEFR/IELTS | **Bền nếu đúng như ELSA nói.** Người học IELTS cần biết điểm app gần điểm thi thật đến đâu; muốn vậy phải có người trong nghề chấm mẫu để đối chiếu, việc này không đến từ model. Nhưng con số 93,88% là ELSA tự công bố | **Cần:** đội giám khảo chấm mẫu, dữ liệu đối chiếu với điểm thi thật. **Hãng model:** chưa thấy hãng nào công bố chấm theo band IELTS. **Ghép:** với dữ liệu accent (nhãn lỗi) và với kênh luyện thi (học viên tin điểm quy đổi) |
| Kênh B2B và kênh luyện thi (trung tâm, trường, doanh nghiệp, IDP) | **Bền.** Hợp đồng với trung tâm, giáo trình đã gắn ELSA, bảng theo dõi cho giáo viên, thoả thuận giới thiệu với IDP: những thứ này không đến từ model | **Cần:** đội bán hàng, quan hệ với từng trung tâm, thời gian triển khai ở mỗi thị trường *(giả định: lâu hơn 6 tháng)*. Thoả thuận kiểu IDP là ưu đãi thương mại, đối thủ có thể ký tương tự. **Hãng model:** Microsoft đang bán công cụ chấm phát âm cho chính các nhà làm giáo dục (Pearson), tức là trang bị cho đối thủ B2B của ELSA. **Ghép:** với bảng theo dõi tiến độ và cách chấm quy đổi IELTS |

### Bậc 4 · Kết luận

**Độ dày: vừa.**

Hai lớp tạo ra lực Kéo của ELSA (model chấm phát âm và hội thoại) đều là "bù model yếu". Phần hội thoại đã bị ChatGPT voice làm thay. Phần chấm phát âm thì LLM đa năng chưa làm tốt, nhưng hãng model đã có công cụ chuyên dụng (Microsoft 2023) và đã đưa vào sản phẩm cho người dùng cuối (Google Translate 04/2026). Phần bền nằm ở **kênh B2B và kênh luyện thi, dữ liệu accent, và cách chấm khớp giám khảo người**. Các lớp này ghép với nhau trong mảng luyện thi ở trường và trung tâm, nhưng không giữ được người học tự trả tiền, vì họ có thể bỏ ELSA mà không mất gì nhiều.

> Lớp bọc của ELSA Speak **vừa**, vì lõi tạo ra giá trị cho người học (chấm phát âm, hội thoại) đang bị model nền và công cụ có sẵn của hãng model đuổi kịp, còn các lớp bền (kênh B2B và kênh luyện thi qua IDP, dữ liệu giọng accent, cách chấm khớp giám khảo người) chỉ giữ chặt được khách trường và trung tâm. Kết luận này sai nếu, sau khi Google hay OpenAI mở luyện phát âm tiếng Anh rộng rãi ở Việt Nam, người học tự trả tiền vẫn ở lại vì ELSA chấm giọng Việt chính xác hơn rõ rệt (khi đó lớp bọc dày hơn mình nghĩ), hoặc nếu các trung tâm đối tác chuyển sang API của Microsoft hay Google (khi đó lớp bọc mỏng hơn).

## §4 Dự đoán (6–12 tháng tới)

- **Dự đoán:** Từ nay tới khoảng 12/2027, ELSA sẽ dồn sức vào **khách tổ chức** (trung tâm luyện thi, trường, doanh nghiệp) hơn là người học tự trả tiền. Cụ thể là ELSA sẽ công bố thêm hợp tác B2B, ở Việt Nam hoặc thị trường mới, và bán gói cho tổ chức với điểm nhấn là **chấm quy đổi theo CEFR/IELTS cùng bảng theo dõi học viên cho giáo viên hoặc HR**. Còn app cho người học tự trả tiền sẽ tiếp tục đổi định vị từ "sửa phát âm" sang "trợ lý giao tiếp", và cạnh tranh bằng game và cá nhân hoá thay vì độ chính xác khi chấm.
- **Dựa trên lớp nào ở §3:** đầu tư thêm vào các lớp bền là **kênh B2B, kênh luyện thi** và **cách chấm quy đổi IELTS**, vì lớp tạo lực Kéo cho người học tự trả tiền (model chấm phát âm) không còn là thứ chỉ ELSA làm được.
- **Lập luận:**
  - Hướng B2B đã có từ trước: Series B 01/2021 lấy tiền làm B2B, API 01/2022 bán model cho tổ chức khác (§1).
  - Mảng người học tự trả tiền đang bị ép từ hai phía. Phía ngoài, Google Translate đã đưa luyện phát âm vào app (04/2026, §3). Phía trong, lực Nỗi lo về tự trừ tiền gói năm làm người học tự trả tiền dễ bỏ đi (§2).
  - Nước đi 02/2025 (định vị lại thành trợ lý giao tiếp, §1) và bản app 01/2026 nhiều game, avatar (§3) cho thấy ELSA đã bắt đầu tránh so thẳng độ chính xác chấm phát âm với model nền.
- **Cách kiểm sau 6–12 tháng:**
  - Dự đoán **đúng** nếu có thông cáo hợp tác B2B mới, hoặc trang B2B và gói cho tổ chức được làm mới và đẩy mạnh.
  - Dự đoán **sai** nếu các nước đi tiếp theo của ELSA vẫn chủ yếu là tính năng cho người học tự trả tiền (game, avatar, giảm giá gói năm) và không có hợp tác B2B mới nào được công bố.

## §5 AI log

**Công cụ:** Claude Code (Claude Opus 5.5), có tìm kiếm web và đọc trang web.

**Ranh giới:** Huy chọn sản phẩm, đặt câu hỏi muốn đào, và yêu cầu AI viết từng phần. Nội dung §1–§4 (chọn mốc, JTBD, bốn lực, nhãn từng lớp, độ dày, dự đoán) **do AI đề xuất và viết**. Phần Huy tự phán đoán và kiểm lại được ghi ở cột cuối.

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Dựng khung memo.md theo đề, sửa README sang UTF-8 | AI | Đối chiếu thứ tự tiêu đề với mục "memo.md gồm các phần" của đề |
| Gợi ý sản phẩm (Cursor, ELSA Speak, Perplexity) | AI gợi ý, **Huy chọn** ELSA Speak và tự đặt câu hỏi "tự làm model riêng có thoát phận wrapper không" | n/a |
| Tìm nguồn trên web, chọn 5 mốc §1 | AI | Kiểm từng link (xem 2 dòng dưới) |
| §2: chọn nhóm người dùng, JTBD, bốn lực, lực mạnh nhất | AI viết theo yêu cầu của Huy | Mỗi lực có nguồn; chỗ không có nguồn ghi *(giả định)*; bài so sánh do app đối thủ viết thì ghi chú cạnh link |
| §3: bóc 8 lớp, gắn nhãn, độ dày, câu "sai nếu" | AI viết theo yêu cầu của Huy | Nhãn "bù model yếu / bền" đều kèm lý do và link; đối chiếu lại nguồn (dòng dưới) |
| §4: dự đoán | AI viết theo yêu cầu của Huy | Kiểm trước xem ELSA đã có chấm IELTS chưa để không đoán điều đã xảy ra: trang Speech Analyzer có chế độ IELTS Speaking Test nhưng ghi "coming soon"; bài IDP 01/2022 nói ELSA đã ra tính năng IELTS Speaking. Vì vậy dự đoán không dựa vào "thêm chấm IELTS" |
| **Kiểm link tự động** (02/12/2026) | AI chạy script | Lần 1: 2 link hỏng (blog Series A của ELSA, FAQ cập nhật 2026), đã thay bằng VnExpress và blog ELSA 04/01/2026. Lần 2, sau khi sửa: 34 link, 25 mở được, 9 trả 403 vì trang chặn truy cập tự động (5 bài TechCrunch, Bloomberg, G2, Capterra, Trustpilot) |
| **Đối chiếu nội dung 14 trang nguồn chính** | AI đọc từng trang, so với câu đã viết | Phát hiện **5 chỗ AI viết sai hoặc nói quá nguồn**, đã sửa: (1) AI viết "GPT-4o chấm ở mức câu đã cạnh tranh được với model chuyên dụng"; bài báo nói **ngược lại** (0,47 so với 0,71), đã sửa nhãn và lập luận ở §3. (2) AI gán cho CNBC chuyện "nhóm từng thử speech API của Google"; bài không nói vậy, đã bỏ và ghi bối cảnh là *(giả định)*. (3) AI xếp IDP vào "cách đánh giá chất lượng"; thật ra đó là thoả thuận giảm giá và giới thiệu học viên, đã chuyển sang lớp "Kênh và lòng tin". (4) "early access 05/2023" và "chấm 4 mặt sau mỗi lượt" không có trong FAQ ELSA AI, đã bỏ. (5) Trang Engadget về Google Translate không tải được, đã thay bằng Android Authority và 9to5Google (cùng ngày 28/04/2026) |
| ⏳ **Việc Huy tự làm** | Huy | Mở 9 link bị 403 bằng trình duyệt; lấy 1–2 review 1–2 sao tiếng Việt trên Google Play hoặc App Store; dùng thử app và ghi lại điều thấy được; tự hỏi lại câu "model ngày mai" cho từng lớp ở §3 và quyết định giữ hay đổi nhãn; soát chéo nhãn với bạn cùng bàn |
