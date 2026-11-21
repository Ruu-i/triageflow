# Learning log

## Phase 0
- Docker CLI pointed at the wrong context (docker_engine). Fixed with `docker context use desktop-linux` and `wsl --shutdown`.
- Test webhook URLs only work while n8n is listening, and only for one request. Production URLs need the workflow published.
- Claude API responses can start with a thinking block, so `content[0].text` failed for 2 of 5 emails. Fixed by finding the block with `type === 'text'`.
- A wrong Structured Output Parser mode produced output that looked structured but was useless, with no error. Evals are needed to catch this.
- A schema enforces structure, not content rules (the summary came back in German). Content rules belong in the prompt.
- In n8n 2.x, error workflows only fire on published runs, and the error workflow itself must be published.
- A sub workflow returns its last node's output, so placeholder nodes must be removed.
- `docker compose down -v` deletes volumes. I lost my local data once; exported workflows saved me. Backups go into Phase 1.
