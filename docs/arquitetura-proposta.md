# Arquitetura proposta — RH-IA

**Status:** documentação inicial — sem código, sem implantação, sem alegação de validação com a Prefeitura. Referência inicial; definir após levantamento técnico e institucional.

1. **Identidade e acesso:** autenticação, perfis, permissões e trilha de acesso.
2. **Integração:** API Gateway, APIs versionadas e mensageria quando necessária.
3. **Processos:** workflow, prazos, notificações e documentos, quando aplicável ao domínio.
4. **Dados:** banco único da prefeitura (`prefeitura`), com um esquema por sistema. Este sistema usa o esquema `rh_ia`, com usuário próprio, que só grava nele. Pessoas, usuários, fornecedores e órgãos ficam no esquema `comum`, que todos leem. Cada prefeitura tem o seu banco, com cópia de segurança própria.
5. **Auditoria:** trilhas verificáveis e histórico de eventos; HeraclitusDB pode ser avaliado como componente de auditoria após validação de requisitos, desempenho, segurança e operação.
6. **IA:** serviços isolados, avaliação de qualidade, logs, proteção de dados e aprovação humana. leitura assistida de documentos, classificação de requerimentos, busca em normas internas e alertas de inconsistências cadastrais. Não deve decidir concessão de direitos funcionais.
7. **Experiência:** portal web responsivo e interfaces móveis adequadas ao trabalho de campo e à conectividade disponível.

## Padrão visual

O mesmo CSS e as mesmas cores do EscolaIA, com a BRASMASTER no rodapé. O sistema abre pelo painel único.

## Ponto de partida

O SIAFIC-IA já tem esta área no módulo `personnel, payroll e timeclock`. Ampliar o que existe, sem refazer.

## Domínio

centralizar a gestão funcional dos servidores municipais, desde o ingresso até o desligamento.

---

**BRASMASTER**
<!-- Rodapé institucional exigido em todos os sistemas. CNPJ e contato: a inserir após confirmação — não inventar. -->
