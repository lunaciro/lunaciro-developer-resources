# Project notes for Claude

## Models

Never set a `model` on subagents or reviewers. They inherit the session's model unless the user names one. This overrides plugin defaults, including superpowers skills that say to use "the most capable available model" for reviews.
