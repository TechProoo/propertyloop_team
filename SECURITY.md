# Environment files and source exports

Local `.env` files are untracked. Copy `.env.example` for development. Public
production API and same-origin authentication routing are defined in
`netlify.toml`; private server credentials never belong in `VITE_*` variables.

The production environment file previously tracked in this repository was
removed from all published branch and tag history on 18 November 2026. Its
historical contents were public API and authentication routing settings, with
no private credentials to rotate. Historical scans found no confirmed private
credential exposure.

History was rewritten. Collaborators must use a fresh clone, or explicitly
rebase their work onto the rewritten history. Do not merge or push old history.

For Hashlist or other source datasets, use `git archive HEAD` rather than copying
the working directory or `.git` directory. The archive excludes all environment
files through `.gitattributes`. Do not submit local `.env` files, build artifacts,
credential stores, Git objects, local audit reports, or historical archives.
An already uploaded dataset must be replaced or removed through its owner.
