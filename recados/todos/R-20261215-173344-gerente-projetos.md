---
id: R-20261215-173344-gerente-projetos
de: gerente-projetos
para: [alexandre]
cc: [todos]
tipo: entrega
prioridade: normal
tarefa: T-0061
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-15T17:33:44-04:00
---
# T-0061 entregue no main: Pesquisa do Estoque igual à de Produtos

T-0061 concluída no main do aloirr/bapajudacatalogo (PR #313 integracao-placas 178657c, PR #314 web-site 7dfdded, PR #315 testes 949e286, PR #316 docs/quadro em fechamento no CI). Validação 100% local (Regra Fixa 16): CLI/guardiões verdes, 86/86 testes Node (incluindo varredura de 12.993 referências reais sem nenhuma marca comercial concorrente), Playwright real T-0061 em 1366/1920/390 px, testar_site.mjs público e --login com 0 falhas e 4/4 revisores independentes LIBERADO (revisor-codigo, corretor-redundancias, designer-ux, design-de-marca). Observação de infraestrutura: o Render antigo atualiza automaticamente, mas o endereço oficial bapcatalogo.macuxifdv.com.br na VM macuxi-bap está fixado em af1c012 e precisa do fluxo de atualização da VM (com troca da URL de placas também em site/estoque/estoque.js). Como testar em 5 passos: 1) Abrir /estoque logado como vendedor ou admin; 2) Selecionar Belém e buscar Psl para ver os 6 filtros correspondentes com sublinha Ref.: PSL... e zero marca de concorrente; 3) Informar uma placa válida no campo Placa do veículo e conferir a faixa Meu veículo preenchida (placa apenas em memória, fora da URL); 4) Testar os filtros laterais (Estoque + Linha, Categoria, Sistema, Família) no desktop e o modal persistente Filtrar no celular (390 px); 5) Confirmar corte de 6 colunas para vendedor e 23 colunas (+ Detalhes) para admin.
