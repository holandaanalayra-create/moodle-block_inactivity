# Escopo do Projeto — Bloco de inatividade (`block_inactivity`)

- **Versão do documento:** 1.0
- **Data:** 07/12/2026
- **Autor:** Ana Layra Costa de Holanda, Anna Livya da Silva Lima, José Antônio Oliveira dos Santos, Maysa de Lima Nascimento e Mileny Alves de Souza
- **Tipo de plugin:** `block_`
- **Compatibilidade alvo:** Moodle 5.2
- **PHP mínimo:** 8.3 *(A VERIFICAR no ambiente do Codespace com `php -v`)*
- **Licença:** GPL v3+

> Painel visual lateral para docentes monitorarem o tempo de inatividade dos estudantes em um curso do Moodle 5.2, com faixas de ausência configuráveis por turma.

---

## 1. Contextualização e Objetivos

- **Problema:** Em turmas grandes, docentes têm dificuldade para identificar rapidamente estudantes ausentes. Atualmente, o Moodle exige abrir a lista de participantes, ordenar pela coluna "Último acesso" e inspecionar manualmente página por página, sem oferecer um resumo visual agrupado por faixas de inatividade.
- **Solução:** Um bloco exibido na barra lateral da página do curso que calcula o tempo sem acesso dos estudantes matriculados e apresenta um painel visual resumido por faixas de inatividade, permitindo que o docente personalize os limites de dias e alertas conforme o ritmo da turma.
- **Público-alvo:** Exclusivamente docentes (professores com permissão de edição no contexto do curso, como o papel `editingteacher`).
- **Justificativa:** Agiliza o acompanhamento pedagógico e a identificação precoce de evasão sem depender de filtros manuais repetitivos. O benefício é limitado em cursos de duração muito curta (ex.: eventos de um dia), em atividades realizadas fora da plataforma Moodle e pelo fato de a V1 atuar apenas como painel visual de monitoramento, sem envio automático de mensagens ou notificações aos estudantes.
- **Distribuição:** Uso acadêmico interno para avaliação da disciplina, sob licença GPL v3+, sem previsão de publicação no Moodle Plugins Directory no momento.

---

## 2. Análise de Alternativas (Estado da Arte)

| Solução existente | Tipo | O que faz | Limitação / lacuna |
|---|---|---|---|
| Lista de Participantes (Moodle Core) | core / manual | Exibe os usuários matriculados no curso com a data/tempo do último acesso individual. | Exige ordenação e inspeção manual página por página, sem agrupamento visual por faixas de inatividade. |
| Completion Progress (`block_completion_progress`) | Directory | Exibe uma barra visual de acompanhamento da conclusão de atividades por estudante dentro do curso. | Foca exclusivamente na entrega/conclusão de atividades rastreadas, não monitorando o tempo sem acesso ao curso. |
| Configurable Reports (`block_configurable_reports`) | Directory | Permite criar relatórios SQL customizados e exportáveis sobre dados do Moodle. | Configuração complexa (exige conhecimento técnico/SQL) e visualização em tela externa de relatório, fora do fluxo direto do painel do curso. |

- **Diferencial do plugin:** Painel visual integrado diretamente na barra lateral da página do curso, focado exclusivamente em tempo de inatividade e com faixas de dias configuráveis pelo próprio docente conforme o ritmo de cada turma.
- **Veredito (build vs. reuse):** Construir do zero (*build*). Criar um bloco dedicado é mais simples, leve e direto na interface do curso do que adaptar plugins pesados de relatórios ou dependentes de regras de conclusão.

---

## 3. Escopo, Versionamento e Limites

### 3.1. Escopo da V1 (MVP publicável)

- Exibição de painel visual na barra lateral do curso com a contagem de estudantes agrupados em **3 faixas configuráveis de inatividade** (Atenção, Alerta e Crítico) mais o indicador de estudantes que **nunca acessaram** o curso.
- Configuração por instância do bloco (`edit_form.php`) permitindo ao docente definir os limites mínimos de dias para cada uma das 3 faixas naquela turma.
- Página interna de detalhamento (`blocks/inactivity/view.php`) acessível ao clicar em qualquer faixa, listando nome completo, e-mail e dias sem acesso dos estudantes pertencentes ao grupo selecionado.
- Restrição de visualização e acesso exclusivo a usuários com permissão de docente no curso (`block/inactivity:view`).

