<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:003b5c,100:007acc&height=200&section=header&text=txtisalie&fontSize=72&fontColor=e6edf3&fontAlignY=38&desc=Software%20Developer%20%7C%20Penetration%20Testing%20%7C%20Network%20Security&descAlignY=58&descSize=18&descColor=79c0ff&animation=fadeIn" alt="txtisalie header" />

<a href="https://github.com/txtisalie1">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=2800&pause=1000&color=58A6FF&center=true&vCenter=true&width=640&lines=Python+%26+JavaScript+Developer;Network+Security+%26+Packet+Analysis;Local-First+Security+CLI+Tools;Automation+%7C+Auditing+%7C+Pentesting" alt="Typing SVG" />
</a>

<br/>

<img src="https://komarev.com/ghpvc/?username=txtisalie1&label=PROFILE+VIEWS&color=007ACC&style=for-the-badge" alt="Profile Views" />
<a href="https://github.com/txtisalie1?tab=followers">
  <img src="https://img.shields.io/github/followers/txtisalie1?label=FOLLOWERS&style=for-the-badge&color=1f6feb&labelColor=0d1117" alt="Followers" />
</a>
<a href="https://github.com/txtisalie1?tab=repositories">
  <img src="https://img.shields.io/badge/REPOS-PUBLIC-0d1117?style=for-the-badge&logo=github&logoColor=58a6ff&labelColor=0d1117" alt="Repositories" />
</a>
<a href="mailto:txtisalie@gmail.com">
  <img src="https://img.shields.io/badge/CONTACT-EMAIL-007ACC?style=for-the-badge&logo=gmail&logoColor=white&labelColor=0d1117" alt="Email" />
</a>

</div>

---

### About

Software developer and penetration testing enthusiast building practical scripts and command-line tools with **Python** and **JavaScript**. My work focuses on network visibility, packet inspection, vulnerability assessment, and automating security workflows.

I prefer **local-first, transparent tooling** — code that runs cleanly on the host, produces explainable output instead of black-box guesses, and avoids unnecessary dependencies or third-party data uploads.

<table>
  <tr>
    <td width="33%" valign="top">
      <b>Network & Traffic Analysis</b><br/><br/>
      Active TCP/UDP socket correlation, HTTP packet sniffing, host/path inspection, and raw payload debugging on controlled interfaces.
    </td>
    <td width="33%" valign="top">
      <b>Security Tooling & CLI</b><br/><br/>
      Explainable risk rules, baseline diffing, SHA-256 binary hashing, live monitoring loops, and structured JSON reporting.
    </td>
    <td width="33%" valign="top">
      <b>Pentesting & Automation</b><br/><br/>
      Vulnerability assessment workflows, security auditing scripts, and reproducible CLI utilities built for authorized testing and education.
    </td>
  </tr>
</table>

---

### Tech Stack

| Category | Technologies |
| :--- | :--- |
| **Languages** | ![Python](https://img.shields.io/badge/Python-0d1117?style=flat-square&logo=python&logoColor=3776AB) ![JavaScript](https://img.shields.io/badge/JavaScript-0d1117?style=flat-square&logo=javascript&logoColor=F7DF1E) |
| **Security & Networking** | ![Scapy](https://img.shields.io/badge/Scapy-0d1117?style=flat-square&logo=wireshark&logoColor=1679A7) `TCP/UDP` `HTTP` `SHA-256` `JSON Reporting` |
| **Testing & Quality** | ![pytest](https://img.shields.io/badge/pytest-0d1117?style=flat-square&logo=pytest&logoColor=0A9EDC) ![Ruff](https://img.shields.io/badge/Ruff-0d1117?style=flat-square&logo=ruff&logoColor=D7FF64) ![Git](https://img.shields.io/badge/Git-0d1117?style=flat-square&logo=git&logoColor=F05032) `pyproject.toml` |
| **Platforms** | ![Windows](https://img.shields.io/badge/Windows-0d1117?style=flat-square&logo=windows&logoColor=0078D6) ![Linux](https://img.shields.io/badge/Linux-0d1117?style=flat-square&logo=linux&logoColor=FCC624) |

---

### Featured Projects

#### 1. [PortScanner](https://github.com/txtisalie1/PortScanner)
![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square&logo=python&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11-0078D6?style=flat-square&logo=windows&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-007ACC?style=flat-square)

An open-source Python CLI tool that maps active **TCP/UDP** connections on Windows to their owning processes, applies explainable risk rules, and exports structured **JSON** reports — strictly locally with zero third-party uploads.

- **Process & Binary Context:** Resolves PID, process name, executable path, and **SHA-256** hash with safe handling for access-denied and exited processes.
- **Explainable Risk Rules:** Flags `unknown-process` (Medium), `public-sensitive-service` (High), `uncommon-remote-port` (Low), and `new-baseline-entry` (Info).
- **Modes:** One-shot scan (`scan`), baseline diffing (`baseline`), and periodic live monitoring (`monitor`).
- **Structure:** Packaged with `pyproject.toml`, automated tests (`pytest`), linting (`ruff`), `SECURITY.md`, and `CONTRIBUTING.md`.

```powershell
portscanner scan --protocol all --listening --json report.json
portscanner baseline --output baseline.json
portscanner monitor --interval 3 --baseline baseline.json
```

---

#### 2. [HttpListener](https://github.com/txtisalie1/HttpListener)
![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white)
![Scapy](https://img.shields.io/badge/Scapy-Packet%20Sniffing-1679A7?style=flat-square)
![Stars](https://img.shields.io/github/stars/txtisalie1/HttpListener?style=flat-square&color=58a6ff)

A lightweight **Scapy**-based HTTP packet sniffer built for network analysis, debugging, and understanding unencrypted HTTP traffic (TCP port 80).

- **Packet Capture:** Listens on active interfaces for TCP/80 traffic (requires admin/root privileges).
- **Request Inspection:** Extracts and prints `Host` headers and request `Path` values in real time.
- **Payload Visibility:** Attempts to decode and display `Raw` bodies (e.g., unencrypted POST requests).

```bash
pip install scapy
sudo python http.py   # Windows: run as Administrator
```

> *Disclaimer: All tools in this profile are intended strictly for educational use, local inspection, debugging, and systems/networks you own or have explicit permission to test.*

---

### GitHub Analytics

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=txtisalie1&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=58a6ff&icon_color=007acc&text_color=c9d1d9" alt="GitHub Stats" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=txtisalie1&layout=compact&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=58a6ff&text_color=c9d1d9" alt="Top Languages" />

<br/>

<img src="https://streak-stats.demolab.com?user=txtisalie1&theme=tokyonight&hide_border=true&background=0d1117&ring=007acc&fire=58a6ff&currStreakLabel=58a6ff" alt="GitHub Streak" />

</div>

---

### Connect

<div align="center">

<a href="mailto:txtisalie@gmail.com">
  <img src="https://img.shields.io/badge/txtisalie%40gmail.com-0d1117?style=for-the-badge&logo=gmail&logoColor=EA4335" alt="Email" />
</a>
<a href="https://github.com/txtisalie1">
  <img src="https://img.shields.io/badge/github.com%2Ftxtisalie1-0d1117?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
</a>

</div>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:007acc,50:003b5c,100:0d1117&height=100&section=footer" alt="txtisalie footer" />
