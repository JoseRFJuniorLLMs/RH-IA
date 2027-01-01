# RH-IA — Gestão de Recursos Humanos

Sistema da **Prefeitura Digital de Eirunepé** (catálogo de sistemas municipais).

**Status:** área existente do SIAFIC-IA, rota `/gestor/pessoal` no painel único. Este repositório guarda só a documentação pública; o código fica no repositório do SIAFIC-IA. Sem alegação de contratação ou validação formal com a Prefeitura.

## Estado atual (01/01/2027)

- **Onde vive:** área existente do SIAFIC-IA — gestão de pessoas. Abre pelo painel único, na rota `/gestor/pessoal`.
- **Pilha de verdade:** FastAPI, PostgreSQL (banco `prefeitura`, um esquema por sistema, com usuário próprio que só grava no seu) e React com o visual do EscolaIA, BRASMASTER no rodapé.
- **O que já funciona:** a área existe no SIAFIC-IA e é ampliada a partir do que já está lá, sem refazer. A lista de módulos desta documentação é o escopo de referência — nem tudo está necessariamente implantado.
- **O que ainda é plano:** conferir regras e fluxos com a secretaria responsável e ligar as integrações oficiais.
- **Demonstração:** pelo painel único da plataforma, com dados fictícios (acesso interno; nenhum endereço público é publicado neste repositório).

> **O sistema já existe:** área existente do SIAFIC-IA, rota `/gestor/pessoal` no painel único. Este repositório é a documentação pública dele; o código não é copiado para cá.

## Objetivo

centralizar a gestão funcional dos servidores municipais, desde o ingresso até o desligamento.

## Problema que resolve

cadastros dispersos, dificuldade de acompanhar férias e licenças, processos manuais de frequência, demora na emissão de documentos e baixa visibilidade da lotação.

## Público-alvo

Secretaria de Administração, setor de RH, gestores de secretarias e servidores.

## Módulos e funcionalidades

- cadastro funcional e histórico de vínculos;
- lotação, cargos, funções e unidades;
- frequência, escalas e banco de horas, conforme legislação municipal;
- férias, licenças, afastamentos e requerimentos;
- folha de dados para integração com sistema de folha já contratado;
- emissão de declarações, fichas funcionais e relatórios;
- portal do servidor para consulta e solicitações;

## IA aplicável

leitura assistida de documentos, classificação de requerimentos, busca em normas internas e alertas de inconsistências cadastrais. Não deve decidir concessão de direitos funcionais.

## Integrações previstas

Protocolo-IA, identidade institucional, sistema de folha, e-mail e assinatura eletrônica.

## Indicadores

tempo médio de atendimento, pendências por tipo, atualização cadastral e solicitações concluídas.

## Princípios comuns

- **Segurança:** autenticação forte, autorização por perfil e princípio do menor privilégio.
- **LGPD:** finalidade, minimização, controle de acesso, retenção e rastreabilidade de dados pessoais.
- **Auditoria:** registro de ações administrativas relevantes, autoria, data/hora e histórico de alterações.
- **Interoperabilidade:** APIs documentadas e integração por padrões abertos sempre que possível.
- **Operação municipal:** suporte a conectividade limitada, contingência e sincronização quando aplicável.
- **IA responsável:** IA como apoio à classificação, busca, extração e elaboração de minutas; decisões administrativas permanecem sob responsabilidade de agentes públicos.
- **Acessibilidade:** interfaces responsivas, linguagem clara e compatibilidade com tecnologias assistivas.

## Dependências e decisões antes de implantar oficialmente

- Levantar sistemas já utilizados pela Prefeitura e contratos vigentes.
- Confirmar competências, fluxos, legislação municipal e responsáveis por cada processo.
- Definir quais módulos existentes serão ampliados, evitando duplicar funcionalidades do PIGP/SIAFIC-IA, Compras-IA, EscolaIA e SaúdeIA.
- Identificar integrações oficiais disponíveis e condições de acesso.
- Elaborar matriz de dados pessoais, bases legais, perfis de acesso e retenção.
- Definir requisitos de hospedagem, conectividade, suporte, continuidade e recuperação.
- Validar escopo, orçamento, contratação e critérios de aceite com a Administração.

## Documentação

- [Visão geral](docs/visao-geral.md)
- [Requisitos funcionais](docs/requisitos-funcionais.md)
- [Requisitos não funcionais](docs/requisitos-nao-funcionais.md)
- [Arquitetura proposta](docs/arquitetura-proposta.md)
- [Modelo de dados conceitual](docs/modelo-de-dados-conceitual.md)
- [Segurança, LGPD e auditoria](docs/seguranca-lgpd-auditoria.md)
- [Integrações](docs/integracoes.md)
- [Roadmap](docs/roadmap.md)

## Limites

A documentação descreve um sistema/área existente na plataforma BRASMASTER. Não afirma contratação, implantação oficial na Prefeitura nem atendimento a requisitos legais específicos de Eirunepé. Regras de negócio, legislação, integrações, custos e cronogramas dependem de levantamento e validação formal. Não substitui estudo técnico preliminar, termo de referência, análise jurídica, avaliação de impacto à proteção de dados ou processo de contratação pública.

---

**BRASMASTER**
<!-- Rodapé institucional exigido em todos os sistemas. CNPJ e contato: a inserir após confirmação — não inventar. -->
