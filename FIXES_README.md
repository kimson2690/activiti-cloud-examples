# Activiti Cloud - Configuration Corrigée

## 🎯 Corrections Appliquées selon la Documentation Officielle

Ce repository contient les corrections appliquées au projet Activiti Cloud Examples pour assurer un fonctionnement conforme à la documentation officielle.

### ❌ Problèmes Corrigés

1. **DOCKER_IP Configuration**
   - ❌ Avant : `DOCKER_IP=localhost` (non conforme)
   - ✅ Après : `DOCKER_IP=192.168.11.141` (IP locale selon la doc)

2. **Configuration OAuth2/Keycloak**
   - ❌ Avant : Configuration hybride incohérente
   - ✅ Après : Configuration standard ADF conforme

3. **Variables d'Environnement**
   - ❌ Avant : Mélange localhost/nginx
   - ✅ Après : Utilisation cohérente de `${DOCKER_IP}`

4. **Client ID OAuth2**
   - ❌ Avant : `APP_CONFIG_OAUTH2_CLIENTID: "activiti"`
   - ✅ Après : `APP_CONFIG_OAUTH2_CLIENTID: "${KEYCLOAK_RESOURCE}"`

### 🚀 Démarrage Rapide

```bash
# 1. Cloner le repository
git clone <votre-repo-url>
cd activiti-cloud-examples/docker-compose

# 2. Configurer votre IP locale dans .env
# Remplacez 192.168.11.141 par votre IP locale
echo "DOCKER_IP=$(ifconfig | grep 'inet ' | grep -v 127.0.0.1 | head -1 | awk '{print $2}')" > .env
echo "VERSION=7.1.0-M13" >> .env
echo "KEYCLOAK_REALM=activiti" >> .env
echo "KEYCLOAK_RESOURCE=activiti" >> .env

# 3. Démarrer tous les services
docker-compose up -d

# 4. Attendre que les services démarrent (2-3 minutes)
docker-compose logs -f

# 5. Accéder à l'application
# Remplacez l'IP par la vôtre
open http://192.168.11.141/modeling/
```

### 🌐 URLs d'Accès

- **Activiti Modeler** : `http://${DOCKER_IP}/modeling/`
- **Keycloak Admin** : `http://${DOCKER_IP}/auth/admin/`
- **RabbitMQ Management** : `http://${DOCKER_IP}:15672/`

### 🔐 Identifiants par Défaut

| Service | Utilisateur | Mot de passe | Rôle |
|---------|-------------|--------------|------|
| **Modeler** | `modeler` | `password` | ACTIVITI_MODELER |
| **Admin** | `admin` | `password` | ACTIVITI_ADMIN |
| **Test User** | `testuser` | `password` | ACTIVITI_USER |
| **Keycloak Admin** | `admin` | `admin` | Admin |
| **RabbitMQ** | `guest` | `guest` | Admin |

### 📋 Services Inclus

- ✅ **Nginx** : Reverse proxy (ports 80, 443)
- ✅ **Keycloak** : Authentification OAuth2/OIDC
- ✅ **PostgreSQL** : Base de données (port 5432)
- ✅ **RabbitMQ** : Message broker (ports 5672, 15672)
- ✅ **Activiti Modeler** : Interface de modélisation BPMN
- ✅ **Modeling Backend** : API REST pour la modélisation
- ✅ **Runtime Bundle** : Moteur d'exécution des processus
- ✅ **Query Service** : Service de requêtes et notifications
- ✅ **Cloud Connector** : Connecteurs pour intégrations

### 🔧 Configuration Technique

#### Variables d'Environnement (.env)
```bash
DOCKER_IP=192.168.11.141  # Votre IP locale
VERSION=7.1.0-M13         # Version Activiti
KEYCLOAK_REALM=activiti   # Realm Keycloak
KEYCLOAK_RESOURCE=activiti # Client OAuth2
```

#### Configuration ADF (Frontend)
```yaml
APP_CONFIG_OAUTH2_HOST: "http://${DOCKER_IP}/auth/realms/${KEYCLOAK_REALM}"
APP_CONFIG_OAUTH2_CLIENTID: "${KEYCLOAK_RESOURCE}"
APP_CONFIG_BPM_HOST: "http://${DOCKER_IP}"
```

#### Configuration Backend
```yaml
ACT_KEYCLOAK_URL: "http://${DOCKER_IP}/auth"
ACT_KEYCLOAK_REALM: "${KEYCLOAK_REALM}"
ACT_KEYCLOAK_RESOURCE: "${KEYCLOAK_RESOURCE}"
```

### 🐛 Dépannage

#### Problème : Page blanche après connexion
```bash
# Vérifier que tous les services sont démarrés
docker-compose ps

# Vérifier les logs du backend
docker-compose logs activiti-cloud-modeling-backend

# Redémarrer si nécessaire
docker-compose restart activiti-cloud-modeling-backend
```

#### Problème : Erreur DNS "nginx"
```bash
# Vérifier la configuration DOCKER_IP
cat .env

# S'assurer que DOCKER_IP n'est pas localhost
# Utiliser votre IP locale réelle
```

#### Problème : Erreur de volume PostgreSQL
```bash
# Supprimer le volume et redémarrer
docker-compose down
docker volume rm docker-compose_pgdata
docker-compose up -d
```

### 📚 Documentation de Référence

- [Documentation Officielle Activiti](https://activiti.gitbook.io/activiti-7-developers-guide/)
- [Docker Compose Setup](https://activiti.gitbook.io/activiti-7-developers-guide/getting-started/getting-started-activiti-cloud/getting-started-docker-compose)
- [Alfresco Development Framework (ADF)](https://www.alfresco.com/abn/adf/)

### 🤝 Contribution

Les corrections ont été appliquées selon la documentation officielle Activiti. Pour toute amélioration :

1. Fork ce repository
2. Créer une branche feature
3. Appliquer vos modifications
4. Créer une Pull Request

### 📄 Licence

Ce projet suit la licence du repository original Activiti Cloud Examples.

---

**✨ Configuration testée et validée selon la documentation officielle Activiti !**
