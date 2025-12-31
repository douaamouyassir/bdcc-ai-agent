# BDCC AI Agent - Application d'Agent IA avec RAG

## Description

Cette application est un système d'agent IA intelligent développé avec **Spring Boot** et **Angular**, utilisant **Spring AI** pour intégrer des capacités de traitement de langage naturel. L'agent utilise la technique **RAG (Retrieval-Augmented Generation)** pour améliorer ses réponses en s'appuyant sur des documents indexés.

##  Architecture

Le projet est composé de deux parties principales :

### Backend (Spring Boot)
- **Framework** : Spring Boot 3.5.4
- **IA** : Spring AI avec OpenAI (GPT-4.1)
- **Port** : 8081
- **Fonctionnalités** :
    - Agent IA avec mémoire de conversation
    - RAG (Recherche Augmentée par Génération) avec indexation de documents PDF
    - Outils personnalisés pour l'agent
    - API REST avec streaming de réponses

### Frontend (Angular)
- **Framework** : Angular 21
- **UI** : Bootstrap 5.3.8
- **Port** : 4200 (développement)
- **Fonctionnalités** :
    - Interface de chat interactive
    - Affichage en temps réel des réponses (streaming)
    - Support Markdown pour le rendu des réponses

##  Installation et Configuration

### Prérequis

- **Java** 21 ou supérieur
- **Maven** 3.6+
- **Node.js** 18+ et npm
- **Clé API OpenAI** (à configurer dans `application.properties`)

### Configuration Backend

1. **Configurer la clé API OpenAI**

   Éditez le fichier `src/main/resources/application.properties` :
   ```properties
   spring.ai.openai.api-key=VOTRE_CLE_API_OPENAI
   spring.ai.openai.chat.options.model=gpt-4.1
   server.port=8081
   ```

2. **Préparer les documents PDF**

   Placez vos documents PDF dans le dossier `src/main/resources/pdfs/`. Par défaut, l'application indexe `cv.pdf`.

3. **Compiler et lancer le backend**
   ```bash
   mvn clean install
   mvn spring-boot:run
   ```

   Le serveur sera accessible sur `http://localhost:8081`

### Configuration Frontend

1. **Installer les dépendances**
   ```bash
   cd agent-ui
   npm install
   ```

2. **Lancer l'application de développement**
   ```bash
   npm start
   ```

   L'application sera accessible sur `http://localhost:4200`

## 📁 Structure du Projet

```
bdcc-ai-agent/
├── src/main/java/org/example/bdccaiagent/
│   ├── agents/
│   │   └── AIAgent.java              # Agent IA principal
│   ├── controllers/
│   │   └── AgentController.java      # Contrôleur REST
│   ├── rag/
│   │   └── RagDocumentIndexor.java   # Indexation des documents PDF
│   ├── tools/
│   │   └── AgentTools.java           # Outils personnalisés pour l'agent
│   └── BdccAiAgentApplication.java   # Classe principale Spring Boot
├── src/main/resources/
│   ├── application.properties        # Configuration de l'application
│   ├── pdfs/                         # Documents PDF à indexer
│   └── store/                        # Stockage du vector store
├── agent-ui/                         # Application Angular
│   ├── src/
│   │   ├── app/
│   │   │   ├── app.ts                # Composant racine
│   │   │   └── chat/
│   │   │       ├── chat.ts           # Composant de chat
│   │   │       └── chat.html         # Template du chat
│   │   └── main.ts                   # Point d'entrée Angular
│   └── package.json
└── pom.xml                           # Configuration Maven
```

##  Fonctionnalités

### Agent IA

L'agent utilise plusieurs composants pour améliorer ses capacités :

1. **Mémoire de Conversation** : L'agent se souvient du contexte de la conversation
2. **RAG (QuestionAnswerAdvisor)** : Recherche dans les documents indexés pour enrichir les réponses
3. **Logging** : Journalisation des interactions pour le débogage

### Indexation de Documents (RAG)

- **Format supporté** : PDF
- **Emplacement** : `src/main/resources/pdfs/`
- **Stockage** : Vector Store sauvegardé dans `src/main/resources/store/store.json`
- **Premier lancement** : Les documents sont automatiquement indexés et le vector store est créé
- **Lancements suivants** : Le vector store existant est chargé

### API REST

#### Endpoint : `/askAgent`

- **Méthode** : GET
- **Paramètre** : `query` (string) - La question de l'utilisateur
- **Réponse** : Flux de texte (streaming) en `text/plain`
- **CORS** : Activé pour toutes les origines (`@CrossOrigin("*")`)

##  Utilisation

1. **Démarrer le backend**
   ```bash
   mvn spring-boot:run
   ```

2. **Démarrer le frontend** (dans un autre terminal)
   ```bash
   cd agent-ui
   npm start
   ```

3. **Ouvrir le navigateur**
    - Accéder à `http://localhost:4200`
    - Saisir une question dans le champ de texte
    - Cliquer sur "Send"
    - La réponse s'affichera en temps réel (streaming)


![img.png](img.png)

![img_1.png](img_1.png)

![img_2.png](img_2.png)