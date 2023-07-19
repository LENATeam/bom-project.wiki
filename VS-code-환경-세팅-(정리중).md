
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
        
        ![Untitled (1)](https://github.com/LENATeam/bom-project/assets/104717866/bb707624-ec65-4398-aaf0-be480422fa78)
        
        - [https://spring.io/tools](https://spring.io/tools)
            - ****Spring Boot Extension Pack****

               ![Untitled (2)](https://github.com/LENATeam/bom-project/assets/104717866/5cf2a958-ee24-4965-a7d4-8f76501a0a07)
                
            - (설치 안함 ) Lombok Annotations Support for VS Code ?? 필요 없을 듯 : Java 라이브러리로 반복되는 `getter`, `setter`, `toString` 등의 메서드 작성 코드를 줄여주는 코드 다이어트 라이브러리
    2. download git for windows
        - vscode에서 git 설치
            
            ![Untitled (3)](https://github.com/LENATeam/bom-project/assets/104717866/738e42c3-2368-4f21-8729-baa0e31e21b6)

                        
        - [Git - Downloading Package (git-scm.com)](https://git-scm.com/)
            
  
          ![Untitled (4)](https://github.com/LENATeam/bom-project/assets/104717866/f319f768-4ef0-4594-a2c4-9f6efa7245c4)
          
          ![Untitled (5)](https://github.com/LENATeam/bom-project/assets/104717866/a019814d-edde-40b5-bd0e-1c43c624d816)
            
                       
        - 나머지는 기본으로 Next
        - VScode을 재실행
            
     
       ![Untitled (6)](https://github.com/LENATeam/bom-project/assets/104717866/b3a22a79-efac-44b3-b7c9-0a60f72eed23)
                   
    3. clone Repository 클릭 > GitHub의 repository 주소 입력후 엔터 > local repository 될 곳을 선택 
4. 아래와 같이 이슈 발생 
    
    ![Untitled (7)](https://github.com/LENATeam/bom-project/assets/104717866/c3ed38d7-debf-49f9-ad10-d154a186b45c)
    
    1. gradle 버전 7.6
        
        
        ![Untitled (8)](https://github.com/LENATeam/bom-project/assets/104717866/65b3be47-743b-4154-98ae-14c9b0151dc3)
        
5. [gradle](https://gradle.org/) installed (or use the Gradle Wrapper shipped with the project)
참고 : [https://velog.io/@kjyeon1101/Spring-VScode-Gradle-환경-설정하기](https://velog.io/@kjyeon1101/Spring-VScode-Gradle-%ED%99%98%EA%B2%BD-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0)
    1. 실패) project 내에 있는 ./gradlew 으로 설치 
        
        ![Untitled (9)](https://github.com/LENATeam/bom-project/assets/104717866/a63f3d96-001b-4404-9325-1da90ad9dc40)
       
    2. 실패) 또는 VScode에서 ctrl+j 로 터미널을 열어서 ./gradle.bat 실행 
        
    
    ![Untitled (10)](https://github.com/LENATeam/bom-project/assets/104717866/bc580aa5-99f1-46b9-b0b3-74ad6ad38543)
        
    3. [https://gradle.org/releases/](https://gradle.org/releases/) 에서 7.6.2 다운
        
        
        ![Untitled (11)](https://github.com/LENATeam/bom-project/assets/104717866/95ce41b7-1c76-4f2a-bebd-e8e4daf9cada)

        1. C:\gradle\gradle-7.6.2 에 압축 해제
        2. 환경변수 설정  
            1. path에 gradle 설치 경로 추가 > C:\gradle\gradle-7.6.2\bin
            
            ![Untitled (12)](https://github.com/LENATeam/bom-project/assets/104717866/d4a2f1ef-8867-4723-8ec9-79a51023a892)
            
        3. 재부팅 후 gradle -v" 명령어를 입력하여 정상적으로 설치 확인 (CMD)
                        
            ![Untitled (13)](https://github.com/LENATeam/bom-project/assets/104717866/853492cf-89f1-489d-bb9b-7669dda75a64)
  
        4. 현상 동일
            
            
            ![Untitled (14)](https://github.com/LENATeam/bom-project/assets/104717866/83123ac5-eb23-43b7-b719-a30804274fab)
            
        5. [vscode build 메뉴얼](https://code.visualstudio.com/docs/java/java-build) 
        6. ****Gradle for Java vscode extension 설치****
            
            ![Untitled (15)](https://github.com/LENATeam/bom-project/assets/104717866/7c5e2c29-5e7c-4378-b1f1-877ad29551a9)
            
        7. terminal에서 아래 명령어 실행 (windows)
          
            ![Untitled (16)](https://github.com/LENATeam/bom-project/assets/104717866/606f77b8-c23e-4c22-93c8-741ce3c3a7f2)
              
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
                
            - 오류나는 부분 대부분 참조 관련 에러 (recipes와 비교 및 소스 수정하면 없어짐)

        
6. build 후 run 

    - 마우스 우클릭 또는 우측 상단

       ![Untitled (17)](https://github.com/LENATeam/bom-project/assets/104717866/3229a249-6566-4e01-8775-bf5ff14cbf22)

       ![Untitled (18)](https://github.com/LENATeam/bom-project/assets/104717866/24866ca1-ff6c-4239-b045-3f44b8a32cf9)

    - 결과 
            
      ![Untitled (19)](https://github.com/LENATeam/bom-project/assets/104717866/8fd80090-e196-460a-a35b-eb02f3343cf4)

- vscode extension list

    - ****Spring Boot Extension Pack (필수)****
        
      ![Untitled (20)](https://github.com/LENATeam/bom-project/assets/104717866/e460277b-0ed5-419c-ab7e-fb4dd072968b)

    - ****Gradle for Java (필수)****
        
      ![Untitled (21)](https://github.com/LENATeam/bom-project/assets/104717866/c995c92e-4f72-4e1e-8205-34ceddd7c973)

    - ****Language Support for Java(TM) by Red Hat (어쩌다 보니 설치된…)****
        
    - ****Debugger for Java (어쩌다 보니 설치된…)****
