# Pearl Dive online com a turma

**Versão das dimensões em grupo** · Este pacote inclui Minha jornada, amizades, convites, enigmas cooperativos e divisão de XP, itens e ecos. O GitHub Pages serve o jogo. O Firebase fornece a presença, o chat e a troca dos dados do grupo.

**Para quem já publicou o jogo** · Guarde a partida, publique as regras atualizadas, substitua o arquivo do jogo e faça o teste em duas sessões. O jogo já aponta para o projeto `github-games-7c5b6`. Não é necessário criar um segundo projeto para esta atualização.

[Endereço previsto para a turma](https://vibe-coding-course.github.io/Pearl-Dive-Game/) · [Repositório](https://github.com/Vibe-Coding-Course/Pearl-Dive-Game) · [Guia do jogador](Guia.html)

## 1. Proteger a partida e separar os arquivos

1. Antes de atualizar, abra o jogo no endereço e navegador em que costuma jogar. Saia de expedições em andamento e abra **⚙ → Baixar partida completa**. Guarde o JSON fora do repositório.
2. Use [index.html](index.html) da pasta **Pearl-Dive-Online**. Gráficos, som e código estão incluídos. A versão ocupa cerca de 23,9 MiB. O limite por arquivo no envio pelo navegador é 25 MiB. [Limites de envio do GitHub](https://docs.github.com/pt/repositories/working-with-files/managing-files/adding-a-file-to-a-repository)
3. [Guia.html](Guia.html) é opcional para os alunos. [firebase.rules.json](firebase.rules.json) é a configuração para o console do Firebase. Colocar o JSON no GitHub por si só não altera o banco.
4. A campanha fica no navegador. Para migrar para outro endereço ou dispositivo, abra **⚙ → Abrir arquivo de mapa ou partida** e selecione a cópia salva. As amizades ficam associadas à identidade anônima do Firebase. Importar o personagem não transfere essa identidade.

## 2. Conferir o projeto e o login

1. Entre no [projeto Firebase do jogo](https://console.firebase.google.com/project/github-games-7c5b6/overview) com a conta administradora. Abra [Authentication → Sign-in method](https://console.firebase.google.com/project/github-games-7c5b6/authentication/providers), habilite **Anônimo** e salve. [Autenticação anônima na Web](https://firebase.google.com/docs/auth/web/anonymous-auth?hl=pt-br)
2. Abra [Realtime Database](https://console.firebase.google.com/project/github-games-7c5b6/database). Selecione a instância `github-games-7c5b6-default-rtdb` em `asia-southeast1`. Confira a URL do banco no console. O jogo usa o Realtime Database. [Configuração do banco para a Web](https://firebase.google.com/docs/database/web/start?hl=pt-br)
3. Se quiser usar **outro projeto**, registre um app Web nele, crie o Realtime Database no modo bloqueado e habilite o login anônimo. Copie o objeto de configuração Web, inclusive `databaseURL`, para `const config` em `Nacar-Livre/encontro.js`. Na pasta que contém `Nacar-Livre`, execute `node Nacar-Livre/publicar.cjs` para gerar novamente o HTML. Não use chaves privadas de contas de serviço no jogo. [Registrar um app Web](https://firebase.google.com/docs/web/setup?hl=pt-br)

## 3. Publicar as regras das amizades e do jogo

1. Em **Realtime Database → Regras**, salve uma cópia das regras atuais. Verifique se outros jogos usam o mesmo banco. Uma permissão ampla de leitura ou escrita na raiz também vale para os caminhos abaixo dela. Preserve as restrições da raiz. [Como as regras se aplicam](https://firebase.google.com/docs/database/security/core-syntax?hl=pt-br)
2. **Banco compartilhado com outros jogos** · Abra [firebase.rules.json](firebase.rules.json). Dentro do objeto `rules` do console, inclua ou atualize somente a propriedade `pearlDive`. Preserve as propriedades irmãs, inclusive as do Guess the World. Compare eventuais regras personalizadas de Pearl Dive antes de trocar o bloco. Não duplique `rules` ou `pearlDive`. Use vírgula entre propriedades.
3. **Banco vazio dedicado ao Pearl Dive** · Neste caso, use o conteúdo completo de [firebase.rules.json](firebase.rules.json). Se já usa as regras da última versão Dark sem personalizações, também pode adicionar apenas os dois novos caminhos `friends` e `invites` dentro de `rules → pearlDive → v1`.
4. Confira os oito caminhos de `pearlDive/v1` — `rooms`, `chats`, `squads`, `inputs`, `guilds`, `rosters`, `friends` e `invites`. Em `rooms → $room → $entry`, mantenha as validações de `cast`, `zone` e `look`. Elas permitem compartilhar poderes Dark e aparecer na área correta.
5. Use o **Rules Playground** para testar leituras. Sem autenticação, a sala `/pearlDive/v1/rooms/TURMA01` deve negar acesso. Simule o UID `testeAna` autenticado. A leitura de `/pearlDive/v1/friends/testeAna` deve ser permitida e a de `/pearlDive/v1/friends/testeLeo` deve ser negada. Se houver acesso indevido, verifique as permissões herdadas antes de publicar. [Testar regras no Firebase](https://firebase.google.com/docs/database/security/get-started?hl=pt-br)
6. Clique em **Publicar**. Abra novamente a aba para confirmar os caminhos. Um ajuste nas regras não exige apagar os dados do banco.

## 4. Atualizar o GitHub Pages

1. Abra o [repositório Pearl-Dive-Game](https://github.com/Vibe-Coding-Course/Pearl-Dive-Game) e selecione a branch `main`. Na raiz, entre em **Add file → Upload files**.
2. Arraste o **arquivo index.html** atualizado. Confira o nome e a posição na raiz. Você também pode enviar o `Guia.html`. Verifique se o arquivo se chama exatamente `index.html`, sem sufixos como `(1)` ou `.txt`.
3. Confirme a alteração em **Commit changes**. Se a branch exigir revisão, conclua o pull request para `main`.
4. Em [Settings → Pages](https://github.com/Vibe-Coding-Course/Pearl-Dive-Game/settings/pages), se estiver configurando a publicação por branch, escolha **Build and deployment → Source → Deploy from a branch → main → /(root) → Save**. Se já houver uma publicação funcional via Actions, preserve o fluxo existente. [Configurar a origem do Pages](https://docs.github.com/pt/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
5. Acompanhe [Actions](https://github.com/Vibe-Coding-Course/Pearl-Dive-Game/actions) até o deploy do novo commit terminar. Abra **Visit site** em Pages. Use o endereço exibido ali para a turma. O link que contém `/blob/main/index.html` abre o arquivo no GitHub.
6. Recarregue com **Ctrl + F5** em cada navegador. Entre no jogo e pressione **T**. A janela **Minha jornada** com dez etapas identifica esta versão.

## 5. Testar amigos e convites em dois navegadores

1. Use dois dispositivos ou dois perfis separados de navegador para obter identidades distintas. Duas abas do mesmo perfil podem compartilhar o login anônimo.
2. Os jogadores abrem **Online [P]**, escolhem a mesma sala, por exemplo `TURMA01`, e clicam em **Conectar**. Testem a movimentação e o chat da sala.
3. Em **Amigos [N]**, o primeiro jogador escolhe **+ Amigo**. O outro recebe o pedido e pode aceitar ou recusar. Após aceitar, ambos devem se ver na lista de amigos. Desconecte e reconecte no mesmo perfil para conferir a persistência.
4. Depois de sair da Alvorada no nível 10 ou superior, um jogador cria um grupo em **C**. O líder abre **Convidar amigos [N]**, seleciona o amigo na mesma sala e envia o convite. O outro abre **N → Entrar no grupo** em até dois minutos. Também é possível entrar com o código de dez caracteres em **C**.
5. Para testar em níveis baixos, usem as Grutas Vivas. Para testar dimensões, reúnam de dois a quatro personagens qualificados no portal do Zênite e sigam a próxima etapa.

## 6. Testar uma dimensão cooperativa

1. Todos devem ter vencido Asterion. O Jardim exige nível 550 e uma peça Dark equipada. A Fornalha exige nível 650, vitória no Jardim e duas peças, uma com prestígio I ou maior. O Firmamento exige nível 800, vitória na Fornalha e três peças Dark com prestígio I ou maior em todas.
2. Criem o grupo sem entrar nas grutas. Todos devem ficar a até uma casa do arco violeta na praça da Coroa do Zênite. O líder abre **L**, escolhe o capítulo e clica em **Propor esta dimensão ao grupo**.
3. Na tela **C**, confiram as pendências de cada pessoa. Experimentem retirar uma peça obrigatória antes de confirmar. A travessia deve ficar bloqueada. Reequipem a peça em **B**, voltem ao portal e confirmem. O líder usa **Atravessar juntos**.
4. Aceitem a missão do guia. Revezem-se nos altares. **J** relembra pistas. Ataquem a mesma criatura e comparem a vida dela. **M** mostra o mapa, o chat e a parcela recebida.
5. Reúnam todos a até cinco casas do chefe. Um integrante ao lado dele usa **E**. Cada um joga seu turno. Confirmem a mesma ordem e as mesmas animações. A primeira vitória conta para cada participante. A escolha final é individual.
6. XP, ecos, ferro e cristais são divididos em partes inteiras. Sobras e peças seguem rodízio. A campanha individual mantém o progresso anterior. Uma nova expedição de grupo começa com os altares apagados. A saída do líder encerra a expedição e cada pessoa conserva o que já recebeu.

## Se algo falhar

- **A versão antiga continua aparecendo.** Verifique a branch, a pasta de publicação e o commit em Actions. Recarregue todas as sessões.
- **O jogo abre, mas o login falha.** Confira o provedor anônimo, a URL do banco e a conexão ao Firebase. Confirme que as regras estão publicadas na instância usada pelo jogo.
- **Amigos indisponíveis ou nenhuma pessoa aparece.** Verifique os caminhos `friends` e `invites`, o nome da sala e se foram usados perfis distintos. Use apelidos diferentes para facilitar o teste.
- **O líder não consegue atravessar.** Confira em C a presença de todos no portal, as vitórias, as peças equipadas e o prestígio. Reúna o grupo e confirme de novo se alguém tiver se afastado.
- **O chefe ainda não apareceu.** Vale o maior tempo de espera entre os membros. Os intervalos são de uma, duas e três horas conforme o capítulo.
- **A conexão foi perdida.** O líder precisa recriar a expedição se sua sessão terminar. Em caso de erro de publicação, recupere o último HTML funcional pelo histórico do GitHub e a cópia compatível das regras.

## Uso com alunos

Use apelidos e evite dados pessoais. Qualquer jogador conectado à sala pode ver a presença e as mensagens da sala. Remover uma amizade também a remove da lista do outro jogador. Limpar os dados do navegador pode apagar a partida e o vínculo com o login anônimo.

O navegador do líder coordena o combate e os personagens são salvos localmente. Essa arquitetura é adequada para atividades colaborativas de confiança. A validação de progressão competitiva precisaria de um servidor de jogo confiável.
