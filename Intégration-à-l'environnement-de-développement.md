# Intégration IDE : Visual Studio Code & Visual Studio

 **Note importante** : La prise en charge et les chemins de configuration diffèrent considérablement selon l'IDE que vous utilisez.

---

## Visual Studio Code (VS Code)

### Prérequis
- Les extensions **GitHub Copilot** et **GitHub Copilot Chat** doivent être installées et connectées à votre compte GitHub.

### 1. Installation rapide des Agents et Skills
Sur le site Awesome GitHub Copilot, la plupart des ressources interactives possèdent un bouton d'installation.
1. Trouvez l'Agent ou le Skill souhaité.
2. Cliquez sur le bouton **Install**.
3. Choisissez **VS Code** (ou **VS Code Insiders**).
4. Votre navigateur vous demandera d'ouvrir VS Code. Acceptez. L'extension ou le contexte s'ajoutera automatiquement à votre environnement.

### 2. Ajout manuel des "Instructions" (Prompts et Standards)
Pour appliquer les bonnes pratiques et les standards de code trouvés dans la section *Instructions* :
1. À la racine de votre espace de travail (workspace), créez un dossier `.github` s'il n'existe pas.
2. Dans le dossier `.github`, créez un dossier `agents` pour y placer les agents que vous voulez utiliser.
3. Placez le fichier ".md" de l'agent que vous avez téléchargé.
4. VS Code Copilot lira automatiquement ce fichier pour contextualiser ses réponses dans le chat et ses suggestions de code.

---

### Visual Studio 2022

Dans VS 2022, GitHub Copilot fonctionne principalement via l'extension classique. L'importation de ressources externes nécessite une configuration au niveau de la solution.

**1. Activer Copilot :**
- Allez dans `Extensions` > `Gérer les extensions`.
- Recherchez et installez **GitHub Copilot** et **GitHub Copilot Chat**.
- Redémarrez VS 2022 et connectez-vous.

**2. Intégrer les Instructions Awesome Copilot :**
- VS 2022 ne gère pas les installations directes en un clic depuis le site web.
- Pour utiliser les *Instructions* : ajoutez le fichier `.github/agents/"agents-installé".md` à la racine du dossier contenant votre fichier de solution (`.sln`). 
- Assurez-vous que les paramètres de Copilot (dans `Outils` > `Options` > `GitHub Copilot`) sont configurés pour indexer le contexte de la solution entière.

**3. Utiliser les Skills et Tools :**
- Les *Skills* doivent être copiés sous forme de documentation ou de snippets directement dans votre base de code. Copilot s'en servira comme contexte de référence lors de l'ouverture des fichiers associés.

### Visual Studio 2026

Visual Studio 2026 intègre l'intelligence artificielle de manière beaucoup plus native et centralisée, modifiant radicalement le cheminement par rapport à 2022.

**1. Le Centre d'IA (Copilot Hub) :**
- Vous n'avez plus besoin de passer par le gestionnaire d'extensions pour l'installation de base.
- Allez dans `Affichage` (View) > `Copilot Hub` (ou via le panneau latéral d'IA intégré).

**2. Importer des Instructions et des Agents :**
- **Configuration par solution** : VS 2026 détecte automatiquement le fichier `.github/agents/"agent-installé".md`.
---