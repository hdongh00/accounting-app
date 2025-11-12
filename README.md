# ☕ Java Swing 기반 가계부 프로그램

## 📝 프로젝트 소개

Java Swing GUI와 JDBC를 활용하여 개발한 데스크톱 가계부 프로그램입니다. 사용자 인증(로그인, 회원가입)을 기반으로 지출 내역을 기록, 조회, 검색 및 필터링할 수 있습니다.

* **개발 동기:** MVC 패턴, 디자인 패턴(빌더, 전략) 및 외부 라이브러리(JFreeChart, iTextPDF) 활용을 통해 객체지향 프로그래밍(OOP)에 대한 이해를 심화하고자 개발했습니다.
* **개발 기간:** 2025.03.19 ~ 2025.06.15 (총 15주)

---

## 🛠️ 핵심 기능

* **사용자 인증:**
    * 회원가입 및 로그인 기능 (SHA-256을 이용한 비밀번호 해싱 적용)
* **지출 내역 관리 (CRUD):**
    * 날짜/시간, 카테고리, 금액, 메모를 포함한 지출 내역 등록 (Create)
    * `JTable`을 이용한 전체 지출 내역 조회 (Read)
    * (수정/삭제 기능은 추가 예정 또는 구현) (Update/Delete)
* **검색 및 필터링:**
    * `TableRowSorter`를 활용하여 키워드 및 카테고리별 동적 필터링 기능 구현
* **데이터 시각화 (JFreeChart):**
    * `JFreeChart` 라이브러리를 활용하여 월별/카테고리별 지출 내역을 **파이 차트**와 **바 차트**로 시각화
* **PDF 리포트 생성 (iTextPDF):**
    * `iTextPDF` 라이브러리를 활용하여 사용자가 선택한 지출 내역을 '지출결의서' 양식의 PDF 파일로 저장
    * 한글 폰트(malgun.ttf)를 임베드하여 PDF 한글 깨짐 문제 해결

---

## 💻 사용 기술 (Tech Stack)

* **Language:** `Java 11`
* **UI:** `Java Swing`
* **Database:** `MySQL 8.0` (JDBC)
* **Libraries & Tools:**
    * `JFreeChart`: 데이터 시각화 (차트 생성)
    * `iTextPDF`: PDF 리포트 생성
    * `Maven`: 의존성 관리
    * `Eclipse IDE`, `Git`, `GitHub`

---

## 💡 아키텍처 및 학습 내용

이 프로젝트를 진행하며 다음과 같은 설계 고민과 학습을 경험했습니다.

### 1. 설계 패턴 (Design Patterns)

* **MVC (Model-View-Controller) 패턴:**
    * **View:** `LoginPanel`, `SummaryPanel` 등 `*.java` 파일 (UI 및 이벤트 발생)
    * **Controller:** `App.java` (이벤트 처리 및 View-Model 간 중재)
    * **Model:** `TableData`, `DBDataManager` (데이터 및 비즈니스 로직)
    * UI 로직과 데이터 로직을 분리하여 **'관심사의 분리(SoC)'**를 적용하려 노력했습니다.

* **빌더 패턴 (Builder Pattern):**
    * `Transaction` 객체 생성 시 생성자의 파라미터가 많아지는 문제를 해결하기 위해 `TransactionBuilder.java`를 도입했습니다.
    * `new TransactionBuilder().name("...").amount(1000).transaction()`와 같이 메서드 체이닝을 통해 객체의 생성 과정을 명확히 했습니다.

* **전략 패턴 (Strategy Pattern):**
    * `DataManager` 인터페이스를 생성하고, `DBDataManager` (DB 저장)와 `FileDataManager` (파일 저장)라는 두 가지 구현체를 만들었습니다.
    * 이를 통해 "데이터를 어디에 저장할지(전략)"를 쉽게 교체할 수 있는 **확장성**을 고려했습니다.

### 2. 보안 (Security)

* **비밀번호 해싱 (Hashing):**
    * `SHA-256` 알고리즘을 사용해 사용자 비밀번호를 단방향 암호화하여 DB에 저장했습니다. (in `App.java`의 `hashPassword()` 메서드)

### 3. 프로젝트 개선점 (To-Do)

프로젝트를 완료하며 다음과 같은 아쉬운 점을 발견했으며, 향후 개선할 계획입니다.

* **비대한 컨트롤러 (Fat Controller):**
    * `App.java`가 패널 전환, 로그인, 회원가입, DB 저장 요청 등 **너무 많은 역할**을 수행하고 있습니다.
    * **(개선)** 다음 Spring 프로젝트에서는 이 로직을 **'서비스(Service) 계층'**으로 분리하여 컨트롤러의 부담을 줄이고 비즈니스 로직을 명확하게 관리하겠습니다.

* **하드코딩된 DB 정보:**
    * `DatabaseConnection.java`에 DB 접속 정보(ID, PW)가 그대로 노출되었습니다.
    * **(개선)** `.properties` 또는 `.yml` **설정 파일**로 민감 정보를 분리하고 `.gitignore`로 관리하여 보안을 강화하는 방법을 학습했습니다.
