Cours: [code.google.com/p/pjchartre/downloads/list](http://code.google.com/p/pjchartre/downloads/list)

#To do
- [x] Intégrer un outil de gestion de persistance (JBoss, Hibernate, OpenJPA...)
- [x] Tester le fait que EntityManager soit bien injecté et donc non null

#Questions
- [x] Est-ce le TransactionManager qui s'occupe de détecter si REQUIRED ou REQUIRES_NEW ? -> Non c'est le Proxy
- [x] Doit-on programmer le @Stateful ? -> Non 
- [x] Dois-ton programmer le @Local et @Remote ? -> Non
- [x] Faire vérifier les tests pour le TransactionAttribute -> c'est bon
- [x] Est-ce l'EJBContainer qui gère le pool d'EJB ? Oui
- [ ] Refaire le test du @Stateless
- [ ] Tester le @PostConstruct
- [ ] Tester le @PreDestroy

#Notes
- Pas d'attribut dans un EJB Stateless