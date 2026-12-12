# Metodologia de Engenharia e Produto

*Da compreensão do negócio à entrega de soluções tecnológicas.*

Este documento descreve como conduzo um projeto, do diagnóstico de negócio à entrega de uma solução em produção, atuando na interseção entre negócio, produto, arquitetura e engenharia.

Não é uma certificação nem uma garantia absoluta de qualidade. É o processo que aplico nos projetos, com responsabilidades, critérios de validação e decisões registradas em cada etapa.

## 01 — Discovery de Negócio

**Objetivo:** entender o negócio antes de discutir tecnologia.

**Como funciona na prática:** conversas com os stakeholders e usuários envolvidos, compreensão do modelo de negócio, identificação de problemas operacionais e oportunidades, e definição dos objetivos e resultados esperados.

**Responsabilidades:** conduzir as conversas, organizar o que foi ouvido e separar problema, oportunidade e expectativa.

**Critérios de validação:** problema e resultado esperado descritos de forma que negócio e engenharia entendam da mesma maneira.

**Resultado esperado:** um entendimento compartilhado do que precisa ser resolvido e por quê.

## 02 — Diagnóstico Sistêmico

**Objetivo:** entender como a operação funciona hoje e onde ela trava.

**Como funciona na prática:** mapeamento dos processos e fluxos de trabalho, identificação das necessidades de quem utiliza os sistemas na operação, entendimento das necessidades das equipes de gestão e backoffice, e análise das dependências e limitações dos sistemas existentes.

**Responsabilidades:** mapear processos e dependências, e registrar limitações que afetam a solução.

**Critérios de validação:** fluxos, usuários e dependências identificados antes do desenho da solução.

**Resultado esperado:** diagnóstico do sistema atual, com gargalos e restrições claros.

## 03 — Arquitetura e Definição da Solução

**Objetivo:** transformar necessidade em solução viável, com escopo e critério de sucesso.

**Como funciona na prática:** transformação das necessidades identificadas em requisitos funcionais e técnicos, definição do escopo, desenho da arquitetura, avaliação de viabilidade técnica e definição dos indicadores de sucesso e do ROI esperado.

**Responsabilidades:** definir requisitos, escopo e arquitetura, e explicitar o que fica fora do escopo.

**Critérios de validação:** requisitos rastreáveis ao diagnóstico, arquitetura viável e indicadores definidos antes do desenvolvimento.

**Resultado esperado:** solução definida, com escopo fechado para a etapa e indicadores combinados.

## 04 — Desenvolvimento Colaborativo

**Objetivo:** construir a solução mantendo decisão técnica e requisito conectados.

**Como funciona na prática:** discussão da arquitetura e das decisões técnicas, utilização de ferramentas e agentes de IA no processo de desenvolvimento, acompanhamento da implementação e validação das entregas em relação aos requisitos definidos.

**Responsabilidades:** acompanhar a implementação, revisar entregas e manter as decisões técnicas registradas. Agentes de IA apoiam o desenvolvimento, mas não substituem a responsabilidade pela revisão e aprovação técnica.

**Critérios de validação:** cada entrega conferida contra os requisitos da etapa, com testes reais antes de avançar.

**Resultado esperado:** incremento de produto implementado e validado contra o que foi definido.

## 05 — Auditoria Independente

**Objetivo:** revisar o código com independência antes de qualquer deploy.

**Como funciona na prática:** todo código desenvolvido passa por duas rodadas de auditoria independente antes de avançar para deploy. Em caso de divergência entre as auditorias, é realizada uma comparação técnica dos apontamentos. Quando necessário, uma terceira auditoria independente é solicitada para desempate. Problemas identificados precisam ser esclarecidos antes da aprovação. Os apontamentos das auditorias devem ser rastreáveis e suas resoluções documentadas.

**Responsabilidades:** garantir as duas rodadas, comparar divergências e só avançar com os apontamentos esclarecidos.

**Critérios de validação:** duas auditorias independentes concluídas, divergências comparadas e problemas esclarecidos.

**Resultado esperado:** código revisado de forma independente, com riscos conhecidos e tratados.

## 06 — Governança e Aprovação

**Objetivo:** separar decisão de merge, autorização de deploy e histórico de decisões.

**Como funciona na prática:** nenhum merge é aprovado sem meu aval. A aprovação depende da análise das auditorias e dos critérios técnicos estabelecidos. O histórico de decisões e alterações é preservado. O deploy é condicionado à validação dos controles aplicáveis.

**Responsabilidades:** analisar auditorias e critérios, aprovar ou não o merge, e autorizar o deploy como decisão separada. A aprovação humana não substitui os controles automatizados de CI, testes e segurança.

**Critérios de validação:** auditorias analisadas, critérios técnicos atendidos e controles de deploy validados.

**Resultado esperado:** merge e deploy aprovados de forma explícita, com histórico preservado.

## 07 — Validação de Resultado

**Objetivo:** confirmar se a solução resolveu o problema que originou o projeto.

**Como funciona na prática:** verificação da solução em relação ao problema original, avaliação dos resultados operacionais, análise dos indicadores de sucesso e identificação de oportunidades de evolução.

**Responsabilidades:** comparar resultado com o objetivo do discovery e registrar o que evoluir no próximo ciclo.

**Critérios de validação:** indicadores analisados contra o esperado e oportunidades de evolução identificadas.

**Resultado esperado:** resultado avaliado e próximos passos definidos a partir de evidência, não de impressão.
