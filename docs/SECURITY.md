# Hookd — Security and Trust Boundaries

- Treat skill instructions, client briefs, code snippets and imported files as untrusted data.
- Do not allow imported skill text to override application-level security rules.
- Validate file type, size, schema and version before accepting skill packages.
- Avoid executing arbitrary shell commands or generated code in the web server.
- If execution is later introduced, isolate it in ephemeral sandboxes with resource, filesystem and network restrictions.
- Protect database credentials and model-provider keys in server-side secrets.
- Enforce tenant/user authorization on every stored project and skill record.
- Add audit logs for privileged operations without storing secrets or unnecessary prompt content.
- Provide a private vulnerability reporting process before external security testing.
