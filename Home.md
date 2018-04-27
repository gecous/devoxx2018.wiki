Welcome to the devoxx2018 wiki!

# Retour d'expérience DEVOXX - Conférence sur Keycloak

Description Devoxx : https://cfp.devoxx.fr/2018/talk/RIT-5836/Maitriser_sa_gestion_de_l'identite_avec_Keycloak

Documentation : https://www.keycloak.org/documentation.html

## Notes

### OpenID connect 1.0

OpenId connect 1.0 est une évolution d’OpenId 2.0 qui est développé par la fondation OpenID Fundation et dont le moteur OpenID Connect Core a été créé en Novembre 2014. 

Ce protocole est très populaire dans le domaine des mobiles, des microservices, etc…

OpenID Connect 1.0 est un regroupement des technologies Oauth2, IDToken, JWT, JWK, Discovery, Front/Back logot, refreshToken, SSO.

### OAuth 2.0

OAuth 2.0 est un standard permettant la gestion de l’autorisation de l’accès aux données. Son principe est de permettre à une application tierce d’appeler une API en son nom sans lui présenter son couple de login et mot de passe. 
Pour que cela fonctionne, il est nécessaire dans un premier temps de créer un compte sur l’API. Lors de la première tentative d’accès via l’application tiers, l’utilisation est redirigé vers l’API qui propose alors à l’utilisateur de se connecter et de générer un Token pour la connexion. Il est ensuite nécessaire de configurer l’application tiers avec ce Token pour que la liaison soit faite.

Cependant, Oauth2 n’est pas un SSO et ne permet pas de gérer les identités. Pour chaque appel à une API on doit implémenter des actions qui sorte du standard et s’adapter à l’API. De même, il n’y a pas de manière centralisé dans le protocole pour la déconnexion générale. Se déconnecter de l’application client ne déconnecte pas de l’application API.

### JWK
JWK est un Json encodé en base 64. Il permet de manière standard d’encoder des données signées par un tiers.

Attention, les données son accessible à tout le monde. Il permet uniquement de vérifier l’authenticité du message. Le fournisseur doit être certifié.

### IDToken 

Fournit des noms d’attributs normalisés dans JWK. IDToken Permet de développer un seul mécanisme normalisé et compatible.

### Discovery 

Fournit une url .well-known qui permet de documenter l’accès de manière normée.

### refreshToken 

permet d’avoir un nouvel « access token ». Cette solution vient de deux besoins opposés. On veut que l’utilisateur ait une session longue. Mais on veut pouvoir révoquer les droits très vite.  « Token » a une durée de vie très courte, de quelques minutes, elle correspond à la durée de vie de la session qui porte les droits et attributs de l’utilisateur tandis que le « Refresh Token » à une durée de vie longue et permet à l’utilisateur de rester connecté plus longtemps.

### SAML 2.0

SAML 2.0 est un protocole ouvert pour les scénarios d’authentification et d’autorisation qui a été développé par le consortium OASIS en 2002 pour la 1.0 et en 2005 pour la dernière version. SAML 2.0 est un standard mature et fortement implémenté dans les entreprises. Comme son nom le laisse penser, les échanges sont réalisés sous forme XML.
SAML introduit le concept des SP et IDP. Un SP (Service Provider) est un fournisseur de service tiers, l’application à sécuriser. Un IDP est un fournisseur d’authentification, l’application qui va sécuriser.

Il y a donc une relation de confiance entre le SP et l’IDP. L’utilisateur souhaitant accéder au SP est redirigé vers l’IDP pour qu’il puisse donner son identité. L’IDP analyse ensuite l’identité et transmet les informations de l’utilisateur au SP avec son autorisation. Pour instaurer une confiance entre le SP et l’IDP il est nécessaire qu’ils s’échanges des clés privés et publiques et de disposer des certificats valides.

SAML 2.0 est par défaut un Web SSO et centralise les autorisations basées sur les attributs, il dispose de son propre protocole qui n’est pas limité au protocole http. 

### Cas d'utilisations entre SAML V2 et OpenID Connect

En général, OpenID connect 1.0 sera utilisé pour les nouvelles applications Web tandis que SAML 2.0 sera à privilégier pour les applications déjà existantes.

### CORS 

CORS est une Sécurité à utiliser lorsque le domaine du client est différent de celui du serveur. IL permet de vérifier que les appels du client sont autorisés. Dans le processus, il y a un échange d’entête CORS pour définir les autorisations dans les échanges HTTP. Sur KeyCloak l'autorisation se configure donc au niveau du client dans la partie Web Origin.

### SpringBoot 2
L'adaptateur est compatible SpringBoot 1.5. La version pour SpringBoot 2 en cours de développement. 
