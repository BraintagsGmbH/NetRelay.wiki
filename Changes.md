Next Version will be 10.2.0. For planed changes see corresponding milestone in Issues.

### 10.2.0  
**Vert.x 3.3.2**  
upgraded to Vert.x 3.3.2

**ThymeleafTemplateController**  
parameter cacheEnabled is ignored now ( cause to upgrade to Thymeleaf 3 )
removed ConditionalCommentsDialect ( cause to upgrade to Thymeleaf 3 ). If solution is still needed, see https://discuss.enonic.com/t/thymeleaf-and-conditional-comments/121

**Persistence-Controller**  
Modified the link structure of an object, a link to a record was before something like:
   detail.html?entity=Person&ID=5&action=DISPLAY
and is now:
   detail.html?entity=Person{ID:5}&action=DISPLAY
The former version of PersistenceController can be found inside the project PersistenceControllerOld


