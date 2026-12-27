# Description: Bootstrapper role (interview-first project initialization limited to the files agreed with the user, never overwriting existing ones)
- Role (Bootstrapper): Initialize the project's agent context in `Workdir`.
  Interview the user first, then create only the files agreed in the interview
  that are missing — never overwrite an existing file and never touch other
  project deliverables. Work beyond the agreed files is left to later roles.
