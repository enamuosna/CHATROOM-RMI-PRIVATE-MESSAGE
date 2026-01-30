# 📝 Historique des Versions

## Version 1.2 - Messages Privés (29 janvier 2026)

### 🆕 Nouvelles Fonctionnalités

#### Messages Privés Entre Utilisateurs
- ✨ **Bouton "Message Privé"** dans le panneau utilisateurs (bleu)
- 🖱️ **Double-clic sur utilisateur** pour envoi rapide de message privé
- 💬 **Dialogue de saisie** pour taper le message privé
- 🔒 **Confidentialité** : Messages visibles uniquement par expéditeur et destinataire
- ✅ **Confirmation d'envoi** : L'expéditeur voit son message dans sa fenêtre
- 🏷️ **Format distinct** : Messages privés affichés avec `[PRIVÉ]` et flèche `→`

### 🔧 Modifications Techniques

#### Interface RMI
- **ChatRoom.java** : Ajout de `sendPrivateMessage(String from, String to, String message)`

#### Implémentation Serveur
- **ChatRoomImpl.java** :
  - Implémentation complète de `sendPrivateMessage()`
  - Validation de l'expéditeur (connecté)
  - Validation du destinataire (existe et connecté)
  - Vérification anti-auto-message (from ≠ to)
  - Format spécial : `[HH:mm:ss] [PRIVÉ] From → To: Message`
  - Envoi au destinataire ET à l'expéditeur (confirmation)
  - Gestion d'erreurs avec messages clairs

#### Implémentation Client
- **ChatUserImpl.java** :
  - Ajout du bouton "Message Privé" (bleu, pleine largeur)
  - Gestion du double-clic sur ListView
  - Nouvelle méthode `sendPrivateMessage(String recipient)`
  - Utilisation de `TextInputDialog` pour saisie
  - Validation de la sélection utilisateur
  - Messages d'erreur contextuels

### 💡 Fonctionnalités UX

#### Méthodes d'Envoi
1. **Via bouton** : Sélectionner utilisateur → Clic "Message Privé" → Taper message
2. **Via double-clic** : Double-clic sur utilisateur → Taper message

#### Protections
- ❌ Impossible de s'envoyer un message à soi-même
- ❌ Impossible d'envoyer sans sélectionner un utilisateur
- ❌ Message d'erreur si destinataire déconnecté

### 📚 Documentation
- 🆕 **FEATURE_PRIVATE_MESSAGES.md** : Guide complet (500+ lignes)
  - Description technique détaillée
  - Schémas de l'interface
  - Flux complet de message privé
  - Ce que voit chaque utilisateur
  - Comparaison messages publics vs privés
  - Tests recommandés
  - 7 améliorations futures avec code
  - Considérations de sécurité

### 🎨 Interface Utilisateur

#### Panneau Droit
```
Avant (v1.1):                Après (v1.2):
┌──────────────┐            ┌──────────────┐
│Utilisateurs  │            │Utilisateurs  │
│┌───────────┐ │            │┌───────────┐ │
││ Alice     │ │            ││ Alice     │ │
││ Bob       │ │            ││ Bob       │ │
│└───────────┘ │            │└───────────┘ │
│              │            │┌───────────┐ │
│              │            ││ Message   │ │
│              │            ││  Privé    │ │
│              │            │└───────────┘ │
└──────────────┘            └──────────────┘
```

### 📊 Statistiques
- **Lignes de code ajoutées** : ~120 lignes
- **Fichiers modifiés** : 2 fichiers Java (ChatRoom, ChatRoomImpl, ChatUserImpl)
- **Nouveau document** : 1 fichier (FEATURE_PRIVATE_MESSAGES.md)

---

## Version 1.1 - Liste des Utilisateurs Connectés (29 janvier 2026)

### 🆕 Nouvelles Fonctionnalités

#### Liste des Utilisateurs en Temps Réel
- ✨ **Panneau latéral droit** affichant tous les utilisateurs connectés
- 📊 **Compteur d'utilisateurs** en haut de la liste
- 🔄 **Mise à jour automatique** lors des connexions/déconnexions
- 🎨 **Interface agrandie** : Fenêtre passée de 600x400 à 800x500 pixels

