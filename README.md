# JURINOW

Protótipo visual da plataforma de estudos para concursos jurídicos. A página foi construída em HTML, CSS e JavaScript e é publicada como site estático no Render, com o código versionado no GitHub.

## O que está no protótipo

- Catálogo de concursos com filtros, fichas e links das bancas.
- Módulos de assinatura, acesso administrativo e painel demonstrativo do candidato.
- Trilha gamificada com XP, níveis, missões, medalhas e aulas marcadas pelo estudante.
- Links para legislação oficial e buscas de videoaulas no YouTube.
- Contato comercial pelo WhatsApp.

## Limites antes de uma operação real

O acesso administrativo, convites, progresso e resultados ficam no armazenamento local do navegador. Eles não são contas compartilhadas nem uma barreira segura para conteúdo pago. O envio de SMS, pagamentos, atualização diária de questões e sincronização entre aparelhos ainda precisam de backend, banco de dados e serviços externos.

As ilustrações atuais são vetoriais de demonstração. As imagens finais geradas por IA ainda precisam ser criadas e salvas na pasta do projeto.

Não inclua credenciais, dados de clientes, chaves de API ou arquivos `.env` no repositório.

## Publicação

O Render acompanha a branch `main` e publica o conteúdo da raiz (`.`). Como é um site estático sem etapa de build, o comando de build fica vazio e `index.html` é servido diretamente. Novos commits no GitHub disparam novas publicações.

