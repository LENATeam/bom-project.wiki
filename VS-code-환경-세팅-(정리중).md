# 0. 환경 설정

1. 참고 : https://github.com/LENATeam/spring-6-recipes
2. java19 
    1. [java19](https://www.oracle.com/java/technologies/javase/jdk19-archive-downloads.html) 설치 
    2. 환경변수 설정 ([환경설정](https://marobiana.tistory.com/163))
        
        ```
        JAVA_HOME = C:\Program Files\Java\jdk-17.0.4.1 (새로만들기)
        CLASSPATH = %JAVA_HOME%\lib (새로만들기)
        Path = %JAVA_HOME%\bin (기존 Path에 편집 > 추가 후 맨위로 이동)
        ```
        
3. vscode 설치  : [vscode download](https://code.visualstudio.com/download)
    1. extension 설치 
        
        ![Untitled](0%20%E1%84%92%E1%85%AA%E1%86%AB%E1%84%80%E1%85%A7%E1%86%BC%20%E1%84%89%E1%85%A5%E1%86%AF%E1%84%8C%E1%85%A5%E1%86%BC%2020d7e793a8cf4838b5035457792dac66/Untitled.png)
        
        - [https://spring.io/tools](https://spring.io/tools)
            - ****Spring Boot Extension Pack****
                
                ![Untitled](0%20%E1%84%92%E1%85%AA%E1%86%AB%E1%84%80%E1%85%A7%E1%86%BC%20%E1%84%89%E1%85%A5%E1%86%AF%E1%84%8C%E1%85%A5%E1%86%BC%2020d7e793a8cf4838b5035457792dac66/Untitled%201.png)
                
            - (설치 안함 ) Lombok Annotations Support for VS Code ?? 필요 없을 듯 : Java 라이브러리로 반복되는 `getter`, `setter`, `toString` 등의 메서드 작성 코드를 줄여주는 코드 다이어트 라이브러리
    2. download git for windows
        - vscode에서 git 설치
            
            ![Untitled](0%20%E1%84%92%E1%85%AA%E1%86%AB%E1%84%80%E1%85%A7%E1%86%BC%20%E1%84%89%E1%85%A5%E1%86%AF%E1%84%8C%E1%85%A5%E1%86%BC%2020d7e793a8cf4838b5035457792dac66/Untitled%202.png)
            
        - [Git - Downloading Package (git-scm.com)](https://git-scm.com/)
            
            ![Untitled](0%20%E1%84%92%E1%85%AA%E1%86%AB%E1%84%80%E1%85%A7%E1%86%BC%20%E1%84%89%E1%85%A5%E1%86%AF%E1%84%8C%E1%85%A5%E1%86%BC%2020d7e793a8cf4838b5035457792dac66/Untitled%203.png)
            
            ![Untitled](0%20%E1%84%92%E1%85%AA%E1%86%AB%E1%84%80%E1%85%A7%E1%86%BC%20%E1%84%89%E1%85%A5%E1%86%AF%E1%84%8C%E1%85%A5%E1%86%BC%2020d7e793a8cf4838b5035457792dac66/Untitled%204.png)
            
        - 나머지는 기본으로 Next
        - VScode을 재실행
            
            ![Untitled](0%20%E1%84%92%E1%85%AA%E1%86%AB%E1%84%80%E1%85%A7%E1%86%BC%20%E1%84%89%E1%85%A5%E1%86%AF%E1%84%8C%E1%85%A5%E1%86%BC%2020d7e793a8cf4838b5035457792dac66/Untitled%205.png)
            
    3. clone Repository 클릭 > GitHub의 repository 주소 입력후 엔터 > local repository 될 곳을 선택 
4. 아래와 같이 이슈 발생 
    
    ![Untitled](0%20%E1%84%92%E1%85%AA%E1%86%AB%E1%84%80%E1%85%A7%E1%86%BC%20%E1%84%89%E1%85%A5%E1%86%AF%E1%84%8C%E1%85%A5%E1%86%BC%2020d7e793a8cf4838b5035457792dac66/Untitled%206.png)
    
    1. gradle 버전 7.6
        
        ![Untitled](0%20%E1%84%92%E1%85%AA%E1%86%AB%E1%84%80%E1%85%A7%E1%86%BC%20%E1%84%89%E1%85%A5%E1%86%AF%E1%84%8C%E1%85%A5%E1%86%BC%2020d7e793a8cf4838b5035457792dac66/Untitled%207.png)
        
5. [gradle](https://gradle.org/) installed (or use the Gradle Wrapper shipped with the project)
참고 : [https://velog.io/@kjyeon1101/Spring-VScode-Gradle-환경-설정하기](https://velog.io/@kjyeon1101/Spring-VScode-Gradle-%ED%99%98%EA%B2%BD-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0)
    1. 실패) project 내에 있는 ./gradlew 으로 설치 
        
        ![Untitled](0%20%E1%84%92%E1%85%AA%E1%86%AB%E1%84%80%E1%85%A7%E1%86%BC%20%E1%84%89%E1%85%A5%E1%86%AF%E1%84%8C%E1%85%A5%E1%86%BC%2020d7e793a8cf4838b5035457792dac66/Untitled%208.png)
        
    2. 실패) 또는 VScode에서 ctrl+j 로 터미널을 열어서 ./gradle.bat 실행 
        
        ![Untitled](0%20%E1%84%92%E1%85%AA%E1%86%AB%E1%84%80%E1%85%A7%E1%86%BC%20%E1%84%89%E1%85%A5%E1%86%AF%E1%84%8C%E1%85%A5%E1%86%BC%2020d7e793a8cf4838b5035457792dac66/Untitled%209.png)
        
    3. [https://gradle.org/releases/](https://gradle.org/releases/) 에서 7.6.2 다운
        
        ![Untitled](0%20%E1%84%92%E1%85%AA%E1%86%AB%E1%84%80%E1%85%A7%E1%86%BC%20%E1%84%89%E1%85%A5%E1%86%AF%E1%84%8C%E1%85%A5%E1%86%BC%2020d7e793a8cf4838b5035457792dac66/Untitled%2010.png)
        
        1. C:\gradle\gradle-7.6.2 에 압축 해제
        2. 환경변수 설정  
            1. path에 gradle 설치 경로 추가 > C:\gradle\gradle-7.6.2\bin
            
            ![Untitled](0%20%E1%84%92%E1%85%AA%E1%86%AB%E1%84%80%E1%85%A7%E1%86%BC%20%E1%84%89%E1%85%A5%E1%86%AF%E1%84%8C%E1%85%A5%E1%86%BC%2020d7e793a8cf4838b5035457792dac66/Untitled%2011.png)
            
        3. 재부팅 후 gradle -v" 명령어를 입력하여 정상적으로 설치 확인 (CMD)
            
            ![Untitled](0%20%E1%84%92%E1%85%AA%E1%86%AB%E1%84%80%E1%85%A7%E1%86%BC%20%E1%84%89%E1%85%A5%E1%86%AF%E1%84%8C%E1%85%A5%E1%86%BC%2020d7e793a8cf4838b5035457792dac66/Untitled%2012.png)
            
        4. 현상 동일
            
            ![Untitled](0%20%E1%84%92%E1%85%AA%E1%86%AB%E1%84%80%E1%85%A7%E1%86%BC%20%E1%84%89%E1%85%A5%E1%86%AF%E1%84%8C%E1%85%A5%E1%86%BC%2020d7e793a8cf4838b5035457792dac66/Untitled%206.png)
            
        5. [vscode build 메뉴얼](https://code.visualstudio.com/docs/java/java-build) 
        6. ****Gradle for Java vscode extension 설치****
            
            ![Untitled](0%20%E1%84%92%E1%85%AA%E1%86%AB%E1%84%80%E1%85%A7%E1%86%BC%20%E1%84%89%E1%85%A5%E1%86%AF%E1%84%8C%E1%85%A5%E1%86%BC%2020d7e793a8cf4838b5035457792dac66/Untitled%2013.png)
            
        7. terminal에서 아래 명령어 실행 (windows)
            
            ![Untitled](0%20%E1%84%92%E1%85%AA%E1%86%AB%E1%84%80%E1%85%A7%E1%86%BC%20%E1%84%89%E1%85%A5%E1%86%AF%E1%84%8C%E1%85%A5%E1%86%BC%2020d7e793a8cf4838b5035457792dac66/Untitled%2014.png)
            
        8. .\gradlew.bat >> 에러 
        9.  .\gradlew.bat build  >> 에러 발생
            
            PS D:\spring\spring-6-recipes> .\gradlew.bat build
            
            FAILURE: Build failed with an exception.
            
            - What went wrong:
            A problem occurred configuring project ':D:\spring\spring-6-recipes\ch01\recipe_1_10_i'.
            
            > The project name '\spring\spring-6-recipes\ch01\recipe_1_10_i' must not contain any of the following characters: [/, \, :, <, >, ", ?, *, |]. Set the 'rootProject.name' or adjust the 'include' statement (see https://docs.gradle.org/7.6/dsl/org.gradle.api.initialization.Settings.html#org.gradle.api.initialization.Settings:include(java.lang.String[]) for more details).
            > 
            - Try:
            
            > Run with --stacktrace option to get the stack trace.
            Run with --info or --debug option to get more log output.
            > 
            - Get more help at [https://help.gradle.org](https://help.gradle.org/)
            
            BUILD FAILED in 1s
            
        10. 아래 와 같이 settings.gradle 에 getProjectName(String dir) 을 변경 ( windows)
            
            https://github.com/Apress/spring-6-recipes/issues/1
            
            ```python
            def getProjectName(String dir) {
                return (dir - (rootDir.toString() + "/")).replaceAll("/", ":")
            }
            ```
            
            ```python
            def getProjectName(String dir) {
            def projName = (dir - (rootDir.toString() + "/")).replaceAll('/', ':')
            if ( projName.equals(dir) ) {
            	projName = (dir - (rootDir.toString() + "\\")).replaceAll('\\\\', ':')
            }
            	return projName
            }
            ```
            
        11. .\gradlew.bat  >> 성공 
        12.  .\gradlew.bat build  >> 에러 발생\
            - 소스 문제 인듯 확인 필요
                
                > Task :ch03:recipe_3_2_i:compileJava FAILED
                D:\spring\spring-6-recipes\ch03\recipe_3_2_i\src\main\java\com\apress\spring6recipes\reactive\court\web\CourtRestApplicationInitializer.java:3: error: package com.apress.spring6recipes.reactive.court.web.config does not exist
                import com.apress.spring6recipes.reactive.court.web.config.CourtRestConfiguration;
                ^
                D:\spring\spring-6-recipes\ch03\recipe_3_2_i\src\main\java\com\apress\spring6recipes\reactive\court\web\CourtRestApplicationInitializer.java:15: error: cannot find symbol
                return new Class<?>[] { CourtRestConfiguration.class };
                ^
                symbol:   class CourtRestConfiguration
                location: class CourtRestApplicationInitializer
                2 errors
                > 
                
                > Task :ch03:recipe_3_1_v:compileJava FAILED
                > 
                > 
                > D:\spring\spring-6-recipes\ch03\recipe_3_1_v\src\main\java\com\apress\spring6recipes\reactive\court\web\CourtRestApplicationInitializer.java:3: error: package com.apress.spring6recipes.reactive.court.web.config does not exist
                > 
                > import com.apress.spring6recipes.reactive.court.web.config.CourtRestConfiguration;
                > ^
                > D:\spring\spring-6-recipes\ch03\recipe_3_1_v\src\main\java\com\apress\spring6recipes\reactive\court\web\CourtRestApplicationInitializer.java:15: error: cannot find symbol
                > return new Class<?>[] { CourtRestConfiguration.class };
                > ^
                > symbol:   class CourtRestConfiguration
                > location: class CourtRestApplicationInitializer
                > 2 errors
                > 
                
                > Task :ch03:recipe_3_1_vi:compileJava FAILED
                D:\spring\spring-6-recipes\ch03\recipe_3_1_vi\src\main\java\com\apress\spring6recipes\reactive\court\web\CourtRestApplicationInitializer.java:3: error: package com.apress.spring6recipes.reactive.court.web.config does not exist
                import com.apress.spring6recipes.reactive.court.web.config.CourtRestConfiguration;
                ^
                D:\spring\spring-6-recipes\ch03\recipe_3_1_vi\src\main\java\com\apress\spring6recipes\reactive\court\web\CourtRestApplicationInitializer.java:15: error: cannot find symbol
                return new Class<?>[] { CourtRestConfiguration.class };
                ^
                symbol:   class CourtRestConfiguration
                location: class CourtRestApplicationInitializer
                2 errors
                > 
                
                FAILURE: Build completed with 3 failures.
                
            - 오류나는 부분은 아마도 문제 풀어서 해결 하면 없어질 듯 (대부분 참조 관련 에러 )
        
6. 

- vscode extension list
    - ****Spring Boot Extension Pack (필수)****
        
        ![Untitled](0%20%E1%84%92%E1%85%AA%E1%86%AB%E1%84%80%E1%85%A7%E1%86%BC%20%E1%84%89%E1%85%A5%E1%86%AF%E1%84%8C%E1%85%A5%E1%86%BC%2020d7e793a8cf4838b5035457792dac66/Untitled%201.png)
        
    - ****Gradle for Java (필수****
        
        ![Untitled](0%20%E1%84%92%E1%85%AA%E1%86%AB%E1%84%80%E1%85%A7%E1%86%BC%20%E1%84%89%E1%85%A5%E1%86%AF%E1%84%8C%E1%85%A5%E1%86%BC%2020d7e793a8cf4838b5035457792dac66/Untitled%2015.png)
        
    - ****Language Support for Java(TM) by Red Hat (어쩌다 보니 설치된…)****
        
        ![Untitled](0%20%E1%84%92%E1%85%AA%E1%86%AB%E1%84%80%E1%85%A7%E1%86%BC%20%E1%84%89%E1%85%A5%E1%86%AF%E1%84%8C%E1%85%A5%E1%86%BC%2020d7e793a8cf4838b5035457792dac66/Untitled%2016.png)
        
    - ****Debugger for Java (어쩌다 보니 설치된…)****
        
        ![Untitled](0%20%E1%84%92%E1%85%AA%E1%86%AB%E1%84%80%E1%85%A7%E1%86%BC%20%E1%84%89%E1%85%A5%E1%86%AF%E1%84%8C%E1%85%A5%E1%86%BC%2020d7e793a8cf4838b5035457792dac66/Untitled%2017.png)
        
    -