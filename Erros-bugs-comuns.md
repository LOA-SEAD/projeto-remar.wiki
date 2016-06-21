# Desenvolvimento

### No Session found for current thread – <http://cl.ly/g3YY/>
- Mensagem: Could not obtain current Hibernate Session; nested exception is org.hibernate.HibernateException: No Session found for current thread

Esse erro pode ocorrer eventualmente quando você tentar fazer login. Ele ocorre quando o [_listener_ para logins ](https://github.com/LOA-SEAD/projeto-remar/blob/014564e6a504702fb6c2e133b6786d8741ad4ce6/ProjetoREMAR/grails-app/conf/Config.groovy#L176) é chamado.

**Causa**<br>
Since it is a very random error, its cause is unknown. 
Por ser um evento muito randômico e esporádico, sua causa é desconhecida.

**Solução**<br>
Um simples ```grails clean-all``` é o suficiente para resolver este erro.
