# Источники к текстам о качественной поставке

Это справочник. Здесь собраны источники, на которые опираются тексты папки `docs/quality/`. Они вынесены из самих текстов, чтобы те были короче.

**Как устроен файл.** На каждый текст отведён свой раздел, внутри него источники сгруппированы по темам этого текста. Один источник может встречаться в нескольких разделах: списки не сводились, чтобы было видно, на что опирается каждый текст.

**Разделы.**

- [Подход к качественной поставке: как писать верно без возврата к человеку](../00-quality-delivery-approach.md)
- [Как писать требования и спецификации вместе с агентом](../03-quality-delivery-requirements.md)
- [Как работать с OpenSpec: устройство, настройка и примеры](../04-quality-delivery-openspec.md)
- [Как прорабатывать архитектуру и структуру кода вместе с агентом](../05-quality-delivery-design.md)
- [Как писать код вместе с агентом](../06-quality-delivery-development.md) — источников пока нет
- [Как обеспечивать безопасность при разработке с агентом](../12-quality-delivery-security.md) — источников пока нет
- [Справочник архитектур и приёмов](architecture-catalog.md)
- [Справочник: встроенное качество, поток работы и улучшение процесса](flow-and-improvement.md)
- [С какими проблемами сталкиваются в коде, написанном агентом](agent-code-problems.md)
- [Справочник запахов кода и того, чем их заменять](code-smells.md)
- [Справочник средств, которые ведут агента к сопровождаемому коду](agent-coding-means.md)
- [С какими проблемами сталкиваются в требованиях и спецификациях](requirements/requirements-problems.md)
- [Справочник терминов о тестах и проверках тестов](testing/testing-terms.md)
- [Справочник приёмов проектирования тестов по спецификации](testing/test-design-techniques.md)
- [Справочник приёмов написания модульных тестов](testing/unit-test-patterns.md)
- [Справочник о быстрой обратной связи от проверок](testing/fast-feedback.md)
- [Инструменты для работы с требованиями](../tools/README.md)

---

## Подход к качественной поставке: как писать верно без возврата к человеку

Текст: [00-quality-delivery-approach.md](../00-quality-delivery-approach.md).