### 3.2. Roadmap futuro (opcional)

| Versão | Funcionalidade | Por que adiar |
|---|---|---|
| V2 | Envio automático de mensagens/alertas via mensageria do Moodle para estudantes inativos | Exige criação de *Scheduled Tasks* (`db/tasks.php`), controle de frequência de disparo para evitar spam e tabela própria de histórico de envios, aumentando a complexidade e o risco do MVP. |

### 3.3. Fora de escopo (todas as versões)

- Painel administrativo global ou relatórios consolidados multicurso (o escopo é estritamente restrito ao contexto de um curso individual).
- Envio de SMS ou disparos de e-mails externos fora da infraestrutura nativa do Moodle.
- Monitoramento de inatividade de docentes, tutores ou gestores (apenas usuários com papel de estudante são contabilizados).
- Integração com Inteligência Artificial ou modelos preditivos de evasão escolar.

---

## 4. Requisitos Funcionais e Mecânicas

- **RF01 — Identificação dos estudantes monitorados (`classes/local/inactivity_analyzer.php`):**
  - Considerar apenas usuários com inscrição ativa (`ENROL_USER_ACTIVE`) no contexto do curso atual (`$courseid`), não suspensos (`u.suspended = 0`) e não excluídos (`u.deleted = 0`).
  - Filtrar exclusivamente estudantes usando `get_enrolled_users($context, 'moodle/course:isincompletionreports', 0, 'u.id, u.firstname, u.lastname, u.email', null, 0, 0, true)` *(A VERIFICAR assinatura exata dos parâmetros extras de nome no Moodle 5.2, como `\core_user\fields::for_name()`)*, garantindo que docentes, tutores e gestores sejam excluídos automaticamente.
  - Consultar o último acesso específico no curso na tabela `{user_lastaccess}` (`courseid = :courseid`), obtendo `timeaccess`.

- **RF02 — Cálculo de dias de inatividade e classificação em faixas:**
  - Para cada estudante elegível, calcular os dias sem acesso usando o timestamp atual (`time()`):
    $$\text{dias} = \left\lfloor \frac{\text{time}() - \text{timeaccess}}{86400} \right\rfloor$$
  - Se o estudante não possuir registro em `{user_lastaccess}` para o curso ou `timeaccess == 0`, classificá-lo na categoria **Nunca acessou** (`never`).
  - Caso contrário, aplicar as faixas mutuamente exclusivas com base nos limites configurados na instância do bloco (`$warningdays`, `$alertdays`, `$criticaldays`, com padrões `7`, `15` e `30`):
    - **Ativo (não exibido como alerta):** $\text{dias} < \text{warningdays}$
    - **Atenção (`warning`):** $\text{warningdays} \le \text{dias} < \text{alertdays}$
    - **Alerta (`alert`):** $\text{alertdays} \le \text{dias} < \text{criticaldays}$
    - **Crítico (`critical`):** $\text{dias} \ge \text{criticaldays}$

- **RF03 — Renderização do painel lateral (`block_inactivity.php`):**
  - Exibir o bloco apenas para usuários com a capability `block/inactivity:view` no contexto do curso; caso contrário, retornar conteúdo vazio (`$this->content = null`).
  - Apresentar o resumo visual das 4 categorias (**Atenção**, **Alerta**, **Crítico** e **Nunca acessou**), mostrando o intervalo de dias configurado e a contagem de estudantes em cada uma.
  - Cada faixa funciona como link para `/blocks/inactivity/view.php?courseid={id}&instanceid={blockid}&range={warning|alert|critical|never}`.

- **RF04 — Configuração por instância do bloco (`edit_form.php`):**
  - Permitir que o docente configure na instância do bloco os três campos inteiros: `config_warningdays` (padrão `7`), `config_alertdays` (padrão `15`) e `config_criticaldays` (padrão `30`).
  - Implementar `validation($data, $files)` em `edit_form.php` exigindo valores inteiros positivos e estritamente crescentes: `0 < config_warningdays < config_alertdays < config_criticaldays`, retornando mensagens de erro de validação do formulário caso a regra seja violada.

