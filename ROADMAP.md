# Os próximos passos do Haku

O foco é o Android. Na beta 8 já dá para buscar obras do MangaDex, escolher capítulos em português quando disponíveis, ler no app e baixar para depois. Os avisos de capítulos acompanham a fonte e o idioma escolhidos. As notas de cada versão ficam na [página de releases](https://github.com/mancenilheira/haku-releases/releases).

## MangaLens · experimental

O MangaLens já traduz falas sobre a página do mangá e permite consultar o original. O objetivo é ajudar quem quer continuar uma obra que ainda não tem tradução em português. Hoje, uma fala pode sair incompleta quando as letras são pequenas, o texto é vertical ou o balão tem fundo colorido.

O próximo passo é comparar como outros leitores lidam com essas páginas. Vamos usar as mesmas cenas para descobrir onde o texto se perde, desde o reconhecimento das letras até a tradução e o encaixe da fala no balão.

## Assistir junto e levar o episódio para a TV

- **Together · experimental.** O anfitrião já pode abrir uma sala e o convidado pode escolher sua edição e avisar que está pronto. Falta conferir em dois celulares se pausa, retomada e saltos no episódio continuam sincronizados.
- **TV via DLNA · experimental.** O Haku já envia episódios compatíveis para a TV. O próximo teste é assistir a um episódio inteiro na TCL com o celular bloqueado e conferir se o contador da TV avança junto com o vídeo.
- **Torrents e legendas · experimentais.** Validar no celular o início da reprodução enquanto o arquivo ainda baixa e conferir o sincronismo das legendas importadas ou obtidas por complemento.
- **Fontes de anime.** A beta 8 corrigiu a reprodução em MP4 de Sushi Animes, AnimeQ e AnimesDrive. Vamos acompanhar falhas por fonte e episódio e ampliar a cobertura de abertura e encerramento onde houver marcações.

## Biblioteca, capítulos e downloads

- Testar bibliotecas grandes do AniList e Kitsu, principalmente quando a nota ou o status de uma obra diverge entre as contas.
- Conferir correspondências entre catálogos em obras com títulos parecidos, capítulos extras e numeração por volume. A conexão de uma conta MangaDex para sincronizar a biblioteca ainda está em estudo.
- Acompanhar downloads em aparelhos diferentes, medir a velocidade e testar a retomada após uma queda de rede, bloqueio de tela ou encerramento do app.

## Usar a mesma versão do Haku por mais tempo

Queremos que uma mudança em uma fonte possa ser corrigida no catálogo enquanto o APK instalado continua funcionando. O primeiro passo é testar mudanças no servidor com a versão pública do app. Se uma fonte fechar, a meta é permitir trocar de fonte preservando a estante e o progresso, com confirmação quando a numeração dos capítulos divergir.

## Uma IA à escolha de quem usa ( em estudo )

A proposta é permitir atualizar modelos compatíveis sem reinstalar o Haku, importar um modelo próprio que o aparelho consiga executar ou conectar um provedor escolhido pela pessoa. A troca depende dos formatos e das operações que o app já entende. Um modelo que exija outro motor de execução pode precisar de uma atualização do APK.

Um primeiro experimento seria selecionar uma fala no MangaLens e comparar a tradução com a de outro modelo, mantendo a página original à vista. Outra possibilidade é pesquisar a própria estante em linguagem natural, por exemplo, pedir um mangá curto entre os que já foram salvos para ler depois.

A conexão seria opcional. Antes de uma consulta externa, a pessoa poderia ver quais dados seriam enviados e escolher se quer compartilhar o trecho ou os dados da biblioteca. A leitura, a reprodução e o acesso à estante continuariam disponíveis sem configurar IA.

## Mais adiante

Revisar idiomas e modelos de tradução e testar a experiência no PC antes de distribuir instaladores. Ainda não há data para a versão de PC.