**Работа с агентами**
- [Бёкелер, Harness engineering for coding agent users](https://martinfowler.com/articles/harness-engineering.html)
- [OpenAI, Harness engineering](https://openai.com/index/harness-engineering/)
- [Stripe, Minions, часть 2](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2)
- [Anthropic, Claude Code best practices](https://code.claude.com/docs/en/best-practices)
- [Anthropic, Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)
- [Anthropic, Effective context engineering](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- [Anthropic, Harness design for long-running apps](https://www.anthropic.com/engineering/harness-design-long-running-apps)
- [Ponytail, SKILL.md](https://raw.githubusercontent.com/DietrichGebert/ponytail/master/skills/ponytail/SKILL.md)

**Спецификации, сценарии, тесты**
- [OpenSpec](https://github.com/Fission-AI/OpenSpec)
- [BDD и SDD с OpenSpec](https://intent-driven.dev/blog/2026/07/17/behavior-driven-development-sdd-openspec/)
- [TDD inside the agent loop](https://martinfowler.com/articles/exploring-gen-ai/tdd-in-the-agent-loop.html)
- [Nagappan и др., TDD в Microsoft и IBM](https://doi.org/10.1007/s10664-008-9062-z)
- [Test-Driven Development for Code Generation](https://arxiv.org/abs/2402.13521v2)
- [Practical Mutation Testing at Scale](https://arxiv.org/abs/2102.11378v2)

**Предметная модель**
- [DDD starter modelling process](https://github.com/ddd-crew/ddd-starter-modelling-process)
- [Bounded Context Canvas](https://github.com/ddd-crew/bounded-context-canvas)
- [Context mapping](https://github.com/ddd-crew/context-mapping)
- [Фаулер, Ubiquitous Language](https://martinfowler.com/bliki/UbiquitousLanguage.html)
- [Фаулер, Bounded Context](https://martinfowler.com/bliki/BoundedContext.html)

**Архитектура**
- [Architecture for AI Agents: Which Patterns Actually Work?](https://codemyspec.com/blog/agentic-architecture)
- [Skeleton architecture, InfoQ](https://infoq.com/articles/skeleton-architecture/)
- [Can AI Agents Generate Microservices?](https://arxiv.org/abs/2603.09004)
- [Shopify, A Packwerk Retrospective](https://shopify.engineering/a-packwerk-retrospective)
- [Segment, Goodbye Microservices](https://www.twilio.com/en-us/blog/developers/best-practices/goodbye-microservices/)
- [Patterns for trusted base, MIT](https://dspace.mit.edu/bitstream/1721.1/86918/1/Jackson_Patterns%20for.pdf)
- [microservices.io, Transactional outbox](https://microservices.io/patterns/data/transactional-outbox)
- [AWS, Timeouts, retries and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter)
- [Azure, Cloud Design Patterns](https://learn.microsoft.com/en-ca/azure/architecture/patterns)
- [Event Sourcing is Hard](https://chriskiehl.com/article/event-sourcing-is-hard)

**Выборочный прогон и границы**
- [Stripe, Selective Test Execution](https://stripe.dev/blog/selective-test-execution-at-stripe-fast-ci-for-a-50m-line-ruby-monorepo)
- [Anthropic, test impact analysis](https://claude.com/blog/agentic-coding-is-straining-ci-heres-how-we-scaled-test-impact-analysis-at-anthropic)
- [The Rise of Test Impact Analysis](https://martinfowler.com/articles/rise-test-impact-analysis.html)
- [Pact, Convince me](https://docs.pact.io/faq/convinceme)

**Подгонка под проверку, лишний код и лишние тесты**
- [ImpossibleBench](https://arxiv.org/abs/2510.20270)
- [SpecBench](https://arxiv.org/pdf/2605.21384)
- [Building to the Test](https://arxiv.org/pdf/2606.28430)
- [Specification Satisficing in Coding Agents](https://arxiv.org/pdf/2611.16289)
- [SlopCodeBench](https://arxiv.org/abs/2603.24755)
- [AI-Generated Smells](https://arxiv.org/html/2605.02741v1)
- [Mutation-Guided LLM-based Test Generation at Meta](https://arxiv.org/abs/2501.12862)
- [Test Smells in LLM-Generated Unit Tests](https://arxiv.org/abs/2410.10628)
- [Google, Test Behaviors, Not Methods](https://testing.googleblog.com/2014/04/testing-on-toilet-test-behaviors-not.html)
- [Google, Code Coverage Best Practices](https://testing.googleblog.com/2020/08/code-coverage-best-practices.html)
- [Kent Beck, Composable Tests](https://newsletter.kentbeck.com/p/composable-tests)

**Значения, параметры и вызовы библиотек**
- [Make hard-coding your default choice](https://enterprisecraftsmanship.com/posts/make-hard-coding-your-default-choice/)
- [ESLint, no-magic-numbers](https://eslint.org/docs/rules/no-magic-numbers)
- [ESLint, max-params](https://eslint.org/docs/rules/max-params)
- [Pylint, too-many-positional-arguments](https://pylint.readthedocs.io/en/v3.3.9/user_guide/messages/refactor/too-many-positional-arguments.html)
- [Refactoring Guru, Long Parameter List](https://refactoring.guru/smells/long-parameter-list)
- [thoughtbot, Long Parameter List](https://thoughtbot.com/ruby-science/long-parameter-list.html)
- [Tornhill, Refactoring Control Coupling](https://adamtornhill.substack.com/p/hidden-design-decisions-refactoring)
- [LLMs Meet Library Evolution](https://arxiv.org/abs/2406.09834v3)

**Автоматы состояний**
- [Stately, Why state machines](https://stately.ai/docs/xstate/v6/why-state-machines)
- [Designing with types: representing states](https://fsharpforfunandprofit.com/posts/designing-with-types-representing-states/)
- [Hypothesis, Stateful testing](https://hypothesis.readthedocs.io/en/latest/_sources/stateful.rst.txt)
- [Red Gate, State transition constraints](https://www.red-gate.com/simple-talk/databases/theory-and-design/state-transition-constraints-2/)

---

## Как писать требования и спецификации вместе с агентом

Тексты: [03-quality-delivery-requirements.md](../03-quality-delivery-requirements.md) и находки к нему, [requirements-findings.md](requirements/requirements-findings.md).

Источники по OpenSpec перечислены в разделе о работе с OpenSpec ниже.

**Зачем нужна спецификация**
- [ISO/IEC/IEEE 29148:2018, предпросмотр](https://cdn.standards.iteh.ai/samples/72089/62bb2ea1ef8b4f33a80d984f826267c1/ISO-IEC-IEEE-29148-2018.pdf)
- [Brooks, No Silver Bullet](https://worrydream.com/refs/Brooks_1986_-_No_Silver_Bullet.pdf)
- [Parnas, Clements: A Rational Design Process: How and Why to Fake It](https://userweb.cs.txstate.edu/~rp31/papers/Fake_it.pdf)
- [Meyer, On Formalism in Specifications](https://se.inf.ethz.ch/~meyer/publications/ieee/formalism.pdf)
- [Spolsky, Painless Functional Specifications](https://www.joelonsoftware.com/2000/10/02/painless-functional-specifications-part-1-why-bother/)
- [Ambig-SWE](https://arxiv.org/abs/2502.13069)
- [ImpossibleBench](https://arxiv.org/abs/2510.20270)
- [Evaluating AGENTS.md](https://arxiv.org/abs/2602.11988)
- [Claude Code: best practices](https://code.claude.com/docs/en/best-practices)
- [Marmelab: Spec-Driven Development: The Waterfall Strikes Back](https://marmelab.com/blog/2025/11/12/spec-driven-development-waterfall-strikes-back.html)

**Требования и спецификация среди других документов**
- [Böckeler: SDD, три инструмента](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html)
- [spec-kit](https://github.com/github/spec-kit/blob/main/spec-driven.md)
- [Kiro: specs](https://kiro.dev/docs/specs/)
- [BMAD](https://docs.bmad-method.org/)
- [ai-dev-tasks](https://github.com/snarktank/ai-dev-tasks)
- [Thoughtworks Radar: spec-driven development](https://www.thoughtworks.com/radar/techniques/spec-driven-development)
- [Scott Logic: spec-kit на практике](https://blog.scottlogic.com/2025/11/26/putting-spec-kit-through-its-paces-radical-idea-or-reinvented-waterfall.html)
- [InfoQ: When Spec-Driven Development Pays Off](https://www.infoq.com/articles/when-spec-driven-development-pays-off/)
- [Исследование применения SDD](https://arxiv.org/abs/2608.25202)
- [ESEM 2026: качество спецификации и дефекты](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.ESEM.2026.84)
- [Product requirements document](https://en.wikipedia.org/wiki/Product_requirements_document)
- [Cagan, Revisiting the Product Spec](https://www.svpg.com/revisiting-the-product-spec/)
- [Nygard, Documenting Architecture Decisions](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)
- [MADR](https://adr.github.io/madr/)
- [AWS: процесс ADR](https://docs.aws.amazon.com/prescriptive-guidance/latest/architectural-decision-records/adr-process.html)
- [O'Reilly: Coding Agents Love Decision Records](https://www.oreilly.com/radar/coding-agents-love-decision-records/)
- [Amplitude: North Star metric](https://amplitude.com/blog/product-north-star-metric)
- [Working Backwards: PR/FAQ](https://workingbackwards.com/resources/working-backwards-pr-faq/)
- [Shape Up: Write the Pitch](https://basecamp.com/shapeup/1.5-chapter-06)
- [Design Docs at Google](https://www.industrialempathy.com/posts/design-docs-at-google/)
- [Rust RFC, шаблон](https://github.com/rust-lang/rfcs/blob/master/0000-template.md)
- [Readme Driven Development](https://tom.preston-werner.com/2010/08/23/readme-driven-development.html)

**Документ-ориентир, PRD и сокращения**
- [Cagan, Product Vision FAQ](https://www.svpg.com/product-vision-faq/)
- [Larson, Engineering strategy](https://lethain.com/engineering-strategy/)
- [LeadDev: техническое видение](https://leaddev.com/technical-direction/clear-technical-vision-is-the-key-for-aligned-growth)
- [Amplitude: North Star](https://amplitude.com/blog/product-north-star-metric)
- [Руководство по документу North Star](https://hanfour.github.io/pm-workspace-kit/docs/guides/authoring-north-star)
- [crystl: NORTH-STAR.md](https://crystl.dev/docs/north-star.md)
- [Kiro: steering](https://kiro.dev/docs/steering/)
- [Product requirements document](https://en.wikipedia.org/wiki/Product_requirements_document)
- [Atlassian: шаблон PRD](https://www.atlassian.com/software/confluence/templates/product-requirements)
- [ai-dev-tasks: create-prd](https://github.com/snarktank/ai-dev-tasks/blob/main/create-prd.md)
- [PRD, MRD, BRD и соседние документы](https://clickhelp.com/clickhelp-technical-writing-blog/prd-vs-mrd-brd-tech-spec-and-user-stories-whats-the-difference/)
- [Nygard, Documenting Architecture Decisions](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)
- [MADR](https://adr.github.io/madr/)
- [RFC 8700](https://www.rfc-editor.org/rfc/rfc8700.html)
- [EARS](https://alistairmavin.com/ears/)
- [Wake, INVEST](https://xp123.com/invest-in-good-stories-and-smart-tasks/)
- [North, Introducing BDD](https://dannorth.net/blog/introducing-bdd/)

**Общие практики написания требований**
- [Naming the Pain in Requirements Engineering](https://arxiv.org/abs/1611.10288)
- [Wiegers, 10 Requirements Traps to Avoid](https://www.cs.hmc.edu/~markk/SWE_copies/reqtraps.html)
- [ISO/IEC/IEEE 29148:2018, предпросмотр](https://www.vde-verlag.de/iec-normen/preview-pdf/info_isoiecieee29148{ed2.0}en.pdf)
- [INCOSE Guide to Writing Requirements, сводный лист](https://www.incose.org/docs/default-source/working-groups/requirements-wg/guidetowritingrequirements/incose_rwg_gtwr_v4_summary_sheet.pdf)
- [Easy Approach to Requirements Syntax](https://en.wikipedia.org/wiki/Easy_Approach_to_Requirements_Syntax)
- [Volere: атомарные требования](https://www.cse.chalmers.se/~feldt/courses/reqeng/robertson_on_atomic_requirements_in_volere.pdf)
- [Gilb, How to Quantify Quality](https://accu.org/journals/overload/13/70/gilb_299)
- BABOK v3, русский перевод: разделы 2.3 (схема классификации требований), 4.3 (подтверждение результатов выявления), 5.1 (трассировка), 5.2 (поддержание требований), 5.4 (оценка изменений), 7.2 (верификация), 7.3 (валидация), 10.9 (анализ бизнес-правил), 10.26 (отслеживание вопросов), 10.30 (анализ нефункциональных требований), 10.40 (анализ корневых причин), 10.41 (моделирование границ)
- [BABOK: Verify Requirements, учебное руководство](https://open-exam-prep.com/study-guides/cbap/requirements-analysis-and-design-definition/verify-requirements)
- [IIBA: виды требований](https://www.iiba.org/contentassets/38e412c7b77d456297d953de5bf5ca61/requirement-types-infograph.pdf)
- [Rapid quality assurance with Requirements Smells](https://arxiv.org/abs/1611.08847)
- [Specification by example](https://www.wikipedia.org/wiki/Specification_by_example)
- [Introducing Example Mapping](https://cucumber.io/blog/example-mapping-introduction)
- [How to write a good spec for AI agents](https://addyosmani.com/blog/good-spec/)
- [Spec-Driven Development: From Code to Contract](https://arxiv.org/html/2602.00180)
- [Ambig-SWE](https://arxiv.org/html/2502.13069v3)
- [The Leprechauns of Software Engineering](https://leanpub.com/leprechauns)
- [Are Delayed Issues Harder to Resolve?](https://ar5iv.arxiv.org/html/1609.04886)

**Практики agile**
- [Principles behind the Agile Manifesto](https://agilemanifesto.org/principles)
- [The 2020 Scrum Guide](https://www.scrumguides.org/scrum-guide.html)
- [Agile Alliance: Definition of Ready](https://www.agilealliance.org/glossary/definition-of-ready/)
- [Microsoft Engineering Playbook: Definition of Ready](https://microsoft.github.io/code-with-engineering-playbook/agile-development/team-agreements/definition-of-ready/)
- [Atlassian: Definition of Ready](https://www.atlassian.com/agile/project-management/definition-of-ready)
- [Scrum.org: Why isn't Definition of Ready described in the Scrum Guide](https://www.scrum.org/resources/blog/why-isnt-definition-ready-described-scrum-guide)
- [Scrum Alliance: Pros and cons of a Definition of Ready](https://resources.scrumalliance.org/Article/pros-cons-definition-ready)
- [Mountain Goat Software: The dangers of a Definition of Ready](https://mountaingoatsoftware.com/blog/the-dangers-of-a-definition-of-ready)
- [GitLab Handbook: Good User Stories](https://handbook.gitlab.com/handbook/customer-experience/professional-services-engineering/professional-services-delivery-methodology/good-user-stories/)
- [NN/g: User Story Mapping](https://www.nngroup.com/articles/user-story-mapping/)
- [Improving agile requirements: the Quality User Story framework and tool](https://link.springer.com/article/10.1007/s00766-016-0250-x)

**Зависимости между требованиями и изменениями**
- BABOK v3, русский перевод: разделы 5.1 (трассировка требований) и 5.3 (приоритизация требований)
- [Carlshamre и др.: An industrial survey of requirements interdependencies in software product release planning](https://csdl.computer.org/comp/proceedings/re/2001/1125/00/11250084abs.htm)
- [Обзор видов зависимостей между требованиями, Maynooth University](https://mural.maynoothuniversity.ie/16025/1/MH_identifying.pdf)
- [Scrum Alliance: Splitting User Stories](https://scrumalliance.org/agile-resources/select-repost-splitting-user-stories)
- [Tackling Dependencies in User Stories](https://medium.com/agileinsider/tackling-dependencies-in-user-stories-challenges-and-techniques-9f33f2593894)
- [Beads, трекер задач для агентов](https://github.com/steveyegge/beads)
- [Thoughtworks Technology Radar: Beads](https://www.thoughtworks.com/en-ca/radar/tools/beads)
- [Fuchsia: dependent changes](https://fuchsia.googlesource.com/fuchsia/+show/HEAD/docs/development/source_code/dependent_changes.md)
- [Коммит OpenSpec с полями parent и dependsOn](https://github.zerozr99.workers.dev/Fission-AI/OpenSpec/commit/be6659cd39f7fd093e729323d6019a705ff2ee29)

**Маркер требования в коде и точка входа**
- [OpenFastTrace, руководство пользователя](https://github.com/itsallcode/openfasttrace/blob/main/doc/user_guide.md)
- [Eclipse S-CORE: Traceability Tooling](https://eclipse-score.github.io/score/main/contribute/development/traceability_tooling.html)
- [X-as-Code (Sphinx-needs): трассировка кода](https://x-as-code.useblocks.com/how-to-guides/trace-code/index.html)
- [StrictDoc, PR 1972: метки в исходном коде](https://github.com/strictdoc-project/strictdoc/pull/1972/files)
- [ReqToCode, arXiv 2603.13999](https://arxiv.org/abs/2603.13999)
- [9.6 Million Links in Source Code Comments: Purpose, Evolution, and Decay, arXiv 1901.07440](https://arxiv.org/pdf/1901.07440)
- [Hexagonal architecture, Википедия](https://en.wikipedia.org/wiki/Hexagonal_architecture_(software))
- [J. M. Garrido de Paz: Hexagonal Architecture](https://jmgarridopaz.github.io/content/hexagonalarchitecture)

**Приёмы DDD**
- [Fowler, Bounded Context](https://martinfowler.com/bliki/BoundedContext.html)
- [Open Group: DDD Strategic Patterns](https://pubs.opengroup.org/architecture/o-aa-standard/DDD-strategic-patterns.html)
- [InfoQ: Strategic Domain Driven Design with Context Mapping](https://www.infoq.com/articles/ddd-contextmapping)
- [Event storming](https://en.wikipedia.org/wiki/Event_storming)
- [Domain Storytelling, книга](https://www.oreilly.com/library/view/domain-storytelling-a/9780137458974/)
- [Automating Domain-Driven Design: Experience with a Prompting Framework](https://arxiv.org/abs/2603.26244)
- [Domain-Driven Design in Software Development: A Systematic Literature Review](https://arxiv.org/abs/2310.01905v4)

**Нужна ли изменению дельта**
- OpenSpec 2.3.0: `schemas/spec-driven/schema.yaml` и `schemas/spec-driven/templates/proposal.md`, правило о `skip_specs`
- [OpenSpec 0.9.0, шаблон указаний агенту: когда предложение не нужно](https://cdn.jsdelivr.net/npm/@fission-ai/openspec@0.9.0/dist/core/templates/agents-template.js)
- [OpenSpec: метаданные изменения](https://openspec.dev/docs/configuration/change-metadata)

**Объём спецификаций**
- [Scott Logic: spec-kit на практике](https://blog.scottlogic.com/2025/11/26/putting-spec-kit-through-its-paces-radical-idea-or-reinvented-waterfall.html)
- [spec-kit: issue 1174](https://github.com/github/spec-kit/issues/1174)
- [OpenSpec: issue 2215](https://github.com/Fission-AI/OpenSpec/issues/2215)
- [Evaluating AGENTS.md](https://arxiv.org/html/2602.11988)
- [IFScale: сколько указаний соблюдает модель](https://arxiv.org/abs/2507.11538)
- [Chroma: Context Rot](https://research.trychroma.com/context-rot)
- [Недосказанные запросы](https://arxiv.org/abs/2505.13360v1)
- [Kiro: Quick Spec](https://kiro.dev/docs/specs/quick-spec/)
- [BMAD: Quick Flow](https://docs.bmad-method.org/explanation/quick-flow)
- [Google: Small CLs](https://google.github.io/eng-practices/review/developer/small-cls.html)
- [SmartBear: best practices for peer code review](https://smartbear.com/learn/code-review/best-practices-for-peer-code-review/)
- [Claude Code: memory](https://code.claude.com/docs/en/memory)
- [Ambler: Agile documentation](https://agilemodeling.com/essays/agileDocumentationBestPractices.htm)
- [Wirfs-Brock: Barely good enough doesn't cut it](https://wirfs-brock.com/blog/2006/09/29/barely-good-enough-doesnt-cut-it)
- [Constrained Chain-of-Thought](https://arxiv.org/abs/2407.19825)
- [Chain of Density](https://arxiv.org/abs/2309.04269)

**Разрешающий агент вместо вызова человека**
- [Claude Code auto mode](https://www.anthropic.com/engineering/claude-code-auto-mode)
- [Measuring agent autonomy](https://www.anthropic.com/research/measuring-agent-autonomy)
- [spec-kit: specify](https://raw.githubusercontent.com/github/spec-kit/main/templates/commands/specify.md)
- [spec-kit: clarify](https://raw.githubusercontent.com/github/spec-kit/main/templates/commands/clarify.md)
- [Decision Ledger](https://mcpmarket.com/tools/skills/decision-ledger-1)
- [Agent-safe DevOps: LOG / REVIEW / BLOCK](https://dev.to/tamizuddin/agent-safe-devops-building-human-in-the-loop-gates-for-autonomous-ai-coding-pipelines-39oo)
- [Stack Overflow Blog: an operating system for coding agents, part 6](https://stackoverflow.blog/2026/10/07/part-6-an-operating-system-for-coding-agents-the-disciplined-build/)
- [Devin 2.1](https://cognition.ai/blog/devin-2-1)
- [Fowler, Ship / Show / Ask](https://martinfowler.com/articles/ship-show-ask.html)
- [Andon cord: stop-the-line myth](https://www.leanblog.org/2026/06/andon-cord-stop-the-line-myth/)
- [Ambig-SWE](https://arxiv.org/abs/2502.13069)
- [Correlated errors in large language models](https://arxiv.org/abs/2506.07962)
- [Работа о нагрузке на ревьюера](https://arxiv.org/abs/2606.08919)
- [Траектории агента как свидетельство](https://arxiv.org/abs/2611.22323)
- [LangChain: ambient agents](https://www.langchain.com/blog/introducing-ambient-agents)
- [Levels of Autonomy for AI Agents](https://knightcolumbia.org/research/levels-of-autonomy-for-ai-agents)
- [Спор агентов и смещение](https://arxiv.org/abs/2505.19477)
- [ClarEval](https://arxiv.org/abs/2603.00187)

---

## Как работать с OpenSpec: устройство, настройка и примеры

Текст: [04-quality-delivery-openspec.md](../04-quality-delivery-openspec.md).

**OpenSpec**
- [Репозиторий OpenSpec](https://github.com/Fission-AI/OpenSpec)
- Схема по умолчанию: `schemas/spec-driven/schema.yaml` и шаблоны рядом с ней
- Тексты навыков: `skills/openspec-*/SKILL.md`
- Набор навыков по умолчанию: `src/core/profiles.ts`
- Правила проверки формы: `src/core/validation/constants.ts`, `src/core/validation/validator.ts`
- Подсчёт текста требования: `src/core/parsers/requirement-text.ts`
- Что отдаёт программа агенту: `docs/agent-contract.md`

**Как настраивают OpenSpec**
- OpenSpec: `docs-lab/customize/`, `src/core/lifecycle.ts`, `openspec/specs/lifecycle-actions/spec.md`
- [OpenSpec: страница сообщества](https://openspec.dev/docs/community)
- [OpenSpec: PR 2305, Lifecycle actions](https://github.com/Fission-AI/OpenSpec/pull/2305)
- [OpenSpec: PR 887](https://github.com/Fission-AI/OpenSpec/pull/887)
- [OpenSpec: issue 1910](https://github.com/Fission-AI/OpenSpec/issues/1910)
- [intent-driven: OpenSpec custom schemas](https://intent-driven.dev/blog/2026/02/12/openspec-custom-schemas/)
- [jikkujoyce/openspec-schemas, anvil](https://github.com/jikkujoyce/openspec-schemas/tree/main/schemas/anvil)
- [sh1ny/specwright](https://github.com/sh1ny/specwright/tree/main/schemas/specwright)
- [openspec-guard](https://github.com/guillaume-flambard/spec-guard)
- [spec-ctx](https://github.com/sonqh/spec-ctx)
- [codecicada/openspec-steward](https://github.com/codecicada/openspec-steward)
- [besthub: схема под TDD](https://besthub.dev/articles/embedding-superpowers-tdd-with-openspec-schema-3-injection-points-4-layers-half-effective-4e9cd535af89)

**Gherkin в Markdown и порождение feature-файлов**
- [Cucumber: Markdown with Gherkin](https://github.com/cucumber/gherkin/blob/main/MARKDOWN_WITH_GHERKIN.md)
- [Cucumber Gherkin: разбор Markdown, исходник](https://github.com/cucumber/gherkin/blob/main/javascript/src/GherkinInMarkdownTokenMatcher.ts)
- [cucumber-js: журнал изменений](https://github.com/cucumber/cucumber-js/blob/main/CHANGELOG.md)
- [Cucumber Gherkin: issue 766](https://github.com/cucumber/gherkin/issues/766)
- [quickpickle: issue 65](https://github.com/dnotes/quickpickle/issues/65)
- [playwright-bdd](https://github.com/vitalets/playwright-bdd)
- [vitest-cucumber](https://github.com/amiceli/vitest-cucumber)
- [OpenSpec: issue 508](https://github.com/Fission-AI/OpenSpec/issues/508)
- [OpenSpec: issue 987](https://github.com/Fission-AI/OpenSpec/issues/987)
- OpenSpec 2.3.0: `src/core/parsers/requirement-text.ts`, шаблоны `BOLD_TRIGGER_STEP` и `BARE_TRIGGER_STEP`

---

## Как прорабатывать архитектуру и структуру кода вместе с агентом

Текст: [05-quality-delivery-design.md](../05-quality-delivery-design.md).

- OpenSpec 2.3.0: `schemas/spec-driven/schema.yaml`, `schemas/spec-driven/templates/design.md`
- [Fowler, Bounded Context](https://martinfowler.com/bliki/BoundedContext.html)
- [Open Group: DDD Strategic Patterns](https://pubs.opengroup.org/architecture/o-aa-standard/DDD-strategic-patterns.html)
- [Automating Domain-Driven Design: Experience with a Prompting Framework](https://arxiv.org/abs/2603.26244)
- [Domain-Driven Design in Software Development: A Systematic Literature Review](https://arxiv.org/abs/2310.01905v4)
- [Spec-Driven Development: From Code to Contract](https://arxiv.org/html/2602.00180)
- [Naming the Pain in Requirements Engineering](https://arxiv.org/abs/1611.10288)

**Условия выхода из проработки архитектуры**
- [Zimmermann, A Definition of Done for Architectural Decision Making](https://ozimmer.ch/practices/2020/05/22/ADDefinitionOfDone.html)
- [Zimmermann, A Definition of Ready for Architectural Decisions](https://ozimmer.ch/practices/2023/12/01/ADDefinitionOfReady.html)
- [RUP, Lifecycle Architecture Milestone](https://home.iscte-iul.pt/~hro/RUPSmallProjects/core.base_rup/guidances/concepts/lifecycle_architecture_34313398.html)
- [Fairbanks, A Risk-Driven Model for Agile Software Architecture](https://www.methodsandtools.com/archive/agilearchi.html)
- [Pureur, Bittner, Enhancing Your "Definition of Done" Can Improve Your Minimum Viable Architecture](https://www.infoq.com/articles/definition-of-done-mva)
- Найдены, но не прочитаны: [Plannotator, Approve an AI coding plan before execution](https://docs.plannotator.ai/learn/code-context/approve-ai-coding-plan-before-execution), [SEI, ADD 3.0](https://sei.cmu.edu/library/add-30-rethinking-drivers-and-decisions-in-the-design-process/)

**Что известно про агентов и архитектуру**
- [AI-Generated Smells](https://arxiv.org/abs/2605.02741)
- [Architecture as Capability Equalizer for Coding Agents](https://arxiv.org/abs/2608.21747)
- [Formal Architecture Descriptors as Navigation Primitives for AI Coding Agents](https://arxiv.org/abs/2604.13108)
- [Agents Out of Bounds, GroundLM 2026](https://aclanthology.org/2026.groundlm-1.76.pdf) — не прочитана, известна по пересказу
- [LLM Consortium for Software Design Refinement](https://arxiv.org/abs/2606.01490)
- [A-SAW: The Agentic Software Architecture Workflow](https://arxiv.org/abs/2610.13647)
- [Using LLMs in Software Design: An Empirical Study of GitHub and A Practitioner Survey](https://arxiv.org/abs/2605.01392)
- [From Prompt to Process: сравнение каркасов разработки от спецификаций](https://arxiv.org/abs/2606.04967)
- [A Gated Spec-Driven Workflow: An Audit-Trail Study](https://arxiv.org/abs/2611.05094)
- [The Spec Growth Engine](https://arxiv.org/abs/2606.27045) — предложение без измерений

Работы arXiv прочитаны по аннотациям.

**Ограждения и обвязка**
- [Бёкелер, Harness engineering for coding agent users](https://www.martinfowler.com/articles/harness-engineering.html)
- [OpenAI, Harness engineering](https://openai.com/index/harness-engineering/)
- [Thoughtworks Technology Radar: GitHub Spec Kit](https://www.thoughtworks.com/en-au/radar/languages-and-frameworks/github-spec-kit) — известен по пересказу

**Новый, существующий и сгенерированный код**
- [Osmani, Brownfield Agentic Engineering](https://addyosmani.com/blog/brownfield-agentic-engineering/)
- [Sawinyh, Greenfield AI, Brownfield AI, and the Vibecode You Just Inherited](https://sawinyh.com/blog/greenfield-vs-brownfield-ai-codebases.md)
- [Legacy System Modernization with Coding Agents: A Case Study](https://arxiv.org/abs/2608.28972)
- [Safer Builders, Risky Maintainers: Breaking Changes in Human vs Agentic PRs](https://arxiv.org/abs/2603.27524)
- [AI-native delivery for software houses and agencies](https://developertoolkit.ai/en/strategy/services-firms.md) — материал поставщика

---

## Справочник архитектур и приёмов

Текст: [architecture-catalog.md](architecture-catalog.md). Большая часть справочника записана по памяти; здесь то, что было найдено поиском.

**Разбиение на части**
- [Parnas, On the Criteria To Be Used in Decomposing Systems into Modules](https://www.cse.sc.edu/~mgv/csce590f20/ParnasCriteria.pdf)
- [Разбор статьи Парнаса](https://blog.acolyer.org/2016/09/05/on-the-criteria-to-be-used-in-decomposing-systems-into-modules/)
- [Ousterhout, Modular Design, конспект лекции](https://web.stanford.edu/~ouster/cgi-bin/cs190-winter18/lecture.php%3Ftopic%3DmodularDesign)
- [Automating Domain-Driven Design: Experience with a Prompting Framework](https://arxiv.org/abs/2603.26244)

**Принципы**
- [SOLID, обзор](https://en.wikipedia.org/wiki/SOLID)
- [Martin, The Single Responsibility Principle](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html)
- [Open–closed principle, обзор](https://en.wikipedia.org/wiki/Open%E2%80%93closed_principle)
- [Liskov substitution principle, обзор](https://en.wikipedia.org/wiki/Liskov_substitution_principle)
- [Принципы пакетов Мартина, конспект курса](https://condor.depaul.edu/mwright1/se450/lectures/class-07-004.html) — вторичный источник, статьи Мартина не открылись
- [Don't repeat yourself, обзор](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself)
- [Orthogonality and the DRY Principle, интервью с Томасом и Хантом](https://www.artima.com/articles/orthogonality-and-the-dry-principle)
- [Metz, The Wrong Abstraction](https://sandimetz.com/blog/2016/1/20/the-wrong-abstraction)
- [Rule of three, обзор](https://en.wikipedia.org/wiki/Rule_of_three_(computer_programming))
- [KISS principle, обзор](https://en.wikipedia.org/wiki/KISS_principle)
- [Fowler, Yagni](https://martinfowler.com/bliki/Yagni.html)

**Устройство системы**
- [Thoughtworks, Modular monolith: a better way to build software](https://www.thoughtworks.com/en-us/insights/blog/microservices/modular-monolith-better-way-build-software)
- [InfoQ, In defense of the monolith](https://www.infoq.com/articles/monolith-defense-part-1)
- [Microservices vs Modular Monolith: a decision framework](https://dev.to/alaikrm/microservices-vs-modular-monolith-a-decision-framework-not-a-trend-follow-ja9)

**Устройство кода и агенты**
- [The Codebase Is the Prompt: Wolverine, Vertical Slices, and AI-Assisted Development](https://jeremydmiller.com/2026/06/04/the-codebase-is-the-prompt-wolverine-vertical-slices-and-ai-assisted-development/)
- [Architecture for AI Agents: Which Patterns Actually Work?](https://codemyspec.com/blog/agentic-architecture)

**Приложения с интерфейсом**
- [MVVM Revisited: Exploring Design Variants of the Model-View-ViewModel Pattern](https://arxiv.org/pdf/2504.18191)

**Библиотеки**
- [Effective Rust: Understand what semantic versioning promises](https://lurklurk.org/effective-rust/semver.html)
- [The Cutting Edge of Versioning](https://v5.chriskrycho.com/elsewhere/cutting-edge-of-versioning/)
- [GNOME: API Stability](https://developer.gnome.org/documentation/guidelines/maintainer/api-stability.html)
- [Kotlin API guidelines](https://kotlinlang.org/docs/_llms/api-guidelines-introduction.txt)
- [Safer Builders, Risky Maintainers: Breaking Changes in Human vs Agentic PRs](https://arxiv.org/abs/2603.27524)

**Приёмы проработки**
- [arc42 FAQ](https://faq.arc42.org/keywords/)
- [arc42 Quality Model](https://quality.arc42.org/)
- [Comparing software architecture documentation models](https://dev.to/adityasatrio/comparing-software-architecture-documentation-models-and-when-to-use-them-495n)
- [Бёкелер, Harness engineering: шаблон топологии с проверками](https://www.martinfowler.com/articles/harness-engineering.html)

**Разведение противоположных свойств**
- Источники перечислены ниже, в разделе «Инструменты для работы с требованиями», группа «АРИЗ».

**Архитектурные тесты**
- [InfoQ, Fitness functions for your architecture](https://www.infoq.com/articles/fitness-functions-architecture/)
- [Enforcing module boundaries with ArchUnit, Spring Modulith and dependency-cruiser](https://kindatechnical.com/software-architecture/enforcing-module-boundaries-with-archunit-spring-modulith-and-dependency-cruiser.html)
- [Architecture fitness functions](https://developertoolkit.ai/en/workflows/test/fitness-functions.md)

---

## Справочник: встроенное качество, поток работы и улучшение процесса

Текст: [flow-and-improvement.md](flow-and-improvement.md). Работы arXiv прочитаны по аннотациям.

**Агенты и поток работы**
- [Jansen, Revisiting the Toyota Production System in the Age of AI Coding Agents](https://www.lean.org/the-lean-post/articles/revisiting-the-toyota-production-system-in-the-age-of-ai-coding-agents/)
- [Yeret, AI Coding Made Code Review the Bottleneck](https://yuvalyeret.com/blog/ai-coding-made-code-review-the-bottleneck/)
- [AI Writes Faster Than Humans Can Review: A Longitudinal Study of an Enterprise 2x Mandate](https://arxiv.org/abs/2607.01904)
- [3100 Opinions on Code Review in an AI World](https://arxiv.org/abs/2607.07980)
- [DORA 2025, State of AI-assisted Software Development](https://dora.dev/dora-report-2025/)
- [Объявление об отчёте DORA 2025](https://cloud.google.com/blog/products/ai-machine-learning/announcing-the-2025-dora-report)

**Система Toyota и бережливое производство**
- [Toyota Production System](https://global.toyota/en/company/vision-and-philosophy/production-system/)
- [Autonomation, обзор](https://en.wikipedia.org/wiki/Autonomation)
- [Andon, обзор](https://en.wikipedia.org/wiki/Andon_(manufacturing))
- [Poka-yoke, обзор](https://en.wikipedia.org/wiki/Poka-yoke)
- [LEI: Standardized Work](https://www.lean.org/lexicon-terms/standardized-work/)
- [LEI: Kaizen](https://www.lean.org/lexicon-terms/kaizen/)
- [LEI: Inspection](https://www.lean.org/lexicon-terms/inspection/)
- [Lean software development, обзор](https://en.wikipedia.org/wiki/Lean_software_development)
- [Atwood, The Last Responsible Moment](https://blog.codinghorror.com/the-last-responsible-moment/)
- [Value-stream mapping, обзор](https://en.wikipedia.org/wiki/Value-stream_mapping)
- [Kanban (development), обзор](https://en.wikipedia.org/wiki/Kanban_(development))
- [Theory of constraints, обзор](https://en.wikipedia.org/wiki/Theory_of_constraints)

**Измерение и разброс**
- [Six Sigma, обзор](https://en.wikipedia.org/wiki/Six_Sigma)
- [DMAIC, обзор](https://en.wikipedia.org/wiki/DMAIC)
- [Common cause and special cause, обзор](https://en.wikipedia.org/wiki/Common_cause_and_special_cause_(statistics))
- [Control chart, обзор](https://en.wikipedia.org/wiki/Control_chart)
- [Shewhart individuals control chart, обзор](https://en.wikipedia.org/wiki/Shewhart_individuals_control_chart)
- [Deming on Tampering](https://curiouscat.com/management/deming/tampering)
- [Опыт с воронкой, конспект курса по книге Деминга](https://sites.ualberta.ca/~yreshef/orga432/print/funnel.html)
- [Tampering, блог последователей Деминга](https://www.profound-deming.com/blog-1/tampering)
- [Wheeler, The Four Questions of Data Analysis](https://www.spcpress.com/pdf/DJW204.pdf)
- [Pareto chart, обзор](https://en.wikipedia.org/wiki/Pareto_chart)
- [Critical to quality, обзор](https://en.wikipedia.org/wiki/Critical_to_quality)
- [Quality costs, обзор](https://en.wikipedia.org/wiki/Quality_costs)
- [DORA: метрики поставки](https://dora.dev/guides/dora-metrics-four-keys/)
- [Google SRE: Embracing Risk](https://sre.google/sre-book/embracing-risk/)
- [Six Sigma's not for everyone](https://adtmag.com/Articles/2004/06/01/Guest-Column-Six-Sigmas-not-for-everyone.aspx)

**Улучшение и разбор риска**
- [PDCA, обзор](https://en.wikipedia.org/wiki/PDCA)
- [W. Edwards Deming, обзор](https://en.wikipedia.org/wiki/W._Edwards_Deming)
- [Failure mode and effects analysis, обзор](https://en.wikipedia.org/wiki/Failure_mode_and_effects_analysis)
- [Сравнение FMEA и STPA](https://link.springer.com/article/10.1007/s11219-017-9396-0)
- [Cynefin framework, обзор](https://en.wikipedia.org/wiki/Cynefin_framework)
- [Checklist, обзор](https://en.wikipedia.org/wiki/Checklist)
- [Quality function deployment, обзор](https://en.wikipedia.org/wiki/Quality_function_deployment)
- [Personal software process, обзор](https://en.wikipedia.org/wiki/Personal_software_process)
- [Cleanroom software engineering, обзор](https://en.wikipedia.org/wiki/Cleanroom_software_engineering)
- [Capability Maturity Model Integration, обзор](https://en.wikipedia.org/wiki/Capability_Maturity_Model_Integration)
- [TRIZ, обзор](https://en.wikipedia.org/wiki/TRIZ)

---

## С какими проблемами сталкиваются в коде, написанном агентом

Текст: [agent-code-problems.md](agent-code-problems.md).

**Подгонка под проверку**
- [ImpossibleBench](https://arxiv.org/abs/2510.20270)
- [Пересказ ImpossibleBench](https://www.lesswrong.com/posts/qJYMbrabcQqCZ7iqm/impossiblebench-measuring-reward-hacking-in-llm-coding-1)
- [SpecBench](https://arxiv.org/pdf/2605.21384)
- [Building to the Test](https://arxiv.org/pdf/2606.28430)
- [Specification Satisficing in Coding Agents](https://arxiv.org/pdf/2611.16289)

**Ошибки в коде**
- [Bugs in Large Language Models Generated Code](https://arxiv.org/abs/2403.08937)
- [A Survey of Bugs in AI-Generated Code](https://arxiv.org/html/2512.05239v1)
- [Robustness of Code Generation by LLMs](https://arxiv.org/html/2503.20197v4)
- [Seeker](https://arxiv.org/html/2410.06949v1)

**Лишний код и архитектура**
- [SlopCodeBench](https://arxiv.org/abs/2603.24755)
- [AI-Generated Smells](https://arxiv.org/html/2605.02741v1)
- [Mining Architectural Quality Under Agentic AI Adoption](https://arxiv.org/pdf/2606.13298)
- [Overeager coding agents](https://arxiv.org/pdf/2604.06373)
- [Работа с MSR'26 о повторах в изменениях агентов](https://arxiv.org/pdf/2601.21276)
- [OpenAI, Harness engineering: копирование образцов и постоянная уборка](https://openai.com/index/harness-engineering/)
- [GitClear, The Maintainability Gap](https://gitclear.com/the_ai_code_quality_maintainability_gap)
- [Обзор отчёта GitClear](https://thenewstack.io/ai-coding-duplication-rose/)
- [Soft Coding](https://thedailywtf.com/articles/comments/Soft_Coding)

**Тесты**
- [Test Smells in LLM-Generated Unit Tests](https://arxiv.org/abs/2410.10628)
- [Using LLMs to Generate JUnit Tests](https://arxiv.org/pdf/2305.00418)
- [Mutation-Guided LLM-based Test Generation at Meta](https://arxiv.org/abs/2501.12862)
- [Pseudo-tested statements](https://eprints.whiterose.ac.uk/216881/1/paper.pdf)

**Форма кода**
- [Clean Code, Better Models](https://arxiv.org/html/2508.11958v1)
- [Investigating The Smells of LLM Generated Code](https://arxiv.org/html/2510.03029v1)
- [Сравнение четырёх моделей](https://sol.sbc.org.br/index.php/eniac/article/download/38735/38508)
- [clanker-discipline](https://raw.githubusercontent.com/gbasin/clanker-discipline/main/SKILL.md)

**Безопасность и зависимости**
- [Veracode, GenAI Code Security Report](https://www.veracode.com/resources/genai-code-security-report/)
- [We Have a Package for You](https://arxiv.org/abs/2406.10279v3)
- [Importing Phantoms](https://export.arxiv.org/pdf/2501.19012)
- [LLMs Meet Library Evolution](https://arxiv.org/abs/2406.09834v3)

**Скорость и параллельность**
- [EffiBench](https://arxiv.org/abs/2402.02037v5)
- [Assessing the Quality and Security of AI-Generated Code](https://arxiv.org/pdf/2508.14727)
- [CONCUR](https://arxiv.org/html/2603.03683v1)
- [Sonar о GPT-5.5](https://www.sonarsource.com/blog/gpt-5-5-biggest-blind-spot/)

**Приёмка изменений агента**
- [Why Agentic-PRs Get Rejected](https://arxiv.org/html/2602.04226v1)
- [Where Do AI Coding Agents Fail](https://arxiv.org/html/2601.15195v1)
- [AI Writes Faster Than Humans Can Review](https://arxiv.org/abs/2607.01904)
- [3100 Opinions on Code Review in an AI World](https://arxiv.org/abs/2607.07980)

---

## Справочник запахов кода и того, чем их заменять

Текст: [code-smells.md](code-smells.md).

**Каталоги**
- [Фаулер, Refactoring, второе издание, глава 3 «Bad Smells in Code»](https://www.informit.com/articles/article.aspx?p=2952392)
- [Фаулер, каталог рефакторингов](https://refactoring.com/catalog/)
- [Industrial Logic, Smells to Refactorings Quick Reference Guide](https://courses.cs.duke.edu/compsci308/fall19/resources/smellstorefactorings.pdf)
- [Кериевски, каталог Refactoring to Patterns](https://www.industriallogic.com/refactoring-to-patterns/catalog/)
- [refactoring.guru, Code Smells](https://refactoring.guru/refactoring/smells)
- [Фаулер, AnemicDomainModel](https://martinfowler.com/bliki/AnemicDomainModel.html)
- [Фаулер, FlagArgument](https://martinfowler.com/bliki/FlagArgument.html)
- Brown, Malveau, McCormick, Mowbray. AntiPatterns: Refactoring Software, Architectures, and Projects in Crisis. Wiley, 1998. Книга не читалась.

**Правила линтеров**
- [PMD, правила устройства для Java](https://pmd.github.io/pmd/pmd_rules_java_design.html)
- [detekt, правила сложности](https://detekt.dev/docs/rules/complexity/)
- [ESLint, правила](https://eslint.org/docs/latest/rules/)
- [ruff, правила](https://docs.astral.sh/ruff/rules/)
- [ArchUnit, руководство](https://www.archunit.org/userguide/html/000_Index.html)

**Запахи в коде агента**
- [Investigating the Smells of LLM Generated Code](https://arxiv.org/abs/2510.03029)
- [Santa Molison и соавторы, ESEM 2025](https://arxiv.org/abs/2508.00700)
- [Работа Sonar о качестве кода пяти моделей](https://arxiv.org/abs/2508.14727)
- [Работа об устойчивости кода модели](https://arxiv.org/abs/2503.20197)
- [Zhu, Tsantalis, Rigby, 2026](https://arxiv.org/abs/2605.02741)
- GitClear, отчёты 2025 и 2026 годов о повторах кода. Сайт не открылся, числа известны по пересказу.
- CodeRabbit, запись декабря 2025 года о 470 запросах на слияние. Известна по прочтению записи в блоге; адрес при сборе не сохранён.

## Справочник средств, которые ведут агента к сопровождаемому коду

Текст: [agent-coding-means.md](agent-coding-means.md).

Пометка «по аннотации» значит, что полный текст не прочитан. Пометка «по выдаче поиска» значит, что страница не открывалась.

**Обвязка агента и общие рекомендации**
- [Бёкелер, Harness engineering for coding agent users](https://martinfowler.com/articles/harness-engineering.html)
- [Бёкелер, Sensors for coding agents](https://martinfowler.com/articles/sensors-for-coding-agents.html)
- [OpenAI, Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/)
- [Anthropic, Best practices for Claude Code](https://code.claude.com/docs/en/best-practices.md)
- [Кент Бек, Augmented Coding: Beyond the Vibes](https://newsletter.kentbeck.com/p/augmented-coding-beyond-the-vibes)
- [Уиллисон, Agentic Engineering Patterns](https://simonwillison.net/guides/agentic-engineering-patterns/)
- [Salesforce, Maintaining Code Quality at Agent Speed: 7 Patterns](https://engineering.salesforce.com/maintaining-code-quality-at-agent-speed-7-patterns-for-agentic-engineering/)
- [Брейниг, 10 Lessons for Agentic Coding](https://www.dbreunig.com/2026/05/04/10-lessons-for-agentic-coding.html)
- [Рулантс, Code quality in agentic software engineering, версия 1.26](https://gist.github.com/peterroelants/69029d4100a99e22dbb7df60a14c286b) (прочитан частично; написан моделью под руководством автора, не рецензирован)
- [How To Make Codebases AI Agents Love](https://www.aihero.dev/how-to-make-codebases-ai-agents-love)
- [Stripe, Minions, часть 2](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2)

**Измерения о коде агента**
- [SlopCodeBench](https://arxiv.org/abs/2603.24755)
- [Is Agent Code Less Maintainable Than Human Code?](https://arxiv.org/abs/2606.21804) (по аннотации)
- [Your Wish Is My Commit: Over-Compliant Refactoring in AI Coding Agents](https://arxiv.org/abs/2610.36346) (по аннотации)
- [Lessons Outlive Their Failures: A Case Study of Rules for AI Coding Agents](https://arxiv.org/abs/2610.32578) (по аннотации)
- [Code for Machines, Not Just Humans: Quantifying AI-Friendliness with Code Health Metrics](https://arxiv.org/abs/2601.02200) (по аннотации)
- [From Cosmetic to Structural: A Paired Experiment on Metric-Guided Agentic Refactoring](https://arxiv.org/abs/2610.33343) (по аннотации)
- [Beyond the 'Diff': Addressing Agentic Entropy in Agentic Software Development](https://arxiv.org/abs/2604.16323) (по аннотации; измерений нет)
- [Trivedi, Schmitt, Does Code Cleanliness Affect Coding Agents?](https://arxiv.org/abs/2605.20049) (по пересказу)

**Файл указаний агенту, правила и их подача**
- [Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents?](https://arxiv.org/abs/2602.11988)
- [ContextCov](https://arxiv.org/html/2603.00822v2)
- [Макмиллан, исследование 1650 сессий](https://arxiv.org/abs/2605.10039) (по аннотации)
- [Guardrails Beat Guidance](https://arxiv.org/html/2604.11088)
- [Is Progressive Disclosure All You Need](https://arxiv.org/abs/2607.17598) (по аннотации)
- [Отчёт Workday о подгрузке навыков](https://arxiv.org/abs/2609.35692) (по аннотации)
- [Разбор файлов указаний в 100 репозиториях](https://arxiv.org/html/2606.15828)
- [Chroma, Context Rot](https://www.trychroma.com/research/context-rot)
- [IFScale](https://arxiv.org/abs/2507.11538) (по аннотации)
- [Anthropic, память Claude Code](https://code.claude.com/docs/en/memory)
- [Бёкелер, три инструмента разработки от спецификации](https://www.martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html)
- [Kiro, steering](https://kiro.dev/docs/steering/) (по выдаче поиска)

**Навыки**
- [Vercel, AGENTS.md outperforms skills in our agent evals](https://vercel.com/blog/agents-md-outperforms-skills-in-our-agent-evals)
- [SkillsBench](https://arxiv.org/abs/2602.12670)
- [Huntress, замер обращения к API](https://www.huntress.com/blog/claude-fable-api-recall)
- [Anthropic, рекомендации по написанию навыков](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices)
- [Anthropic, skill-creator](https://raw.githubusercontent.com/anthropics/skills/main/skills/skill-creator/SKILL.md)
- [superpowers, writing-skills](https://raw.githubusercontent.com/obra/superpowers/main/skills/writing-skills/SKILL.md)
- [Anthropic, Equipping agents for the real world with Agent Skills](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills)
- [Романов, session-start hook и срабатывание навыка](https://towardsdatascience.com/a-session-start-hook-raised-claude-code-skill-firing-from-15-to-62/) (не открылась)

**Образцы в кодовой базе**
- [LegalZoom, Agent-accelerated platform migrations](https://42.legalzoom.com/agent-accelerated-platform-migrations)
- [Spotify, Context engineering for background coding agents, часть 2](https://engineering.atspotify.com/2025/11/context-engineering-background-coding-agents-part-2)
- [Anthropic, рекомендации по составлению запросов](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)

**Проверка формы и смысла, обходы проверок**
- [Factory, Using linters to direct agents](https://factory.com/using-linters-to-direct-agents)
- [Thoughtworks Radar, ast-grep](https://www.thoughtworks.com/radar/tools/ast-grep)
- [SWE-Mutation](https://arxiv.org/html/2605.22175v1)
- [Meta, тесты от мутаций](https://arxiv.org/abs/2501.12862) (по аннотации)
- [Anthropic, Property-based testing](https://www.anthropic.com/research/property-based-testing)
- [Datadog, Ephyra](https://www.datadoghq.com/blog/ai/agentic-property-based-testing-with-ephyra/)
- [EvilGenie](https://arxiv.org/html/2511.21654v1)
- [CR-Bench](https://arxiv.org/html/2603.11078v1)
- [Builder.io, De-slop an AI-generated codebase](https://www.builder.io/blog/de-slop-ai-generated-codebase)
- [Liam, AI agent lint enforcement](https://liambx.com/blog/ai-agent-lint-enforcement-lefthook-claude-code)
- [Protect the oracle](https://developertoolkit.ai/en/workflows/test/protect-the-oracle/)
- [Разбор пометок об отключении проверок](https://kenrinzero.github.io/ai-code-audit-taxonomy/taxonomy/notes/codified-guidance-is-insufficient/)
- [Your coding agent will route around your rules](https://dev.to/brianrhall/your-coding-agent-will-route-around-your-rules-heres-how-to-actually-stop-it-1c82)

**Инструменты агента**
- [Serena](https://github.com/oraios/serena) и [её запуск в Docker](https://raw.githubusercontent.com/oraios/serena/main/DOCKER.md)
- [Независимый разбор Serena](https://pantheon-org.github.io/agentic-context/analysis/oraios-serena/)
- [cclsp](https://github.com/ktnyt/cclsp)
- [Claude Code, справочник инструментов](https://code.claude.com/docs/en/tools-reference) и [плагины понимания кода](https://code.claude.com/docs/en/plugins/code-intelligence.md)
- [OpenCode, LSP](https://opencode.ai/docs/lsp/)
- [multilspy](https://github.com/microsoft/multilspy)
- [gopls, сервер для агента](https://go.dev/gopls/features/mcp)
- [JetBrains, mcp-jetbrains](https://github.com/JetBrains/mcp-jetbrains)
- [VS Code, расширение lsp-mcp](https://marketplace.visualstudio.com/items?itemName=cjl.lsp-mcp)
- [BifrostMCP](https://raw.githubusercontent.com/biegehydra/BifrostMCP/master/README.md)
- [ast-grep, работа с агентом](https://ast-grep.github.io/advanced/prompting.html)
- [OpenRewrite, начало работы](https://docs.openrewrite.org/running-recipes/getting-started)
- [Aider, карта репозитория](https://aider.chat/docs/repomap.html)
- [Context7](https://github.com/upstash/context7)

**MCP, командная строка и навыки**
- [Anthropic, Code execution with MCP](https://www.anthropic.com/engineering/code-execution-with-mcp)
- [Anthropic, Advanced tool use](https://www.anthropic.com/engineering/advanced-tool-use)
- [Arize, MCP vs CLI skills for agents](https://arize.com/blog/mcp-vs-cli-skills-for-agents-what-our-eval-found-and-which-you-should-use.md)
- [Цехнер, MCP vs CLI](https://mariozechner.at/posts/2025-08-15-mcp-vs-cli/)
- [Checkly, MCP vs CLI token efficiency](https://www.checklyhq.com/blog/mcp-vs-cli-token-efficiency/)

**Ревью вторым читателем**
- [Google, The Standard of Code Review](https://google.github.io/eng-practices/review/reviewer/standard.html)
- [Conventional Comments](https://conventionalcomments.org/)
- [Anthropic, Code Review](https://code.claude.com/docs/en/code-review), [настройка](https://code.claude.com/docs/en/code-review-customize.md), [запись в блоге](https://claude.com/blog/code-review)
- [Uber, uReview](https://www.uber.com/blog/ureview/)
- [Cursor, Building Bugbot](https://cursor.com/blog/building-bugbot)
- [Greptile, Make LLMs shut up](https://greptile.com/blog/make-llms-shut-up)
- [ByteDance, BitsAI-CR](https://arxiv.org/abs/2501.15134)
- [Atlassian, RovoDev](https://arxiv.org/html/2601.01129v1)
- [SWR-Bench](https://arxiv.org/abs/2509.01494)
- [Ревью на другой модели](https://arxiv.org/abs/2610.01471) (по аннотации)
- [Мягкость модели к собственным действиям](https://arxiv.org/abs/2603.04582) (по аннотации)
- [Исследование университета Билькент о ревью моделью в компании](https://arxiv.org/abs/2412.18531)
- [Нахождение запахов кода моделями](https://arxiv.org/abs/2601.09873) (по выдаче поиска)
- [superpowers, code-reviewer](https://raw.githubusercontent.com/obra/superpowers/main/skills/requesting-code-review/code-reviewer.md)
- [Contrast Security, When AI reviewers cannot agree](https://www.contrastsecurity.com/security-influencers/when-ai-reviewers-cannot-agree)

**Форма правила для агента**
- [Anthropic, рекомендации по составлению запросов](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)
- [OpenAI, GPT-5 prompting guide](https://developers.openai.com/cookbook/examples/gpt-5/gpt-5_prompting_guide) (прочитано частично)
- [Разбор приёма запретов в ревью кода](https://trilogyai.substack.com/p/case-study-i-tested-the-negative) (по выдаче поиска; в справочник не вошёл)

**Связь сценариев с кодом и проверка соответствия спецификации**
- [Карта примеров, изложение Мэтта Уинна](https://speakerdeck.com/mattwynne/example-mapping) (по выдаче поиска)
- [Gherkin, слово Rule](https://docs.reqnroll.net/latest/gherkin/gherkin-reference.html) (по выдаче поиска)
- [superpowers, задание проверяющему задачу](https://raw.githubusercontent.com/obra/superpowers/44c9b2d6e889982ac18c27d05a19fefe335194e1/skills/subagent-driven-development/task-reviewer-prompt.md) (по выдаче поиска)
- [Qodo, разработка от спецификации](https://qodo.ai/blog/spec-driven-development-ai-coding-agents) (по выдаче поиска)
- [Spec-Driven Development as Prescribed and as Practiced](https://arxiv.org/pdf/2608.25202) (не прочитана)
- [A Gated Spec-Driven Workflow: An Audit-Trail Study of Coding-Agent Work](https://arxiv.org/pdf/2611.05094) (не прочитана)

**Элегантный код**
- [CACM, What makes a program elegant](https://cacm.acm.org/blogcacm/what-makes-a-program-elegant) (по выдаче поиска)
- [Solita, What is elegant code, actually?](https://dev.solita.fi/2016/06/02/what-is-elegant-code.html) (по выдаче поиска)

**Правка в одном месте: повторы и неполная правка**
- [More Code, Less Reuse: Investigating Code Quality and Reviewer Sentiment towards AI-generated Pull Requests](https://arxiv.org/abs/2601.21276)
- [GoodCodeBench: Evaluating Repository-Level Maintainability Agents from Real Code Reviews](https://arxiv.org/abs/2612.07307) (начало дословно, остальное пересказом)
- [SWE Atlas: Benchmarking Coding Agents Beyond Issue Resolution](https://arxiv.org/html/2605.08366v1) (начало дословно, остальное пересказом)
- [Does a Language Server Save Tokens for Coding Agents?](https://arxiv.org/abs/2608.13568)
- [Kiro, Refactoring made right](https://kiro.dev/blog/refactoring-made-right/)
- [Тянь Пань, The unmergeable agentic refactor](https://tianpan.co/blog/2026/04/23/unmergeable-agentic-refactor-multi-file-seams) (прочитана до закрытой части)
- [CodeEcho](https://github.com/AanandRimal/CodeEcho)
- [deja-func](https://github.com/rwrife/deja-func)
- [jscpd](https://app.unpkg.com/jscpd@4.2.0/files/README.md) (по выдаче поиска)
- [Холт, The Case Against DRY in the Agentic Age](https://justinholt.com/blog/the-case-against-dry-in-the-agentic-age/)
- [CodeScene, Temporal Coupling](https://docs.enterprise.codescene.io/versions/3.1.0/guides/technical/temporal-coupling.html) (по выдаче поиска)
- [couplingguard](https://pypi.org/project/couplingguard/) (не открылась)

**Поиск готового кода**
- [Embeddings vs. Grep: Rethinking the Dense Advantage in Code Search](https://arxiv.org/abs/2611.20455) (начало дословно, остальное пересказом)
- [How Do Small Coding Agents Use Code Graphs and Embeddings?](https://arxiv.org/html/2610.33958v1) (начало дословно, остальное пересказом)
- [Is Grep All You Need? How Agent Harnesses Reshape Agentic Search](https://arxiv.org/abs/2605.15184) (начало дословно, остальное пересказом; не о коде)
- [Code Isn't Memory: A Structural Codebase Index Inside a Coding Agent](https://arxiv.org/abs/2606.22417) (начало дословно, остальное пересказом)
- [Cursor, Improving agent with semantic search](https://cursor.com/blog/semsearch)
- [A3-CodGen](https://arxiv.org/html/2312.05772v4) (начало дословно, остальное пересказом)
- [TICoder](https://arxiv.org/html/2606.08135) (начало дословно, остальное пересказом)
- [FeatLens: Feature-Guided Dynamic Code Graph Construction and Retrieval](https://arxiv.org/html/2609.26480v1)
- [ProjAgent: Procedural Similarity Retrieval](https://arxiv.org/abs/2607.08691) (начало дословно, остальное пересказом; в справочник не вошла)

**Вики о коде и граф кода**
- [Карпати, LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)
- [CodeWiki: Evaluating AI's Ability to Generate Holistic Documentation for Large-Scale Codebases](https://arxiv.org/html/2510.24428v3)
- [Meta-RAG on Large Codebases Using Code Summarization](https://arxiv.org/abs/2508.02611) (начало дословно, остальное пересказом)
- [Knowledge Compounding: An Empirical Economic Analysis of Self-Evolving Knowledge Wikis](https://arxiv.org/abs/2604.11243) (по аннотации)
- [Обзор самообновляемых вики о коде](https://www.nocoders.com/blog/self-updating-codebase-wiki-tested/)
- [Codebase-Memory: Tree-Sitter-Based Knowledge Graphs for LLM Code Exploration via MCP](https://arxiv.org/html/2603.27277v1) (начало дословно, остальное пересказом)
- [CodeCompass: Navigating the Navigation Paradox in Agentic Code Intelligence](https://arxiv.org/abs/2602.20048) (начало дословно, остальное пересказом)
- [Theory of Code Space: Do Code Agents Understand Software Architecture?](https://arxiv.org/abs/2603.00601) (начало дословно, остальное пересказом)
- [Build-and-Find: An Effort-Aware Protocol for Evaluating Agent-Managed Codebases](https://arxiv.org/abs/2605.06136) (прочитана частично)
- [Уэст, Code Intelligence and Code-Graph Indexing for AI Agents](https://anthonywest.co.uk/research/code-intelligence-indexing-2026-openai) (вторичный обзор)

## С какими проблемами сталкиваются в требованиях и спецификациях

Текст: [requirements-problems.md](requirements/requirements-problems.md).

**Что встречается чаще всего**
- [Naming the Pain in Requirements Engineering](https://arxiv.org/abs/1611.10288)
- [Preventing Incomplete/Hidden Requirements](https://arxiv.org/pdf/1612.00163)

**Неполнота, двусмысленность, не то требование**
- [ISO/IEC/IEEE 29148:2018, предпросмотр](https://www.vde-verlag.de/iec-normen/preview-pdf/info_isoiecieee29148{ed2.0}en.pdf)
- [INCOSE Guide to Writing Requirements, сводный лист](https://www.incose.org/docs/default-source/working-groups/requirements-wg/guidetowritingrequirements/incose_rwg_gtwr_v4_summary_sheet.pdf)
- [Rapid quality assurance with Requirements Smells](https://arxiv.org/abs/1611.08847)
- [Easy Approach to Requirements Syntax](https://en.wikipedia.org/wiki/Easy_Approach_to_Requirements_Syntax)
- [Volere: атомарные требования](https://www.cse.chalmers.se/~feldt/courses/reqeng/robertson_on_atomic_requirements_in_volere.pdf)
- [Gilb, How to Quantify Quality](https://accu.org/journals/overload/13/70/gilb_299)
- BABOK v3, русский перевод: разделы 2.3 (схема классификации требований), 4.3 (подтверждение результатов выявления), 5.1 (трассировка), 5.2 (поддержание требований), 5.4 (оценка изменений), 7.2 (верификация), 7.3 (валидация), 10.9 (анализ бизнес-правил), 10.26 (отслеживание вопросов), 10.30 (анализ нефункциональных требований), 10.40 (анализ корневых причин), 10.41 (моделирование границ)
- [BABOK: Verify Requirements, учебное руководство](https://open-exam-prep.com/study-guides/cbap/requirements-analysis-and-design-definition/verify-requirements)
- [IIBA: виды требований](https://www.iiba.org/contentassets/38e412c7b77d456297d953de5bf5ca61/requirement-types-infograph.pdf)

**Изменения и процесс**
- [Wiegers, 10 Requirements Traps to Avoid](https://www.cs.hmc.edu/~markk/SWE_copies/reqtraps.html)
- [Specification by example](https://www.wikipedia.org/wiki/Specification_by_example)
- [Introducing Example Mapping](https://cucumber.io/blog/example-mapping-introduction)

**Пользовательские истории**
- [Improving agile requirements: the Quality User Story framework and tool](https://link.springer.com/article/10.1007/s00766-016-0250-x)
- [Agile Alliance: Definition of Ready](https://www.agilealliance.org/glossary/definition-of-ready/)

**Когда исполнитель — агент**
- [Ambig-SWE](https://arxiv.org/html/2502.13069v3)
- [ClarEval](https://arxiv.org/html/2603.00187)
- [How to write a good spec for AI agents](https://addyosmani.com/blog/good-spec/)
- [Spec-Driven Development: From Code to Contract](https://arxiv.org/html/2602.00180)

**Что известно о цене**
- [The Leprechauns of Software Engineering](https://leanpub.com/leprechauns)
- [Are Delayed Issues Harder to Resolve?](https://ar5iv.arxiv.org/html/1609.04886)

---

## Справочник терминов о тестах и проверках тестов

Текст: [testing-terms.md](testing/testing-terms.md).

**Уровни и формы набора тестов**
- [Vocke, The Practical Test Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html)
- [Фаулер, On the Diverse And Fantastical Shapes of Testing](https://martinfowler.com/articles/2021-test-shapes.html)
- [Фаулер, UnitTest](https://martinfowler.com/bliki/UnitTest.html)
- [Фаулер, ContractTest](https://martinfowler.com/bliki/ContractTest.html)
- [Фаулер, SubcutaneousTest](https://martinfowler.com/bliki/SubcutaneousTest.html)
- [Software Engineering at Google, Testing Overview](https://abseil.io/resources/swe-book/html/ch11.html)
- [Software Engineering at Google, Larger Testing](https://abseil.io/resources/swe-book/html/ch14.html)
- [ISTQB, Test Levels and Test Types](https://astqb.org/2-2-test-levels-and-test-types/)
- [Pact, Convince me](https://docs.pact.io/faq/convinceme)

**Нагрузочные тесты**
- [Grafana k6, Test types](https://grafana.com/docs/k6/latest/testing-guides/test-types/)
- [Grafana k6, Automated performance testing](https://grafana.com/docs/k6/latest/testing-guides/automated-performance-testing/)

**Работа с агентом**
- [Are Coding Agents Generating Over-Mocked Tests?](https://arxiv.org/abs/2602.00409)
- [Executable but Unfaithful: Mock Object, Stub, and Assertion Generation](https://arxiv.org/abs/2610.14629)
- [Do Coverage and Mutation Scores of LLM-Generated Test Suites Correlate with Their Effectiveness?](https://arxiv.org/pdf/2607.22880)
- [A Differential Fuzzing-Based Evaluation of Functional Equivalence in LLM-Generated Code Refactorings](https://arxiv.org/abs/2602.15761)
- [Agentic Method for Deterministic Validation of Legacy Code Migration](https://arxiv.org/abs/2607.28271)
- [How to spot when an AI agent weakened or deleted your tests](https://dev.to/yenpodev/how-to-spot-when-an-ai-agent-weakened-or-deleted-your-tests-265a)
- [When AI Changes Tests to Pass: The Rewrite Failure Mode](https://pyor.review/blog/test-rewrite-failure-mode)
- [Differential testing, SpecStory](https://specstory.com/learning/test-quality/differential-testing)
- [Testcontainers for Integration Testing](https://qaskills.sh/blog/testcontainers-docker-integration-testing)
- [Бёкелер, TDD inside the agent loop](https://martinfowler.com/articles/exploring-gen-ai/tdd-in-the-agent-loop.html)
- [TDAD: Test-Driven Agentic Development](https://arxiv.org/abs/2603.17973)
- [TDDev: Multi-Agent Test-Driven Development](https://arxiv.org/abs/2605.17242)
- [On the Risks of using LLM-Generated Tests for Regression Testing](https://arxiv.org/abs/2610.11835)
- [Beyond Coverage and Mutation: A Blind-Spot Analysis of LLM-Generated Unit Tests](https://arxiv.org/abs/2610.32548)
- [Rethinking the Value of Agent-Generated Tests](https://arxiv.org/abs/2602.07900)
- [FrontierRefactor](https://arxiv.org/abs/2610.25834)
- [SAINT: Service-level Integration Test Generation](https://arxiv.org/abs/2511.13305)
- [Benchmarking LLM Agents for Behaviorally Adequate Test Generation from Software Requirements](https://arxiv.org/pdf/2610.36584)
- [A Multi-Domain Study on the Effectiveness of LLMs at Writing Property-Based Tests](https://arxiv.org/abs/2610.34487)
- [Spec-Driven PBT](https://arxiv.org/abs/2611.15920)
- [PBT-Bench](https://arxiv.org/abs/2605.15229)
- [HarnessAgent](https://arxiv.org/abs/2512.03420)
- [How Effective Are They? Exploring LLM Based Fuzz Driver Generation](https://arxiv.org/abs/2307.12469)
- [How to Stop a Coding Agent From Weakening or Faking Tests](https://www.vincentschmalbach.com/how-to-stop-a-coding-agent-from-weakening-or-faking-tests-to-make-them-pass/)
- [Testing for AI coding agents](https://www.xythian.com/notes/2026/02/testing-for-ai-agents/)
- [Lecture 10. Only a Full Pipeline Run Counts as Real Verification](https://walkinglabs.github.io/learn-harness-engineering/en/lectures/lecture-10-why-end-to-end-testing-changes-results/)
- [Claude Code best practices](https://code.claude.com/docs/en/best-practices)

---

## Справочник приёмов проектирования тестов по спецификации

Текст: [test-design-techniques.md](testing/test-design-techniques.md).

### Порядок работы и приёмы

- [Аниче, Effective Software Testing, глава 2](https://livebook.manning.com/book/effective-software-testing/chapter-2)
- [Cucumber, Introducing Example Mapping](https://cucumber.io/blog/example-mapping-introduction)
- [ASTQB, Test Analysis and Design](https://study.astqb.org/?p=22)
- [TechTarget, Specification-based test techniques](https://www.techtarget.com/searchsoftwarequality/tip/How-to-make-use-of-specification-based-test-techniques)
- [Category-Partition, курс SFU](https://coursys.sfu.ca/2026sp-cmpt-473-e1/pages/CategoryPartition)
- [Classification Tree Method](https://en.wikipedia.org/wiki/Classification_Tree_Method)
- [NIST, Interactions involved in software failures](https://csrc.nist.gov/projects/automated-combinatorial-testing-for-software/combinatorial-methods-in-testing/interactions-involved-in-software-failures)
- [TMAP, State Transition Testing](https://www.tmap.net/node/645)
- [Ministry of Testing, Test Heuristics Cheat Sheet](https://www.ministryoftesting.com/articles/test-heuristics-cheat-sheet)
- [InfoQ, риск и глубина тестирования](https://www.infoq.com/articles/resurrection-pra)
- [Влашин, Choosing properties for property-based testing](https://fsharpforfunandprofit.com/posts/property-based-testing-2/)
- [Splunk, How To Design Synthetic Tests with Purpose](https://www.splunk.com/en_us/blog/observability/synthetic-test-design.html)

### Негативные тесты

- [DZone, A complete guide to negative testing](https://dzone.com/articles/a-complete-guide-to-negative-testing-in-software-t)
- [Misuse case](https://en.wikipedia.org/wiki/Misuse_case)
- [Abuse case](https://en.wikipedia.org/wiki/Abuse_case)
- [RESTifAI: LLM-Based Workflow for Reusable REST API Testing](https://arxiv.org/abs/2512.08706)

### Работа с агентом

- [Beyond Coverage and Mutation: A Blind-Spot Analysis of LLM-Generated Unit Tests](https://arxiv.org/html/2610.32548)
- [Evaluating LLMs for the Generation of Unit Tests with Equivalence Partitions and Boundary Values](https://arxiv.org/abs/2505.09830)
- [Tracking the Moving Target](https://arxiv.org/html/2504.18985v1)
- [Generating High-Level Test Cases from Requirements using LLM: An Industry Study](https://arxiv.org/pdf/2510.03641)
- [Validating Formal Specifications with LLM-generated Test Cases](https://arxiv.org/pdf/2510.23350)
- [LLM-Aided Testbench Generation and Bug Detection for Finite-State Machines](https://arxiv.org/pdf/2406.17132)

## Справочник приёмов написания модульных тестов

Текст: [unit-test-patterns.md](testing/unit-test-patterns.md).

Оба источника являются книгами. Они читались по русским переводам; файлы книг в репозиторий не входят.

- Кент Бек. Экстремальное программирование. Разработка через тестирование. СПб.: Питер, 2017. Оригинал: Kent Beck, Test-Driven Development: By Example, 2003.
- Джерард Месарош. Шаблоны тестирования xUnit: рефакторинг кода тестов. Оригинал: Gerard Meszaros, xUnit Test Patterns: Refactoring Test Code, 2007. Каталог шаблонов и запахов автор ведёт на [xunitpatterns.com](http://xunitpatterns.com/).

## Справочник о быстрой обратной связи от проверок

Текст: [fast-feedback.md](testing/fast-feedback.md).

**Как устроена проверка у компаний, которые пишут код агентами**
- [OpenAI, Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/)
- [Anthropic, Building a C compiler with a team of parallel Claudes](https://www.anthropic.com/engineering/building-c-compiler)
- [Claude, Building verification loops in Claude Code with skills](https://claude.com/blog/building-verification-loops-in-claude-code-with-skills)
- [Stripe, Minions, часть 1](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents)
- [Stripe, Minions, часть 2](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2)
- [The New Stack, Anthropic Claude Code verification](https://thenewstack.io/anthropic-claude-code-verification/) (не открылась)
- [InfoQ, Claude Code creator workflow](https://www.infoq.com/news/2026/01/claude-code-creator-workflow)
- [Бёкелер, Harness engineering for coding agent users](https://martinfowler.com/articles/harness-engineering.html)

**Слои проверок и круг агента**
- [codecentric, The bottleneck in the AI coding loop](https://www.codecentric.de/en/knowledge-hub/blog/the-bottleneck-in-the-ai-coding-loop)
- [Stop babysitting your coding agent: give it backpressure](https://dev.to/bibryam/stop-babysitting-your-coding-agent-give-it-backpressure-3gg1)
- [Flavio Copes, How to speed up tests for AI coding agents](https://flaviocopes.com/fast-tests-for-agents/)
- [The New Stack, Automate AI agent verification](https://thenewstack.io/automate-ai-agent-verification/)
- [DZone, Inner loop is eating the outer loop](https://dzone.com/articles/inner-loop-is-eating-the-outer-loop)
- [Feedback latency is the agent's IQ](https://dev.to/tacoda/feedback-latency-is-the-agents-iq-3kjf)
- [Code coverage best practices for agentic development](https://dev.to/arielf/code-coverage-best-practices-for-agentic-development-28hd)
- [CircleCI, Test hooks in AI development](https://circleci.com/blog/test-hooks-ai-development)
- [Encore, Claude Code hooks for backend checks](https://encore.dev/articles/claude-code-hooks-backend-checks)
- [Evil Martians, Use agent hooks instead of rules in AGENTS.md](https://evilmartians.com/chronicles/stop-writing-rules-in-agents-md-use-agent-hooks-and-nano-staged-instead)

**Вывод проверки для агента**
- [HumanLayer, Context-efficient backpressure](https://www.humanlayer.dev/blog/context-efficient-backpressure)
- [Cypress, 75% less Cypress bloat in your agent's context](https://www.cypress.io/blog/75-less-cypress-bloat-in-your-agents-context)
- [Don't make the agent re-run the test suite to find the failure](https://dev.to/tacoda/dont-make-the-agent-re-run-the-test-suite-to-find-the-failure-427)
- [GitHub, How we make AI coding more cost efficient](https://github.blog/engineering/how-we-make-ai-coding-more-cost-efficient-without-sacrificing-task-quality/)

**Отбор тестов и потолок времени**
- [TDAD: Test-Driven Agentic Development](https://arxiv.org/abs/2603.17973)
- [TDFlow: Agentic Workflows for Test Driven Software Engineering](https://arxiv.org/html/2510.23761v1)
- [When Old Meets New: Evaluating the Impact of Regression Tests on SWE Issue Resolution](https://arxiv.org/html/2510.18270v1)
- [Rethinking the Value of Agent-Generated Tests](https://arxiv.org/html/2602.07900v2)
- [A Survey of Vibe Coding with Large Language Models](https://arxiv.org/pdf/2510.12399)
- [Meta, Predictive Test Selection](https://engineering.fb.com/2018/11/21/developer-tools/predictive-test-selection/)
- [Фаулер, The Rise of Test Impact Analysis](https://martinfowler.com/articles/rise-test-impact-analysis.html)
- [Bazel, Test encyclopedia](https://bazel.build/reference/test-encyclopedia.md)
- [thoughtbot, Introducing Test Budget](https://thoughtbot.com/blog/introducing-test-budget)
- [Shopify, Test Budget: time constrained CI feedback](https://shopify.engineering/test-budget-time-constrained-ci-feedback)
- [Trunk, Slow test monitor](https://docs.trunk.io/flaky-tests/detection/slow-test-monitor)
- [CircleCI, Smarter testing: stop running tests that don't matter](https://circleci.com/blog/smarter-testing-stop-running-tests-that-dont-matter/)
- [Cypress, Optimizing test performance](https://docs.cypress.io/app/guides/test-performance)
- [Nx, Test splitting techniques](https://nx.dev/blog/test-splitting-techniques)
- [Discover, End-to-end contract testing](https://technology.discover.com/posts/end-to-end-contract-testing)
- [The New Stack, Microservices testing cycles are too slow](https://thenewstack.io/microservices-testing-cycles-are-too-slow/)
- [Augment Code, 12 faster testing strategies](https://augmentcode.com/guides/12-faster-testing-strategies)

**Мутации и их замены**
- [Google, Practical Mutation Testing at Scale](https://arxiv.org/abs/2102.11378v2)
- [Meta, Mutation-Guided LLM-based Test Generation](https://arxiv.org/abs/2501.12862)
- [Test Double, Keep your coding agent on task with mutation testing](https://testdouble.com/insights/keep-your-coding-agent-on-task-with-mutation-testing)
- [Awesome Testing, Mutation Testing for Agent-Written Code](https://www.awesome-testing.com/2026/08/mutation-testing-for-agent-written-code)
- [Augment Code, Mutation Testing for AI-Generated Code](https://www.augmentcode.com/guides/mutation-testing-ai-generated-code)
- [Extreme mutation testing in practice](https://arxiv.org/pdf/2103.08480)
- [A Comprehensive Study of Pseudo-tested Methods](https://arxiv.org/pdf/1807.05030)
- [Descartes: A PITest Engine to Detect Pseudo-Tested Methods](https://ar5iv.arxiv.org/html/1811.03045)
- [Maton, Kapfhammer, McMinn: pseudo-tested statements](https://mgnmtn.github.io/assets/pdf/Maton2024.pdf)
- [Contextual Predictive Mutation Testing](https://ar5iv.labs.arxiv.org/html/2309.02389)
- [TestSuiteBench: Coding Agents Struggle to Generate Strong Test Suites from Specifications](https://arxiv.org/html/2610.13065)

**Другие меры качества тестов**
- [Mind the Gap: The Difference Between Coverage and Mutation Score Can Guide Testing Efforts](https://arxiv.org/abs/2309.02395)
- [Assessing Oracle Quality with Checked Coverage](https://ieeexplore.ieee.org/document/5770598)
- [Шулер, Assessing Test Quality](https://d-nb.info/1051432480/34)
- [State Field Coverage: A Metric for Oracle Quality](https://arxiv.org/html/2510.03071v1)
- [A Brief Survey on Oracle-based Test Adequacy Metrics](https://arxiv.org/pdf/2212.06118)
- [SpecStory, What is assertion coverage](https://specstory.com/learning/test-quality/assertion-coverage)
- [On the Diffusion of Test Smells in LLM-Generated Unit Tests](https://arxiv.org/abs/2410.10628v2)
- [Test smell detection tools on generated tests](https://link.springer.com/article/10.1007/s10664-022-10207-5)
- [Code quality metrics that predict production bugs](https://www.cubic.dev/blog/code-quality-metrics-that-predict-production-incidents)

**Показатель CRAP**
- [Ryware, The CRAP Metric: Finding Untested Complexity in AI Code](https://ryware.dev/qa/automation/crap-metric)
- [cargo-crap: Finding Untested Complexity in AI-Generated Rust Code](https://minikin.me/blog/cargo-crap/)
- [crap-check, навык для агентов](https://github.com/n0an/crap-check)
- [Crap4j FAQ](http://www.crap4j.org/faq.html) (не открылась)
- [crap4dotnet](https://github.com/7Factor/crap4dotnet)
- [Better Stack, The CRAP Metric](https://betterstack.com/community/guides/ai/crap-metric/)
- [GMetrics, CRAP Metric](https://dx42.github.io/gmetrics/metrics/CrapMetric.html)
- [Nineteen years of CRAP](https://phpunit.expert/articles/nineteen-years-of-crap.html)
- [Запись Роберта Мартина о пороге 10](https://x.com/unclebobmartin/status/2108946115169030596)
- [Конспект выступления Роберта Мартина о CRAP](https://github.com/osolmaz/slophammer/blob/main/docs/uncle-bob/2026-04-24-crap.md)
- [How Uncle Bob Uses AI Coding Agents](https://blog.alexrusin.com/uncle-bob-ai-coding-agents/)
- [Howardism, Impose values, not disciplines](https://www.howardism.dev/articles/impose-values-not-disciplines)

**Сложность функции и выбор `switch`**
- [NIST 500-235, Structured testing: a methodology using the cyclomatic complexity metric](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication500-235.pdf)
- [SonarSource, Cognitive Complexity: a new way of measuring understandability](https://www.cis.upenn.edu/~tqmcgaha/cis3990/25fa/documents/CognitiveComplexity.pdf)
- [An Empirical Validation of Cognitive Complexity as a Measure of Source Code Understandability](https://arxiv.org/abs/2007.12520)
- [ESLint, правило complexity](https://eslint.org/docs/latest/rules/complexity)
- [Qt, Coco: code metrics](https://doc.qt.io/coco/code-metrics.html)
- [Measuring Complexity Through Execution Flow](https://www.arothuis.nl/posts/cyclomatic-complexity/)
- [What does cyclomatic complexity actually count](https://zenn.dev/mhackit/articles/cyclomatic-complexity-explained?locale=en)
- [Did Java just flip the switch?](https://schneide.blog/2019/03/10/did-java-just-flip-the-switch/)
- [Refactoring, 2nd edition: summary and review](https://www.web-developpeur.com/en/library/refactoring)
- [DevIQ, Switch Statements Code Smell](https://deviq.com/code-smells/switch-statements/)

**Инструменты**
- [StrykerJS, incremental mode](https://stryker-mutator.io/docs/stryker-js/incremental/)
- [mutant, incremental mode](https://www.github.com/mbj/mutant/blob/main/docs/incremental.md)
- [Mull, incremental mutation testing](https://mull.readthedocs.io/en/0.26.0/IncrementalMutationTesting.html)
- [Mutation Testing Survey: Go, Rust, Python, TypeScript](https://illumination-k.dev/en/techblog/post/ba9eb27a-e56c-4e44-924f-4b921ef3e222)
- [SpecStory, Incremental mutation testing in CI](https://specstory.com/learning/test-quality/diff-scoped-mutation-testing)
- [Vitest CLI](https://vitest.dev/guide/cli.html)
- [How Jest finds related tests](https://dev.to/srshifu/under-the-hood-how-jest-finds-related-tests-1bpo)
- [pytest-testmon](https://www.pypi.org/project/pytest-testmon)
- [pytest-timeout](https://pypi.org/project/pytest-timeout)
- [Datadog, Test Impact Analysis](https://docs.datadoghq.com/tests/test_impact_analysis/)
- [affected: запуск тестов затронутых пакетов](https://github.com/Rani367/affected)

## Инструменты для работы с требованиями

Тексты: папка [tools/](../tools/README.md).

**«5 почему» и «рыбий скелет»**
- BABOK v3, русский перевод: раздел 10.40 (анализ корневых причин)
- [Вигерс о вопросе «почему» при выявлении требований, изложение](https://www.batimes.com/?p=3876)
- [Volere: атомарные требования](https://www.cse.chalmers.se/~feldt/courses/reqeng/robertson_on_atomic_requirements_in_volere.pdf)
- [5 Whys, 5 Hows](https://www.itbusinessedge.com/development/5-whys-5-hows)
- [Card, The problem with 5 whys](https://qualitysafety.bmj.com/content/early/2016/09/02/bmjqs-2016-005849.full)
- [Пересказ статьи Карда](https://gigazine.net/gsc_news/en/20190413-problem-with-5-whys)
- [van Lamsweerde, Goal-Oriented Requirements Engineering](https://webperso.info.ucl.ac.be/~avl/files/avl-RE04-Keynote.pdf)
- [Impact Mapping, статья на InfoQ](https://www.infoq.com/articles/impact-map-orhpanages)
- [Уточняющие вопросы модели и человека при выявлении требований](https://arxiv.org/html/2507.02858v1)
- [LLMREI](https://arxiv.org/abs/2507.02564)
- [ReqElicitGym](https://arxiv.org/html/2602.18306)

**Приёмы DDD**
- Источники перечислены выше, в разделе о требованиях и спецификациях, группа «Приёмы DDD». Эванс, Брандолини и Domain Storytelling записаны по памяти, ссылок нет.

**АРИЗ**
- [Альтшуллер, АРИЗ-85В, текст на сайте фонда](https://www.altshuller.ru/triz/ariz85v.asp)
- [Рубин, Основы ТРИЗ. Применение ТРИЗ в программных и информационных системах, СПбГУ, 2011](https://mpei.ru/Structure/Universe/tanpe/structure/astpc/Documents/%d0%a2%d0%a0%d0%98%d0%97.pdf)
- [Mann, TRIZ For Software?, TRIZ Journal, 2004](https://www.metodolog.ru/triz-journal/archives/2004/10/04.pdf)
- [Рубин, Сысоев, Применение ТРИЗ в проектировании и разработке ПО, SECR-2017, слайды](https://speakerdeck.com/secrsecr/primienieniie-triz-v-proiektirovanii-i-razrabotkie-po-mikhail-rubin-healbe-corp-dot-cee-secr-2017)
- Найдены, но не прочитаны: [AutoTRIZ](https://arxiv.org/html/2403.13002v1), [TRIZ Agents](https://arxiv.org/html/2506.18783), [глава о противоречиях в программах, Springer](https://link.springer.com/chapter/10.1007/978-981-16-1041-7_8)

**Инструменты из BABOK**
- BABOK v3, русский перевод: глава 10 «Техники»; номер раздела указан в описании каждого инструмента

**Чек-лист**
- [Гаванде, Боорман и др., A Checklist for Checklists, Project Check, 2010](https://www.projectcheck.org/checklist-for-checklists.html)
- [Google, Site Reliability Engineering, глава 27: Reliable Product Launches at Scale](https://sre.google/sre-book/reliable-product-launches/)
- [Google, Site Reliability Engineering, приложение E: Launch Coordination Checklist](https://sre.google/sre-book/launch-checklist/)
- [Clay-Williams, Colligan, Back to basics: checklists in aviation and healthcare, BMJ Quality & Safety, 2015](https://pmc.ncbi.nlm.nih.gov/articles/PMC4484042/)
- [Akinola, Osofisan, Checklist based and Ad Hoc Code Reading Techniques, 2009](https://arxiv.org/abs/0909.4260)
- [Luo и др., Can Terminal Agents Trust Their Own Verification?, 2026](https://arxiv.org/abs/2609.38812)
- [Zhang и др., Rethinking Verification in Agent Harnesses, 2026](https://arxiv.org/abs/2610.34577)
- Найдены, но не прочитаны: Гаванде, The Checklist Manifesto, 2009; [Haynes и др., 2009](https://pubmed.ncbi.nlm.nih.gov/19144931/); [Urbach и др., 2014](https://pubmed.ncbi.nlm.nih.gov/24620866/); [направляемый чек-лист для ревью кода, Empirical Software Engineering, 2022](https://link.springer.com/article/10.1007/s10664-022-10123-8)

**Условия готовности к работе и критерии готовности результата**
- [Agile Alliance: Definition of Ready](https://www.agilealliance.org/glossary/definition-of-ready/)
- [Agile Alliance: Definition of Done](https://www.agilealliance.org/glossary/definition-of-done/)
- [The 2020 Scrum Guide](https://www.scrumguides.org/scrum-guide.html)
- [Microsoft Engineering Playbook: Definition of Ready](https://microsoft.github.io/code-with-engineering-playbook/agile-development/team-agreements/definition-of-ready/)
- [Atlassian: Definition of Ready](https://www.atlassian.com/agile/project-management/definition-of-ready)
- [Boost: Definition of Ready for agile user stories](https://boost.co.nz/blog/2022/07/definition-of-ready-agile-user-stories)
- [Rework: Definition of Ready, checklist and template](https://resources.rework.com/libraries/project-management/definition-of-ready)
- [Scrum.org: Why isn't Definition of Ready described in the Scrum Guide](https://www.scrum.org/resources/blog/why-isnt-definition-ready-described-scrum-guide)
- [Scrum Alliance: Pros and cons of a Definition of Ready](https://resources.scrumalliance.org/Article/pros-cons-definition-ready)
- [Mountain Goat Software: The dangers of a Definition of Ready](https://mountaingoatsoftware.com/blog/the-dangers-of-a-definition-of-ready)
