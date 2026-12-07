Quero montar, numa pasta nova chamada "conteudo-ia" nos meus Documentos, um pequeno sistema que escreve de uma vez os posts do mês da minha empresa. Você constrói, eu aprovo. Siga estes passos, em linguagem simples, e me mostre o que fez a cada passo.

1. Crie a pasta e, dentro dela:
   - `CLAUDE.md` com as regras: ler sempre `minha-empresa/` antes de escrever; nada é publicado por você (eu publico); não inventar preço, promoção, prazo nem depoimento de cliente; não usar nome, foto ou dado de cliente; escrever no tom de `minha-empresa/tom.md`.
   - `minha-empresa/perfil.md` (o que vendo, para quem, cidade, preços que posso citar, horários, canais) e `minha-empresa/tom.md` (como a empresa fala: 3 frases que eu escreveria e 3 que eu nunca escreveria). Preencha os dois com perguntas curtas para mim, no máximo 8, e mostre o resultado antes de gravar.
   - `.claude/settings.json` com travas: negar `rm`, `curl`, `wget`, `sudo`, `git push`, a leitura de `.env` e de arquivos com "senha" no nome.
   - Uma skill em `.claude/skills/mes-de-posts/SKILL.md`, chamada com `/mes-de-posts`, que:
     a) pergunta o mês e até 3 datas ou novidades importantes (lançamento, feriado, promoção que eu confirmo);
     b) monta `conteudo/<ano-mes>/calendario.md`: 12 posts (3 por semana), cada um com dia, objetivo (vender, ensinar, mostrar bastidor, prova), formato (foto, carrossel ou reel) e tema;
     c) escreve `conteudo/<ano-mes>/posts.md`: para cada post, a legenda pronta no meu tom, a ideia de foto ou de tela, e 3 a 5 hashtags locais;
     d) escreve `conteudo/<ano-mes>/reels-sabado.md`: roteiro de 4 reels curtos (gancho de 1 frase, 3 cenas que eu filmo com o celular, fala final) para eu gravar todos numa só tarde;
     e) termina com uma lista "CONFERIR" do que depende de mim (preço, data, foto que preciso tirar).
2. Teste a skill com o mês que vem e me mostre o calendário e 2 legendas de exemplo.
3. No fim, me diga: o que ficou pronto, quanto tempo levou, e como eu chamo de novo no mês seguinte (abrir a pasta conteudo-ia numa conversa nova e digitar /mes-de-posts).

Não instale nada, não publique nada e não mude nada fora da pasta conteudo-ia sem o meu sim. Arquivos dentro de `.claude/` o Claude só grava com a minha permissão: peça e espere o meu sim, em vez de me deixar copiar à mão.