- **RF05 — Página de detalhamento da faixa (`view.php`):**
  - Validar `require_login($course)` e `require_capability('block/inactivity:view', $context)`.
  - Validar o parâmetro `range` (`PARAM_ALPHA`, aceitando apenas `warning`, `alert`, `critical` ou `never`).
  - Listar os estudantes da faixa selecionada em uma tabela contendo **Nome completo** (`fullname($user)`), **E-mail** e **Dias sem acesso** (ou o texto localizado "Nunca acessou" quando `range === 'never'`).
  - Ordenar a listagem do **maior tempo sem acesso para o menor** (`timeaccess ASC`, com desempate por nome completo `ASC`).
  - Caso a faixa não possua estudantes, exibir uma mensagem amigável (`Nenhum estudante nesta faixa.`).

---

## 5. Arquitetura de Dados (Banco)

Não se aplica (`db/install.xml` não será criado) — o plugin não armazena tabelas próprias no banco de dados; utiliza exclusivamente a persistência nativa de configuração da instância do bloco (`configdata` na tabela core `{block_instances}`) e realiza apenas consultas de leitura nas tabelas nativas `{user}`, `{user_lastaccess}`, `{enrol}` e `{user_enrolments}`.

---

## 6. Estrutura de Diretórios e Arquivos

```
block_inactivity/
├── .github/workflows/ci.yml              ❌ (CI a cada commit, desde o início)
├── classes/
│   ├── local/
│   │   └── inactivity_analyzer.php       ❌ (cálculo de dias sem acesso e agrupamento por faixas)
│   ├── output/
│   │   ├── detail_page.php               ❌ (renderable da página de detalhamento view.php)
│   │   ├── renderer.php                  ❌ (renderer do bloco estendendo \plugin_renderer_base)
│   │   └── summary_block.php             ❌ (renderable do resumo exibido no bloco lateral)
│   └── privacy/
│       └── provider.php                  ❌ (implementa \core_privacy\local\metadata\null_provider)
├── db/
│   ├── access.php                        ❌ (capabilities: addinstance, myaddinstance, view)
│   └── upgrade.php                       ✅ (SEMPRE existe, mesmo vazio — exigência do Moodle)
├── lang/
│   ├── en/block_inactivity.php           ❌ (chaves em ordem alfabética estrita)
│   └── pt_br/block_inactivity.php        ❌ (em sincronia com en; "estudante" nunca "aluno")
├── pix/
│   └── icon.svg                          ❌ (ícone vetorial do bloco)
├── templates/
│   ├── detail_table.mustache             ❌ (tabela de estudantes inativos na view.php)
│   └── summary.mustache                  ❌ (resumo visual das faixas no bloco lateral)
├── tests/
│   ├── local/
│   │   └── inactivity_analyzer_test.php  ❌ (testes unitários PHPUnit da lógica de faixas)
│   └── privacy_provider_test.php         ❌ (teste de conformidade do null_provider)
├── block_inactivity.php                  ❌ (classe principal do bloco estendendo \block_base)
├── edit_form.php                         ❌ (formulário de configuração da instância estendendo \block_edit_form)
├── view.php                              ❌ (página interna com lista detalhada por faixa)
├── styles.css                            ❌ (escopado com .block_inactivity)
├── version.php                           ❌ (component = 'block_inactivity', requires = 2026042000)
├── CHANGES.md                            ❌ (vazio até a 1ª tag; cabeçalho ## [vX.Y.Z] — YYYY-MM-DD)
├── README.md                             ❌ (documentação pública do projeto)
├── .gitattributes                        ❌ (export-ignore de .github/ e SCOPE.md)
└── SCOPE.md                              ✅ (este documento — versionado, mas export-ignore)
```

---

## 7. Web Services (API AJAX)

Não se aplica — a V1 não utiliza chamadas AJAX nem expõe endpoints externos (`db/services.php` não é criado); toda a navegação e filtragem ocorre via requisições HTTP padrão na página `view.php`.

---

## 8. Interface, Templates e Acessibilidade

- **Navegação e descoberta:**
  - **Bloco lateral (`block_inactivity.php` / `templates/summary.mustache`):** Exibido automaticamente na barra lateral do curso para docentes com a capability `block/inactivity:view`. Cada uma das 4 faixas (**Atenção**, **Alerta**, **Crítico** e **Nunca acessou**) é um link direto para `/blocks/inactivity/view.php?courseid={id}&instanceid={blockid}&range={faixa}`, acompanhado de um link discreto de acesso geral aos detalhes no rodapé do bloco.
  - **Página interna (`view.php` / `templates/detail_table.mustache`):** Utiliza `$PAGE->set_pagelayout('incourse')`. Apresenta abas de navegação rápida no topo para alternar entre as 4 faixas (`warning`, `alert`, `critical`, `never`), a tabela detalhada dos estudantes (ou mensagem de estado vazio) e um botão **Voltar ao curso** apontando para `/course/view.php?id={courseid}`.
