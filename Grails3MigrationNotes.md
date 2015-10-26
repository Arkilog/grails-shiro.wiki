# Grails 3 Migration Notes

During the migration process, several points were addressed in the Grails Shiro plugin. The present page attempts to list them.

## Changes
* The file structure was changed using the excellent [migrate2-grails3](https://grails.org/plugin/migrate2-grails3) plugin :
  * [SHIRO2_ROOT/](https://github.com/pledbrook/grails-shiro/tree/master/shiro2/) -> [SHIRO3_ROOT/grails-shiro](https://github.com/pledbrook/grails-shiro/tree/master/shiro3/grails-shiro)
  * [SHIRO2_ROOT/test/projects/annotation-test](https://github.com/pledbrook/grails-shiro/tree/master/shiro2/test/projects/annotation-test) -> [SHIRO3_ROOT/annotation-test](https://github.com/pledbrook/grails-shiro/tree/master/shiro3/annotation-test)
  * [SHIRO2_ROOT/test/projects/cli-tests](https://github.com/pledbrook/grails-shiro/tree/master/shiro2/test/projects/cli-tests) -> [SHIRO3_ROOT/cli-tests](https://github.com/pledbrook/grails-shiro/tree/master/shiro3/cli-tests)
  * [SHIRO2_ROOT/test/projects/default](https://github.com/pledbrook/grails-shiro/tree/master/shiro2/test/projects/default) -> [SHIRO3_ROOT/default](https://github.com/pledbrook/grails-shiro/tree/master/shiro3/default)
  * [SHIRO2_ROOT/test/projects/native-realm-only](https://github.com/pledbrook/grails-shiro/tree/master/shiro2/test/projects/native-realm-only) -> [SHIRO3_ROOT/native-realm-](https://github.com/pledbrook/grails-shiro/tree/master/shiro3/native-realm-only)only
  * [SHIRO2_ROOT/test/projects/native-session](https://github.com/pledbrook/grails-shiro/tree/master/shiro2/test/projects/native-session) -> [SHIRO3_ROOT/native-session](https://github.com/pledbrook/grails-shiro/tree/master/shiro3/native-session)
  * [SHIRO2_ROOT/test/projects/spring-filter](https://github.com/pledbrook/grails-shiro/tree/master/shiro2/test/projects/spring-filter) -> [SHIRO3_ROOT/spring-filter](https://github.com/pledbrook/grails-shiro/tree/master/shiro3/spring-filter)
  * [SHIRO2_ROOT/test/projects/wildcard-realm](https://github.com/pledbrook/grails-shiro/tree/master/shiro2/test/projects/wildcard-realm) -> [SHIRO3_ROOT/wildcard-realm](https://github.com/pledbrook/grails-shiro/tree/master/shiro3/wildcard-realm)
* Shiro library bumped to 1.2.4
* 