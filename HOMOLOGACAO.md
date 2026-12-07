# Homologação do portal de chamados

Validação iniciada em 7 de dezembro de 2026 a partir de `7730cd4`.

## Resultado

- A rota interna de diagnóstico foi removida. Ela criava registros e acionava o fluxo de e-mail. A remoção foi conferida no Git.
- `npm ci` falhou porque o pacote fixado no lockfile estava ausente do cache e o ambiente não resolveu o registro npm. Build e lint ficaram pendentes.
- A revisão de código encontrou políticas permissivas em `supabase/setup_complete.sql`, incluindo acesso a clientes, usuários, chamados, comentários e anexos. Reserve esse script para ambientes descartáveis e sem dados reais.
- A interface de anexos registra URLs de exemplo. Ainda é necessário implementar upload e leitura sob políticas de um bucket privado.
- A autenticação inclui caminhos que usam dados locais de demonstração. O modo hospedado precisa exigir sessão autenticada e falhar quando a autenticação real falhar.
- A rota de e-mail ainda recebe destinatário e conteúdo do cliente sem validar a sessão. Antes de publicar, derive o destinatário e o conteúdo a partir de um chamado autorizado e use um coletor de e-mail na homologação.

## Critérios para liberar o link institucional

Use um projeto Supabase de homologação e dois clientes fictícios com empresas distintas, além de um técnico de teste. Configure a URL HTTPS e o retorno de autenticação nesse ambiente.

1. Pelo portal, faça login, abra e acompanhe um chamado, inclua um arquivo fictício e gere a ordem de serviço.
2. Confirme que cada cliente consegue ler os próprios registros. Com as sessões dos clientes, confira na interface, nas APIs e no Supabase que a outra empresa fica isolada. Inclua histórico, comentários, anexos e ordem de serviço.
3. Confira que o proprietário autorizado consegue baixar o anexo do bucket privado. Verifique que outro cliente e uma sessão anônima não conseguem listar, baixar, substituir ou assinar a URL do mesmo objeto.
4. Verifique que a rota removida retorna 404 e que o envio normal de e-mail funciona apenas para operações autorizadas.
5. Registre a URL validada e a revisão implantada. Só depois publique o botão do portal no repositório institucional, mantendo o WhatsApp.
