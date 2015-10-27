# Grails 3 Migration Notes
During the migration process tracked by [#44](https://github.com/pledbrook/grails-shiro/issues/44), several points were addressed in the Grails Shiro plugin. The present page attempts to list them.

## Changes
* The projects file structure was changed using the excellent [migrate2-grails3](https://grails.org/plugin/migrate2-grails3) plugin :
    * For the main project (the plugin)
        * [shiro2/](https://github.com/pledbrook/grails-shiro/tree/master/shiro2/) -> [shiro3/grails-shiro](https://github.com/pledbrook/grails-shiro/tree/master/shiro3/grails-shiro)
    * And it's test suite :
        * [shiro2/test/projects/annotation-test](https://github.com/pledbrook/grails-shiro/tree/master/shiro2/test/projects/annotation-test) -> [shiro3/annotation-test](https://github.com/pledbrook/grails-shiro/tree/master/shiro3/annotation-test)
        * [shiro2/test/projects/cli-tests](https://github.com/pledbrook/grails-shiro/tree/master/shiro2/test/projects/cli-tests) -> [shiro3/cli-tests](https://github.com/pledbrook/grails-shiro/tree/master/shiro3/cli-tests)
        * [shiro2/test/projects/default](https://github.com/pledbrook/grails-shiro/tree/master/shiro2/test/projects/default) -> [shiro3/default](https://github.com/pledbrook/grails-shiro/tree/master/shiro3/default)
        * [shiro2/test/projects/native-realm-only](https://github.com/pledbrook/grails-shiro/tree/master/shiro2/test/projects/native-realm-only) -> [shiro3/native-realm-](https://github.com/pledbrook/grails-shiro/tree/master/shiro3/native-realm-only)only
        * [shiro2/test/projects/native-session](https://github.com/pledbrook/grails-shiro/tree/master/shiro2/test/projects/native-session) -> [shiro3/native-session](https://github.com/pledbrook/grails-shiro/tree/master/shiro3/native-session)
        * [shiro2/test/projects/spring-filter](https://github.com/pledbrook/grails-shiro/tree/master/shiro2/test/projects/spring-filter) -> [shiro3/spring-filter](https://github.com/pledbrook/grails-shiro/tree/master/shiro3/spring-filter)
        * [shiro2/test/projects/wildcard-realm](https://github.com/pledbrook/grails-shiro/tree/master/shiro2/test/projects/wildcard-realm) -> [shiro3/wildcard-realm](https://github.com/pledbrook/grails-shiro/tree/master/shiro3/wildcard-realm)
* Multi project build was enabled in [shiro3/settings.gradle](https://github.com/pledbrook/grails-shiro/tree/master/shiro3/settings.gradle)
* Web xml configuration is not used anymore which drops support for Ini configuration in favor of a [pure bean DSL](https://github.com/pledbrook/grails-shiro/blob/master/shiro3/grails-shiro/src/main/groovy/shiro/ShiroGrailsPlugin.groovy#L93)
* Security Filters are not used anymore in favor of [interceptors](https://github.com/pledbrook/grails-shiro/blob/master/shiro3/wildcard-realm/grails-app/controllers/AuthInterceptor.groovy), using this command `create-security-interceptor` should enable a default interceptor.
* Each sample project received a `compile project(":grails-shiro")` dependency
* Shiro library bumped to 1.2.4
* Travis build [.travis.yml](https://github.com/pledbrook/grails-shiro/tree/master/.travis.yml) :
    * Jdk7 and Jdk8 variants
    * Firefox setup using Xvfb
    * Less verbose builds while providing useful Gradle output (-i option + grep)
    * Runs gradle tests on the plugin and the sample projects (integrationTest)

## Limitations
* Native session configuration uses `MYSESSIONID` as a cookie name by default, you can revert to JSESSIONID by configuring `beans.shiroSessionIdCookie.name="JSESSIONID"`. For an unknown reason, using `JSESSIONID` breaks these tests :
  * [Test authentication with query parameters](https://github.com/pledbrook/grails-shiro/blob/master/shiro3/native-session/src/integration-test/groovy/FormAuthenticationSpec.groovy#L67)
  * [Using flash does not break access control](https://github.com/pledbrook/grails-shiro/blob/master/shiro3/native-session/src/integration-test/groovy/MainFunctionalSpec.groovy#L300)
* Legacy configuration doesn't work, please check these samples for workarounds :
  * [Annotations](https://github.com/pledbrook/grails-shiro/blob/master/shiro3/annotation-test/grails-app/conf/application.yml#L113)
  * [Native sessions](https://github.com/pledbrook/grails-shiro/blob/master/shiro3/native-session/grails-app/conf/application.yml#L113)
  * [Spring filters](https://github.com/pledbrook/grails-shiro/blob/master/shiro3/spring-filter/grails-app/conf/application.yml#L113)
* The `default` sample project is disabled since it uses the legacy configuration

## Future
Many things could be done in the future, this is a proposal :
 * Use traits for `accessControl` instead of dynamic methods
 * Use `@CompileStatic` in interceptors (as a consequence of using traits)
 * Setup automatic publishing to bintray via Travis CI

