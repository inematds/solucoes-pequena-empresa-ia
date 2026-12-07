Quero montar, numa pasta nova chamada "cliente-ia" nos meus Documentos, um pequeno sistema para o cliente não sumir: orçamento na hora, retorno para quem pediu preço e não respondeu, e lembrete para quem marcou horário ou encomenda. Você constrói, eu aprovo e eu envio. Siga estes passos, em linguagem simples, e me mostre o que fez a cada passo.

1. Crie a pasta e, dentro dela:
   - `CLAUDE.md` com as regras: você só rascunha mensagens, quem envia sou eu; nunca prometer preço, desconto ou prazo que não esteja em `minha-empresa/precos.md`; nunca insistir mais de 2 vezes com o mesmo cliente; tratar dado de cliente com cuidado (LGPD): só primeiro nome e o que foi pedido, nada de telefone, CPF ou endereço em arquivo.
   - `minha-empresa/precos.md` (minha tabela: item, preço, prazo, o que está incluído) e `minha-empresa/tom.md` (como eu falo com cliente). Preencha com perguntas curtas para mim, no máximo 8, ou a partir de uma tabela que eu colar.
   - `controle/pendentes.md`: uma linha por orçamento aberto (data, primeiro nome, o que pediu, valor, situação). O `.gitignore` deixa a pasta `controle/` só no meu computador.
   - `.claude/settings.json` com travas: negar `rm`, `curl`, `wget`, `sudo`, `git push`, a leitura de `.env` e de arquivos com "senha" no nome.
   - Três skills em `.claude/skills/`:
     a) `/orcamento`: eu colo o pedido do cliente; você monta o orçamento a partir de `precos.md`, em texto pronto para o WhatsApp (itens, total, prazo, validade de 7 dias, como pagar sem escrever a chave Pix: use [CHAVE PIX]); o que não estiver na tabela vira "CONFERIR"; anota em `pendentes.md`.
     b) `/retorno`: lê `pendentes.md` e lista quem está sem resposta há 2 dias ou mais; para cada um, um rascunho curto e gentil (o 1º no 2º dia, o 2º e último no 7º dia, depois disso marca "encerrado").
     c) `/lembrete`: eu colo a agenda do dia seguinte (horário, primeiro nome, serviço); você escreve o lembrete de confirmação para cada um, com o pedido de resposta "1 confirma, 2 remarca".
2. Teste as três com uma empresa inventada (por exemplo, uma pequena oficina ou um salão): 2 orçamentos, 1 retorno e 3 lembretes. Mostre os rascunhos.
3. No fim, me diga o que ficou pronto e como eu uso no dia a dia (abrir a pasta cliente-ia numa conversa nova e digitar /orcamento, /retorno ou /lembrete).

Não instale nada, não envie nada a ninguém e não mude nada fora da pasta cliente-ia sem o meu sim. Arquivos dentro de `.claude/` o Claude só grava com a minha permissão: peça e espere o meu sim, em vez de me deixar copiar à mão.
