# 🎯 ToQuiz - Application Mobile de Quiz Ludique

ToQuiz est une application mobile développée avec Flutter qui propose des quiz variés avec un mode duel entre amis pour des parties compétitives et amusantes.

## ✨ Fonctionnalités Principales

- 🎮 **Quiz diversifiés** - Large sélection de quiz sur différents thèmes
- ⚔️ **Mode Duel** - Défie tes amis en temps réel
- 👥 **Système d'amis** - Ajoute et gère tes amis
- 🏆 **Classements** - Suis ta progression dans le leaderboard
- 🎖️ **Badges et Récompenses** - Débloque des succès
- 📊 **Historique** - Consulte tes parties précédentes
- 🔐 **Authentification sécurisée** - Connexion et inscription
- 📧 **Récupération de mot de passe** - Système OTP par email

## 🛠️ Technologies Utilisées

- **Flutter** - Framework de développement mobile cross-platform
- **Supabase** - Backend-as-a-Service (Base de données, Auth, Stockage)
- **PostgreSQL** - Base de données relationnelle
- **Dart** - Langage de programmation

## 📁 Structure du Projet

```
android/               
assets/                
build/                 
ios/          
lib/+--main.dart
    +---src
        +---config
        |       constants.dart
        |       supabase.dart
        |
        +---models
        |       answer.dart
        |       badge.dart
        |       category.dart
        |       challenge.dart
        |       challenge_quiz.dart
        |       friend.dart
        |       history.dart
        |       question.dart
        |       quiz.dart
        |       user.dart
        |       user_badge.dart
        |       user_response.dart
        |       verification_code.dart
        |
        +---screens
        |       duel_screen.dart
        |       forgot_password_screen.dart
        |       friends_screen.dart
        |       home_screen.dart
        |       leaderboard_screen.dart
        |       lobby_screen.dart
        |       login_screen.dart
        |       profile_other_user_screen.dart
        |       profile_screen.dart
        |       quiz_list_screen.dart
        |       quiz_screen.dart
        |       register_screen.dart
        |       reset_password_screen.dart
        |       settings_screen.dart
        |       splash_screen.dart
        |       verify_otp_screen.dart
        |
        +---services
        |       auth_service.dart
        |       badge_service.dart
        |       challenge_service.dart
        |       friend_service.dart
        |       quiz_service.dart
        |       user_service.dart
        |
        \---theme
                app_theme.dart          
test/
devtools_options.yaml  
analysis_options.yaml  
quiz_gamifie.iml
pubspec.lock  
pubspec.yaml
README.md

```

## 🚀 Installation et Configuration

### Prérequis

- **Flutter SDK** (version stable recommandée)
- **Android Studio** ou **VS Code**
- **Compte Supabase**
- **Compte email** (pour l'envoi de notifications)

### Étapes d'installation

1. **Cloner le repository**
   ```bash
   git clone https://github.com/ToslinRazafy/ToQuiz.git
   cd ToQuiz
   ```

2. **Installer les dépendances**
   ```bash
   flutter pub get
   ```

3. **Configuration des variables d'environnement**

   Créer un fichier `.env` à la racine du projet avec le contenu suivant :

   ```env
   # Configuration Supabase
   SUPABASE_URL=votre_url_supabse
   SUPABASE_ANON_KEY=votre_cle_anon_supabase

   # Configuration JWT
   JWT_SECRET=votre_scret_

   # Configuration Email
   MAIL_HOST=smtp.gmail.com
   MAIL_PORT=587
   MAIL_USERNAME=votre_email
   MAIL_PASSWORD=votre_mot_de_passe_application
   ```

   ⚠️ **IMPORTANT** : Le fichier `.env` contenant vos clés secrètes ne doit **JAMAIS** être commit dans le repository Git. Assurez-vous qu'il est bien listé dans votre `.gitignore`.

4. **Lancer l'application**
   ```bash
   flutter run
   ```

## 🔧 Configuration Supabase

### Tables Requises

Configurez les tables suivantes dans votre projet Supabase :

```sql
-- Table des utilisateurs
```

## 📱 Build de l'Application

### Pour Android
```bash
flutter build apk --release
```

### Pour iOS
```bash
flutter build ios --release
```

## 🔐 Sécurité

- ✅ Utilisation des variables d'environnement pour les secrets
- ✅ Authentification via Supabase Auth
- ✅ Validation des données côté serveur
- ❌ **NE JAMAIS COMMITTER** le fichier `.env`
- ❌ **NE JAMAIS PARTAGER** les clés API publiquement

## 🤝 Contribution

Les contributions sont les bienvenues ! Pour contribuer :

1. **Fork** le projet
2. Créer une branche feature : `git checkout -b feature/NouvelleFonctionnalite`
3. Commit les changements : `git commit -m 'Ajout d'une nouvelle fonctionnalité'`
4. Push sur la branche : `git push origin feature/NouvelleFonctionnalite`
5. Ouvrir une **Pull Request**

## 📋 Développement

### Commandes utiles

```bash
# Analyser le code
flutter analyze

# Formatter le code
flutter format .

# Tests unitaires
flutter test

# Générer les icônes et splash screens
flutter pub run flutter_launcher_icons:main
```

### Architecture

L'application suit une architecture modulaire avec :
- **Models** : Classes de données
- **Services** : Logique métier et appels API
- **Screens** : Interface utilisateur
- **Config** : Configuration et constantes

## 🐛 Dépannage

### Problèmes courants

1. **Erreur de connexion Supabase**
   - Vérifier les clés API dans `.env`
   - Vérifier la configuration CORS dans Supabase

2. **Problème d'authentification email**
   - Vérifier la configuration SMTP dans Supabase
   - Vérifier les templates d'email

3. **Build échoue**
   - Lancer `flutter clean`
   - Relancer `flutter pub get`

## 📄 Licence

Ce projet est sous licence MIT. Voir le fichier `LICENSE` pour plus de détails.

## 👨‍💻 Auteur

**ToslinRazafy**
- GitHub: [@ToslinRazafy](https://github.com/ToslinRazafy)
- Email: razafitosy@gmail.com

## 📞 Support

Pour toute question ou problème :
1. Consulter les [issues GitHub](https://github.com/ToslinRazafy/ToQuiz/issues)
2. Créer une nouvelle issue avec une description détaillée
3. Contacter par email : razafitosy@gmail.com

---

**Développé avec ❤️ en utilisant Flutter & Supabase**