### hexwatch

I build small, local-first tools that keep Windows PCs healthy and safe, and
tell you on your phone when something goes wrong.

**Main project: [PC Sentinel](https://github.com/hexwatch/pc-sentinel).** It
watches a Windows PC for malware detections, antivirus being switched off,
crashes, frozen apps, failing or full disks and runaway CPU or memory. It sends
plain-language alerts to your phone through ntfy or Telegram, and can add an
explanation from a local AI model. No admin rights, no dependencies.

**Working on next:** a remote-access scam alarm that warns a family member
when someone remote-controls an older person's PC and opens a banking site.
The rest of the plan is in [IDEAS.md](https://github.com/hexwatch/pc-sentinel/blob/main/IDEAS.md).

**What I work with**

- **Python**: standard library only where I can manage it, unittest, packaging
- **Windows internals**: Win32 API through ctypes, Event Log, Defender and
  Security Center, scheduled tasks
- **PowerShell** for system automation
- **Local AI**: llama.cpp and Ollama through OpenAI-compatible APIs, small
  models on CPU
- **Notifications**: ntfy, Telegram Bot API
- **CI**: GitHub Actions on Windows runners

Bug reports, false alarms and ideas are welcome on
[PC Sentinel's issues](https://github.com/hexwatch/pc-sentinel/issues).