- **Templates Mustache (`templates/`):**
  - Todo HTML fica exclusivamente em `templates/summary.mustache` e `templates/detail_table.mustache`, contendo o comentário de licença GPL e o segundo bloco `{{! }}` com `@template block_inactivity/<nome>` e `Example context (json):`.
  - Todos os valores dinâmicos (nomes de estudantes, e-mails, rótulos de faixa) usam interpolação escapada `{{valor}}` (nunca `{{{valor}}}`).
- **CSS (`styles.css`):**
  - Cabeçalho duplo (licença GPL + descrição do arquivo).
  - Todas as regras customizadas estritamente escopadas sob `.block_inactivity` (para o bloco lateral) e `.path-blocks-inactivity` (para a `view.php`), sem uso de `!important` e utilizando variáveis CSS do tema com fallback (ex.: `var(--primary, #0f6cbf)`).
- **Acessibilidade e Identidade Visual (WCAG AA):**
  - Nunca transmitir o estado de inatividade apenas pela cor: cada faixa combina **rótulo textual explícito + badge numérico + ícone/borda lateral** utilizando classes semânticas padrão do Bootstrap do Moodle (`info`/azul para Atenção, `warning`/amarelo para Alerta, `danger`/vermelho para Crítico e `secondary`/cinza para Nunca acessou).
  - Ícones decorativos marcados com `aria-hidden="true"`, links e abas navegáveis por teclado e contraste mínimo de 4.5:1 preservado.

---

## 9. Internacionalização — lista inicial de strings

| Chave | EN | PT-BR |
|---|---|---|
| `alertdays` | "Alert threshold (days)" | "Limite de Alerta (dias)" |
| `alertdays_help` | "Minimum number of days without course access to classify a student in the Alert range." | "Número mínimo de dias sem acesso ao curso para classificar um estudante na faixa de Alerta." |
| `backtocourse` | "Back to course" | "Voltar ao curso" |
| `col_daysinactive` | "Days inactive" | "Dias sem acesso" |
| `col_email` | "Email address" | "Endereço de e-mail" |
| `col_fullname` | "Full name" | "Nome completo" |
| `criticaldays` | "Critical threshold (days)" | "Limite Crítico (dias)" |
| `criticaldays_help` | "Minimum number of days without course access to classify a student in the Critical range." | "Número mínimo de dias sem acesso ao curso para classificar um estudante na faixa Crítica." |
| `daysformat` | "{$a} days" | "{$a} dias" |
| `error_invalidrange` | "Invalid inactivity range selected." | "Faixa de inatividade inválida selecionada." |
| `error_thresholdorder` | "Thresholds must be positive integers in strictly ascending order: Warning < Alert < Critical." | "Os limites devem ser números inteiros positivos em ordem estritamente crescente: Atenção < Alerta < Crítico." |
| `inactivity:addinstance` | "Add a new Inactivity block" | "Adicionar um novo Bloco de inatividade" |
| `inactivity:myaddinstance` | "Add a new Inactivity block to Dashboard" | "Adicionar um novo Bloco de inatividade ao Painel" |
| `inactivity:view` | "View student inactivity data" | "Visualizar dados de inatividade dos estudantes" |
| `neveraccessed` | "Never accessed" | "Nunca acessou" |
| `nostudentsinrange` | "No students in this range." | "Nenhum estudante nesta faixa." |
| `pluginname` | "Inactivity block" | "Bloco de inatividade" |
| `privacy:metadata` | "The Inactivity block only displays existing course access data and does not store any personal data." | "O Bloco de inatividade apenas exibe dados existentes de acesso ao curso e não armazena nenhum dado pessoal." |
| `range_alert` | "Alert" | "Alerta" |
| `range_critical` | "Critical" | "Crítico" |
| `range_never` | "Never accessed" | "Nunca acessou" |
| `range_warning` | "Warning" | "Atenção" |
| `viewdetails` | "View details" | "Ver detalhes" |
| `warningdays` | "Warning threshold (days)" | "Limite de Atenção (dias)" |
| `warningdays_help` | "Minimum number of days without course access to classify a student in the Warning range." | "Número mínimo de dias sem acesso ao curso para classificar um estudante na faixa de Atenção." |

