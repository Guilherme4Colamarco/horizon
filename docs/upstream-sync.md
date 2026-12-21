# Sincronização do Horizon Offline

O fork acompanha `horizon-rust/horizon` por merge (sem force push nem descarte de
commits). Prefira a fonte de uma Nightly (`nightly-source/<data>-<commit>`), que
o upstream já publicou e testou.

Regras de cada sincronização:

- O código do launcher fica igual ao do upstream. O login Microsoft e a
  verificação de que a conta tem o Minecraft: Java Edition nunca são removidos
  nem contornados; em conflito nesses arquivos, vale a versão do upstream.
- O que é do fork: empacotamento (`packaging/offline`, `packaging/aerynos`),
  o workflow `offline-release.yml`, esta documentação e o cabeçalho do README.
- Validar (build e testes do launcher) antes de abrir o PR para `main`. O merge
  na `main` e a publicação de releases só acontecem com o sim do Guilherme.
- Não incluir arquivos da Mojang nem credenciais.

O workflow `Sync Horizon upstream` permanece apenas para execução manual: faz o
merge de `upstream/main` e para em conflitos, sem testes funcionais.
