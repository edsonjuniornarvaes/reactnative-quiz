# Ignite Quiz (`reactnative-quiz`)

App mobile de estudo (Rocketseat Ignite): quizzes de tecnologia com níveis,
perguntas com alternativas animadas, sons de acerto/erro, vibração
(haptics), histórico de partidas salvo no aparelho e tela final com troféu.
Sem backend — perguntas locais em `src/data`.

## Stack

- Expo SDK 58 / React Native 0.88 / React 19 / TypeScript 5.9
- React Navigation 7 (native-stack)
- react-native-reanimated 4 + react-native-worklets (plugin no Babel),
  react-native-gesture-handler 3 (`ReanimatedSwipeable` no histórico)
- @shopify/react-native-skia 2 (Canvas: círculo da alternativa, estrelas)
- expo-audio (sons), expo-haptics, AsyncStorage 2 (histórico),
  phosphor-react-native 3, fonte Roboto
- SVG via `react-native-svg-transformer` (`metro.config.js`)

## Como rodar

Pré-requisitos: Node.js atual (validado com Node 24) e Expo Go ou emulador.

```bash
npm install
npm start          # QR code para o Expo Go
npm run android    # ou: npm run ios / npm run web
```

## Scripts

| Script | O que faz |
| --- | --- |
| `npm start` | Servidor de desenvolvimento do Expo |
| `npm run android` / `ios` / `web` | Inicia mirando a plataforma |
| `npm run typecheck` | `tsc --noEmit` |

## Estrutura

```
App.tsx                  # GestureHandlerRootView, fontes, rotas
src/
  routes/                # Home → Quiz → Finish, History
  screens/               # Home, Quiz, Finish, History
  components/            # Question, Option (Skia), ProgressBar, Stars (Skia),
                         # QuizCard, HistoryCard, Level, OverlayFeedback...
  data/                  # quizzes.ts (catálogo) e quiz.ts (perguntas)
  storage/               # quizHistoryStorage (AsyncStorage)
  styles/theme.ts        # cores e fontes
  assets/                # sons (correct/wrong.mp3), trophy.svg
```

## Status

Projeto de estudo, atualizado em 2026-12-21: Expo SDK 47 → 58
(RN 0.88, React 19, Navigation 7, Reanimated 4/Worklets, Skia 2,
gesture-handler 3), `expo-av` → `expo-audio`, animações do Skia migradas
para shared values do Reanimated (API antiga removida). Também foram
criados `src/components/Stars/styles.ts` e as cores `STAR_BLUE`/`STAR_GRAY`
do tema, que faltavam no repo e quebravam a compilação.
Validado com `npm run typecheck` e `npx expo export --platform android`.
Lockfile: `package-lock.json` (npm); `yarn.lock` legado removido.
Sem testes automatizados.
