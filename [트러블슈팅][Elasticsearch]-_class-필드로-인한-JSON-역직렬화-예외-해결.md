# Before(Elasticsearch 검색 결과 빈 페이징 반환)
  - ## 문제 상황
    - ### Elasticsearch에 "서해안"이라는 단어가 정상적으로 저장되어있음에도 결과가 빈 페이지 객체로 반환됨
    - ### 예외 로그에서 `co.elastic.clients.transport.TransportException` 발생
      <img width="601" height="422" alt="image" src="https://github.com/user-attachments/assets/0be31541-1f6b-4a07-a839-6275f2385abd" />

   - ## 원인 분석
     - ### TransportException은 보통 아래 상황에서 발생함
        - ### 네트워크 연결 불안정
        - ### 설정 불일치
        - ### 서버 오류
        - ### 응답 JSON 역직렬화 실패
     - ### 내 경우, JSON 역직렬화 단계에서 발생한 문제였다.
  - ## 상세 원인
    - ### Spring Data Elasticsearch의 `save()` 메서드로 문서를 저장할 때 자동으로 `_class`필드가 JSON에 포함된다.
    - ### `_class` 필드는 해당 문서의 Java 클래스 정보를 나타내는 내부 필드이다.
    - ### Jackson 기본 설정(FAIL_ON_UNKNOWN_PROPERTIES = true) 때문에 `ExperienceDocument` 클래스에 `_class`필드가 없으면 역직렬화가 실패하게된다.
    ```
    com.fasterxml.jackson.databind.exc.UnrecognizedPropertyException:
    Unrecognized field "_class" (class ExperienceDocument)
    ```

<br><br>

# After(@JsonIgnoreProperties 설정 추가로 해결)
  - ## 해결 방법
    - ### `ExperienceDoucment` 클래스에 `JsonIgnoreProperties(ignoreUnknwn = true) 추가
    - ### 존재하지 않는 필드는 무시하도록 설정
    ```java
    @Getter
    @NoArgsConstructor(access = AccessLevel.PRIVATE)
    @Setting(settingPath = "elasticsearch/experience-setting.json")
    @Mapping(mappingPath = "elasticsearch/experience-mapping.json")
    @Document(indexName = "experience", createIndex = true)
    @JsonIgnoreProperties(ignoreUnknown = true)
    @Builder
    public class ExperienceDocument {
    ```
<br>

  - ## 결과
    - ### 역직렬화 오류 해결
    - ### "서해안"이 포함된 제목 문서, "딸기"라는 키워드가 포함된 상세 설명 문서 검색됨
    - ### Elasticsearch 고급 검색 기능 완성
      <img width="599" height="410" alt="image" src="https://github.com/user-attachments/assets/8882943a-a38e-4f2d-805b-5693543e4b8b" />
