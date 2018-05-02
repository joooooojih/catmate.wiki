## 암호화

* pom.xml 버전은 spring와 동일 버전
***

<dependency>
      <groupId>org.springframework.security</groupId>
      <artifactId>spring-security-web</artifactId>
      <version>${org.springframework-version}</version>
    </dependency>
    <dependency>
      <groupId>org.springframework.security</groupId>
      <artifactId>spring-security-core</artifactId>
      <version>${org.springframework-version}</version>
    </dependency>
    <dependency>
      <groupId>org.springframework.security</groupId>
      <artifactId>spring-security-config</artifactId>
      <version>${org.springframework-version}</version>
    </dependency>

***

* spring-security.xml 생성

***

<bean id="bcryptPasswordEncoder" class="org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder" />

***

* JAVA
***

@Autowired
    BCryptPasswordEncoder passwordEncoder;

passwordEncoder.encode(password) // 암호화

passwordEncoder.matches(비교할 비밀번호, 암호화된 비밀번호);

***