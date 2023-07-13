기존 https://github.com/Apress/spring-6-recipes/issues 에 등록된 이슈 

**settings.gradle**

```
def getProjectName(String dir) {
    return (dir - (rootDir.toString() + "/")).replaceAll("/", ":")
}
```
아래와 같이 변경 필요

```
def getProjectName(String dir) {
def projName = (dir - (rootDir.toString() + "/")).replaceAll('/', ':')
if ( projName.equals(dir) ) {
	projName = (dir - (rootDir.toString() + "\\")).replaceAll('\\\\', ':')
}
	return projName
}
```