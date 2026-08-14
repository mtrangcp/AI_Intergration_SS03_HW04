1. Sơ đồ luồng ETL

CV văn bản thô
|
v
[Extract] resumeText
|
v
[Transform] ChatModel + BeanOutputConverter
|
v
CandidateExtraction
|
v
[Validation]

- fullName không trống
- email đúng định dạng
- yearsExperience >= 0
  |
  v
  [Load] CandidateRepository.save()
  |
  v
  SQL Database

2. CandidateExtraction

public record CandidateExtraction(
String fullName,
String phone,
String email,
List<String> skills,
int yearsExperience
) {}

3. Candidate Entity

@Entity
@Getter
@Setter
@NoArgsConstructor
public class Candidate {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String fullName;
    private String phone;
    private String email;

    @ElementCollection
    private List<String> skills;

    private int yearsExperience;

}

4. CandidateRepository

public interface CandidateRepository extends JpaRepository<Candidate, Long> {
}

5. CandidateETLService

@Service
@RequiredArgsConstructor
public class CandidateETLService {

    private final ChatModel chatModel;
    private final CandidateRepository candidateRepository;

    public Candidate processResume(String resumeText) {

        BeanOutputConverter<CandidateExtraction> converter =
                new BeanOutputConverter<>(CandidateExtraction.class);

        String promptText = """
                Hãy trích xuất thông tin ứng viên từ CV dưới đây.
                Chỉ trả về JSON đúng theo format được yêu cầu.

                CV:
                %s
                %s
                """.formatted(
                        resumeText,
                        converter.getFormatInstructions()
                );

        ChatResponse response = chatModel.call(new Prompt(promptText));

        CandidateExtraction data =
                converter.convert(
                        response.getResult().getOutput().getText()
                );

        if (data.fullName() == null || data.fullName().isBlank()) {
            throw new IllegalArgumentException("Tên ứng viên không được để trống");
        }

        if (data.email() == null ||
                !data.email().matches("^[A-Za-z0-9+_.-]+@[A-Za-z0-9.-]+$")) {
            throw new IllegalArgumentException("Email không hợp lệ");
        }

        if (data.yearsExperience() < 0) {
            throw new IllegalArgumentException("Số năm kinh nghiệm phải >= 0");
        }

        Candidate candidate = new Candidate();
        candidate.setFullName(data.fullName());
        candidate.setPhone(data.phone());
        candidate.setEmail(data.email());
        candidate.setSkills(data.skills());
        candidate.setYearsExperience(data.yearsExperience());

        return candidateRepository.save(candidate);
    }

}

6. Trade-off với @Transactional

Gọi LLM bên trong @Transactional

BEGIN TRANSACTION
|
|--- gọi LLM (15-20 giây)
|
|--- validation
|
|--- INSERT DB
|
COMMIT

Ưu: Toàn bộ thao tác DB nằm trong transaction và có thể rollback khi save lỗi.

Nhược: Connection DB có thể bị giữ trong lúc chờ LLM, làm transaction dài và dễ làm cạn connection pool.

Gọi LLM bên ngoài @Transactional — khuyến nghị

CV
|
+--> LLM Call
|
+--> Parse + Validation
|
+--> @Transactional
|
+--> save()
|
+--> COMMIT

Ưu: Không giữ connection DB khi chờ LLM; transaction ngắn và hệ thống chịu tải tốt hơn.

Nhược: LLM và DB không còn cùng một transaction nguyên tử. Nếu LLM thành công nhưng DB lỗi thì cần retry hoặc xử lý lỗi riêng.

Kết luận: Nên gọi LLM và validation trước, sau đó chỉ dùng @Transactional cho phần ghi DB.

7. Minh chứng chạy thực tế

Prompt

Hãy trích xuất thông tin ứng viên từ CV.
Chỉ trả về JSON đúng theo format được yêu cầu.

CV:
Nguyễn Văn An
Email: an.nguyen@example.com
Phone: 0901234567
Skills: Java, Spring Boot, MySQL
Kinh nghiệm: 3 năm

Kết quả LLM

{
"fullName": "Nguyễn Văn An",
"phone": "0901234567",
"email": "an.nguyen@example.com",
"skills": ["Java", "Spring Boot", "MySQL"],
"yearsExperience": 3
}

Sau validation, dữ liệu được chuyển thành Candidate và lưu qua CandidateRepository.
