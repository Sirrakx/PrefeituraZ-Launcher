# Prefeitura Z 0.4.34 para Project Zomboid B42.23.0

As edições Jogador, Admin e Controle reconhecem a B42.23.0. A versão anterior interrompia a preparação com o aviso de que o jogo não correspondia à B42.22.

## Como atualizar

Feche o jogo e reabra o launcher. Se a sua versão não buscar atualizações, baixe o executável da sua edição nesta release e substitua o antigo com o launcher fechado. Preserve suas pastas de dados e contas.

Em **Ajustes**, confira a pasta do jogo. Para começar com a física original, use **Sem otimizador adicional**. Para usar o **PZ_Optimization**, selecione a opção xD3I e aplique o perfil com o jogo fechado. A versão integrada é a [6d60a4c1 para B42.23.0](https://github.com/xD3I/PZ_Optimization/releases/tag/b42.23.0-20261214-1908-6d60a4c1). O PZO continua como alternativa. A troca retira o otimizador anterior com backup.

## Compatibilidade

- Horse e a integração de controle foram adaptados para a nova revisão. As correções de visibilidade foram conferidas com as classes atuais.
- **Better Car Physics e Tempo estão temporariamente desativados.** O jogo usa a física original. Quem usava Tempo deve conferir o perfil antes de aplicar.
- O painel do dedicado continua na versão 2.1.8. A edição Admin continua exigindo autorização individual.

Os testes em ambiente isolado cobriram a validação do JAR da B42.23.0 distribuído com o dedicado, a troca do PZ_Optimization, o perfil sem otimizador e as integrações Java. A entrada em partida com o modpack, o Workshop, o ajuste AMD e o controle físico ainda precisam de confirmação. Autotestes de memória e de navegação com o botão A apresentaram as mesmas falhas na 0.4.33 e na 0.4.34.

Em caso de falha, guarde o diagnóstico de **Suporte** e o console.txt do jogo. Antes de compartilhar os arquivos, confira se há dados pessoais.