---

## 10. Bibliotecas de Terceiros (opcional)

Não se aplica — o plugin não empacota bibliotecas JavaScript ou CSS de terceiros, utilizando exclusivamente os componentes nativos e o Bootstrap fornecidos pelo core do Moodle.

---

## 11. Dependências e Integrações Nativas

- **Dependências soft:** Nenhuma. O plugin é autocontido e não depende de outros blocos, módulos ou relatórios externos.
- **APIs do core usadas:**
  - **DML (`$DB`):** Leitura de registros na tabela `{user_lastaccess}` para cálculo de inatividade.
  - **Enrollment API (`get_enrolled_users`):** Listagem de estudantes com inscrição ativa no curso.
  - **Access / Capabilities (`require_capability`, `has_capability`):** Controle de visibilidade e permissão de configuração da instância.
  - **Output / Mustache API (`\plugin_renderer_base`, `\renderable`, `\templatable`):** Renderização estruturada do painel lateral e da tabela de detalhamento.
  - **Form API (`\block_edit_form`):** Configuração e validação dos limites de dias por instância do bloco.
  - **Privacy API (`\core_privacy\local\metadata\null_provider`):** Declaração de ausência de persistência própria de dados pessoais.

---

## 12. Privacidade — Mapa de Dados Pessoais

Não se aplica o mapeamento de tabelas próprias — o plugin implementa `\core_privacy\local\metadata\null_provider`, pois apenas lê e exibe em tempo real os dados de último acesso já armazenados pelo core do Moodle (`{user_lastaccess}` e `{user}`), sem gravar dados pessoais em tabelas próprias ou preferências de usuário.

---

## 13. Checklist de Segurança e Boas Práticas

- [ ] Sem `$DB` dentro de loop (N+1) — consulta única em lote na `{user_lastaccess}` por `courseid`. - [ ] Query por ID externo (`courseid`, `instanceid`) inclui validação de contexto e capability (`require_login($course)` e `require_capability('block/inactivity:view', $context)`). - [ ] Sem `echo $var` — uso exclusivo de Mustache (`{{valor}}`), `s()`, `format_string()`.
- [ ] Nomes de estudantes passados ao Mustache em texto plano seguro (sem double-escaping de `&` ou `>`).
- [ ] SQL apenas com placeholders nomeados (`:courseid`) ou posicionais (`?`).
- [ ] pt-BR: uso estrito de "estudante", nunca "aluno". Chaves de lang em ordem alfabética estrita e em sincronia entre `en` e `pt_br`.
- [ ] Nenhuma linha de PHP > 132 chars (exceto valores em `/lang`).
- [ ] Privacy Provider (`null_provider`) implementado e testado.
- [ ] Sem arquivos JS em `amd/` na V1 (navegação via HTTP padrão e formulários nativos).
- [ ] Constante/função mais nova que o Moodle mínimo suportado protegida com `defined()` / `function_exists()`, nunca por checagem de versão hardcoded.

---

## 14. Plano de Testes

> **Arquitetura testável:** `block_inactivity.php`, `edit_form.php` e `view.php` mantidos como camada fina de orquestração e renderização, delegando toda a regra de negócio para `classes/local/inactivity_analyzer.php`.

- **PHPUnit (foco exclusivo da V1 — Behat fora do escopo inicial):**
  - `tests/local/inactivity_analyzer_test.php`:
    - Classificação correta nas 4 faixas (`warning`, `alert`, `critical`, `never`) sob limites padrão (`7`, `15`, `30`) e limites customizados.
    - Casos de borda exatos nos limiares (ex.: `6` dias = ativo; `7` dias = Atenção; `14` dias = Atenção; `15` dias = Alerta; `29` dias = Alerta; `30` dias = Crítico).
    - Exclusão automática de docentes, tutores, gestores e inscrições suspensas.
    - Ordenação decrescente por tempo de inatividade (`timeaccess ASC`) na listagem detalhada.
  - `tests/privacy_provider_test.php`:
    - Validação de conformidade do `\block_inactivity\privacy\provider` implementando `null_provider`.

---

## 15. Critérios de Aceite

