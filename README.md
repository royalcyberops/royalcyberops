<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/signal-trace.png">
  <img src="./assets/signal-trace.gif" width="768" alt="@royalcyberops — a cyan pulse follows a branching trace, pauses at a node, and lights up a fingerprint.">
</picture>

## Choose an investigation

<details>
<summary><strong>A file changed overnight. Which one?</strong></summary>

At 02:14, `settings.json` still measured 824 bytes. Its SHA-256 hash had changed.

Open that path in Ledger’s timeline and compare the old and new hashes. The difference tells you the file’s contents changed even though its size stayed the same. You can review the change before accepting a new baseline.

[Inspect file changes with Ledger →](https://github.com/royalcyberops/file-integrity-monitor)

</details>

<details>
<summary><strong>This email looks convincing. What gives it away?</strong></summary>

“Can you confirm tomorrow’s interview?” The fictional message comes from `jobs@campus.example`, but its Reply-To is `desk@intake.example`.

Press Reply and your answer goes to a different domain. Open the saved email in Trace to see the two fields behind the warning. A recruiting service could explain the mismatch, so verify the reply address before sharing details.

[Examine the email evidence with Trace →](https://github.com/royalcyberops/phishing-email-analyzer)

</details>

<details>
<summary><strong>What happens after I speak to a local AI assistant?</strong></summary>

Ask “What is a checksum?” and listen for the first sentence of the answer.

Windows JARVIS passes the browser’s speech transcript to an ongoing local Ollama chat. It splits the response into sentences and sends them to ElevenLabs for speech. That’s where the local model hands its words to an external voice service.

[Follow the voice pipeline in Windows JARVIS →](https://github.com/royalcyberops/windows-jarvis)

</details>