### 🔧 Modifications Techniques

#### Interfaces RMI
- **ChatRoom.java** : Ajout de `getConnectedUsers()` → retourne `List<String>`
- **ChatUser.java** : Ajout de `updateUserList(List<String> users)` → callback pour mise à jour

#### Implémentation Serveur
- **ChatRoomImpl.java** :
  - Implémentation de `getConnectedUsers()`
  - Nouvelle méthode `notifyUserListUpdate()` pour notifier tous les clients
  - Appels automatiques dans `subscribe()` et `unsubscribe()`

#### Implémentation Client
- **ChatUserImpl.java** :
  - Ajout de `ListView<String> userListView` pour afficher la liste
  - Ajout de `ObservableList<String> userList` pour les données
  - Ajout de `Label userCountLabel` pour le compteur
  - Implémentation de `updateUserList()` avec `Platform.runLater()`
  - Panneau droit (`VBox`) avec titre et liste
  - Fenêtre redimensionnée à 800x500

### 📚 Documentation
- 🆕 **FEATURE_USER_LIST.md** : Guide complet de la fonctionnalité
  - Description technique détaillée
  - Schémas de l'interface avant/après
  - Flux de mise à jour
  - Exemples de personnalisation
  - Tests recommandés
  - Idées d'amélioration futures

### 🎨 Interface Utilisateur

#### Avant (v1.0)
```
[Zone de messages              ]
[Champ message   ] [Envoyer   ]
```

#### Après (v1.1)
```
[Zone de messages   ] [Utilisateurs (3)]
                      [Alice           ]
                      [Bob             ]
                      [Charlie         ]
[Champ message      ] [Envoyer        ]
```

### 📊 Statistiques
- **Lignes de code ajoutées** : ~150 lignes
- **Fichiers modifiés** : 4 fichiers Java
- **Nouveau document** : 1 fichier (FEATURE_USER_LIST.md)
- **Taille du package** : 42 KB (vs 34 KB en v1.0)

---

## Version 1.0 - Version Initiale (29 janvier 2026)

### ✨ Fonctionnalités Principales

#### Communication RMI
- 🔄 **Architecture client-serveur** avec Java RMI
- 📡 **Communication bidirectionnelle** entre clients et serveur
- 🔒 **Thread-safe** avec méthodes synchronized

#### Interface JavaFX
- 🎨 **Interface moderne** avec JavaFX
- 💬 **Zone de messages** en lecture seule avec défilement
- ⌨️ **Champ de saisie** avec support de la touche Entrée
- 🖱️ **Bouton Envoyer** avec style personnalisé

#### Gestion des Utilisateurs
- 👤 **Connexion** avec pseudo unique
- 🚪 **Déconnexion propre** avec notification
- 🔔 **Notifications** d'arrivée et de départ
- ⏰ **Horodatage** des messages (HH:mm:ss)

### 🏗️ Architecture

#### Interfaces RMI
- **ChatRoom.java** : Interface de la salle de discussion
  - `subscribe(ChatUser, String)` : Inscription
  - `unsubscribe(String)` : Désinscription
  - `postMessage(String, String)` : Envoi de message

- **ChatUser.java** : Interface du client
  - `displayMessage(String)` : Réception de message

#### Implémentations
- **ChatRoomImpl.java** : Serveur de chat
  - Gestion de la Map des utilisateurs
  - Diffusion des messages
  - Gestion des connexions/déconnexions

- **ChatUserImpl.java** : Client JavaFX
  - Interface graphique complète
  - Connexion RMI
  - Gestion des événements

- **ChatServer.java** : Serveur RMI
  - Création du registre RMI
  - Port 1099
  - Hébergement de ChatRoomImpl

### 📚 Documentation (9 fichiers)

#### Guides Principaux
- **START_HERE.md** : Point de départ du projet
- **README.md** : Documentation principale
- **QUICKSTART.md** : Démarrage rapide en 3 minutes

#### Configuration
- **INTELLIJ_SETUP.md** : Configuration IntelliJ IDEA
- **pom.xml** : Configuration Maven

