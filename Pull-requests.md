When creating a pull request two checks will run:
- `Build` This step will restore dependencies, build the project and run all tests.
- `Docker` This step will run `docker compose`.

Both checks are required.

One reviewer must also approve the pull request before it can be merged.

Write appropriate description.

Assign relevant reviewers.

Do not link the project or development or anything else. This is automatically happen because the branch was created from the issue.