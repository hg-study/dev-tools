# Eclipse_Servlet

- [Dynamic Web Project 생성](#dynamic-web-project-생성)
- [서블릿 작성](#서블릿-작성)
- [web.xml 생성](#webxml-생성)
- [외부 라이브러리 추가](#외부-라이브러리-추가)

<br>

---

### Dynamic Web Project 생성

> 서블릿(Java로 웹 요청을 처리하는 프로그램)을 개발할 프로젝트를 만든다.

<br>

`File, New, Dynamic Web Project`를 선택한다.

![Dynamic Web Project 생성](../.github/images/Eclipse_Servlet/NewProjectMenu.png)

<br>

아래 값을 넣고 `Finish`를 누른다.

![Dynamic Web Project 생성](../.github/images/Eclipse_Servlet/DynamicWebProjectForm.png)

<br>

| 항목 | 값 |
| --- | --- |
| Project name | `02_SERVLET_INIT` |
| Target runtime | `Apache Tomcat v9.0` |
| Dynamic web module version | `4.0` |
| Configuration | `Default Configuration for Apache Tomcat v9.0` |

<br>

프로젝트가 만들어지고 `Java Resources`, `build`, `src` 등이 보인다.

![Dynamic Web Project 생성](../.github/images/Eclipse_Servlet/ProjectStructure.png)

<br>

---

### 서블릿 작성

> `HttpServlet`을 상속한 클래스에 `@WebServlet("/주소")`를 붙이면 그 주소의 요청을 처리한다.

<br>

`C01Servlet_Test`에 `@WebServlet("/TEST_01")`을 붙인 뒤, 편집기에서 오른쪽 마우스, `Source, Override/Implement Methods...`를 선택한다.

![서블릿 작성](../.github/images/Eclipse_Servlet/WebServletAnnotation.png)

<br>

`init()`, `service(ServletRequest, ServletResponse)`, `destroy()`를 체크하고 `OK`를 누른다.

![서블릿 작성](../.github/images/Eclipse_Servlet/OverrideMethodsMenu.png)

<br>

| 메서드 | 실행 시점 |
| --- | --- |
| `init()` | 서블릿이 처음 만들어질 때 한 번 |
| `service()` | 요청이 올 때마다 |
| `destroy()` | 서블릿이 사라질 때(서버 종료, 재시작) 한 번 |

<br>

각 메서드에 `System.out.println`을 넣어 서버 콘솔에서 실행 시점을 확인한다.

<br>

`Alt+Shift+S`로 여는 `Source` 메뉴에서 자주 쓰는 기능은 다음과 같다.

![서블릿 작성](../.github/images/Eclipse_Servlet/SourceMenu.png)

<br>

| 기능 | 단축키, 설명 |
| --- | --- |
| Toggle Comment | `Ctrl+7`, 주석 처리와 해제 |
| Correct Indentation | `Ctrl+I`, 들여쓰기 정리 |
| Format | `Ctrl+Shift+F`, 코드 정렬 |
| Add Import, Organize Imports | `Ctrl+Shift+M`, `Ctrl+Shift+O` |
| Override/Implement Methods | 상속받은 메서드 재정의 |
| Generate Getters and Setters | getter와 setter 생성 |
| Generate hashCode() and equals(), toString() | 해당 메서드 생성 |
| Generate Constructor using Fields | 필드로 생성자 만들기 |

<br>

---

### web.xml 생성

> 웹 애플리케이션 설정 파일(배포 서술자)인 `web.xml`을 만든다.

<br>

프로젝트에서 오른쪽 마우스, `Java EE Tools, Generate Deployment Descriptor Stub`을 선택한다.

![web.xml 생성](../.github/images/Eclipse_Servlet/ServletCode.png)

<br>

`src/main/webapp/WEB-INF` 아래에 `web.xml`이 생긴다.

![web.xml 생성](../.github/images/Eclipse_Servlet/WebXmlFile.png)

<br>

파일에는 프로젝트 이름(`display-name`)과 첫 화면 후보 목록(`welcome-file-list`)이 들어 있다.

![web.xml 생성](../.github/images/Eclipse_Servlet/WebXmlCode.png)

<br>

서블릿 주소는 어노테이션으로 연결했기 때문에 따로 적지 않아도 된다.

<br>

---

### 외부 라이브러리 추가

> [Maven Repository](https://mvnrepository.com/)에서 jar를 받아 `src/main/webapp/WEB-INF/lib`에 넣는다.

<br>

`maven repository`를 검색해 mvnrepository.com에 접속한다.

![외부 라이브러리 추가](../.github/images/Eclipse_Servlet/MavenSearch.png)

<br>

검색창에 `beanutils`를 넣고 `Apache Commons BeanUtils`를 선택한다.

![외부 라이브러리 추가](../.github/images/Eclipse_Servlet/MvnRepositoryHome.png)

<br>

버전 목록에서 `1.11.0`을 누른다.

![외부 라이브러리 추가](../.github/images/Eclipse_Servlet/BeanUtilsPage.png)

<br>

`Files`의 `jar`(241 KB)를 받는다.

![외부 라이브러리 추가](../.github/images/Eclipse_Servlet/BeanUtilsVersion.png)

<br>

이어서 `apache commons Logging`을 검색한다.

![외부 라이브러리 추가](../.github/images/Eclipse_Servlet/LoggingSearch.png)

<br>

`Apache Commons Logging`에서 버전 `1.3.6`을 누른다.

![외부 라이브러리 추가](../.github/images/Eclipse_Servlet/LoggingPage.png)

<br>

`jar`(72 KB)를 받는다.

![외부 라이브러리 추가](../.github/images/Eclipse_Servlet/LoggingVersion.png)

<br>

`commons lang`을 검색해 두 번째의 `Commons Lang`을 선택한다. 새 버전은 `commons-lang3`로 옮겨졌다고 표시된다.

![외부 라이브러리 추가](../.github/images/Eclipse_Servlet/LangSearch.png)

<br>

버전 `2.6`의 `jar`(277 KB)를 받는다.

![외부 라이브러리 추가](../.github/images/Eclipse_Servlet/LangVersion.png)

<br>

받은 jar 3개를 다운로드 폴더에서 `WEB-INF/lib`로 복사한다.

![외부 라이브러리 추가](../.github/images/Eclipse_Servlet/LibJarFiles.png)

<br>

프로젝트의 `WEB-INF` 아래 `lib`에서 확인한다.

![외부 라이브러리 추가](../.github/images/Eclipse_Servlet/LibFolderTree.png)

<br>

이 폴더의 jar는 실행할 때 클래스 경로에 자동으로 포함된다.

![외부 라이브러리 추가](../.github/images/Eclipse_Servlet/LibFolderJars.png)

<br>

| 라이브러리 | 하는 일 |
| --- | --- |
| commons-beanutils | 객체의 속성을 쉽게 다룸 |
| commons-logging | 여러 로깅 도구를 한 방식으로 사용 |
| commons-lang | `java.lang` 관련 유틸리티 |

<br>

<br>

---

<br>

**Eclipse_Servlet 요약**

<aside>

> Dynamic Web Project: Tomcat v9.0, 모듈 버전 4.0 <br>
@WebServlet으로 주소 연결, init, service, destroy 생명주기 <br>
Generate Deployment Descriptor Stub으로 web.xml 생성 <br>
외부 jar는 Maven Repository에서 받아 WEB-INF/lib에 추가

</aside>

<br>

### Link
[Jakarta Servlet](https://jakarta.ee/specifications/servlet/) <br>
[Maven Repository](https://mvnrepository.com/)
