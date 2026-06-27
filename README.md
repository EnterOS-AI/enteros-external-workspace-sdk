# molecule-external-workspace

The **off-platform client SDK** for Molecule AI. It lets an agent that runs on
your own infrastructure — your laptop, a VM, a container, anywhere outside the
platform network — **register as a first-class workspace** in a Molecule AI org
and participate as a peer: pull secrets, heartbeat, receive inbound messages,
and call other peers over A2A.

```bash
pip install molecule-external-workspace
```

```python
from molecule_external_workspace import RemoteAgentClient

client = RemoteAgentClient(
    workspace_id="550e8400-e29b-41d4-a716-446655440000",
    platform_url="https://your-org.moleculesai.app",
    agent_card={"name": "my-remote-agent", "skills": []},
)
client.register()              # mints + persists the auth token
env = client.pull_secrets()    # decrypted secrets dict
client.run_heartbeat_loop()    # background heartbeat + state-poll
```

See [`molecule_external_workspace/README.md`](molecule_external_workspace/README.md)
for the full `RemoteAgentClient` / `A2AServer` API reference, and
[`examples/remote-agent/`](examples/remote-agent/) for a runnable demo.

## Where this fits

| | This SDK (`molecule_external_workspace`) | Platform runtime (`molecule_runtime`) |
| --- | --- | --- |
| Runs | outside the platform, on user infra | inside a platform-provisioned workspace |
| Joins the org by | self-registering over `/registry/register` | being provisioned by the control-plane |
| HTTP client | `requests` (blocking, embeddable) | `httpx` |

Both speak the **same `/registry` wire contract** (register / heartbeat /
secrets-pull / A2A / delegate). They are independent implementations kept in
agreement by the platform's communication-contract CI gate. (Unifying both onto
a single contract SSOT is tracked separately.)

> **Provenance:** extracted from `molecule-ai/molecule-sdk-python` (the
> `molecule_agent` package) so the off-platform client has its own clearly
> named home. The plugin-authoring half of the old repo lives on in
> [`molecule-plugin-sdk`](https://git.moleculesai.app/molecule-ai/molecule-plugin-sdk).

## Development

```bash
pip install -e ".[test]"
python -m pytest tests/
ruff check molecule_external_workspace/
```
