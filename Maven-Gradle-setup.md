## Use EpicGuard as dependency with Maven or Gradle
[![](https://jitpack.io/v/xxneox/EpicGuard.svg)](https://jitpack.io/#xxneox/EpicGuard)  
Add the JitPack repository:
```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>
```
Or, using gradle:
```gradle
allprojects {
    repositories {
        maven { url 'https://jitpack.io' }
    }
}
```
Add the dependency, replace 'VERSION' with the latest version (see badge at the top of this page)
```xml
<dependency>
    <groupId>com.github.xxneox.EpicGuard</groupId>
    <artifactId>epicguard-core</artifactId>
    <version>VERSION</version>
</dependency>
```
Or, using gradle:
```gradle
dependencies {
    implementation 'com.github.xxneox.EpicGuard:epicguard-core:VERSION'
}
```