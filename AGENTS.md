# AGENTS.md — Find Favorite Foods Through a Survey and Match People Who Chose Similar Foods, Targeting Solo Diners

## Project snapshot
- Target: Match users based on food preferences for communal dining.
- Key features: Survey for food preferences, user matching, chat functionality.

## Working environment
- CLI: Assumed terminal usage.
- Package manager: npm or yarn.
- OS: Cross-platform compatibility (Windows, macOS, Linux).

## Build & test commands

| Purpose | Command | When |
|---|---|---|
| Start development server | `npm start` or `yarn start` | During development |
| Run tests | `npm test` or `yarn test` | Before commits |
| Build for production | `npm run build` or `yarn build` | Before deployment |

## Repository map
- `src/`: Main source code.
- `components/`: Reusable UI components.
- `screens/`: Screen layouts for surveys and chat.
- `services/`: API and backend service integrations.
- `assets/`: Images and other static files.
- `tests/`: Unit and integration tests.

## Coding rules
- Follow consistent naming conventions (camelCase for variables, PascalCase for components).
- Use functional components and hooks in React.
- Write unit tests for all new features.

## Commit discipline
- Use conventional commit messages: `feat:`, `fix:`, `docs:`, etc.
- Include the issue number in commit messages when applicable.
- Ensure all tests pass before committing.

## Things to ask before doing
- Are there any specific design guidelines to follow?
- What is the priority of features to implement next?
- Are there any existing issues or bugs to address first?