# Spring6-Recipes STS 설치 가이드

## Spring 6 recipe 소스 받기

원하는 workspace 경로에서 아래 명령어로 spring-6-recipes 코드를 clone 해준다.

```
$ git clone https://github.com/Apress/spring-6-recipes.git
```

## 기본 환경설정

- JDK19 설치
- Gradle 설치(https://gradle.org/)

## STS 다운로드 

아래 사이트에서 설치하고자 하는 OS에 맞는 파일을 다운로드 받는다. 본 문서는 STS 4.19.0 버전을 기준으로 작성한다.
https://spring.io/tools

![image](https://github.com/LENATeam/bom-project/assets/67827968/d4174e3a-f5ae-4f64-a16d-b74933517662)

다운로드 받은 파일의 압축을 해제한다. 

파일명이 너무 길어 압축해제에 실패할 경우 아래와 같이 조치한다. 

![image](https://github.com/LENATeam/bom-project/assets/67827968/f82caa61-1f8c-4d4a-a207-ead16f3d35aa)


![image](https://github.com/LENATeam/bom-project/assets/67827968/39dcaf52-5050-4e4d-9502-83ddb56ce425)


![image](https://github.com/LENATeam/bom-project/assets/67827968/e61f1ff7-606c-4f3d-8fb4-574ccee89ae8)



![image](https://github.com/LENATeam/bom-project/assets/67827968/d83968fe-9d6f-4735-9a0c-cc1128c16cda)





## STS 실행 

압축 해제된 경로 하위 sts-4.19.0.RELEASE 폴더 하위에 SpringToolSuite4.exe 를 실행한다.
원하는 경로로 Workspace 경로를 지정해주고 Launch 버튼을 클릭한다.

![image](https://github.com/LENATeam/bom-project/assets/67827968/968bd179-fced-40d6-a6ab-8b1354f679e4)

STS 초기화면이다.

![image](https://github.com/LENATeam/bom-project/assets/67827968/dfeeeae1-7efa-47b0-9d2f-db57f8eea6e2)

![image](https://github.com/LENATeam/bom-project/assets/67827968/acb2bc70-655f-4d2b-96ea-5ad4084d6738)










![image](https://github.com/LENATeam/bom-project/assets/67827968/ca37efa4-b26e-428c-b03d-86f955ad39ac)




![image](https://github.com/LENATeam/bom-project/assets/67827968/38760710-e4dc-4075-af98-8a8c7a70e49e)



![image](https://github.com/LENATeam/bom-project/assets/67827968/510c3f1d-c01c-4955-b47e-93a522db08cd)


![image](https://github.com/LENATeam/bom-project/assets/67827968/346a49b6-2f45-4e37-9720-3d0b9b6bfef6)

== Project 가져오기

Import Projects.. 를 선택한다. 

![image](https://github.com/LENATeam/bom-project/assets/67827968/168a6441-6e48-4add-942a-acef90a31357)

Gradle > Existing Gradle Project 를 선택한다. 

![image](https://github.com/LENATeam/bom-project/assets/67827968/528b9539-d9a3-48c0-baca-a68af93fab85)

소스코드를 받은 위치로 디렉터리를 지정한다. 

![image](https://github.com/LENATeam/bom-project/assets/67827968/1d4cbf52-552a-405a-b2cd-53ce713e663a)

Import preview 내용을 확인한 뒤 Finish 를 선택하여 프로젝트를 가져온다.

![image](https://github.com/LENATeam/bom-project/assets/67827968/265a27e5-a65e-436b-96f6-a2d8c69dccb6)

### JRE 설정

Windows > Preferences 메뉴로 들어가서 좌측 목록에서 Java > Installed JREs 를 선택하고 Add 버튼을 선택하여 Java 19버전을 추가해준다. 

![image](https://github.com/LENATeam/bom-project/assets/67827968/22bb8811-1620-4a7d-9f8d-eaf43edfcfbb)

Standard VM 을 선택하고 다음으로 넘어간다. 

![image](https://github.com/LENATeam/bom-project/assets/67827968/b2153441-f0bb-41f6-a659-d8ebdd73560e)

Java 19를 설치한 디렉터리를 지정해준다. 

![image](https://github.com/LENATeam/bom-project/assets/67827968/37b0b330-e700-489d-8f37-db8f6677da2e)

추가한 JDK 19 를 체크해준다. 

![image](https://github.com/LENATeam/bom-project/assets/67827968/246fda50-e872-4752-8446-24066ef71b1d)

### Gradle 설정

gradle.properties에 아래와 같이 java 위치(org.gradle.java.home)를 추가해 준다.

```
group=com.apress.spring6recipes
version=6.0.0-SNAPSHOT

org.gradle.java.home=C:\\Program Files\\Java\\jdk-19
org.gradle.caching=true
org.gradle.parallel=true
org.gradle.jvmargs=-Xmx2g -Dfile.encoding=UTF-8
org.gradle.warning.mode=all
```


Windows 환경에서 실행할 경우 아래와 같이 settings.gradle을 수정한다.

settings.gradle(기존)

```
def getProjectName(String dir) {
    return (dir - (rootDir.toString() + "/")).replaceAll("/", ":")
}
```

settings.gradle(변경 후)

```
def getProjectName(String dir) {
     def projName = (dir - (rootDir.toString() + "/")).replaceAll('/', ':')
     if ( projName.equals(dir) ) {
        projName = (dir - (rootDir.toString() + "\\")).replaceAll('\\\\', ':')
     }
    return projName
}
```



gradlew 를 실행한다. 
```

PS C:\Users\user\Documents\workspace\spring-6-recipes> .\gradlew

Welcome to Gradle 7.6!

Here are the highlights of this release:
 - Added support for Java 19.
 - Introduced `--rerun` flag for individual task rerun.
 - Improved dependency block for test suites to be strongly typed.
 - Added a pluggable system for Java toolchains provisioning.

For more details see https://docs.gradle.org/7.6/release-notes.html

Starting a Gradle Daemon, 1 incompatible Daemon could not be reused, use --status for details

> Task :help

Welcome to Gradle 7.6.

To run a build, run gradlew <task> ...

To see a list of available tasks, run gradlew tasks

To see more detail about a task, run gradlew help --task <task>

To see a list of command-line options, run gradlew --help

For more detail on using Gradle, see https://docs.gradle.org/7.6/userguide/command_line_interface.html

For troubleshooting, visit https://help.gradle.org

BUILD SUCCESSFUL in 1m 36s
1 actionable task: 1 executed
```