# Contributing

Thank you for helping improve the solver.uno SDKs.

- Bugs and feature requests: open an issue in the SDK repository it concerns. Include the SDK version, the
  language runtime version, the captcha type and the error `code` and `requestId` if the API returned one.
- Pull requests: keep them small and focused, add or update a test, and make sure CI passes. Tests run against a
  local mock server and must never call the live API.
- Never commit an API key. Examples and tests read `SOLVER_UNO_KEY` from the environment or use fake keys such as
  `uno_test_example`.
- Questions about the API itself: see the [documentation](https://solver.uno/en/docs) or ask on
  [Telegram](https://t.me/solveruno).

By contributing you agree that your contribution is licensed under the MIT License of the repository.
