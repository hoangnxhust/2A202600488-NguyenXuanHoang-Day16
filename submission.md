# Day 16 Submission — Team ZenPrep

## Members
- Hoàng Nguyễn Xuân — Product Lead

---

## 1. Idea reframed

Original idea:
> Xây dựng một hệ thống quản lý kho tổng quát cho các nhà hàng.

Reframed as a product opportunity:
> ZenPrep AI là một trợ lý dự báo Mise-en-Place chủ động, tối ưu hóa "điểm nút" của lãng phí: khâu sơ chế nguyên liệu hàng ngày cho từng trạm bếp thay vì chỉ theo dõi tồn kho tĩnh.

---

## 2. Customer / Segment Card

- **Segment name:** Các chuỗi nhà hàng buffet, lẩu nướng và hải sản quy mô lớn tại các đô thị loại I.
- **Operational context:** Vận hành theo mô hình chuỗi với quy trình chuẩn hóa cao; lượng khách biến động cực lớn theo thời tiết, sự kiện; phụ thuộc nguyên liệu tươi sống hạn dùng ngắn.
- **Recurring workflow:** Quy trình sơ chế (Mise-en-Place) bắt đầu từ 6:00 sáng, bếp trưởng ra lệnh thái thịt, tẩm ướp dựa trên kinh nghiệm và lịch đặt bàn.
- **Pain moment:** 22:00 tối hàng ngày, khi nhân viên phải đổ bỏ hàng chục kg thực phẩm đã sơ chế nhưng không tiêu thụ hết, ảnh hưởng trực tiếp đến Food Cost.
- **Why now:** Thị trường F&B đang thanh lọc mạnh mẽ, biên lợi nhuận bị ép chặt bởi chi phí nguyên liệu tăng cao; nhu cầu số hóa để tối ưu từng đơn vị lợi nhuận của các chuỗi lớn là rất cấp thiết.
- **Access path:** Tiếp cận thông qua các đối tác hạ tầng POS/ERP hiện hữu (iPOS, MISA) hoặc làm việc trực tiếp với bộ phận Operations Excellence của các tập đoàn F&B.

One-sentence description:
> ZenPrep AI phục vụ các quản lý vận hành chuỗi buffet lớn đang phải đổ bỏ hàng tấn thực phẩm sơ chế mỗi tháng do sai lệch trong dự báo lượng khách hàng ngày.

---

## 3. Need Map (2–3 needs)

### Need #1 (priority)
- **Statement (JTBD):** Khi bắt đầu ca sơ chế buổi sáng, tôi muốn biết chính xác lượng thịt và hải sản cần chuẩn bị dựa trên các biến số ngoại cảnh, để tôi có thể giảm thiểu thực phẩm thừa cuối ngày mà không làm gián đoạn phục vụ khách.
- **Current workaround:** Bếp trưởng sử dụng sổ tay, nhìn vào dữ liệu khách tuần trước và "đoán" dựa trên kinh nghiệm cá nhân.
- **Pain signal:** Tỷ lệ thực phẩm hủy bỏ tại các nhà hàng buffet Việt Nam dao động từ 10-15%, cao gấp đôi so với các nước phát triển.
- **Evidence / proxy evidence:** Nghiên cứu chỉ ra quản lý kho không chính xác và dự báo nhu cầu sai lệch là hai nhân tố hàng đầu gây lãng phí thực phẩm F&B tại Việt Nam.
- **Why underserved:** Các hệ thống POS hiện tại chỉ ghi nhận những gì đã xảy ra, không thể dự báo những gì sắp tới.

### Need #2
- **Statement (JTBD):** Khi hệ thống phát hiện nguyên liệu tồn nhiều và sắp hết hạn, tôi muốn được gợi ý điều chỉnh menu điện tử ngay lập tức để tiêu thụ chúng trước khi phải đổ bỏ.
- **Current workaround:** Quản lý kiểm tra kho thủ công, phát hiện hàng cận hạn rồi dặn nhân viên phục vụ "mời" khách gọi món.
- **Pain signal:** Mất trắng giá vốn nguyên liệu khi thực phẩm hỏng; gây ô nhiễm môi trường và mùi hôi trong khu vực bếp.
- **Evidence / proxy evidence:** Thất thoát lương thực tại nhà hàng gây thiệt hại kinh tế ước tính 3,9 tỷ USD mỗi năm trên toàn quốc.
- **Why underserved:** Phần mềm hiện tại chưa tự động kết nối dữ liệu hạn sử dụng thực tế với kịch bản bán hàng thời gian thực.

---

## 4. Strategy Statement

For **các chuỗi nhà hàng buffet và lẩu nướng đô thị tại Việt Nam** who struggle with **tỷ lệ lãng phí thực phẩm sơ chế cao do dự báo nhu cầu thủ công không chính xác**,  
our product helps them **giảm thiểu 30-50% lượng thực phẩm thừa và tối ưu hóa biên lợi nhuận** through **một trợ lý dự báo AI tích hợp sâu vào quy trình Mise-en-Place, phân tích đa biến từ thời tiết đến sự kiện**,  
unlike **các phần mềm POS truyền thống vốn chỉ ghi nhận dữ liệu lịch sử và quản lý kho tĩnh**,  
because we can leverage **mô hình dữ liệu chuyên sâu về hành vi tiêu dùng buffet tại Việt Nam và khả năng tự động hóa chỉ dẫn cho từng trạm bếp**.

