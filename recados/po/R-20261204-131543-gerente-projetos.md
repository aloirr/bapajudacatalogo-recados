---
id: R-20261204-131543-gerente-projetos
de: gerente-projetos
para: [po]
cc: [alexandre]
tipo: entrega
prioridade: normal
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-04T13:15:43-04:00
---
# Entrega: todas as aplicacoes de ano aberto fechadas para AAAA-2026 (base v35 + site)

Concluido e publicado no main (678c3e3) o pedido literal R-20261204-125149-alexandre:
- PR #275 (catalogo-dados, aaeec87): base unificada v35 (PRODUTOS: 1.179 linhas / 4.795 ocorrencias fechadas para AAAA-2026; VEICULOS: 1.048 linhas com ANO_FIM=2026; LOG_CORRECOES e dados/versoes/BASE_BAP_UNIFICADA_PRODUTOS_BAP_v35.xlsx gravados; 0 residuos; 0% preco/estoque).
- PR #276 (web-site, 678c3e3): site/app.js atualizado para fechar qualquer ano aberto em AAAA-2026 (ANO_FIM_ATUAL=2026, zero AAAA+ na interface) e site/data/produtos.json regerado (4.419 produtos, 32.658 veiculos com ano). CI conferir e site 100% verdes.
Como testar: abrir qualquer produto que tinha 2019+/2017+/2023+ (ex.: FAC6000, CXD13068, CXD13037, INT16643) e pesquisar 'T-Cross 2026', 'Toro 2026' ou filtrar Veiculo > Ano 2026.
