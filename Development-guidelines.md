# Development strategies

## Branching strategy

- `master` branch is the main development branch all the new feature branches get merged into
- All the necessary testing takes place on `master` branch
- After `master` branch stability is somewhat checked, it can be merged into `release` branch
- `release` branch holds only stable and tested features
- The amount of features to be included each time `master` - `release` merge occurs is up to contributors
- The amount of testing performed for each feature is up to feature author
- The unit-tests for a feature are the author's responsibility
- `release` branch can act as a backup point

## Branch naming

- Each feature branch name should consist only of lowercase latin characters and hyphens
- Branch name should reflect the main change or main feature that this branch holds
- Examples of correct branch names:
- - `new-message-button`
- - `chat-scroll-hotfix`
- Examples of incorrect branch names:
- - `New-message-button` - _uppercase_
- - `Add_button` - _underscore_