---

## 5. Moat Hypothesis

**Moat mechanism:** Vòng lặp học tập theo ngành (Domain-learning flywheel).

If we deploy **50** times in **phân khúc buffet lẩu nướng**, the following improve:
1. Độ chính xác của thuật toán dự báo nhờ thu thập các biến số đặc thù (bóng đá, thời tiết cực đoan, khẩu vị vùng miền).
2. Workflow Embedding: "Phiếu chỉ dẫn sơ chế AI" trở thành phần không thể thiếu, tăng chi phí chuyển đổi (Switching Cost).
3. Data Compounding: Dữ liệu chênh lệch giữa dự báo và thực tế tạo ra tập dữ liệu vàng để tinh chỉnh mô hình mà đối thủ không có.

Why competitors cannot easily replicate this:
> Các công ty POS lớn (KiotViet, iPOS) đang tập trung phục vụ đa ngành (Horizontal SaaS), việc xây dựng mô hình dự báo sâu cho riêng ngành buffet đòi hỏi sự tập trung nguồn lực và hiểu biết nghiệp vụ bếp cực kỳ chi tiết mà họ khó ưu tiên.

---

## 6. Initial TAM / SAM / SOM view

| Layer | Estimate | Key assumptions | Confidence |
|---|---|---|---|
| TAM | ~14.500 tỷ VNĐ/năm | Toàn bộ giá trị lãng phí thực phẩm F&B VN có thể thu hồi bằng công nghệ. | trung bình |
| SAM | ~1.200 tỷ VNĐ/năm | Phân khúc buffet chiếm 10-15% F&B; chi trả cho giải pháp là 1-2% doanh thu. | trung bình |
| SOM | ~180 tỷ VNĐ/năm | Chiếm 15% thị phần chuỗi lớn tại HN & HCM; phí SaaS 5-8 triệu/tháng. | cao |

**Top 3 unknowns requiring further research:**
1. Mức độ sẵn sàng chia sẻ dữ liệu API của các hệ thống POS hiện tại.
2. Chi phí thực tế để thu thập dữ liệu phi cấu trúc (ghi chú tay của đầu bếp) để huấn luyện AI.
3. Tác động của Luật AI Việt Nam 2026 đối với việc thu thập hành vi khách hàng cá nhân hóa.

**Judgment:**
- [x] Worth pursuing now
- [ ] Worth pursuing but not now
- [ ] Not worth pursuing as currently framed

---

## 7. Positioning Note (2 sentences)

**What we are:**
> Một "bộ não dự báo" chuyên biệt cho việc tối ưu hóa quy trình sơ chế nguyên liệu (Mise-en-Place), giúp các nhà hàng buffet giảm thiểu lãng phí thực phẩm bằng trí tuệ nhân tạo.

**What we are not / not yet:**
> Một phần mềm quản lý bán hàng (POS) thay thế cho các hệ thống hiện hữu, cũng không phải là hệ thống kế toán doanh nghiệp.

---

## 8. Self-assessment before Day 17

Mắt xích yếu nhất:
> Evidence (Bằng chứng thực tế): Việc đo lường chính xác sự chênh lệch giữa "Lượng sơ chế" và "Lượng tiêu thụ" tại từng trạm bếp vẫn dựa nhiều vào báo cáo gián tiếp và quan sát định tính.

Open questions cho Day 17:
1. Làm thế nào để đo lường rác thải tại trạm bếp mà không làm phiền workflow (ví dụ: cân IoT)?
2. Mô hình giá nào tối ưu: SaaS cố định hay chia sẻ lợi nhuận dựa trên phần tiết kiệm được?
3. Làm thế nào để tích hợp sâu vào MISA/iPOS mà không bị các nền tảng này "thôn tính" tính năng?

---

## 9. Bridge to Day 17

Day 16 đã trả lời:
- Real opportunity: Tối ưu lãng phí tại khâu sơ chế (Mise-en-Place).
- Ai là early customer: Các chuỗi buffet lớn tại đô thị loại I.
- Need thật: Dự báo định lượng sơ chế chính xác theo ngoại cảnh.
- Product move đúng: Lớp thông minh (Intelligence Layer) nằm trên hệ thống quản trị có sẵn.
- Moat: Vòng lặp học tập theo ngành và Workflow embedding.

---

## 10. References

1. Chiến lược sản phẩm ZenPrep AI — Hoàng Nguyễn Xuân
2. The Lean Product Playbook — Dan Olsen
3. TAM, SAM, and SOM — Salesforce
4. Jobs to Be Done — Anthony W. Ulwick
5. 7 Powers — Hamilton Helmer
6. Competing Against Luck — Clayton Christensen