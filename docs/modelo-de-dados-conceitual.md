# Modelo de dados conceitual — RH-IA

**Status:** área existente do SIAFIC-IA, rota `/gestor/pessoal` no painel único. Este repositório guarda só a documentação pública; o código fica no repositório do SIAFIC-IA. Sem alegação de contratação ou validação formal com a Prefeitura. Modelo conceitual inicial, sem esquema físico.

## Entidades candidatas (a validar)

Derivadas dos módulos do catálogo:

- cadastro funcional e histórico de vínculos;
- lotação, cargos, funções e unidades;
- frequência, escalas e banco de horas, conforme legislação municipal;
- férias, licenças, afastamentos e requerimentos;
- folha de dados para integração com sistema de folha já contratado;
- emissão de declarações, fichas funcionais e relatórios;
- portal do servidor para consulta e solicitações;

## Diretrizes

- Identificadores estáveis e histórico de alterações (auditoria).
- Dados pessoais minimizados, com base legal, retenção e controle de acesso (LGPD).
- Tabelas no esquema `rh_ia`. Cadastros mestres lidos do esquema `comum`, sem cópia.
- Dados de outro sistema por identificador e API. Nunca gravar no esquema dele.
- Estados e transições explícitos para processos com prazo ou decisão administrativa.
- Exportação em formatos abertos quando a informação for pública.

O detalhamento (entidades, atributos, relacionamentos, dicionário de dados) é etapa da validação de escopo, antes da implementação.

---

**BRASMASTER**
<!-- Rodapé institucional exigido em todos os sistemas. CNPJ e contato: a inserir após confirmação — não inventar. -->
