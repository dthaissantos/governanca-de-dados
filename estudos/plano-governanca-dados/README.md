# Plano de Governança de Dados

**Thais Santos | Estudo colaborativo — Grupo 5**

Estudo acadêmico com cenário hipotético de tecnologia em saúde. Entrega: assessment de maturidade e Canvas de dez blocos. Não houve implantação ou impacto medido.

## Problema e raciocínio

Três dashboards Power BI foram bem avaliados em um hospital piloto, mas nunca replicados. Relatórios são feitos manualmente em Excel, cada área calcula a taxa de ocupação de forma diferente e não há governança de dados mestres.

A prioridade foi definir significado comum, responsabilidades e critérios de aprovação antes de replicar dashboards. Expandir sem padronizar também replicaria números divergentes.

## Assessment

| Categoria IBM adotada na atividade | Atual | Evidência | Alvo em 12 meses |
| --- | --- | --- | --- |
| Criação de valor | 2 | Piloto existente, sem padrão organizacional | 3 |
| Classificação e metadados | 1 | Indicadores sem definição oficial | 3 |

Os níveis são avaliações do cenário, não uma auditoria. A maior lacuna é metadados; a meta é padronizar processos, sem reivindicar medição e otimização já alcançadas.

## Canvas do plano

| Bloco | Proposta |
| --- | --- |
| Objetivos e escopo | Definir oficialmente todos os indicadores dos três dashboards até o mês 6; pacote padrão em três hospitais em 12 meses. |
| Princípios | Uma definição oficial por indicador, com fórmula, fonte e dono de negócio; padronizar e reutilizar. |
| Estrutura | Comitê decide, Owner responde, Stewards mantêm definições, BI e TI executam. |
| Políticas | Somente indicadores aprovados seguem ao cliente; relatórios gerenciais utilizam o pacote padrão. |
| Processos | Steward propõe, Owner aprova; acompanhamento mensal no comitê. BI implanta em um hospital a cada dois meses entre os meses 7 e 12. |
| Tecnologia | Glossário compartilhado e cálculos de BI reutilizáveis. |
| Segurança e riscos | Aprovação de definições para evitar divergências; acesso restrito aos dados do próprio hospital. |
| Pessoas e cultura | Treinar equipes no uso dos dashboards e glossário; meta do BI de três hospitais no ano. |
| Métricas | 100% dos indicadores com definição oficial no mês 6, monitoramento mensal; maturidade nível 3 nas duas categorias, revisão semestral. |
| Roadmap | Meses 1–3: formalizar papéis e aprovar taxa de ocupação. Até mês 6: concluir glossário. Meses 7–12: replicar pacote em três hospitais. |

## Quem decide e quem executa

- **Comitê de Dados:** diretores passam a incluir dados na pauta; aprovam definições e escolhem hospitais.
- **Data Owner:** diretor de negócio define o significado dos indicadores e responde pelas metas.
- **Data Stewards:** dois analistas de BI documentam definições e resolvem divergências.
- **BI e TI:** implantam dashboards e garantem cargas de dados.

São papéis propostos, não estrutura já implantada.

## Decisões e alternativas

1. Priorizar metadados antes da replicação para preservar consistência.
2. Reutilizar o piloto existente e delimitar o primeiro ciclo aos indicadores dos três dashboards.
3. Rejeitar metas de 50% dos hospitais e dez indicadores: o caso não informa total de clientes nem inventário de dez indicadores. A versão revisada utiliza três hospitais e os indicadores dos três dashboards.
4. Adiar modelo preditivo de readmissões e governança de dados mestres do primeiro ano. Cadastros confiáveis continuam sendo dependência e limitação para evolução futura.
5. Separar decisão e responsabilização da execução técnica. Uma ferramenta, isoladamente, não estabelece governança.

## Contribuição e uso de IA

Participei do assessment e da construção do plano em grupo, conectando evidências, lacunas, prioridades, responsabilidades e entregas. Esta documentação não atribui autoria exclusiva dos blocos.

A IA apoiou a revisão crítica e organização. O grupo confrontou sugestões com as evidências e rejeitou metas sem base no cenário.

## Limitações e referenciais

As metas são propostas, não resultados atingidos. Não houve acesso a dados reais de pacientes nem avaliação de conformidade legal.

Referenciais estudados: DAMA-DMBOK2, modelo de maturidade IBM e COBIT. Síntese textual do estudo, sem reprodução dos slides e instruções originais da disciplina.
