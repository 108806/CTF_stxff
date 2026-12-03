# CTF writeups

Solutions and notes from CTFs and Hack The Box challenges. The point is the
reasoning — what the challenge was actually testing, what I tried first, and what
I'd script next time. Flags are omitted.

One directory per challenge, named after the event and challenge.

---

## Index

### BCA CTF

| Challenge | Folder |
|---|---|
| Welcome to the Casino | [`bcaCTF_WelcomeToTheCasino/`](bcaCTF_WelcomeToTheCasino) |
| EZ RSA | [`bcactf_EZ_RSA/`](bcactf_EZ_RSA) |

### picoCTF

| Challenge | Folder |
|---|---|
| crackme-py | [`crackme-py/`](crackme-py) |
| mind your p's and q's | [`picoCTF/mind_yr_p_and_q/`](picoCTF/mind_yr_p_and_q) |
| easy peasy | [`picoCTF_easy_peasy/`](picoCTF_easy_peasy) |
| new caesar | [`picoCTF_new_ceasar/`](picoCTF_new_ceasar) |

### Hack The Box — Cyber Apocalypse 2021

 | Category | Challenges |
|---|---|
| Crypto | `nintendo_b64`, `phasestream2`, `phasestream3`, `phasestream4` |

See [`htb-apoc-2k21/`](htb-apoc-2k21).

---

## What's in a writeup

Not every folder has a full writeup — some are just the solve script. Where a
writeup exists it covers:

1. **The setup** — what you're given
2. **The reasoning** — how the vulnerability or weakness was identified
3. **The solve** — scripted where it's repeatable
4. **The takeaway** — the general technique worth remembering

## Notes on approach

- Crypto challenges: identify the primitive before touching the numbers. A lot of
  "hard" RSA challenges are a single bad parameter.
- Reversing: get it running and observe before reading the disassembly.
- Script everything repeatable. A manual solve is a solve you can't rerun.

## License

Solutions are my own work. Challenge material belongs to the respective CTF
organisers.
