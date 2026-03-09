# Documentation du Projet - Coder (Assistant IA Terminal)

Ce document explique chaque partie du code de ce projet, un assistant de codage IA qui fonctionne dans le terminal.

---

## Table des matieres

1. [Vue d'ensemble](#vue-densemble)
2. [Structure du projet](#structure-du-projet)
3. [Point d'entree](#point-dentree)
4. [Client API](#client-api)
5. [Logique principale (Core)](#logique-principale-core)
6. [Outils disponibles](#outils-disponibles)
7. [Interface utilisateur (UI)](#interface-utilisateur-ui)
8. [Utilitaires](#utilitaires)

---

## Vue d'ensemble

Ce projet est un **assistant de codage IA** qui s'execute dans le terminal. Il utilise l'API OpenRouter pour communiquer avec des modeles de langage (par defaut Claude Sonnet 4) et dispose d'outils pour interagir avec le systeme de fichiers.

### Technologies utilisees
- **TypeScript** - Langage de programmation
- **React + Ink** - Interface utilisateur en terminal
- **Zod** - Validation des schemas
- **Commander** - Gestion des arguments CLI
- **Chalk** - Couleurs dans le terminal

---

## Structure du projet

```
src/
├── index.ts          # Point d'entree executable
├── main.ts           # Configuration CLI
├── api/              # Communication avec l'API
│   ├── client.ts     # Client OpenRouter
│   └── types.ts      # Types TypeScript pour l'API
├── core/             # Logique metier principale
│   ├── messageLoop.ts    # Boucle de messages avec l'IA
│   ├── query.ts          # Gestion des conversations
│   ├── systemPrompt.ts   # Prompt systeme
│   └── toolExecutor.ts   # Execution des outils
├── tools/            # Outils disponibles pour l'IA
│   ├── index.ts      # Registre des outils
│   ├── types.ts      # Interface Tool
│   ├── bash.ts       # Execution de commandes bash
│   ├── edit.ts       # Edition de fichiers
│   ├── glob.ts       # Recherche de fichiers par pattern
│   ├── grep.ts       # Recherche dans le contenu des fichiers
│   ├── read.ts       # Lecture de fichiers
│   └── write.ts      # Ecriture de fichiers
├── ui/               # Interface utilisateur (terminal)
│   ├── App.tsx       # Composant racine
│   ├── REPL.tsx      # Boucle lecture-evaluation-affichage
│   └── components/   # Composants UI
│       ├── MessageList.tsx   # Liste des messages
│       ├── TextInput.tsx     # Champ de saisie
│       └── ToolResult.tsx    # Affichage resultats d'outils
└── utils/
    └── colors.ts     # Definition des couleurs
```

---

## Point d'entree

### `src/index.ts`

```typescript
#!/usr/bin/env node
import { createCLI } from "./main.js";

createCLI().parse();
```

**Role**: Fichier executable principal. Le shebang `#!/usr/bin/env node` permet d'executer le script directement depuis le terminal.

### `src/main.ts`

**Role**: Configure l'interface en ligne de commande (CLI) avec Commander.

**Fonctionnalites**:
- Definit le nom du programme: `coder`
- Option `-m, --model` pour choisir le modele IA (defaut: `anthropic/claude-sonnet-4`)
- Verifie que la variable d'environnement `OPENROUTER_API_KEY` est definie
- Lance l'application React/Ink avec les parametres

```typescript
const program = new Command();

program
  .name("coder")
  .option("-m, --model <model>", "Model to use", "anthropic/claude-sonnet-4")
  .action((options) => {
    // Verifie la cle API et lance l'app
    render(React.createElement(App, { apiKey, model: options.model }));
  });
```

---

## Client API

### `src/api/types.ts`

**Role**: Definit tous les types TypeScript pour communiquer avec l'API OpenRouter.

**Types principaux**:

| Type | Description |
|------|-------------|
| `ChatMessage` | Message dans la conversation (role: system/user/assistant/tool) |
| `ToolCall` | Appel d'outil demande par l'IA |
| `ToolDefinition` | Definition d'un outil disponible |
| `ChatCompletionRequest` | Requete vers l'API |
| `ChatCompletionChunk` | Fragment de reponse en streaming |

### `src/api/client.ts`

**Role**: Client HTTP pour communiquer avec l'API OpenRouter en mode streaming.

**Classe `OpenRouterClient`**:

```typescript
class OpenRouterClient {
  async *streamChatCompletion(request): AsyncGenerator<ChatCompletionChunk>
}
```

**Fonctionnement**:
1. Envoie une requete POST a `https://openrouter.ai/api/v1/chat/completions`
2. Lit la reponse en streaming (Server-Sent Events)
3. Parse chaque ligne `data: {...}` et yield les chunks
4. Gere le signal `[DONE]` pour terminer le stream

---

## Logique principale (Core)

### `src/core/systemPrompt.ts`

**Role**: Genere le prompt systeme qui definit le comportement de l'IA.

```typescript
export function buildSystemPrompt(): string {
  return `You are an AI coding assistant...
  
  ## Environment
  - Working directory: ${process.cwd()}
  - Platform: ${os.platform()} (${os.arch()})
  - Node.js: ${process.version}
  
  ## Guidelines
  - Be concise and direct...
  `;
}
```

Le prompt inclut dynamiquement:
- Le repertoire de travail actuel
- La plateforme (linux, darwin, win32)
- La version de Node.js

### `src/core/query.ts`

**Role**: Gere une conversation complete avec l'IA.

**Classe `Conversation`**:

```typescript
class Conversation {
  private messages: ChatMessage[] = [];
  
  async send(userMessage: string, callbacks: MessageLoopCallbacks): Promise<void>
  getMessages(): ChatMessage[]
}
```

- Maintient l'historique des messages
- Ajoute les messages utilisateur
- Delegue a `runMessageLoop` pour obtenir la reponse

### `src/core/messageLoop.ts`

**Role**: Boucle principale de communication avec l'IA. Gere le streaming et l'execution des outils.

**Fonction `runMessageLoop`**:

```typescript
async function runMessageLoop(
  client: OpenRouterClient,
  messages: ChatMessage[],
  model: string,
  callbacks: MessageLoopCallbacks
): Promise<ChatMessage[]>
```

**Algorithme**:
1. Envoie les messages a l'API avec les definitions d'outils
2. Recoit la reponse en streaming (tokens de texte + appels d'outils)
3. Si l'IA demande des outils:
   - Execute les outils via `toolExecutor`
   - Ajoute les resultats aux messages
   - Recommence la boucle (l'IA peut reagir aux resultats)
4. Si `finish_reason === "stop"`: termine la boucle

**Callbacks**:
| Callback | Declencheur |
|----------|-------------|
| `onToken` | Chaque fragment de texte recu |
| `onToolStart` | L'IA demande d'executer des outils |
| `onToolResult` | Les outils ont fini leur execution |
| `onComplete` | La reponse est terminee |
| `onError` | Une erreur s'est produite |

### `src/core/toolExecutor.ts`

**Role**: Execute les appels d'outils demandes par l'IA.

**Fonction `executeToolCalls`**:

```typescript
async function executeToolCalls(toolCalls: ToolCall[]): Promise<{
  messages: ChatMessage[];
  results: ToolExecutionResult[];
}>
```

**Processus pour chaque appel**:
1. Trouve l'outil dans le registre via `getTool(name)`
2. Parse les arguments JSON
3. Execute l'outil via `tool.call(parsedArgs)`
4. Genere un resume pour l'affichage
5. Cree le message `role: "tool"` pour l'API

---

## Outils disponibles

### `src/tools/types.ts`

**Role**: Definit l'interface commune a tous les outils.

```typescript
interface Tool {
  name: string;                        // Nom de l'outil
  description: string;                 // Description pour l'IA
  inputSchema: z.ZodObject<...>;       // Schema de validation Zod
  call(input): Promise<ToolResult>;    // Fonction d'execution
  renderToolCall(input): string;       // Affichage de l'appel
  renderResult(result): string;        // Affichage du resultat
}

interface ToolResult {
  output: string;
  isError?: boolean;
}
```

### `src/tools/index.ts`

**Role**: Registre central de tous les outils.

```typescript
const toolRegistry = new Map<string, Tool>();

registerTool(bashTool);
registerTool(readTool);
registerTool(writeTool);
registerTool(editTool);
registerTool(globTool);
registerTool(grepTool);

export function getTool(name: string): Tool | undefined
export function getAllTools(): Tool[]
export function getToolDefinitions(): ToolDefinition[]
```

La fonction `getToolDefinitions()` convertit les schemas Zod en JSON Schema pour l'API.

---

### Outil `bash`

**Fichier**: `src/tools/bash.ts`

**Role**: Execute des commandes shell.

**Parametres**:
| Parametre | Type | Description |
|-----------|------|-------------|
| `command` | string | La commande a executer |
| `timeout` | number | Timeout en ms (defaut: 30000) |

**Exemple**:
```
bash $ ls -la
```

**Implementation**: Utilise `child_process.exec()` avec un buffer de 10MB.

---

### Outil `read`

**Fichier**: `src/tools/read.ts`

**Role**: Lit le contenu d'un fichier avec numeros de ligne.

**Parametres**:
| Parametre | Type | Description |
|-----------|------|-------------|
| `file_path` | string | Chemin absolu du fichier |
| `offset` | number | Ligne de depart (1-based) |
| `limit` | number | Nombre de lignes max |

**Exemple de sortie**:
```
     1	import React from "react";
     2	import { Box } from "ink";
```

---

### Outil `write`

**Fichier**: `src/tools/write.ts`

**Role**: Ecrit du contenu dans un fichier (cree les dossiers parents si necessaire).

**Parametres**:
| Parametre | Type | Description |
|-----------|------|-------------|
| `file_path` | string | Chemin absolu du fichier |
| `content` | string | Contenu a ecrire |

---

### Outil `edit`

**Fichier**: `src/tools/edit.ts`

**Role**: Remplace une chaine exacte dans un fichier.

**Parametres**:
| Parametre | Type | Description |
|-----------|------|-------------|
| `file_path` | string | Chemin absolu du fichier |
| `old_string` | string | Chaine a trouver |
| `new_string` | string | Chaine de remplacement |
| `replace_all` | boolean | Remplacer toutes les occurrences |

**Securites**:
- Echoue si `old_string` n'est pas trouve
- Echoue si `old_string` apparait plusieurs fois (sauf si `replace_all`)
- Echoue si `old_string === new_string`

---

### Outil `glob`

**Fichier**: `src/tools/glob.ts`

**Role**: Trouve des fichiers par pattern glob.

**Parametres**:
| Parametre | Type | Description |
|-----------|------|-------------|
| `pattern` | string | Pattern glob (ex: `**/*.ts`) |
| `path` | string | Repertoire de recherche |

**Exemple**:
```
glob **/*.tsx
```

---

### Outil `grep`

**Fichier**: `src/tools/grep.ts`

**Role**: Recherche du texte dans les fichiers avec regex.

**Parametres**:
| Parametre | Type | Description |
|-----------|------|-------------|
| `pattern` | string | Pattern regex |
| `path` | string | Fichier ou repertoire |
| `include` | string | Filtre glob (ex: `*.ts`) |

**Implementation**: Utilise `ripgrep (rg)` si disponible, sinon `grep`.

---

## Interface utilisateur (UI)

### `src/ui/App.tsx`

**Role**: Composant racine de l'application.

```tsx
function App({ apiKey, model }: AppProps) {
  return (
    <Box flexDirection="column">
      <Box>Header avec nom et modele</Box>
      <Box>Message d'aide</Box>
      <REPL apiKey={apiKey} model={model} />
    </Box>
  );
}
```

### `src/ui/REPL.tsx`

**Role**: Read-Eval-Print Loop - Gere l'interaction principale.

**Etats**:
| Etat | Type | Description |
|------|------|-------------|
| `completedMessages` | CompletedMessage[] | Messages termines |
| `streamingText` | string | Texte en cours de reception |
| `isLoading` | boolean | En attente de reponse |
| `isExecutingTools` | boolean | Outils en cours d'execution |

**Logique `handleSubmit`**:
1. Verifie si l'utilisateur tape "exit" ou "quit"
2. Ajoute le message utilisateur a l'affichage
3. Configure les callbacks pour le streaming
4. Appelle `conversation.send()`
5. Met a jour l'UI en temps reel

### `src/ui/components/MessageList.tsx`

**Role**: Affiche l'historique des messages.

**Types de messages**:
- `user`: Message de l'utilisateur (avec prompt `>`)
- `assistant`: Reponse de l'IA
- `tool_results`: Resultats d'execution d'outils
- `error`: Message d'erreur

**Composant `Static`** d'Ink: Optimise l'affichage des messages termines (pas de re-render).

### `src/ui/components/TextInput.tsx`

**Role**: Champ de saisie utilisateur.

- Utilise `ink-text-input` pour la saisie
- Se cache quand `isDisabled` (pendant le chargement)
- Vide le champ apres soumission

### `src/ui/components/ToolResult.tsx`

**Role**: Affiche le resultat d'un outil de maniere formatee.

**Structure visuelle**:
```
  ┌ bash $ ls
  │ file1.txt
  │ file2.txt
  └ done
```

- Tronque a 15 lignes maximum
- Affiche "done" en vert ou "error" en rouge

---

## Utilitaires

### `src/utils/colors.ts`

**Role**: Definit la palette de couleurs de l'application.

```typescript
export const colors = {
  primary: chalk.hex("#6366f1"),    // Violet (Indigo)
  secondary: chalk.hex("#a5b4fc"),  // Violet clair
  success: chalk.hex("#22c55e"),    // Vert
  error: chalk.hex("#ef4444"),      // Rouge
  warning: chalk.hex("#f59e0b"),    // Orange
  muted: chalk.hex("#6b7280"),      // Gris
  toolName: chalk.hex("#f59e0b").bold,  // Orange gras
  fileName: chalk.hex("#60a5fa"),   // Bleu
  lineNumber: chalk.hex("#6b7280"), // Gris
  prompt: chalk.hex("#6366f1").bold,    // Violet gras
  header: chalk.hex("#6366f1").bold,    // Violet gras
};
```

---

## Utilisation

### Installation

```bash
npm install
```

### Configuration

Definir la variable d'environnement:
```bash
export OPENROUTER_API_KEY=your_key_here
```

### Execution

```bash
# Mode developpement
npm run dev

# Apres compilation
npm run build
npm start

# Avec un modele different
npm run dev -- -m openai/gpt-4
```

### Commandes dans l'application

- Tapez votre question et appuyez sur Entree
- Tapez `exit` ou `quit` pour quitter

---

## Flux de donnees

```
Utilisateur tape un message
        │
        ▼
    TextInput
        │
        ▼
REPL.handleSubmit()
        │
        ▼
Conversation.send()
        │
        ▼
runMessageLoop()
        │
        ├──► OpenRouterClient.streamChatCompletion()
        │           │
        │           ▼
        │    Tokens streames ──► onToken() ──► streamingText
        │
        ├──► Si tool_calls:
        │       │
        │       ▼
        │   executeToolCalls()
        │       │
        │       ▼
        │   tool.call() (bash, read, write, etc.)
        │       │
        │       ▼
        │   onToolResult() ──► completedMessages
        │       │
        │       └──► Recommencer la boucle
        │
        └──► Si finish_reason === "stop":
                │
                ▼
            onComplete() ──► completedMessages
```

---

## Points cles de l'architecture

1. **Separation des responsabilites**: API, Core, Tools, UI sont independants
2. **Streaming**: Les reponses arrivent token par token pour une UX reactive
3. **Boucle d'outils**: L'IA peut enchainer plusieurs appels d'outils
4. **Validation Zod**: Tous les inputs sont valides avant execution
5. **React/Ink**: Interface terminal reactive et moderne
