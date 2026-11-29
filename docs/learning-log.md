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

## Phase 1

### What happens when a worker crashes? (tested 2026-11-29)
It depends on when the worker goes down:
- **Before it picks up the job:** nothing is lost. The job waits in the queue and runs once a worker is back.
- **During the job:** the execution fails with an error and is not retried. The Slack message never arrives, so the error workflow has to catch it.

| Run | Worker action | Execution status | Slack |
| --- | --- | --- | --- |
| 15:24 | Stopped before picking up the job | Succeeded (ran after restart) | Message at 3:25 PM |
| 15:29 | Killed mid job | Error (crashed) | No message |
