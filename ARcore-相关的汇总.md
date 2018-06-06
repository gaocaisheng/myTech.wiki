# Android Studio 编译的那些坑
## 1. 认证失败
> Unable to resolve dependency for ':app@debug/compileClasspath': Could not resolve com.google.ar:core:1.2.1.
Could not resolve com.google.ar:core:1.2.1.
Required by:
    project :app
 > Could not resolve com.google.ar:core:1.2.1.
    > Could not get resource 'https://dl.google.com/dl/android/maven2/com/google/ar/core/1.2.1/core-1.2.1.pom'.
          > Could not HEAD 'https://dl.google.com/dl/android/maven2/com/google/ar/core/1.2.1/core-1.2.1.pom'.
                   > sun.security.validator.ValidatorException: PKIX path building failed: sun.security.provider.certpath.SunCertPathBuilderException: unable to find valid certification path to requested target
                               > PKIX path building failed: sun.security.provider.certpath.SunCertPathBuilderException: unable to find valid certification path to requested target
                                              > unable to find valid certification path to requested target

### 解决办法
`//jcenter()`

        `jcenter{`

            `url 'http://jcenter.bintray.com'`

        `}`