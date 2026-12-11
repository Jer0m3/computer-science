# Hands-on practice

Practical challenges to go alongside the courses. Most of them work like [Cryptopals](https://cryptopals.com): a fixed set of exercises that build on each other, where you write the code or the exploit yourself.

**Order:** the Stage column refers to the [learning path](learning-path.md). Do each challenge after finishing the courses of that stage.

Status legend: ✅ done · 🟡 in progress · ⬜ planned

## Cryptography

Challenge | Status | What you do | Stage
:-- | :--: | :-- | :--
[Cryptopals](https://cryptopals.com) | ⬜ | 8 sets: implement real-world crypto attacks yourself (CBC padding oracle, ECB, MT19937, RSA…) | 4 (sets 1–4), 8 (sets 5–8)
[CryptoHack](https://cryptohack.org) | ⬜ | Guided crypto challenges, from encoding basics to RSA, ECC and lattices | 3 (Lattices: 11)

## Build-it-yourself (programming & systems)

Challenge | Status | What you do | Stage
:-- | :--: | :-- | :--
[Protohackers](https://protohackers.com) | ⬜ | Implement network servers against a protocol spec; an automated checker tests them | 7
[Gossip Glomers](https://fly.io/dist-sys/) | ⬜ | Distributed systems challenges (echo, broadcast, counters, Kafka-style log) tested with Maelstrom | 11
[Coding Challenges](https://codingchallenges.fyi) | ⬜ | Rebuild real tools (wc, JSON parser, grep, Redis server, load balancer…) | 2
[CodeCrafters](https://app.codecrafters.io) | ⬜ | Build your own Git, Redis, DNS server, HTTP server step by step with tests | 2
[Build your own X](https://github.com/codecrafters-io/build-your-own-x) | ⬜ | Tutorial collection for rebuilding technologies from scratch | 2
[Advent of Code](https://adventofcode.com) | ⬜ | 25 puzzles per year, all past years available | 1
[Project Euler](https://projecteuler.net) | ⬜ | Math and algorithms problems | 3
[Exercism](https://exercism.org) | ⬜ | Language tracks with mentoring | 1 (Python), 2 (Racket, OCaml, Ruby)
[Crafting Interpreters](https://craftinginterpreters.com) | ⬜ | Build a tree-walking interpreter in Java and a bytecode VM in C | 11
[Ray Tracing in One Weekend](https://raytracing.github.io) | ⬜ | Write a ray tracer from scratch | 8

## Algorithms & theory

Challenge | Status | What you do | Stage
:-- | :--: | :-- | :--
[CSES Problem Set](https://cses.fi/problemset/) | ⬜ | 300+ problems sorted by topic: sorting, graphs, DP, trees, geometry | 8 (Geometry: 11)
[Kattis](https://open.kattis.com) | ⬜ | Competitive programming problems with difficulty ratings | 8
[LeetCode](https://leetcode.com) | ⬜ | Interview-style algorithm problems | 8
[JFLAP](https://www.jflap.org) | ⬜ | Build and simulate automata, grammars and Turing machines | 11
[CodinGame bot programming](https://www.codingame.com/multiplayer/bot-programming) | ⬜ | Write game bots (minimax, game trees) that play against others | 11

## Math & logic

Challenge | Status | What you do | Stage
:-- | :--: | :-- | :--
[Natural Number Game](https://adam.math.hhu.de/#/g/leanprover-community/nng4) | ⬜ | Prove basic facts about numbers in Lean, mostly by induction | 3
[Z3 Guide](https://microsoft.github.io/z3guide/) | ⬜ | Interactive tutorial for the Z3 SMT solver: logic, constraints, solving puzzles | 11
[Seeing Theory](https://seeing-theory.brown.edu) | ⬜ | Interactive visual introduction to probability and statistics | 11

## Data & databases

Challenge | Status | What you do | Stage
:-- | :--: | :-- | :--
[SQL Murder Mystery](https://mystery.knightlab.com) | ⬜ | Solve a crime by querying a SQL database | 8
[PostgreSQL Exercises](https://pgexercises.com) | ⬜ | Graded SQL exercises from simple selects to recursive queries | 8
[Kaggle Learn](https://www.kaggle.com/learn) | ⬜ | Short hands-on ML courses, then real competitions (start with Titanic) | 8

## Web security

Challenge | Status | What you do | Stage
:-- | :--: | :-- | :--
[PortSwigger Web Security Academy](https://portswigger.net/web-security) | ⬜ | Free labs for every major web vulnerability class (SQLi, XSS, SSRF, request smuggling…) | 9
[OWASP WrongSecrets](https://github.com/OWASP/wrongsecrets) | ⬜ | Find secrets stored the wrong way in apps, containers and Kubernetes | 4
[OWASP WebGoat](https://github.com/WebGoat/WebGoat) | ⬜ | Deliberately vulnerable Java web app with guided lessons | 8

## Cloud security

Challenge | Status | What you do | Stage
:-- | :--: | :-- | :--
[flAWS](http://flaws.cloud) | ⬜ | Levels about common AWS misconfigurations | 7
[flAWS 2](http://flaws2.cloud) | ⬜ | Attacker and defender paths, including log analysis on the defender side | 10
[CloudGoat](https://github.com/RhinoSecurityLabs/cloudgoat) | ⬜ | Deploy vulnerable AWS scenarios in your own account and attack them | 10

## Exploitation & reverse engineering

Challenge | Status | What you do | Stage
:-- | :--: | :-- | :--
[Microcorruption](https://microcorruption.com) | ⬜ | Exploit firmware of a simulated embedded lock (MSP430) in a browser debugger | 5
[Exploit Education](https://exploit.education) | ⬜ | VMs with step-by-step levels: stack, heap, format strings (Phoenix, Nebula, Fusion) | 6
[ROP Emporium](https://ropemporium.com) | ⬜ | 8 challenges focused only on return-oriented programming | 11
[pwnable.kr](https://pwnable.kr) | ⬜ | Classic binary exploitation wargame | 11
[crackmes.one](https://crackmes.one) | ⬜ | Community reverse engineering challenges by difficulty | 5
[Flare-On](https://flare-on.com) | ⬜ | Yearly reverse engineering competition by Mandiant/Google; past challenges and write-ups available | 11

## CTF platforms & wargames

Challenge | Status | What you do | Stage
:-- | :--: | :-- | :--
[OverTheWire](https://overthewire.org/wargames/) | ⬜ | Linux basics (Bandit), then Natas (web), Leviathan, Narnia (exploitation) | 1 (Bandit), 6 (Leviathan, Narnia), 9 (Natas)
[picoCTF](https://picoctf.org) | ⬜ | Beginner-friendly CTF practice gym | 4
[pwn.college](https://pwn.college) | ⬜ | Structured modules from Linux basics to kernel exploitation | 6
[Root Me](https://www.root-me.org) | ⬜ | Hundreds of challenges in all categories, incl. forensics and network | 8
[TryHackMe](https://tryhackme.com) | ⬜ | Guided rooms for red and blue team topics | 4
[Hack The Box](https://www.hackthebox.com) | ⬜ | Realistic machines and challenges | 11
[SANS Holiday Hack Challenge](https://www.sans.org/mlp/holiday-hack-challenge/) | ⬜ | Yearly story-based challenge; past years stay playable | any time after 4
[CTFtime](https://ctftime.org) | ⬜ | Calendar of live CTF events and write-ups | any time after 4

## Defensive / Blue team

Challenge | Status | What you do | Stage
:-- | :--: | :-- | :--
[Splunk Boss of the SOC v3](https://github.com/splunk/botsv3) | ⬜ | Answer investigation questions on a large realistic log dataset | 10
[CyberDefenders](https://cyberdefenders.org) | ⬜ | DFIR and SOC investigation labs | 10
[Blue Team Labs Online](https://blueteamlabs.online) | ⬜ | SOC, forensics and threat hunting challenges | 10

## Log

Date | Challenge | What I did | Takeaway
:--: | :-- | :-- | :--
| | |
