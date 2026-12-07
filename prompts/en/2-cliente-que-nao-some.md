I want to set up, in a new folder called "cliente-ia" in my Documents, a small system so clients don't vanish: instant quotes, follow-ups for people who asked for a price and didn't reply, and reminders for people with an appointment or an order. You build, I approve, and I send. Follow these steps, in plain language, and show me what you did at each step.

1. Create the folder and, inside it:
   - `CLAUDE.md` with the rules: you only draft messages, I am the one who sends them; never promise a price, discount, or deadline that isn't in `minha-empresa/precos.md`; never follow up more than 2 times with the same client; handle client data carefully (LGPD, Brazil's data protection law): only the first name and what was requested, no phone number, CPF, or address in any file.
   - `minha-empresa/precos.md` (my price list: item, price, turnaround time, what's included) and `minha-empresa/tom.md` (how I talk to clients). Fill them in by asking me short questions, 8 at most, or from a price list I paste.
   - `controle/pendentes.md`: one line per open quote (date, first name, what they asked for, amount, status). The `.gitignore` keeps the `controle/` folder only on my computer.
   - `.claude/settings.json` with locks: deny `rm`, `curl`, `wget`, `sudo`, `git push`, reading `.env`, and reading files with "password" in the name.
   - Three skills in `.claude/skills/`:
     a) `/orcamento`: I paste the client's request; you build the quote from `precos.md`, as text ready for WhatsApp (items, total, turnaround time, valid for 7 days, how to pay without writing out the Pix key — Pix is Brazil's instant payment system: use [PIX KEY]); anything not on the list becomes "CHECK"; log it in `pendentes.md`.
     b) `/retorno`: read `pendentes.md` and list who hasn't replied for 2 days or more; for each one, a short, friendly draft (the 1st on day 2, the 2nd and last on day 7, after that mark it "closed").
     c) `/lembrete`: I paste the next day's schedule (time, first name, service); you write a confirmation reminder for each one, asking them to reply "1 to confirm, 2 to reschedule".
2. Test all three with a made-up business (for example, a small auto repair shop or a salon): 2 quotes, 1 follow-up, and 3 reminders. Show me the drafts.
3. At the end, tell me what's ready and how I use it day to day (open the cliente-ia folder in a new conversation and type /orcamento, /retorno, or /lembrete).

Don't install anything, don't send anything to anyone, and don't change anything outside the cliente-ia folder without my OK. Claude only saves files inside `.claude/` with my permission: ask and wait for my OK, instead of having me copy them by hand.
