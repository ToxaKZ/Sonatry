# Reporting a security issue

Use **Security → Report a vulnerability** in the affected Sonatry repository if the option is available. If it is unavailable, open an issue asking the maintainer for a private channel. Keep the details private until a fix is available.

Include the repository, commit or version, operating system, affected interface and the impact you observed. Reproduce the issue with a disposable configuration and synthetic data. Keep real recordings, transcripts, model files, credentials, session cookies, database files and unredacted logs out of the report.

## Local deployments

Use a separate state directory for each running host. Protect the entire directory, including the SQLite archive, PCM files, `.credentials/` and `web-keys/`. File permissions do not encrypt stored content.

Only load trusted plugins and model runtimes. Native and managed plugins execute with the host's privileges. Keep the server on loopback. Give clients the narrowest credentials they need and enter provider keys in the local settings interface.

If a credential is exposed, revoke or rotate it at its source. Removing a file from the working tree leaves prior commits intact.
