# stowive-api

Stowive의 Spring Boot API 스타터입니다. Java 21, Spring Boot 4.0.10, Gradle Groovy, Spring Web MVC, MyBatis, MySQL Connector/J, Lombok, Validation을 사용합니다.

## 준비

- JDK 21을 설치하고 `JAVA_HOME`을 JDK 경로로 설정합니다.
- MySQL을 실행합니다. Gradle은 프로젝트에 포함된 Wrapper로 실행하며, 첫 빌드에는 다운로드를 위한 인터넷 연결이 필요합니다.

## 로컬 MySQL 설정

관리자 계정으로 아래 SQL을 실행합니다. `YOUR_LOCAL_PASSWORD`는 직접 정한 로컬 비밀번호로 바꿉니다.

```sql
CREATE DATABASE stowive CHARACTER SET utf8mb4;
CREATE USER 'stowive_app'@'localhost' IDENTIFIED BY 'YOUR_LOCAL_PASSWORD';
GRANT SELECT, INSERT, UPDATE, DELETE ON stowive.* TO 'stowive_app'@'localhost';
```

기본 접속 주소는 `jdbc:mysql://localhost:3306/stowive`, 계정은 `stowive_app`입니다. 다른 값을 쓰려면 `DB_URL`, `DB_USERNAME` 환경 변수를 설정합니다. 비밀번호는 `DB_PASSWORD` 환경 변수로 전달합니다.

## 실행 및 빌드

ZIP을 풀고 `stowive-api` 폴더에서 실행합니다.

**Windows PowerShell**

```powershell
$env:DB_PASSWORD = 'YOUR_LOCAL_PASSWORD'
.\gradlew.bat bootRun
```

**macOS / Linux**

```sh
chmod +x gradlew
export DB_PASSWORD='YOUR_LOCAL_PASSWORD'
./gradlew bootRun
```

서버는 기본적으로 8080 포트에서 시작합니다. 아직 등록된 API가 없어 `/` 요청에는 404가 반환됩니다.

빌드하려면 `./gradlew clean build`를 실행합니다. Windows에서는 `.\gradlew.bat clean build`를 사용합니다. 기본 테스트는 Spring 애플리케이션 컨텍스트를 확인하며 실행 중인 MySQL이 필요하지 않습니다.

실행 JAR는 `build/libs/stowive-api-0.0.1-SNAPSHOT.jar`에 생성됩니다. 같은 환경 변수를 설정한 터미널에서 아래 명령으로 실행할 수 있습니다.

```sh
java -jar build/libs/stowive-api-0.0.1-SNAPSHOT.jar
```