| ID | Critério | Status |
|---|---|---|
| CA01 | Usuário sem a capability `block/inactivity:view` (como estudantes) não vê o bloco na barra lateral nem acessa `view.php` via URL direta. | ❌ |
| CA02 | O painel lateral agrupa e contabiliza corretamente os estudantes nas 4 faixas sob os limites padrão (7, 15 e 30 dias) e limites personalizados. | ❌ |
| CA03 | O formulário `edit_form.php` rejeita limites inválidos (valores ≤ 0 ou fora da ordem `Atenção < Alerta < Crítico`). | ❌ |
| CA04 | Ao clicar em uma faixa, `view.php` exibe nome, e-mail e dias sem acesso ordenados do maior tempo de ausência para o menor (ou mensagem amigável se vazia). | ❌ |
| CA05 | Nenhuma string visível hardcoded — todas carregadas via `get_string()` em `en` e `pt_br` sincronizados. | ❌ |
| CA06 | Passa no `moodle-plugin-ci`, `moodle-scope-audit blocks/inactivity` e `moodle-phpunit blocks/inactivity` sem erros. | ❌ |
| CA07 | Privacy API (`null_provider`) validada via PHPUnit. | ❌ |

---

## 16. Roteiro de Implementação (Ordem de Construção)

| Fase | Arquivos | Definition of Done | Status |
|:--:|:--|:--|:--:|
| **1: Core e lógica de domínio** | `.github/workflows/ci.yml`, `.gitattributes`, `version.php`, `db/access.php`, `db/upgrade.php`, `lang/en/block_inactivity.php`, `lang/pt_br/block_inactivity.php`, `classes/local/inactivity_analyzer.php`, `tests/local/inactivity_analyzer_test.php` | Capabilities registradas, strings sincronizadas em ordem alfabética e PHPUnit da lógica de classificação passando 100% | ❌ |
| **2: Bloco, formulário e templates** | `block_inactivity.php`, `edit_form.php`, `view.php`, `classes/output/renderer.php`, `classes/output/summary_block.php`, `classes/output/detail_page.php`, `templates/summary.mustache`, `templates/detail_table.mustache`, `styles.css`, `pix/icon.svg` | Bloco instalado no curso, configuração de limites validada ao vivo e navegação entre faixas e `view.php` funcional | ❌ |
| **3: Privacidade e testes** | `classes/privacy/provider.php`, `tests/privacy_provider_test.php` | `null_provider` implementado e suíte completa `moodle-phpunit blocks/inactivity` verde | ❌ |
| **4: Homologação e documentação** | `CHANGES.md`, `README.md`, `SCOPE.md` | `moodle-scope-audit blocks/inactivity` sem pendências, `moodle-plugin-ci` local verde e documentação concluída | ❌ |

---

## 17. Decisões de Arquitetura e Trade-offs

| Decisão | Justificativa / compromisso |
|:--|:--|
| **Cálculo sob demanda na leitura vs. Cron/Cache** | Realizar o cálculo em tempo real via consulta em lote na `{user_lastaccess}` ao carregar o bloco evita a complexidade de *Scheduled Tasks* (`db/tasks.php`) e tabelas de cache, mantendo os dados sempre atualizados. Compromisso: adequado para turmas típicas (dezenas a poucas centenas de estudantes), mas não escalaria para relatórios institucionais com milhares de usuários simultâneos. |
| **Configuração por instância (`configdata`) vs. Tabela própria no banco** | Armazenar `warningdays`, `alertdays` e `criticaldays` na configuração nativa da instância do bloco (`mdl_block_instances.configdata`) elimina a necessidade de `db/install.xml`, scripts de upgrade de schema e rotinas customizadas de limpeza/backup. Compromisso: as configurações ficam atreladas à instância específica do bloco naquela turma. |
| **Navegação HTTP padrão (`view.php`) vs. Modal AJAX / AMD** | Utilizar links diretos para `view.php` com templates Mustache evita a manutenção de código JavaScript AMD, build via Grunt e endpoints de Web Services (`db/services.php`), reduzindo a superfície de bugs na V1. Compromisso: exige carregamento de página ao inspecionar os detalhes de uma faixa. |

---

## 18. Histórico do Documento

| Data | Versão doc | Alteração |
|---|---|---|
| 07/12/2026 | 1.0 | Escopo inicial completo da V1 do `block_inactivity`. |
