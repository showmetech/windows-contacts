# SMT Contacts

Documentação pública do SMT Contacts, anteriormente Windows Contacts, da Showmetech.

- [Apresentação](https://windows-contacts.showmetech.com.br/)
- [Privacidade](https://windows-contacts.showmetech.com.br/privacy.html)
- [Termos](https://windows-contacts.showmetech.com.br/terms.html)
- Suporte: comercial@showmetech.com.br

## Funcionamento

Widget Windows com quatro colunas, busca, fotos circulares, favoritos e até duas contas Google escolhidas pelo usuário. As configurações e a revisão de duplicados permanecem abertas ao trocar de aplicativo. O widget recolhe ao clicar fora.

A consulta usa leitura. A função opcional Entre contas exige consentimento e permissão de edição em cada conta. Na versão local 1.5.5 e posteriores, resultados explicitamente aprovados podem aplicar nome, campos selecionados e foto às origens, com backup e releitura. A versão local 1.6.2 reúne a interface Fluent, revisão lado a lado, edição do contato final antes de concluir, telefones móveis separados dos demais e diálogos que acompanham o tema. Corrige a abertura de recursos opcionais em PCs sem Outlook clássico. Notas e endereços são preservados; fichas não são criadas nem excluídas. Conflitos, limites de campos e respostas incertas exigem revisão. Veja o funcionamento completo na política de privacidade.

Outlook/iCloud depende do perfil do Outlook clássico; confirmação local não prova propagação à nuvem. VCF é importação manual. Não há login direto Samsung, Apple ou Microsoft nessa versão.

## Validação da versão 1.6.3

Os executáveis finais passaram por 259 verificações em x64 e 259 em x86, com dados fictícios. Os três pacotes MSIX foram gerados; a auditoria de 1.432 arquivos não encontrou os dados pessoais conhecidos nem padrões de credenciais verificados. ARM64 foi compilado, sem execução em máquina ARM. O teste de instalação MSIX em ambiente limpo e a certificação desta versão ainda estão pendentes. Esses resultados não equivalem a compatibilidade universal nem aprovação da Store.

A versão local 1.6.3 continua a leitura das agendas acessíveis quando um repositório do Outlook falha. Preserva o cache das agendas indisponíveis e informa a sincronização parcial; não mascara a falha como sucesso completo. A recuperação do repositório no Outlook/iCloud pode exigir intervenção do usuário.

## Distribuição

A distribuição pública está em preparação. O produto reservado na Microsoft Store é 9NB7JF7JDZ06. O [link reservado](https://apps.microsoft.com/detail/9NB7JF7JDZ06) depende de aprovação e publicação. Esta documentação não comprova disponibilidade do app, certificação ou aprovação pública Google do escopo de edição.

Este repositório contém apenas documentação e ícone. Não contém código, instaladores, agendas, fotos de contatos, credenciais, tokens, backups ou contas pré-conectadas. O produto é independente de Google e Microsoft. Compatibilidade final depende dos testes e da distribuição; não se afirma funcionamento em todas as máquinas.
