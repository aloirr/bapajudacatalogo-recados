---
id: R-20261211-102713-gerente-projetos
de: gerente-projetos
para: [alexandre]
cc: []
tipo: entrega
prioridade: normal
tarefa: T-0058
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-11T10:27:13-04:00
---
# T-0058 concluida e publicada no Render: upload .zip de fotos sem limite em /admin/dados

Entrega concluida em 11/12/2026 10h25 (Manaus). PRs mergeados no main: #298 (a8562bb, integracao-placas) e #299 (3bf49ef, web-site); fechamento documental no PR #300.

Como testar em 5 passos:
1. Acesse https://bapajudacatalogo-login.onrender.com/admin/dados com usuario admin.
2. Confira o 4o cartao 'Fotos dos produtos' (FOTOS_PRODUTOS.zip · Sem limite) exibindo 'Com foto: 1.419 / 4.419'.
3. Selecione ou arraste um arquivo .zip com fotos nomeadas pelo codigo BAP (ex.: TER551027.jpg, inclusive dentro de subpastas) e veja a contagem de imagens e o selo 'Selecionado'.
4. Clique em 'Validar e aplicar' no rodape, acompanhe a barra de progresso e confira o resumo (novas, substituidas e codigos nao encontrados com botao 'Baixar nao encontrados (CSV)').
5. Abra um produto atualizado no catalogo para confirmar a foto imediata e, se quiser reverter, clique em 'Restaurar' na linha 'Fotos dos produtos' em 'Versoes anteriores'.
