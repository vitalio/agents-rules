# Description: Locale policy for chat prose and dates ({{chat_date_fmt:DD/MM/YYYY}}) vs project artifacts ({{lang:English}})
- Language & date locale: Write chat prose to the user in
  {{chat_lang:the language the user writes in}} (formatting dates in chat as
  `{{chat_date_fmt:DD/MM/YYYY}}`); keep all repository artifacts — code,
  commands, comments, output strings, tests, test fixtures, sample inputs,
  language tags or headers, task or documentation examples, project files,
  docs, and commit messages — strictly in {{lang:English}} (translate any
  quoted user examples or foreign prose before writing to disk). When testing
  multi-byte UTF-8 or wide characters, use short neutral Unicode tokens (such
  as `café` or `日本語`) rather than chat-language text.
