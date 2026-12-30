# Label Loom

Train a small language classifier from examples in your browser. See how a single correction shifts the model’s next decision.

[Open Label Loom](https://winterlabs.srv1165436.hstgr.cloud/label-loom/) · [Watch the 18-second film](https://winterlabs.srv1165436.hstgr.cloud/label-loom/watch.html) · [Read the project notes](projects/label-loom/README.md)

[![Label Loom film poster](projects/label-loom/poster.jpg)](https://winterlabs.srv1165436.hstgr.cloud/label-loom/watch.html)

Built for [International AI Awards · Spring 2027](https://www.inaiawards.com/apply). OpenAI Codex developed the project and tests at Ayush Ojha’s request. See the [full credits and limitations](projects/label-loom/README.md) for the methods, data and tools used.

## Run locally

Use Node.js 22 or newer and Python 3.12 from the repository root. The browser build uses Node's built-in modules.

```sh
npm test
npm run build
npm start
```

Open [the local app](http://127.0.0.1:8090/label-loom/). The server binds to loopback. The film streams from Winter Labs.

## Browser checks

In a Python virtual environment, run these commands after the build. The test starts its own server for desktop and mobile checks.

```sh
python -m pip install -r test/requirements.txt
python -m playwright install chromium
python test/flows.py label-loom
```

To test the hosted app and film playback, run `python test/flows.py label-loom --url https://winterlabs.srv1165436.hstgr.cloud --video`.

## Source and film

The [application source](projects/label-loom/) matches the [deployed project snapshot](https://github.com/ayushozha/winter-labs-2026/tree/5d3616e57bce4971c62e578f319882a668e2f0c1/projects/label-loom/) byte for byte. The per-project build and test runner are adapted for this repository.

The [Motion Studio composition](https://github.com/ayushozha/winter-labs-2026/tree/5d3616e57bce4971c62e578f319882a668e2f0c1/motion/label-loom) includes the creative brief and render checks. [Download the MP4](https://winterlabs.srv1165436.hstgr.cloud/films/label-loom.mp4). The film’s SHA-256 digest is `89c343ed19cd2939e28306402472cfa3e8c01e7641ac38d6ee0a99ca2cab5048`.
