# music-player
Intelligent Audio Focus
diff --git a/README.md b/README.md
new file mode 100644
index 0000000..e69de29
--- /dev/null
+++ b/README.md
@@ -0,0 +1,58 @@
+# music-player
+
+Intelligent Audio Focus
+
+## Project Goals
+
+- Provide a lightweight, extensible foundation for an intelligent music player that can manage playback queues, prioritize audio focus, and expose hooks for integrations (e.g., ML-based focus detection, OS audio APIs).
+- Keep the core small and testable so features can be prototyped quickly.
+- Provide clear contribution paths so others can add adapters (web, CLI, mobile).
+
+## Features (planned)
+
+- Queue management (add, remove, list)
+- Basic play / pause interface
+- Extensible backend for audio output adapters
+- Hooks for intelligent focus management (pause on interruption, ducking)
+
+## Installation
+
+Requirements
+- Node.js 18+ (recommended)
+
+Install
+
+```bash
+git clone https://github.com/ashuman215-cmd/music-player.git
+cd music-player
+npm install
+```
+
+## Usage
+
+CLI (development/demo):
+
+```bash
+# add a track to the queue
+node src/index.js add "My Song"
+
+# play next track
+node src/index.js play
+
+# pause currently playing
+node src/index.js pause
+
+# list queue
+node src/index.js list
+```
+
+API (programmatic):
+
+```js
+const Player = require('./src/player');
+const p = new Player();
+p.addTrack('song1');
+p.play();
+```
+
+## Development
+
+Scripts
+- npm start — run the demo CLI
+- npm test — run the basic test suite
+
+Testing
+
+The repository includes a minimal test harness using Node's built-in assert module. Run `npm test` to run the tests.
+
+## Contributing
+
+See CONTRIBUTING.md for details on how to contribute, file issues, and the code of conduct.
+
+## License
+
+This project is licensed under the MIT License. See LICENSE for details.
diff --git a/package.json b/package.json
new file mode 100644
index 0000000..e69de29
--- /dev/null
+++ b/package.json
@@ -0,0 +1,15 @@
+{
+  "name": "music-player",
+  "version": "0.1.0",
+  "description": "Intelligent Audio Focus",
+  "main": "src/index.js",
+  "scripts": {
+    "start": "node src/index.js",
+    "test": "node tests/test.js"
+  },
+  "license": "MIT",
+  "engines": {
+    "node": ">=18"
+  }
+}
diff --git a/src/player.js b/src/player.js
new file mode 100644
index 0000000..e69de29
--- /dev/null
+++ b/src/player.js
@@ -0,0 +1,42 @@
+class Player {
+  constructor() {
+    this.queue = [];
+    this.playing = null;
+  }
+
+  addTrack(track) {
+    if (!track) throw new Error('track required');
+    this.queue.push(track);
+  }
+
+  play() {
+    if (this.playing) return this.playing; // already playing
+    if (this.queue.length === 0) return null;
+    this.playing = this.queue.shift();
+    return this.playing;
+  }
+
+  pause() {
+    const was = this.playing;
+    this.playing = null;
+    return was;
+  }
+
+  nowPlaying() {
+    return this.playing;
+  }
+}
+
+module.exports = Player;
diff --git a/src/index.js b/src/index.js
new file mode 100644
index 0000000..e69de29
--- /dev/null
+++ b/src/index.js
@@ -0,0 +1,35 @@
+const Player = require('./player');
+
+const [,, cmd, ...rest] = process.argv;
+const player = new Player();
+
+if (cmd === 'add') {
+  const track = rest.join(' ');
+  player.addTrack(track);
+  console.log('Added:', track);
+} else if (cmd === 'play') {
+  const t = player.play();
+  console.log(t ? `Playing: ${t}` : 'Queue empty');
+} else if (cmd === 'pause') {
+  const prev = player.pause();
+  console.log(prev ? `Paused: ${prev}` : 'Nothing playing');
+} else if (cmd === 'list') {
+  console.log('Queue:', player.queue);
+} else {
+  console.log('Usage: node src/index.js [add|play|pause|list] "track name"');
+}
diff --git a/tests/test.js b/tests/test.js
new file mode 100644
index 0000000..e69de29
--- /dev/null
+++ b/tests/test.js
@@ -0,0 +1,28 @@
+const Player = require('../src/player');
+const assert = require('assert');
+
+const p = new Player();
+
+// basic queue behavior
+p.addTrack('song1');
+p.addTrack('song2');
+assert.strictEqual(p.queue.length, 2, 'queue should have 2 items');
+
+// play
+const now = p.play();
+assert.strictEqual(now, 'song1', 'first played track should be song1');
+assert.strictEqual(p.nowPlaying(), 'song1', 'nowPlaying should return the current track');
+
+// pause
+const paused = p.pause();
+assert.strictEqual(paused, 'song1', 'pause should return the previously playing track');
+
+console.log('All tests passed');
diff --git a/.github/workflows/nodejs-ci.yml b/.github/workflows/nodejs-ci.yml
new file mode 100644
index 0000000..e69de29
--- /dev/null
+++ b/.github/workflows/nodejs-ci.yml
@@ -0,0 +1,22 @@
+name: Node.js CI
+
+on:
+  push:
+    branches: [ main ]
+  pull_request:
+    branches: [ main ]
+
+jobs:
+  test:
+    runs-on: ubuntu-latest
+    strategy:
+      matrix:
+        node-version: [18.x]
+    steps:
+      - uses: actions/checkout@v4
+      - name: Use Node.js ${{ matrix.node-version }}
+        uses: actions/setup-node@v4
+        with:
+          node-version: ${{ matrix.node-version }}
+      - name: Install dependencies
+        run: npm install
+      - name: Run tests
+        run: npm test
diff --git a/.github/ISSUE_TEMPLATE/bug_report.md b/.github/ISSUE_TEMPLATE/bug_report.md
new file mode 100644
index 0000000..e69de29
--- /dev/null
+++ b/.github/ISSUE_TEMPLATE/bug_report.md
@@ -0,0 +1,26 @@
+---
+name: Bug report
+about: Create a report to help us improve
+---
+
+**Describe the bug**
+A clear and concise description of what the bug is.
+
+**To Reproduce**
+Steps to reproduce the behavior:
+1. Go to '...'
+2. Click on '....'
+3. See error
+
+**Expected behavior**
+A clear and concise description of what you expected to happen.
+
+**Screenshots**
+If applicable, add screenshots to help explain your problem.
+
+**Environment (please complete the following information):**
+ - OS: [e.g. macOS, Windows, Linux]
+ - Node.js version: [e.g. 18.x]
+
+**Additional context**
+Add any other context about the problem here.
diff --git a/.github/ISSUE_TEMPLATE/feature_request.md b/.github/ISSUE_TEMPLATE/feature_request.md
new file mode 100644
index 0000000..e69de29
--- /dev/null
+++ b/.github/ISSUE_TEMPLATE/feature_request.md
@@ -0,0 +1,20 @@
+---
+name: Feature request
+about: Suggest an idea for this project
+---
+
+**Is your feature request related to a problem? Please describe.**
+A clear and concise description of what the problem is. Ex. I'm always frustrated when...
+
+**Describe the solution you'd like**
+A clear and concise description of what you want to happen.
+
+**Describe alternatives you've considered**
+A clear and concise description of any alternative solutions or features you've considered.
+
+**Additional context**
+Add any other context or screenshots about the feature request here.
diff --git a/.github/PULL_REQUEST_TEMPLATE.md b/.github/PULL_REQUEST_TEMPLATE.md
new file mode 100644
index 0000000..e69de29
--- /dev/null
+++ b/.github/PULL_REQUEST_TEMPLATE.md
@@ -0,0 +1,20 @@
+<!-- Please provide a short, descriptive title for your changes -->
+
+## Description
+
+Please include a summary of the change and which issue is fixed. Also include relevant motivation and context.
+
+## Type of change
+- [ ] Bug fix
+- [ ] New feature
+- [ ] Documentation update
+
+## Checklist
+- [ ] My code follows the repository style
+- [ ] I have added tests that prove my fix is effective or that my feature works
+- [ ] I have added necessary documentation (if appropriate)
diff --git a/CONTRIBUTING.md b/CONTRIBUTING.md
new file mode 100644
index 0000000..e69de29
--- /dev/null
+++ b/CONTRIBUTING.md
@@ -0,0 +1,28 @@
+# Contributing to music-player
+
+Thanks for your interest in contributing! We welcome bug reports, feature requests, and code contributions.
+
+How to contribute
+
+1. Fork the repository and create a branch named `feature/<short-description>` or `fix/<short-description>`.
+2. Make your changes in a branch and include tests when applicable.
+3. Run the test suite: `npm test`.
+4. Open a pull request describing your changes and linking any related issues.
+
+Code style
+
+- Keep code small and focused.
+- Prefer descriptive function and variable names.
+
+Reporting issues
+
+- Use the provided issue templates for bugs and feature requests.
+
+Questions
+
+If you have any questions, open an issue or start a discussion in the repo.diff --git a/README.md b/README.md
new file mode 100644
index 0000000..e69de29
--- /dev/null
+++ b/README.md
@@ -0,0 +1,58 @@
+# music-player
+
+Intelligent Audio Focus
+
+## Project Goals
+
+- Provide a lightweight, extensible foundation for an intelligent music player that can manage playback queues, prioritize audio focus, and expose hooks for integrations (e.g., ML-based focus detection, OS audio APIs).
+- Keep the core small and testable so features can be prototyped quickly.
+- Provide clear contribution paths so others can add adapters (web, CLI, mobile).
+
+## Features (planned)
+
+- Queue management (add, remove, list)
+- Basic play / pause interface
+- Extensible backend for audio output adapters
+- Hooks for intelligent focus management (pause on interruption, ducking)
+
+## Installation
+
+Requirements
+- Node.js 18+ (recommended)
+
+Install
+
+```bash
+git clone https://github.com/ashuman215-cmd/music-player.git
+cd music-player
+npm install
+```
+
+## Usage
+
+CLI (development/demo):
+
+```bash
+# add a track to the queue
+node src/index.js add "My Song"
+
+# play next track
+node src/index.js play
+
+# pause currently playing
+node src/index.js pause
+
+# list queue
+node src/index.js list
+```
+
+API (programmatic):
+
+```js
+const Player = require('./src/player');
+const p = new Player();
+p.addTrack('song1');
+p.play();
+```
+
+## Development
+
+Scripts
+- npm start — run the demo CLI
+- npm test — run the basic test suite
+
+Testing
+
+The repository includes a minimal test harness using Node's built-in assert module. Run `npm test` to run the tests.
+
+## Contributing
+
+See CONTRIBUTING.md for details on how to contribute, file issues, and the code of conduct.
+
+## License
+
+This project is licensed under the MIT License. See LICENSE for details.
diff --git a/package.json b/package.json
new file mode 100644
index 0000000..e69de29
--- /dev/null
+++ b/package.json
@@ -0,0 +1,15 @@
+{
+  "name": "music-player",
+  "version": "0.1.0",
+  "description": "Intelligent Audio Focus",
+  "main": "src/index.js",
+  "scripts": {
+    "start": "node src/index.js",
+    "test": "node tests/test.js"
+  },
+  "license": "MIT",
+  "engines": {
+    "node": ">=18"
+  }
+}
diff --git a/src/player.js b/src/player.js
new file mode 100644
index 0000000..e69de29
--- /dev/null
+++ b/src/player.js
@@ -0,0 +1,42 @@
+class Player {
+  constructor() {
+    this.queue = [];
+    this.playing = null;
+  }
+
+  addTrack(track) {
+    if (!track) throw new Error('track required');
+    this.queue.push(track);
+  }
+
+  play() {
+    if (this.playing) return this.playing; // already playing
+    if (this.queue.length === 0) return null;
+    this.playing = this.queue.shift();
+    return this.playing;
+  }
+
+  pause() {
+    const was = this.playing;
+    this.playing = null;
+    return was;
+  }
+
+  nowPlaying() {
+    return this.playing;
+  }
+}
+
+module.exports = Player;
diff --git a/src/index.js b/src/index.js
new file mode 100644
index 0000000..e69de29
--- /dev/null
+++ b/src/index.js
@@ -0,0 +1,35 @@
+const Player = require('./player');
+
+const [,, cmd, ...rest] = process.argv;
+const player = new Player();
+
+if (cmd === 'add') {
+  const track = rest.join(' ');
+  player.addTrack(track);
+  console.log('Added:', track);
+} else if (cmd === 'play') {
+  const t = player.play();
+  console.log(t ? `Playing: ${t}` : 'Queue empty');
+} else if (cmd === 'pause') {
+  const prev = player.pause();
+  console.log(prev ? `Paused: ${prev}` : 'Nothing playing');
+} else if (cmd === 'list') {
+  console.log('Queue:', player.queue);
+} else {
+  console.log('Usage: node src/index.js [add|play|pause|list] "track name"');
+}
diff --git a/tests/test.js b/tests/test.js
new file mode 100644
index 0000000..e69de29
--- /dev/null
+++ b/tests/test.js
@@ -0,0 +1,28 @@
+const Player = require('../src/player');
+const assert = require('assert');
+
+const p = new Player();
+
+// basic queue behavior
+p.addTrack('song1');
+p.addTrack('song2');
+assert.strictEqual(p.queue.length, 2, 'queue should have 2 items');
+
+// play
+const now = p.play();
+assert.strictEqual(now, 'song1', 'first played track should be song1');
+assert.strictEqual(p.nowPlaying(), 'song1', 'nowPlaying should return the current track');
+
+// pause
+const paused = p.pause();
+assert.strictEqual(paused, 'song1', 'pause should return the previously playing track');
+
+console.log('All tests passed');
diff --git a/.github/workflows/nodejs-ci.yml b/.github/workflows/nodejs-ci.yml
new file mode 100644
index 0000000..e69de29
--- /dev/null
+++ b/.github/workflows/nodejs-ci.yml
@@ -0,0 +1,22 @@
+name: Node.js CI
+
+on:
+  push:
+    branches: [ main ]
+  pull_request:
+    branches: [ main ]
+
+jobs:
+  test:
+    runs-on: ubuntu-latest
+    strategy:
+      matrix:
+        node-version: [18.x]
+    steps:
+      - uses: actions/checkout@v4
+      - name: Use Node.js ${{ matrix.node-version }}
+        uses: actions/setup-node@v4
+        with:
+          node-version: ${{ matrix.node-version }}
+      - name: Install dependencies
+        run: npm install
+      - name: Run tests
+        run: npm test
diff --git a/.github/ISSUE_TEMPLATE/bug_report.md b/.github/ISSUE_TEMPLATE/bug_report.md
new file mode 100644
index 0000000..e69de29
--- /dev/null
+++ b/.github/ISSUE_TEMPLATE/bug_report.md
@@ -0,0 +1,26 @@
+---
+name: Bug report
+about: Create a report to help us improve
+---
+
+**Describe the bug**
+A clear and concise description of what the bug is.
+
+**To Reproduce**
+Steps to reproduce the behavior:
+1. Go to '...'
+2. Click on '....'
+3. See error
+
+**Expected behavior**
+A clear and concise description of what you expected to happen.
+
+**Screenshots**
+If applicable, add screenshots to help explain your problem.
+
+**Environment (please complete the following information):**
+ - OS: [e.g. macOS, Windows, Linux]
+ - Node.js version: [e.g. 18.x]
+
+**Additional context**
+Add any other context about the problem here.
diff --git a/.github/ISSUE_TEMPLATE/feature_request.md b/.github/ISSUE_TEMPLATE/feature_request.md
new file mode 100644
index 0000000..e69de29
--- /dev/null
+++ b/.github/ISSUE_TEMPLATE/feature_request.md
@@ -0,0 +1,20 @@
+---
+name: Feature request
+about: Suggest an idea for this project
+---
+
+**Is your feature request related to a problem? Please describe.**
+A clear and concise description of what the problem is. Ex. I'm always frustrated when...
+
+**Describe the solution you'd like**
+A clear and concise description of what you want to happen.
+
+**Describe alternatives you've considered**
+A clear and concise description of any alternative solutions or features you've considered.
+
+**Additional context**
+Add any other context or screenshots about the feature request here.
diff --git a/.github/PULL_REQUEST_TEMPLATE.md b/.github/PULL_REQUEST_TEMPLATE.md
new file mode 100644
index 0000000..e69de29
--- /dev/null
+++ b/.github/PULL_REQUEST_TEMPLATE.md
@@ -0,0 +1,20 @@
+<!-- Please provide a short, descriptive title for your changes -->
+
+## Description
+
+Please include a summary of the change and which issue is fixed. Also include relevant motivation and context.
+
+## Type of change
+- [ ] Bug fix
+- [ ] New feature
+- [ ] Documentation update
+
+## Checklist
+- [ ] My code follows the repository style
+- [ ] I have added tests that prove my fix is effective or that my feature works
+- [ ] I have added necessary documentation (if appropriate)
diff --git a/CONTRIBUTING.md b/CONTRIBUTING.md
new file mode 100644
index 0000000..e69de29
--- /dev/null
+++ b/CONTRIBUTING.md
@@ -0,0 +1,28 @@
+# Contributing to music-player
+
+Thanks for your interest in contributing! We welcome bug reports, feature requests, and code contributions.
+
+How to contribute
+
+1. Fork the repository and create a branch named `feature/<short-description>` or `fix/<short-description>`.
+2. Make your changes in a branch and include tests when applicable.
+3. Run the test suite: `npm test`.
+4. Open a pull request describing your changes and linking any related issues.
+
+Code style
+
+- Keep code small and focused.
+- Prefer descriptive function and variable names.
+
+Reporting issues
+
+- Use the provided issue templates for bugs and feature requests.
+
+Questions
+
+If you have any questions, open an issue or start a discussion in the repo.
