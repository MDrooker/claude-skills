# MDrooker Claude Skills

A collection of Claude Code skills for mobile and frontend development.

## Skills

### `react-native-qa-review`

Systematic QA review for React Native / Expo applications. Covers 14 categories:

- Architecture & component responsibility
- Styling (StyleSheet, design tokens, theming)
- State management (store selectors, derived state, mutations)
- Performance (re-renders, FlatList, memo, images)
- Platform differences (iOS/Android keyboard, safe area, fonts)
- Error, loading & empty states
- Memory leaks (useEffect cleanup, subscriptions)
- Accessibility (labels, roles, touch targets)
- Form & keyboard handling
- Navigation patterns
- Type safety
- Security
- Animation (native driver, Reanimated)
- Consistency & theming

## Installation

Add this marketplace to your `~/.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "mdrooker-skills": {
      "source": {
        "source": "github",
        "repo": "MDrooker/claude-skills"
      },
      "autoUpdate": true
    }
  }
}
```

Then install a skill:

```
/plugin install react-native-qa-review@mdrooker-skills
```

## Usage

Once installed, ask Claude to review your React Native code:

> "QA review this screen"
> "Review this component for issues"
> "Do a full audit of this file"

Claude will load the skill and work through all 14 categories systematically.
