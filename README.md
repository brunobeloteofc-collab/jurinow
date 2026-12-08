# JURINOW

Protótipo visual da plataforma de estudos para concursos jurídicos. A página foi construída em HTML, CSS e JavaScript e pode ser publicada como site estático no GitHub Pages.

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

## GitHub Pages

O workflow em `.github/workflows/pages.yml` publica o conteúdo da raiz quando houver push para `main`. No repositório, habilite **Settings → Pages → Build and deployment → GitHub Actions**. O arquivo publicado é `index.html`.

