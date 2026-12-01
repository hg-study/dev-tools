# MySQL_Driver

- [MySQL Connector/J 다운로드](#mysql-connectorj-다운로드)
- [프로젝트에 jar 추가](#프로젝트에-jar-추가)

<br>

---

### MySQL Connector/J 다운로드

> Java에서 MySQL에 접속(JDBC)할 때 쓰는 드라이버 Connector/J를 받는다.

<br>

[MySQL Community Downloads](https://dev.mysql.com/downloads/)에서 `Connector/J`를 선택한다.

![MySQL Connector/J 다운로드](../.github/images/MySQL_Driver/ConnectorJPage.png)

<br>

버전 `9.7.0`, `Platform Independent`를 고르고 ZIP의 `Download`를 누른다.

![MySQL Connector/J 다운로드](../.github/images/MySQL_Driver/ConnectorJSelect.png)

<br>

로그인 화면에서는 `No thanks, just start my download.`를 눌러 받는다.

![MySQL Connector/J 다운로드](../.github/images/MySQL_Driver/ConnectorJDownload.png)

<br>

---

### 프로젝트에 jar 추가

> 받은 jar를 프로젝트에 넣고 Build Path에 등록한다.

<br>

압축을 풀어 `mysql-connector-j-9.7.0.jar`를 `JAVA03`의 `src/Ch03`으로 끌어다 놓는다.

![프로젝트에 jar 추가](../.github/images/MySQL_Driver/DragJarToProject.png)

<br>

프로젝트에서 오른쪽 마우스, `Properties`(`Alt+Enter`)를 선택한다.

![프로젝트에 jar 추가](../.github/images/MySQL_Driver/BuildPathMenu.png)

<br>

`Java Build Path`의 `Libraries` 탭에서 `Modulepath`를 고르고 `Add JARs...`를 누른다.

![프로젝트에 jar 추가](../.github/images/MySQL_Driver/JavaBuildPath.png)

<br>

`src/Ch03`의 jar를 선택하고 `OK`를 누른다.

![프로젝트에 jar 추가](../.github/images/MySQL_Driver/AddJarsDialog.png)

<br>

`Modulepath`에 jar가 보이면 `Apply and Close`를 누른다. `module-info.java`가 있는 프로젝트라 `Modulepath`에 추가한다.

![프로젝트에 jar 추가](../.github/images/MySQL_Driver/JarAdded.png)

<br>

Package Explorer의 `Referenced Libraries`에 jar가 보이면 끝이다.

![프로젝트에 jar 추가](../.github/images/MySQL_Driver/ReferencedLibraries.png)

<br>

<br>

---

<br>

**MySQL_Driver 요약**

<aside>

> Connector/J: Java에서 MySQL에 접속하는 JDBC 드라이버(jar) <br>
Platform Independent ZIP을 받아 jar를 프로젝트에 넣고 Java Build Path의 Libraries에 Add JARs <br>
Referenced Libraries에 보이면 완료

</aside>

<br>

### Link
[MySQL Connector/J](https://dev.mysql.com/doc/connector-j/en/)
