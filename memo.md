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

ELSA có **hai lõi AI khác nhau**: model chấm phát âm do ELSA tự xây, và phần hội thoại chạy trên LLM đi thuê. Hai lõi này phải tách ra mới đánh giá đúng được.

| Lớp | Có? | Bằng chứng |
|---|---|---|
| Model nền | **Có, nửa tự làm, nửa đi thuê.** Model chấm phát âm do ELSA tự xây, huấn luyện trên giọng bản xứ và không bản xứ. Phần hội thoại (ELSA AI) nối với nhiều LLM, không công khai là của hãng nào | Trang Efficacy của ELSA: recognizer được huấn luyện trên dữ liệu giọng bản xứ và không bản xứ; ELSA nối với nhiều LLM nhưng giữ lớp kiểm soát riêng về sư phạm, văn phong, an toàn ([ELSA Efficacy](https://elsaspeak.com/en/efficacy)). ELSA không dùng API nhận giọng có sẵn của các trợ lý ảo lớn ([Dell](https://www.dell.com/nl-be/perspectives/ai-app-helps-non-native-english-speakers-ace-pronunciation/)). LLM cụ thể là gì: không tìm được nguồn |
| Giao diện và prompt | **Có.** Hội thoại nhập vai theo tình huống, chấm 4 mặt sau mỗi lượt, lộ trình cá nhân hoá, game và avatar (bản 2026) | [FAQ ELSA AI](https://elsaspeak.com/en/faqs/elsa-ai-feature) · [FAQ cập nhật 2026](https://elsaspeak.com/en/faqs/your-elsa-speak-experience-is-getting-better) |
| Quy trình | **Có, ở mảng B2B.** Trung tâm đưa ELSA vào giáo trình; giáo viên theo dõi kết quả của học viên. Với người học tự trả tiền thì chỉ có lộ trình học một người | IMAP đưa ELSA vào chương trình học ([ELSA × IMAP](https://vn.elsaspeak.com/en/elsa-partners-with-imap-to-educate-millions-in-vietnam/)). Giáo viên theo dõi học viên: chỉ thấy qua mô tả gián tiếp, chưa xem được sản phẩm *(giả định)* |
| Tích hợp vào việc hằng ngày | **Yếu.** ELSA là app riêng, không nằm trong lịch, email hay công cụ học hằng ngày. Có API để bên khác nhúng vào nền tảng của họ | [Trang API](https://elsaspeak.com/en/elsa-api) · đối tác edtech ở Brazil, Ấn Độ, Nhật nhúng API ([Voicebot.ai](https://voicebot.ai/2022/01/31/elsa-releases-api-for-english-tutor-voice-ai/)). Không nằm trong công cụ hằng ngày: *(giả định, Huy kiểm khi dùng thử)* |
| Dữ liệu riêng của khách | **Có, hai loại.** (1) Lịch sử ghi âm và tiến độ của từng người học, dùng để cá nhân hoá. (2) Kho giọng nói accent không bản xứ ELSA tích luỹ từ người dùng | ELSA AI nhớ kết quả cũ để chỉnh bài ([TechCrunch 2023](https://techcrunch.com/2023/09/12/elsa-series-c)). Quy mô kho giọng: ELSA không công bố, chỉ tự nhận 90 triệu lượt tải ([Malay Mail](https://www.malaymail.com/news/money/mediaoutreach/2026/01/08/90-million-downloads-counting-elsa-speaks-ai-helps-hk-professionals-increase-market-value-and-unlock-global-opportunities/441170)) |
| Cách đánh giá chất lượng | **Có, nhưng phần lớn do ELSA tự đánh giá.** Thang điểm theo CEFR; hợp tác với IDP, đơn vị đồng sở hữu kỳ thi IELTS. Nghiên cứu độc lập chỉ có vài nghiên cứu nhỏ ở trường học | [ELSA Efficacy](https://elsaspeak.com/en/efficacy) ("internal studies") · [ELSA × IDP](https://vn.elsaspeak.com/announcing-idp-co-owner-of-ielts-partnership-2) · ví dụ nghiên cứu độc lập: [CALL-EJ](https://callej.org/index.php/journal/article/download/519/439/2179). Không tìm thấy nghiên cứu bình duyệt nào kiểm định model của ELSA |
| Kênh và lòng tin | **Có.** Kênh B2B qua trung tâm, trường học và doanh nghiệp; IDP và quỹ AI của Google đứng tên. **Điểm trừ:** nhiều phàn nàn về tự gia hạn gói năm | B2B: [TechCrunch 2021](https://techcrunch.com/2021/01/31/english-learning-app-elsa-lands-15-million-series-b-for-international-growth-and-its-b2b-platform/), [Twinkl VN](https://vn.elsaspeak.com/twinkl-vietnam-partnered-with-elsa-speak). Điểm trừ: [Trustpilot 2.5/5](https://uk.trustpilot.com/review/elsaspeak.com) |
| Phụ thuộc model | **Thấp ở phần chấm phát âm** (tự xây). **Dễ đổi ở phần hội thoại**, vì đã nối nhiều LLM. Nhưng chính vì dễ đổi nên phần hội thoại không phải lợi thế riêng của ELSA | [ELSA Efficacy](https://elsaspeak.com/en/efficacy) |

**Nối với §2:** lớp giúp làm JTBD tốt nhất là **model chấm phát âm**: nó tạo ra lực Kéo ("biết chính xác sai âm nào"). Lớp tạo lực giữ mạnh nhất là **kênh B2B**: khi trung tâm hay trường đưa ELSA vào giáo trình, người học dùng vì lớp yêu cầu chứ không tự chọn *(giả định)*. Lớp **Kênh và lòng tin** cũng gánh lực Nỗi lo ở §2: chuyện tự trừ tiền gói năm làm lòng tin giảm.

### Bậc 2 và 3 · "Model ngày mai" và "chép trong 6 tháng"

| Lớp (chỉ lớp có) | Model ngày mai: bù model yếu / bền, vì sao | Chép trong 6 tháng (chỉ lớp bền) |
|---|---|---|
| Model chấm phát âm tự xây | **Bù model yếu, đang co lại.** Giá trị của lớp này có được vì model đa năng từng không chấm được tới từng âm. Khoảng cách đó đang hẹp lại: Microsoft bán sẵn API chấm tới từng âm, có nhịp và ngữ điệu, từ 2/2023 ([Microsoft](https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/speech-pronunciation-assessment-is-generally-available/3740894)); nhóm nghiên cứu của Microsoft thấy GPT-4o chấm ở mức câu đã cạnh tranh được với model chuyên dụng, dù ở mức âm vẫn kém hơn ([arXiv 2503.11229](https://arxiv.org/abs/2503.11229)) | n/a. Đã có hãng model làm đúng việc này: Google Translate ra luyện phát âm bằng AI, chỉ ra phần nào của từ cần sửa (4/2026, Android, Mỹ và Ấn Độ) ([Engadget](https://www.engadget.com/ai/google-translate-uses-ai-to-help-you-practice-pronunciation-160000542.html)) |
| Hội thoại nhập vai bằng LLM và prompt | **Bù model yếu.** ChatGPT voice đã nói chuyện tự nhiên và miễn phí ([OpenAI 2023](https://openai.com/index/chatgpt-can-now-see-hear-and-speak), [GPT-4o 2024](https://openai.com/index/hello-gpt-4o/)). ELSA lại đi thuê chính các LLM này | n/a |
| Lộ trình cá nhân hoá, game, avatar | **Bù model yếu.** Xếp bài theo trình độ và mục tiêu là việc LLM làm được khi có lịch sử học. Lớp này chỉ còn giá trị nhờ phần dữ liệu tiến độ bên dưới | n/a |
| API chấm phát âm cho bên khác | **Bù model yếu.** Đối tác giáo dục có thể thuê API của Microsoft thay thế: Pearson đã dùng Azure cho Longman English Plus ([Microsoft](https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/speech-pronunciation-assessment-is-generally-available/3740894)) | n/a |
| Dữ liệu giọng accent không bản xứ có chấm lỗi | **Bền, nhưng chưa kiểm chứng được.** Model đa năng học từ giọng *đúng*, còn dữ liệu giọng *sai* có gắn nhãn lỗi theo từng âm thì hiếm. Bộ dữ liệu công khai mà nghiên cứu GPT-4o dùng (Speechocean762) chỉ có vài nghìn câu ([arXiv](https://arxiv.org/abs/2503.11229)). Quy mô kho của ELSA không công bố *(giả định)* | **Cần:** hàng triệu người học không bản xứ ghi âm nhiều năm, có nhãn lỗi. **Hãng model:** Google có lượng người dùng Translate đủ để thu dữ liệu tương tự sau khi ra tính năng 4/2026 *(giả định)*. **Ghép:** dữ liệu này nuôi model chấm phát âm. Nhưng lớp model ở trên đang co lại, nên lợi thế dữ liệu cũng co theo |
| Đánh giá chất lượng theo chuẩn IELTS/CEFR, có IDP | **Bền.** Người học IELTS cần biết điểm ELSA gần điểm thi thật đến đâu. Model ngày mai có chấm giỏi thì vẫn không có tên đơn vị đồng sở hữu IELTS đứng sau | **Cần:** quan hệ với tổ chức thi và dữ liệu đối chiếu điểm thật. **Hãng model:** chưa thấy hãng nào hợp tác với IELTS cho mục đích này. **Ghép:** với kênh B2B, vì trung tâm luyện IELTS chọn ELSA phần vì chuẩn điểm này *(giả định)* |
| Kênh B2B: trung tâm, trường, doanh nghiệp | **Bền.** Hợp đồng với trung tâm, giáo trình đã gắn ELSA, giáo viên quen theo dõi trên ELSA: những thứ này không đến từ model | **Cần:** đội bán hàng, quan hệ với từng trung tâm, thời gian triển khai, nhiều hơn 6 tháng ở mỗi thị trường. **Hãng model:** Microsoft đang bán công cụ chấm phát âm cho chính các nhà làm giáo dục (Pearson), tức là trang bị cho đối thủ B2B của ELSA. **Ghép:** với chuẩn IELTS và với dữ liệu tiến độ học viên |

### Bậc 4 · Kết luận

**Độ dày: vừa.**

Hai lớp tạo ra lực Kéo của ELSA (model chấm phát âm và hội thoại) đều là "bù model yếu", và đã có hãng model bước vào đúng mảng này (Google Translate 4/2026). Phần bền nằm ở **kênh B2B, chuẩn IELTS và dữ liệu accent**. Ba lớp này ghép với nhau trong mảng luyện thi ở trường và trung tâm, nhưng không ghép với lõi kéo người học tự trả tiền. Một người học tự trả tiền có thể bỏ ELSA mà không mất gì nhiều.

> Lớp bọc của ELSA Speak **vừa**, vì lõi tạo ra giá trị cho người học (chấm phát âm, hội thoại) đang bị model nền và API có sẵn đuổi kịp, còn các lớp bền (kênh B2B, chuẩn IELTS cùng IDP, dữ liệu giọng accent) chỉ giữ chặt được khách trường và trung tâm. Kết luận này sai nếu, sau khi Google hay OpenAI mở luyện phát âm tiếng Anh rộng rãi ở Việt Nam, người học tự trả tiền vẫn ở lại vì ELSA chấm giọng Việt chính xác hơn rõ rệt (khi đó lớp bọc dày hơn mình nghĩ), hoặc nếu các trung tâm đối tác chuyển sang API của Microsoft hay Google (khi đó lớp bọc mỏng hơn).

## §4 Dự đoán (6–12 tháng tới)

- **Dự đoán:** Từ nay tới khoảng 12/2027, ELSA sẽ dồn sức vào **khách tổ chức** (trung tâm luyện thi, trường, doanh nghiệp) hơn là người học tự trả tiền. Cụ thể là ELSA sẽ công bố thêm hợp tác B2B, ở Việt Nam hoặc thị trường mới, và bán gói cho tổ chức với điểm nhấn là **chấm theo chuẩn IELTS/CEFR cùng bảng theo dõi học viên cho giáo viên hoặc HR**. Còn app cho người học tự trả tiền sẽ tiếp tục đổi định vị từ "sửa phát âm" sang "trợ lý giao tiếp", và cạnh tranh bằng game và cá nhân hoá thay vì độ chính xác khi chấm.
- **Dựa trên lớp nào ở §3:** đầu tư thêm vào hai lớp bền là **kênh B2B** và **chuẩn IELTS/CEFR có IDP**, vì lớp tạo lực Kéo cho người học tự trả tiền (model chấm phát âm) đang bị model nền làm thay.
- **Lập luận:**
  - Hướng B2B đã có từ trước: Series B 01/2021 lấy tiền làm B2B, API 01/2022 bán model cho tổ chức khác (§1).
  - Mảng người học tự trả tiền đang bị ép từ hai phía. Phía ngoài, Google Translate đã ra luyện phát âm miễn phí (4/2026, §3). Phía trong, lực Nỗi lo về tự trừ tiền gói năm làm người học tự trả tiền dễ bỏ đi (§2).
  - Nước đi 02/2025 (định vị lại thành trợ lý giao tiếp, §1) cho thấy ELSA đã bắt đầu tránh so thẳng độ chính xác chấm phát âm với model nền.
- **Cách kiểm sau 6–12 tháng:**
  - Dự đoán **đúng** nếu có thông cáo hợp tác B2B mới, hoặc trang B2B và gói cho tổ chức được làm mới và đẩy mạnh.
  - Dự đoán **sai** nếu các nước đi tiếp theo của ELSA vẫn chủ yếu là tính năng cho người học tự trả tiền (game, avatar, giảm giá gói năm) và không có hợp tác B2B mới nào được công bố.

## §5 AI log

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Dựng khung tiêu đề và bảng trống cho memo.md, sửa README sang UTF-8 | AI (Claude Code) | Không tạo nội dung bài; tự đối chiếu khung với đề |
| Chọn sản phẩm và câu hỏi muốn đào | AI gợi ý 3 sản phẩm (Cursor, ELSA Speak, Perplexity); Huy chọn ELSA Speak và tự đặt câu hỏi | n/a |
| §1: tìm nguồn trên web, đề xuất 7 mốc, viết bảng 5 mốc (bối cảnh, vì sao lớn) | AI (Claude Code, có tìm web) | ⏳ Huy mở lại từng link, kiểm ngày và nội dung từng mốc |
| §2: chọn nhóm người dùng, viết JTBD, bốn lực, lực mạnh nhất, kèm review thật (G2, Capterra, Trustpilot) | AI viết theo yêu cầu của Huy | ⏳ Huy kiểm lại các trích dẫn review; bổ sung review 1–2 sao tiếng Việt và trải nghiệm dùng thử |
| §3: tìm bằng chứng (ELSA Efficacy, Azure Pronunciation Assessment, Google Translate 4/2026, arXiv GPT-4o), bóc 8 lớp, gắn nhãn, viết kết luận "vừa" và câu "sai nếu" | AI viết theo yêu cầu của Huy | ⏳ Huy mở lại các link; tự hỏi lại câu "model ngày mai" cho từng lớp và quyết định có giữ nhãn không; soát chéo nhãn với bạn cùng bàn |
| §4: kiểm xem ELSA đã có chấm IELTS chưa (để không đoán điều đã xảy ra), viết dự đoán dồn sức vào B2B kèm cách kiểm đúng/sai | AI viết theo yêu cầu của Huy | ⏳ Huy kiểm xem tính năng IELTS Speaking Test trong app có thật đang chạy không; tự quyết có đồng ý với dự đoán không |