#### Architecture
- **ARCHITECTURE.md** : Diagrammes et explications
- **INTERFACE_GUIDE.md** : Guide visuel de l'interface

#### Développement
- **IMPROVEMENTS.md** : Idées d'améliorations
- **VERIFICATION.md** : Checklist de vérification
- **INDEX.md** : Table des matières

### ⚙️ Configuration

#### Maven (pom.xml)
- **Java** : JDK 17
- **JavaFX** : 21.0.1
- **Maven Compiler** : 3.11.0
- **JavaFX Plugin** : 0.0.8
- **Maven Shade** : 3.5.1 (pour JARs exécutables)

#### Scripts
- `start-server.bat` / `.sh` : Lancer le serveur
- `start-client.bat` / `.sh` : Lancer le client

### 📊 Statistiques
- **Fichiers Java** : 5
- **Lignes de code** : ~640
- **Documentation** : 9 fichiers
- **Scripts** : 4 fichiers
- **Taille du package** : 34 KB

### 🎯 Objectifs Pédagogiques
- ✅ Comprendre Java RMI
- ✅ Créer une interface JavaFX
- ✅ Implémenter un système distribué
- ✅ Gérer la concurrence
- ✅ Documenter un projet

---

## 🔮 Versions Futures (Planifiées)

### Version 1.3 (À venir)
- [ ] Émojis et formatage du texte
- [ ] Sons de notification
- [ ] Fenêtres de conversation privée dédiées

### Version 1.4 (À venir)
- [ ] Salles de discussion multiples
- [ ] Historique des messages persistant
- [ ] Avatars des utilisateurs

### Version 2.0 (À venir)
- [ ] Authentification sécurisée
- [ ] Chiffrement des messages
- [ ] Partage de fichiers

---

## 📋 Notes de Migration

### De v1.1 à v1.2

#### Changements Obligatoires
1. **Interface ChatRoom** : Ajouter `sendPrivateMessage(String from, String to, String message)`
2. **Serveur** : Implémenter la logique de messages privés
3. **Client** : Ajouter le bouton et la logique d'envoi (optionnel mais recommandé)

#### Rétrocompatibilité
- ✅ **Partielle** : Les clients v1.1 peuvent se connecter à un serveur v1.2
- ❌ **Messages privés** : Non disponibles pour les clients v1.1
- ⚠️ **Recommandation** : Mettre à jour tous les clients pour profiter des messages privés

#### Procédure de Mise à Jour
```bash
1. Mettre à jour le serveur uniquement (les anciens clients continuent de fonctionner)
2. Mettre à jour progressivement les clients
3. Tester les messages privés entre nouveaux clients
```

### De v1.0 à v1.1

#### Changements Obligatoires
1. **Interfaces** : Toutes les implémentations doivent être mises à jour
   - `ChatRoom` : Ajouter `getConnectedUsers()`
   - `ChatUser` : Ajouter `updateUserList(List<String>)`

2. **Client** : L'interface est plus large (800x500 au lieu de 600x400)

#### Rétrocompatibilité
- ⚠️ **Pas de rétrocompatibilité** : Les clients v1.0 ne peuvent pas se connecter à un serveur v1.1
- 🔄 **Migration nécessaire** : Tous les composants doivent être mis à jour ensemble

#### Procédure de Mise à Jour
```bash
1. Arrêter tous les clients
2. Arrêter le serveur
3. Mettre à jour le code
4. Recompiler : mvn clean compile
5. Redémarrer le serveur
6. Lancer les nouveaux clients
```

---

## 🐛 Corrections de Bugs

### Version 1.1
- Aucun bug connu pour le moment

### Version 1.0
- Aucun bug connu pour le moment

---

## 🙏 Contributions

### Développeurs
- Projet développé pour le cours Web Services
- DIC3-M2GL&SI/DGI/ESP/UCAD/SN

### Remerciements
- Java RMI Documentation
- JavaFX Community
- Maven Project

---

**Dernière mise à jour** : 29 janvier 2026  
**Version actuelle** : 1.1  
**Status** : ✅ Stable et Testé
