## 0. 네이버 캠퍼스 핵데이 자바 코딩 컨벤션 내용

[캠퍼스 핵데이 Java 코딩 컨벤션](https://naver.github.io/hackday-conventions-java/)

## 1. 인텔리제이 코딩 컨벤션 설정

1. 해당 XML 파일을 원하는 폴더에 저장

[hackday-conventions-java/naver-intellij-formatter.xml at master · naver/hackday-conventions-java](https://github.com/naver/hackday-conventions-java/blob/master/rule-config/naver-intellij-formatter.xml)

2. 인텔리제이 실행 후 상단에 파일 > 설정 > 코드 스타일로 이동

![image](/uploads/92ed237da96a0ca0cf3e7c29ec0c0451/image.png)

3. 구성표 옆 톱니 모양 클릭 후 구성표 가져오기 > Intellij IDEA 코드 스타일 XML로 이동 후 저장한 XML 파일 선택 후 확인

![image](/uploads/18a0338943e8e119d72343ee8e6a226d/image.png)

4. 구성표에서 추가한 코드 스타일 선택 후 적용

![image](/uploads/565db56d4222a873c0df6f7d7c317f01/image.png)

5. 코드를 Ctrl + A 로 전체 선택 후 Ctrl + Alt + L 을 통해 정렬

## 2. Gradle CheckStyle Plugin 적용

1. 해당 XML 파일들을 적용할 프로젝트에 Root > checkstyle 폴더에 저장

[hackday-conventions-java/naver-checkstyle-rules.xml at master · naver/hackday-conventions-java](https://github.com/naver/hackday-conventions-java/blob/master/rule-config/naver-checkstyle-rules.xml)

[hackday-conventions-java/naver-checkstyle-suppressions.xml at master · naver/hackday-conventions-java](https://github.com/naver/hackday-conventions-java/blob/master/rule-config/naver-checkstyle-suppressions.xml)

2. 적용할 Gradle Project에 build.gradle 파일에 해당 코드 추가

```groovy
plugins {
    id 'checkstyle'
}

compileJava.options.encoding = 'UTF-8'
compileTestJava.options.encoding = 'UTF-8'

tasks.withType(Checkstyle) {
    reports {
        xml.required = true
        html.required = true
    }
}

checkstyle {
    configFile = file("checkstyle/naver-checkstyle-rules.xml")
    configProperties = ["suppressionFile": "checkstyle/naver-checkstyle-suppressions.xml"]
}
```

추가 설정은 아래 페이지에서 확인 

[CheckstyleExtension](https://docs.gradle.org/current/dsl/org.gradle.api.plugins.quality.CheckstyleExtension.html)

3. gradle에서 checkstyleMain, checkstyleTest를 통해 코드 스타일 점검

![image](/uploads/208b734572ec769b139e6f8423222d17/image.png)

## 3. 적용 결과
추가 예정
