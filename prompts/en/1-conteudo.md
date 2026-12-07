I want to set up, in a new folder called "conteudo-ia" in my Documents, a small system that writes my business's posts for the whole month at once. You build, I approve. Follow these steps, in plain language, and show me what you did at each step.

1. Create the folder and, inside it:
   - `CLAUDE.md` with the rules: always read `minha-empresa/` before writing; you publish nothing (I publish); never make up prices, promotions, deadlines, or client testimonials; never use a client's name, photo, or data; write in the voice described in `minha-empresa/tom.md`.
   - `minha-empresa/perfil.md` (what I sell, to whom, city, prices I can mention, hours, channels) and `minha-empresa/tom.md` (how the business talks: 3 sentences I would write and 3 I would never write). Fill in both by asking me short questions, 8 at most, and show me the result before saving.
   - `.claude/settings.json` with locks: deny `rm`, `curl`, `wget`, `sudo`, `git push`, reading `.env`, and reading files with "password" in the name.
   - A skill in `.claude/skills/mes-de-posts/SKILL.md`, called with `/mes-de-posts`, that:
     a) asks for the month and up to 3 important dates or news items (a launch, a holiday, a promotion I confirm);
     b) builds `conteudo/<ano-mes>/calendario.md`: 12 posts (3 per week), each with a day, a goal (sell, teach, show behind the scenes, proof), a format (photo, carousel, or reel), and a topic;
     c) writes `conteudo/<ano-mes>/posts.md`: for each post, the ready caption in my voice, the photo or screen idea, and 3 to 5 local hashtags;
     d) writes `conteudo/<ano-mes>/reels-sabado.md`: scripts for 4 short reels (a 1-sentence hook, 3 scenes I film with my phone, a closing line) so I can film them all in one afternoon;
     e) ends with a "CHECK" list of what depends on me (prices, dates, photos I need to take).
2. Test the skill with next month and show me the calendar and 2 sample captions.
3. At the end, tell me: what's ready, how long it took, and how I run it again next month (open the conteudo-ia folder in a new conversation and type /mes-de-posts).

Don't install anything, don't publish anything, and don't change anything outside the conteudo-ia folder without my OK. Claude only saves files inside `.claude/` with my permission: ask and wait for my OK, instead of having me copy them by hand.
