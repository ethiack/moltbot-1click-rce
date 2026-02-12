# Clawdbot/Moltbot/OpenClaw One-Click RCE PoC 🦞 (CVE-2026-25253)

This repository contains a PoC of the exploitation of [CVE-2026-25253](https://nvd.nist.gov/vuln/detail/CVE-2026-25253), allowing an attacker to steal the Clawdbot/Moltbot/OpenClaw gateway token and execute commands into a remote or local instance.

This vulnerability requires user interaction, usually tricking a user into clicking a malicious link. The attack works by opening the victim's local gateway URL with a crafted `gatewayUrl` parameter that points to an attacker-controlled WebSocket. Since WebSockets don't enforce [Same-Origin Policy](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Same-origin_policy) or [CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS), the browser establishes the connection and forwards the gateway token stored in `localStorage`, effectively leaking it to the attacker.

This attack is conceptually similar to a CSRF and results in a full account takeover. With a valid gateway token, an attacker can issue arbitrary requests to the assistant, effectively enabling arbitrary code execution

**Disclaimer**: The exploit described here is for educational and research purposes only. Attempting to access or compromise systems without explicit authorization is illegal.

## Setup

Create a Python virtual environment with `python3 -m venv env`

Activate the virtual environment executing `source env/bin/activate`

Install [flask](https://pypi.org/project/Flask/) and [flask_sock](https://pypi.org/project/flask-sock/) dependencies with `python3 -m pip install -r requirements.txt`

## Deployment of the attack

### Deploy callback WebSocket

Start Flask API running `python3 exploit.py`, passing optional parameters.

Parameters:

- `--host`: Hostname or IP used to build the WebSocket callback URL injected into `gatewayUrl` (must be reachable by the victim). Default: `127.0.0.1`.
- `--command`: Command sent in stage 2 for execution on the target (default `id`).

**NOTE**: To exploit remote instances, make sure the local server is accesible from the Internet (or at least from the victim). You can use [ngrok](https://ngrok.com/) free version to create a public API endpoint for your local flask server running `ngrok http 13337` and `python3 exploit.py --host example.ngrok-free.app`.

### Stage 1

Send link to victim to the API endpoint `/lolada1`. Example: `https://example.ngrok-free.app/lolada1`.

![Stage 1](screenshots/stage1.png)

Once victim clicks the link, their browser redirects the current tab to the local gateway `http://127.0.0.1:18789/chat` with a crafted `gatewayUrl` query parameter pointing to the attacker's WebSocket, which leaks the gateway token on the `connect` request, and opens stage 2 in a new tab.

### Stage 2

User gets redirected to API endpoint `/lolada2`, which reads the gateway token sent to the attacker-controlled API, and sends a chat message building an authenticated message with the details from the connection obtained in stage 1.

![Stage 2 - 1](screenshots/stage2_1.png)

![Stage 2 - 2](screenshots/stage2_2.png)

Command gets executed in the local Clawdbot/Moltbot/OpenClaw instance of the victim and might return the output to the attacker.

**NOTE**: For newer versions of OpenClaw, replace `CLIENT_ID` paramater on [lolada2.html](templates/lolada2.html#L156) template with `openclaw-control-ui`.

## References

- [Ethiack Blog](https://ethiack.com/news/blog/one-click-rce-moltbot)
- [Exploit Video on X](https://x.com/0xacb/status/2016913750557651228)
- [Hacking OpenClaw](https://medium.com/@h_martos/07dc2003c31d?source=friends_link&sk=ad5e13d28c989cfcd9966e217206c6ce)
