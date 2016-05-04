# Development

### No Session found for current thread – <http://cl.ly/g3YY/>
- Message: Could not obtain current Hibernate Session; nested exception is org.hibernate.HibernateException: No Session found for current thread

This can happen when you try to log in. It occurs when the [listener for successful logins](https://github.com/LOA-SEAD/projeto-remar/blob/014564e6a504702fb6c2e133b6786d8741ad4ce6/ProjetoREMAR/grails-app/conf/Config.groovy#L176) is executed.

**Cause**<br>
Since it is a very random error, its cause is unknown. 

**Solution**<br>
A simple ```grails clean-all``` is enough to solve this error.
