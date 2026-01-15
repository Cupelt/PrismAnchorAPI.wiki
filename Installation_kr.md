PrismAnchorAPI를 사용하기 위해선 일단 프로젝트에 의존성을 등록해 줘야 합니다.

### Gradle
```gradle
repositories {
    mavenCentral()
    maven { url 'https://jitpack.io' }
}

dependencies {
    implementation("com.github.Cupelt:PrismAnchorAPI:{$version}") { // replace {$version} with the latest version
    }
}
```

### Maven
```xml
<repositories>
  <repository>
      <id>jitpack.io</id>
      <url>https://jitpack.io</url>
  </repository>
</repositories>

<dependency>
    <groupId>com.github.cupelt</groupId>
    <artifactId>PrismAnchorAPI</artifactId>
    <version>{$version}</version>
</dependency>
```

## 빌드 결과물에 포함
그 다음 PrismAnchorAPI가 플러그인으로서 정상적으로 작동하기 위해서는, 빌드된 결과물에 PrismAnchorAPI가 포함 되어 있어야 합니다.

Gradle의 ShadowJar을 추천합니다.
```gradle
plugins {
    id 'com.gradleup.shadow'
}

dependencies {
    ...other Dependencies
    shadow 'com.github.cupelt:PrismAnchorAPI:{$version}'
}

jar {
    enabled = false
    dependsOn shadowJar
}

shadowJar {
    relocate 'org.cupelt.prismanchor', project.group + '.prismanchor'
}
```

여기까지 되셨다면 PrismAnchorAPI를 사용하기 위한 준비는 끝났습니다!

***

### 이 다음에는 무엇을 해야 하나요?
[← (Home) **Previous Page**](https://github.com/Cupelt/PrismAnchor/wiki/Home_kr) | [**Next Page** (Implementation JavaPlugin) →](https://github.com/Cupelt/PrismAnchor/wiki/Implementatation-JavaPlugin_kr)