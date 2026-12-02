# Ads Intelligence

Dashboard pessoal de diagnóstico de funil. Dados de demonstração fictícios. Histórico apenas no navegador.

## Vercel
Importe este repositório, Framework Preset Other, Root Directory raiz, sem build personalizado. Para consulta real, configure META_ACCESS_TOKEN (ads_read), META_GRAPH_VERSION (versão suportada pela aplicação) e DASHBOARD_PASSWORD (senha exclusiva com pelo menos 16 caracteres) nas variáveis de ambiente do servidor. Nunca coloque segredos no GitHub. Faça redeploy. Abra /api/meta?action=accounts e autentique com usuário admin e senha configurada. Depois recarregue a página inicial.

A interface de demonstração é pública; as consultas reais exigem autenticação. Não use em computador compartilhado, pois o histórico local contém dados das campanhas. A integração Meta ainda precisa ser validada com credenciais reais e comparada ao Gerenciador de Anúncios. Não altera campanhas. A receita é estimada pelo ticket e não conciliada com checkout. Datas em America/Cuiaba, contas BRL. A régua é configurável.
