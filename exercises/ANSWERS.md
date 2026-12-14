# Bài làm Ngày 27 · FinOps

Họ tên: Vũ Tiến Hùng
Mã sinh viên: 2A202603882

> Trả lời ngắn gọn, dẫn số liệu chạy được. Câu hỏi đầy đủ nằm trong README của từng bài.

## Bài 1 · Unit economics

1. Per call, B (Haiku, $0.0005) rẻ hơn A (Sonnet, $0.0100) **20 lần**. Per resolved ticket, B ($0.6486) lại đắt hơn A ($0.1652) khoảng **3,9 lần**. Term lớn nhất của B là **escalation sang người**: $45,00 trên tổng $45,40 (99%), do 30/100 ticket không tự giải quyết được.
2. Gọi h là chi phí mỗi lần escalate: A = (3,2 + 8h)/92, B = (0,4 + 30h)/70. Hai vế bằng nhau khi **h ≈ $0,085**. Escalation đắt hơn mức này thì A rẻ hơn.
3. "Requests served" và "per token" tính cả những request không giải quyết được việc. Chúng bỏ qua số vòng loop (B gọi 4 lần, A gọi 3 lần) và chi phí người xử lý phần agent làm hỏng, nên một thay đổi có thể trông như tiết kiệm trong khi tổng hoá đơn cho mỗi việc hoàn thành tăng lên.

## Bài 2 · Visibility & attribution

1. Theo report (chỉ prod, tổng $0,3237), **acme** tốn nhất: $0,1320 (40,8%), sau đó là lawfirm $0,1160 (35,8%). Nhóm `(untagged)` có $0,0270 (8,3%), lớn hơn khoảng cách $0,016 giữa hai tenant đầu. Nếu toàn bộ phần này thuộc lawfirm thì lawfirm ($0,1430) vượt acme, nên câu trả lời hiện tại **chưa chắc chắn**. (Tỉ lệ 5,8% mà script in ra là chỉ số khác: spend thiếu `user_id`/`feature`/`model`, không xét tenant.)
2. Gateway điền tag từ **virtual key**: mỗi key gắn sẵn tenant và feature mặc định, job hệ thống có service account làm `user_id`. Request chỉ bị từ chối khi sau bước điền vẫn thiếu tag. Triển khai ở chế độ cảnh báo trước, đo `untagged_share` theo từng key, rồi mới chuyển sang chặn.
3. Bắt đầu bằng **showback**, vì dữ liệu tag còn lỗ hổng và chưa đủ tin để tính tiền. Rủi ro: tenant không phải trả tiền nên ít có động lực giảm dùng, chi phí có thể tiếp tục tăng.

## Bài 3 · Routing & cascade theo Pareto

1. Với gate 90%, ngưỡng được chọn là **0,6**: resolution 90,5%, escalate 17,4%, $0,00199/resolved, **rẻ hơn 75,6%** so với gọi thẳng Sonnet ($0,00819, resolution 98,3%).
2. Với `human_cost_usd=1.5`, trong các ngưỡng cascade thì ngưỡng rẻ nhất chuyển thành **1,0** ($0,03454/resolved), tức escalate mọi ticket. Mỗi ticket sai giờ tốn $1,50, lớn hơn rất nhiều so với tiền model, nên resolution rate quyết định cost. Ngay cả ngưỡng 1,0 vẫn đắt hơn gọi thẳng Sonnet ($0,03413), nên trong trường hợp này **không nên dùng cascade**.
3. Khi chưa tính chi phí người, cascade đắt hơn Sonnet ở ngưỡng **1,0** ($0,00860 so với $0,00819, đắt hơn 5%): mọi ticket đều trả Haiku rồi trả thêm Sonnet, mà resolution không tăng. Khi `human_cost_usd=1.5`, **mọi ngưỡng** trong bảng quét đều đắt hơn Sonnet, do thêm cả chi phí của các câu Haiku trả lời sai mà vẫn tự tin.
4. Cần kiểm: (a) tập eval lấy từ ticket thật, có nhãn đúng/sai; (b) confidence của Haiku có được calibrate không; (c) kết quả theo từng loại ticket, không chỉ trung bình; (d) ngưỡng chọn trên một tập và kiểm lại trên tập giữ riêng, vì 90,5% chỉ cao hơn gate 0,5 điểm; (e) p95 latency và TTFT của nhánh escalate; (f) chạy shadow/canary và theo dõi drift.

## Bài 4 · Prompt caching

