# Falta água ou luz aqui?

Protótipo de consulta e registro de interrupções por bairro. Abra `dist/index.html` em um navegador. Busque por bairro e serviço ou adicione um relato à lista.

Os exemplos são fictícios; novos relatos permanecem apenas na memória da página e desaparecem ao recarregá-la. Ainda não há compartilhamento, moderação, dados oficiais ou links de concessionárias. Para informações reais, consulte a concessionária.

Página estática em HTML, CSS e JavaScript, sem dependências. Consulte `docs/planejamento.md` para a ideia e o estágio do projeto.

É possível importar e filtrar um CSV local separado por ponto e vírgula com as colunas `municipio;bairro;servico;situacao;data;fonte`. Os dados são fornecidos pelo usuário e não são verificados; o arquivo permanece no navegador e não substitui a integração futura.

Execute `node --test tests/*.test.js` para verificar o registro e a pesquisa dos relatos locais.
