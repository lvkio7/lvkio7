<img src="assets/header.svg" alt="Caio Santos — cybersecurity" width="100%">

### Hi, I'm Caio 👋

Cybersecurity student at **FIAP**. I build small, focused Python tools for both sides of security: **recon** to understand a target, and **detection** to catch the attacker in the logs.

Right now I'm looking for my first internship in **SOC**, **Pentest** or **Network Infrastructure**.

![Status](https://img.shields.io/badge/status-open%20to%20internships-5ad7ff?style=flat-square)
![Focus](https://img.shields.io/badge/focus-SOC%20%C2%B7%20Pentest%20%C2%B7%20Networks-30363d?style=flat-square)

## What I build

- **Recon tooling** — DNS, ports, TLS and subdomain enumeration wrapped in one terminal menu.
- **Detection & log analysis** — parsing Linux auth logs to spot brute force and successful intrusions.
- **Email threat analysis** — taking phishing emails apart: SPF/DKIM/DMARC, spoofed senders, hidden links and malicious attachments.
- **Active Directory offense** — mapping a domain's attack paths over LDAP: Kerberoasting, AS-REP roasting, delegation and privileged accounts.
- **Terminal-first tools** — pure Python, zero external dependencies, runs anywhere Python runs.

## Projects

<p>
  <a href="https://github.com/lvkio7/requiem"><img src="assets/card-requiem.svg" alt="requ1em — recon framework" width="49%"></a>
  <a href="https://github.com/lvkio7/lockout"><img src="assets/card-lockout.svg" alt="lockout — SSH brute-force detector" width="49%"></a>
  <a href="https://github.com/lvkio7/nullbait"><img src="assets/card-nullbait.svg" alt="nullbait — phishing email analyzer" width="49%"></a>
  <a href="https://github.com/lvkio7/svchost"><img src="assets/card-svchost.svg" alt="svchost — Active Directory attack-surface mapper" width="49%"></a>
</p>

| Project | Side | What it demonstrates |
|---|---|---|
| [**requ1em**](https://github.com/lvkio7/requiem) | 🔴 Red | Modular recon framework: port scanning, DNS/WHOIS, SSL inspection, subdomain discovery, hashing and file entropy. |
| [**lockout**](https://github.com/lvkio7/lockout) | 🔵 Blue | Reads `auth.log`, ranks attacking IPs by risk, flags logins that succeeded after many failures and exports a blocklist. |
| [**nullbait**](https://github.com/lvkio7/nullbait) | 🔵 Blue | Analyzes `.eml` files: SPF/DKIM/DMARC, lookalike domains, links that lie about their destination and disguised attachments, then gives a 0–100 risk score. |
| [**svchost**](https://github.com/lvkio7/svchost) | 🔴 Red | Enumerates Active Directory over LDAP: Kerberoastable and AS-REP accounts, unconstrained delegation, credentials left in object fields and privileged-group members, ranked by severity. |

Every tool installs as a real command with one line:

```bash
pipx install git+https://github.com/lvkio7/svchost.git   # or requiem / lockout / nullbait
```

## Product I founded

<a href="https://github.com/lvkio7/hovr-app"><img src="assets/card-hovr.svg" alt="hovr — voice and chat app (closed source)" width="49%"></a>

**[Hovr](https://github.com/lvkio7/hovr-app)** is a voice and chat app for friends who play together. I designed and built it end to end (server, desktop and mobile apps) and I run it in production, with security baked in: anti-phishing link validation, verified staff accounts, rate limiting and automated tests on every release. It's closed source, so the repo is a showcase.

## Toolbox

<a href="https://skillicons.dev"><img src="https://skillicons.dev/icons?i=py,linux,kali,bash,powershell,windows,git,github,regex&perline=9" alt="Python, Linux, Kali Linux, Bash, PowerShell, Windows, Git, GitHub, Regex"></a>

`Recon` · `Log analysis` · `Brute-force detection` · `Phishing analysis` · `Active Directory` · `Networking` · `CTFs` · `CLI tools`

## Currently

- 🎓 Studying Cyber Security at FIAP
- 🚩 Practicing CTFs on Linux and Windows Server
- 🔍 Learning pentest with Kali Linux

<details>
<summary><b>🇧🇷 Em português</b></summary>
<br>

Sou estudante de Cybersecurity na FIAP e crio ferramentas em Python para os dois lados da segurança: **reconhecimento** (Red Team) e **detecção** (Blue Team).

- **requ1em** — framework de recon no terminal, com 12 módulos.
- **lockout** — detecta ataques de força bruta em logs SSH e avisa quando um atacante conseguiu entrar.
- **nullbait** — analisa e-mails suspeitos (SPF/DKIM/DMARC, links falsos, anexos disfarçados) e dá uma nota de risco de 0 a 100.
- **svchost** — mapeia a superfície de ataque de um Active Directory via LDAP (Kerberoasting, AS-REP, delegação, contas privilegiadas), classificado por severidade.
- **Hovr** — app de voz e chat para amigos que jogam juntos, que eu criei e mantenho no ar (código fechado, o repositório é uma vitrine).

Estou buscando meu primeiro estágio em **SOC**, **Pentest** ou **Infraestrutura de Redes**.

</details>

---

<p align="center"><sub><code>recon → detect → respond → learn</code></sub></p>