1. Hoà vốn: TTL 5 phút **20,8%**, TTL 1 giờ **51,3%** (Sonnet). Trả thêm cho TTL 1 giờ khi các request cùng prefix thường cách nhau hơn 5 phút nhưng dưới 1 giờ, và hit rate đạt được với 1 giờ đủ cao để bù giá ghi 2×.
2. Cache khớp theo **prefix từ đầu prompt**. Order ID đứng đầu làm prefix khác nhau giữa các đơn, nên chỉ hit khi lặp lại đúng đơn đó (mô phỏng: 2 hit / 8 miss, so với 9/1). Mỗi lần miss vẫn ghi cache và trả write premium. Với traffic mà order ID gần như không lặp, hit rate về gần 0.
3. Ở hit rate 80%, output chiếm khoảng **50%** cost ($0,0050 trên $0,01004). Đòn bẩy tiếp theo là giảm output: giới hạn độ dài, yêu cầu định dạng ngắn gọn, route câu đơn giản sang model rẻ; việc không cần trả lời ngay thì dùng Batch (giảm 50%).
4. (tuỳ chọn) Chưa làm thí nghiệm llama.cpp.

## Bài 5 · Semantic-cache trap

1. Ở ngưỡng 0,85: 8 hit, trong đó 7 false hit, **false-hit rate 87,5%** (đo bằng embedding trigram offline). Khách hỏi đơn hoặc mã giảm giá này nhưng nhận câu trả lời của đơn/mã khác: sai trạng thái, sai số tiền, có thể lộ thông tin của người khác.
2. Ở ngưỡng 0,95 không còn hit nào (0 hit), tức là cache mất tác dụng và cả paraphrase đúng cũng bị bỏ. Ở 0,90 vẫn còn 6 false hit trên 7 hit. Near-miss chỉ khác vài chữ số nên giống nhau hơn cả paraphrase thật; chỉnh ngưỡng không tách được hai nhóm.
3. Guard chỉ so các từ có chữ số, nên bỏ sót phủ định ("được đổi" và "không được đổi"), ngày hoặc số viết bằng chữ ("thứ hai", "năm mươi phần trăm"), tên sản phẩm, địa danh ("nội thành" và "ngoại thành"), và câu trả lời phụ thuộc người hỏi ("đơn của tôi"). Cần thêm scope cache theo user/tenant và không cache câu hỏi về dữ liệu cá nhân.
4. (tuỳ chọn) Chưa đo với embedding thật. Dự đoán: bẫy có thể nặng thêm, vì embedding ngữ nghĩa coi hai câu chỉ khác mã số là gần như cùng nghĩa. Đây là giả thuyết, chưa được kiểm chứng.

## Bài 6 · Log sampling

1. Giảm **5,9 lần** (50.000 xuống 8.538 log), giữ đủ 98/98 ERROR; cost 1M log/ngày từ $2,10 còn $0,36. Thấp hơn mức 10–100× vì 567/5.000 trace (11,3%) thuộc diện giữ 100%, và trace bình thường vẫn giữ 10% INFO. Riêng phần giữ toàn bộ đã đặt trần mức giảm dưới 9 lần.
2. Để mọi log của một trace được quyết định nhất quán: trace được chọn thì có đủ chuỗi INFO để đọc lại luồng chạy. Tung xu riêng từng log sẽ tạo ra các trace thủng lỗ. (DEBUG dùng cùng bucket, nên trace có DEBUG cũng là trace có INFO.)
3. Head sampling quyết định lúc trace bắt đầu, khi chưa biết latency, cost hay lỗi. Nó sẽ bỏ phần lớn trace chậm, trace đắt và trace lỗi. Trong tập này có 198 trace chỉ được giữ nhờ latency hoặc cost, không có WARN/ERROR nào để nhận ra sớm.
4. Giữ luật tail sampling, thêm mẫu nhỏ **giữ đầy đủ cả trace** (ví dụ 1% trace bình thường gồm mọi level), bật tăng tạm thời theo feature/tenant khi đang debug rồi tự hết hạn, và đặt trần số log mỗi ngày. Pattern tổng quát thì theo dõi bằng metrics, rẻ hơn giữ log.

## Bài 7 · Cut-validation gate

1. Rẻ nhất là **100% Haiku** (-94% cost), nhưng eval chỉ 0,818: dưới mức tối thiểu 0,90 và giảm 0,102 so với baseline (cho phép 0,02).
2. Scale-to-zero có p95 TTFT 8.900 ms (SLO 800 ms) do cold start. Cách xử lý: giữ **tối thiểu 1 replica ấm** vào ban đêm và chỉ scale phần còn lại; hoặc warm-up theo lịch trước giờ cao điểm, hoặc ban đêm chuyển sang API serverless. Khoản tiết kiệm sẽ nhỏ hơn 17% và phải chạy lại gate để xác nhận.
3. Mục tiêu của thay đổi là cắt cost. Order ID đứng đầu làm cost tăng **11%** (cache miss liên tục mà vẫn trả write premium). Ship nó là thêm rủi ro mà không được lợi gì; gate này bắt đúng lỗi cấu hình đó.
4. Gắn vào CI cho mọi PR đổi router, prompt, model hoặc cấu hình hạ tầng, và chạy lại trước khi mở rộng canary; exit code 1 thì chặn merge/deploy. Override chỉ dành cho người chịu trách nhiệm cả chất lượng lẫn ngân sách (ví dụ engineering lead cùng product owner), có ghi lý do, thời hạn và kế hoạch rollback; người viết thay đổi không tự override.
