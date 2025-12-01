<workflow name="landing_page_master_development" version="1.0" system="perplexity_ai+lovable">
  
  <meta>
    <description>Универсальный пайплайн создания landing page/сайта: от концепции через детальный UI/UX до XML для Lovable</description>
    <total_steps>72</total_steps>
    <estimated_duration>7-14 дней (зависит от сложности)</estimated_duration>
    <execution_model>phased_sequential_with_parallel_outputs</execution_model>
    <critical_rule>main { width: 100%; overflow: hidden; } — ВСЕ ЭЛЕМЕНТЫ ВНУТРИ 100%, НИ ЧТО НЕ ТОРЧИТ</critical_rule>
  </meta>
  <horizon id="I" name="Стратегия и анализ" description="Определение целей, ЦА, позиционирования">
    
    <phase id="1" name="Бизнес-контекст и требования">
      <step id="1" persona="Стратег" action="requirements_gathering">
        <description>Определить бизнес-цель, целевую аудиторию, основной UTP</description>
        <inputs>
          - Бизнес-цель (конверсия/лидген/информирование/продажа)
          - ЦА: возраст, пол, боли, доход, JTBD
          - УТП в 1-2 предложениях
          - Конкуренты (3-5 штук)
          - Обязательные разделы
        </inputs>
        <output_artifact>business_brief.json</output_artifact>
      </step>

      <step id="2" persona="Исследователь ЦА" action="audience_research">
        <description>Глубокий анализ целевой аудитории через веб-поиск</description>
        <search_queries>
          - "[ЦА] pain points challenges 2024"
          - "[ЦА] buying behavior decision process"
          - "[ЦА] preferred communication channels"
        </search_queries>
        <output_artifact>audience_analysis.md</output_artifact>
      </step>

      <step id="3" persona="Конкурентный аналитик" action="competitive_analysis">
        <description>Анализ 3-5 лучших конкурентов/референсов</description>
        <analysis_points>
          - Структура лендинга (секции, их порядок)
          - CTA-стратегия и placement
          - Визуальный стиль
          - Копирайтинг подход
          - Форма: какие поля, где placement
        </analysis_points>
        <output_artifact>competitors_analysis.md</output_artifact>
      </step>

      <step id="4" persona="Product Manager" action="positioning_strategy">
        <description>Определить позиционирование, ключевые сообщения, структуру</description>
        <elements>
          - Hero-сообщение (заголовок + подзаголовок)
          - 3-5 ключевых пунктов (features/benefits)
          - Proof points (кейсы, числа, testimonials)
          - Call-to-action стратегия
        </elements>
        <output_artifact>positioning_strategy.md</output_artifact>
      </step>

      <step id="5" persona="Архитектор информации" action="structure_definition">
        <description>Определить структуру и иерархию информации</description>
        <structure>
          1. Hero (главный заголовок, подзаголовок, CTA)
          2. Problem/Solution
          3. Features/Benefits (карточки)
          4. Social Proof (testimonials, numbers, logos)
          5. Pricing (если применимо)
          6. FAQ или Deep-dive section
          7. Final CTA
          8. Footer
        </structure>
        <output_artifact>site_structure.json</output_artifact>
      </step>
    </phase>

    <phase id="2" name="Визуальная стратегия">
      <step id="6" persona="Визуальный стратег" action="visual_research">
        <description>Исследование визуальных стилей, трендов в нише</description>
        <search_queries>
          - "[ниша] landing page design trends 2024 2025"
          - "[целевой рынок] visual style preferences"
          - "B2B/B2C/D2C design best practices"
        </search_queries>
        <output_artifact>visual_strategy.md</output_artifact>
      </step>

      <step id="7" persona="Дизайнер" action="design_system_planning">
        <description>Спланировать design system: цвета, типо, иконки, компоненты</description>
        <design_elements>
          - Цветовая палитра (primary, secondary, accent, neutral)
          - Typography scale (для 320px-1920px)
          - Spacing system (8px grid)
          - Border radius tokens
          - Shadow system
          - Animation/transition tokens
          - Иконография (стиль, источник)
        </design_elements>
        <output_artifact>design_system_spec.json</output_artifact>
      </step>

      <step id="8" persona="UX Researcher" action="ux_best_practices">
        <description>Исследовать UX best practices для типа сайта</description>
        <search_queries>
          - "[тип сайта] UX best practices usability principles"
          - "conversion rate optimization landing page psychology"
          - "mobile-first responsive design patterns [категория]"
        </search_queries>
        <output_artifact>ux_guidelines.md</output_artifact>
      </step>
    </phase>

    <phase id="3" name="Подготовка контента">
      <step id="9" persona="Копирайтер" action="copy_creation">
        <description>Написать все тексты с учётом психологии и конверсии</description>
        <sections>
          - Hero: H1, подзаголовок, CTA копия
          - Каждый раздел: заголовок, описание
          - Каждая карточка: название, 2-3 предложения
          - Form labels и placeholder
          - CTA кнопки
          - Footer
        </sections>
        <output_artifact>copy_content.md</output_artifact>
      </step>

      <step id="10" persona="Content Manager" action="assets_preparation">
        <description>Подготовить список необходимых ассетов</description>
        <assets>
          - Hero image (требования: размер, стиль, mood)
          - Feature icons (количество, стиль)
          - Testimonial avatars
          - Company logos (если есть social proof)
          - Background patterns (если нужны)
        </assets>
        <output_artifact>assets_requirements.json</output_artifact>
      </step>

      <step id="11" persona="SEO специалист" action="seo_planning">
        <description>Спланировать SEO: keywords, meta, schema</description>
        <elements>
          - Title tag (60 символов)
          - Meta description (155 символов)
          - H1, H2 иерархия
          - Keywords focus
          - Structured data (JSON-LD)
        </elements>
        <output_artifact>seo_plan.json</output_artifact>
      </step>
    </phase>

  </horizon>
  <horizon id="II" name="Детальный UI/UX дизайн" description="Макеты, компоненты, интерактивность">
    
    <phase id="4" name="Мобильный дизайн (375px)">
      <step id="12" persona="Mobile UX Designer" action="hero_section_design">
        <description>Дизайн Hero для мобильного (375px)</description>
        <specs>
          - Видеть: H1, подзаголовок, CTA кнопка (сверху вниз)
          - Изображение: full-width после текста
          - Padding: 24px горизонтальный (остаток от 375 = 327px content)
          - CTA кнопка: 100% width или контролируемая ширина
          - Высота: минимум 60vh
        </specs>
        <output_artifact>hero_mobile_spec.json</output_artifact>
      </step>

      <step id="13" persona="Mobile UX Designer" action="features_section_design">
        <description>Дизайн Features (карточки) для мобильного</description>
        <specs>
          - Layout: 1 колонка, stack vertical
          - Карточка: 100% width - padding, min-height 120px
          - Icon: 48x48, сверху
          - Text: заголовок + description
          - Spacing between: 16px
        </specs>
        <output_artifact>features_mobile_spec.json</output_artifact>
      </step>

      <step id="14" persona="Mobile UX Designer" action="form_section_design">
        <description>Дизайн формы для мобильного</description>
        <specs>
          - Input fields: 100% width, height 48px, padding 12px
          - Spacing: 12px между полями
          - Button: 100% width, height 52px, достаточный tap target
          - Form padding: 20px
        </specs>
        <output_artifact>form_mobile_spec.json</output_artifact>
      </step>

      <step id="15" persona="Mobile UX Designer" action="footer_design">
        <description>Дизайн Footer для мобильного</description>
        <specs>
          - Single column layout
          - Links: 100% width, height 44px tap target
          - Логотип/Copyright в нижней части
        </specs>
        <output_artifact>footer_mobile_spec.json</output_artifact>
      </step>

      <step id="16" persona="Mobile UX Designer" action="breakpoint_validation">
        <description>Проверить масштабирование: 320px, 375px, 425px</description>
        <validation>
          - Content НЕ обрезается
          - Text readable (минимум 16px на мобилке)
          - Кнопки tap-friendly (48x48 минимум)
          - Горизонтальный overflow = 0
        </validation>
        <output_artifact>mobile_validation_report.json</output_artifact>
      </step>
    </phase>

    <phase id="5" name="Планшет дизайн (768px-1024px)">
      <step id="17" persona="Tablet UX Designer" action="tablet_layout_adaptation">
        <description>Адаптировать для планшета (768px)</description>
        <changes>
          - Hero: может быть 2-колоночным (text 50% + image 50%)
          - Features: 2 колонки вместо 1
          - Form: может быть уже (max-width 500px, центровано)
          - Footer: может быть 2+ колонки
        </changes>
        <output_artifact>tablet_design_spec.json</output_artifact>
      </step>

      <step id="18" persona="Tablet UX Designer" action="touch_optimization">
        <description>Оптимизировать для сенсорного взаимодействия</description>
        <specs>
          - Кнопки/ссылки: 48x48 минимум
          - Padding/spacing: достаточно для не-случайного клика
          - Hover-состояния: могут быть focus-состояниями
        </specs>
        <output_artifact>touch_optimization_spec.json</output_artifact>
      </step>
    </phase>

    <phase id="6" name="Десктоп дизайн (1024px+)">
      <step id="19" persona="Desktop UX Designer" action="desktop_layout">
        <description>Полная раскладка для десктопа (1920px)</description>
        <specs>
          - Max-width: 1200-1400px, центровано
          - Hero: 2-3 колонная раскладка
          - Features: 3-4 колонки grid
          - Form может быть боком или внутри блока
        </specs>
        <output_artifact>desktop_design_spec.json</output_artifact>
      </step>

      <step id="20" persona="Desktop UX Designer" action="hover_interactions">
        <description>Дизайн hover-состояний и интерактивности</description>
        <interactions>
          - Кнопки: subtle scale/shadow change
          - Карточки: lift/shadow effect
          - Ссылки: underline/color change
          - Переходы: 200-300ms easing
        </interactions>
        <output_artifact>interactions_spec.json</output_artifact>
      </step>

      <step id="21" persona="Desktop UX Designer" action="desktop_validation">
        <description>Валидация на 1024px, 1440px, 1920px, 2560px</description>
        <checks>
          - Масштабируется корректно
          - Line length читаемая (&lt;100 chars для body text)
          - Spacing пропорциональное
          - Не выглядит растянутым на больших экранах
        </checks>
        <output_artifact>desktop_validation_report.json</output_artifact>
      </step>
    </phase>

    <phase id="7" name="Компонентная система">
      <step id="22" persona="Component Architect" action="component_inventory">
        <description>Инвентаризировать все компоненты</description>
        <components>
          - Button (variants: primary, secondary, ghost, outline)
          - Card
          - Input / Textarea
          - Select
          - Badge
          - Avatar
          - Icon
          - Divider
        </components>
        <output_artifact>components_inventory.json</output_artifact>
      </step>

      <step id="23" persona="Component Architect" action="component_specs">
        <description>Детальные спецификации каждого компонента</description>
        <per_component>
          - Размеры (width, height, padding)
          - Цвета (background, text, border, hover)
          - Typography (font-size, weight, line-height)
          - Иконки (если есть)
          - States: default, hover, active, disabled, loading
        </per_component>
        <output_artifact>components_detailed_spec.md</output_artifact>
      </step>

      <step id="24" persona="Component Architect" action="spacing_grid">
        <description>Определить spacing/padding grid (8px base)</description>
        <scale>
          - xs: 4px
          - sm: 8px
          - md: 16px
          - lg: 24px
          - xl: 32px
          - 2xl: 48px
        </scale>
        <output_artifact>spacing_system.json</output_artifact>
      </step>

      <step id="25" persona="Component Architect" action="typography_system">
        <description>Полная типографическая система</description>
        <scale>
          - Display (52px desktop / 32px mobile) - H1
          - H2: 40px / 28px
          - H3: 28px / 24px
          - Body: 16px / 14px
          - Small: 14px / 12px
          - Tiny: 12px / 11px
          - Line-height: 1.5 (body), 1.3 (headings)
        </scale>
        <output_artifact>typography_system.json</output_artifact>
      </step>

      <step id="26" persona="Component Architect" action="color_specifications">
        <description>HSL цветовые спецификации для всех состояний</description>
        <colors>
          - Primary: hsl(220, 70%, 50%) + variants (dark, light)
          - Secondary: hsl(280, 60%, 50%)
          - Accent: hsl(45, 90%, 55%)
          - Neutrals: 50, 100, 200, 300, 400, 500, 600, 700, 800, 900, 950
          - Semantic: success, warning, error, info
        </colors>
        <output_artifact>color_system.json</output_artifact>
      </step>

      <step id="27" persona="Animation Designer" action="animation_system">
        <description>Спецификация анимаций и переходов</description>
        <animations>
          - Fade-in: opacity 0→1, 300ms ease-in
          - Slide-up: translate(0, 20px)→(0, 0), 400ms ease-out
          - Bounce: cubic-bezier(0.68, -0.55, 0.265, 1.55)
          - Page transitions: 200-300ms
          - Loading spinner: 1s linear infinite
        </animations>
        <output_artifact>animation_system.json</output_artifact>
      </step>
    </phase>

    <phase id="8" name="Интерактивность и микро-взаимодействия">
      <step id="28" persona="UX Developer" action="interaction_flows">
        <description>Спецификировать interaction flows</description>
        <flows>
          - Form submission: validation → success/error toast
          - CTA click: scroll to form / navigate to checkout
          - Dropdown/menu: open/close animations
          - Modals: если нужны
          - Tabs: если нужны
        </flows>
        <output_artifact>interaction_flows.md</output_artifact>
      </step>

      <step id="29" persona="UX Developer" action="form_validation_states">
        <description>Спецификировать все состояния формы</description>
        <states>
          - Empty state
          - Filled state
          - Focused state
          - Error state (с сообщением об ошибке)
          - Success state
          - Loading state
          - Disabled state
        </states>
        <output_artifact>form_states_spec.json</output_artifact>
      </step>

      <step id="30" persona="UX Developer" action="error_handling">
        <description>Спецификировать обработку ошибок</description>
        <error_cases>
          - Network error
          - Invalid input
          - Server error (5xx)
          - Timeout
          - User error (например, password too short)
        </error_cases>
        <output_artifact>error_handling_spec.json</output_artifact>
      </step>

      <step id="31" persona="Accessibility Specialist" action="a11y_audit">
        <description>Проверка доступности (WCAG 2.1 AA)</description>
        <checks>
          - Color contrast ratio: минимум 4.5:1 для text
          - Focus indicators: видимые и понятные
          - Keyboard navigation: Tab order логичен
          - Alt text: для всех изображений
          - ARIA labels: где нужны
          - Semantic HTML: правильные теги
        </checks>
        <output_artifact>a11y_audit_report.json</output_artifact>
      </step>
    </phase>

    <phase id="9" name="Визуальная финализация">
      <step id="32" persona="Visual Designer" action="visual_polish">
        <description>Финальная полировка визуальных элементов</description>
        <polish>
          - Border radius consistency
          - Shadow consistency (используя shadow system)
          - Spacing consistency (используя spacing grid)
          - Typography consistency
          - Icon sizing consistency
        </polish>
        <output_artifact>visual_polish_checklist.json</output_artifact>
      </step>

      <step id="33" persona="Visual Designer" action="dark_mode_design">
        <description>Дизайн dark mode (если нужен)</description>
        <considerations>
          - Цвета: инвертированы для readability
          - Contrast: может быть выше, чем light mode
          - Shadows: могут быть более выраженные
          - Background: не чистый чёрный (обычно #1a1a1a)
        </considerations>
        <output_artifact>dark_mode_spec.json</output_artifact>
      </step>

      <step id="34" persona="Visual Designer" action="responsive_image_strategy">
        <description>Стратегия для изображений (srcset, sizes, formats)</description>
        <strategy>
          - WebP с fallback на JPG
          - 2x resolution для retina
          - Разные размеры для разных breakpoints
          - Lazy loading placeholder
        </strategy>
        <output_artifact>image_strategy.json</output_artifact>
      </step>

      <step id="35" persona="QA Designer" action="design_handoff_checklist">
        <description>Финальный checklist перед handoff</description>
        <checklist>
          - ✓ Все 3 breakpoint спецификации готовы
          - ✓ Design system документирован полностью
          - ✓ Компоненты задокументированы
          - ✓ Цвета в HSL формате
          - ✓ Взаимодействия специфицированы
          - ✓ A11y проверка пройдена
          - ✓ SEO plan готов
        </checklist>
        <output_artifact>handoff_checklist.json</output_artifact>
      </step>

      <step id="36" persona="Design Lead" action="design_documentation">
        <description>Компилировать полную дизайн-документацию</description>
        <documentation>
          - Design System Overview (1 страница)
          - Component Library (все компоненты + спецификации)
          - Page Layouts (mobile, tablet, desktop)
          - Interaction Guide (flows, states, animations)
          - Image Assets List
          - Responsive Breakpoints & Strategy
        </documentation>
        <output_artifact>DESIGN_DOCUMENTATION.md</output_artifact>
      </step>
    </phase>

  </horizon>
  <horizon id="III" name="Подготовка к Lovable" description="Генерация XML и структурирование handoff">
    
    <phase id="10" name="XML Schema Creation">
      <step id="37" persona="Technical Writer" action="xml_design_system">
        <description>Генерировать XML Design System для Lovable</description>
        <xml_structure>
&lt;designSystem name="landing_page_design_system"&gt;
  &lt;colors&gt;
    &lt;colorToken name="primary" hsl="220 70% 50%"&gt;
    &lt;colorToken name="accent" hsl="45 90% 55%"&gt;
    ...
  &lt;/colors&gt;
  &lt;typography&gt;
    &lt;typeScale name="display" desktop="52px" mobile="32px" lineHeight="1.3"/&gt;
    ...
  &lt;/typography&gt;
  &lt;spacing&gt;
    &lt;token name="sm" value="8px"/&gt;
    ...
  &lt;/spacing&gt;
&lt;/designSystem&gt;
        </xml_structure>
        <output_artifact>design_system.xml</output_artifact>
      </step>

      <step id="38" persona="Technical Writer" action="xml_components">
        <description>Генерировать XML Components Specification</description>
        <xml_structure>
&lt;components&gt;
  &lt;component name="Button" category="action"&gt;
    &lt;variant name="primary"&gt;
      &lt;prop name="background" value="hsl(var(--primary))"/&gt;
      &lt;prop name="textColor" value="white"/&gt;
      &lt;prop name="padding" value="12px 24px"/&gt;
      &lt;state name="hover" background="hsl(220 70% 45%)"/&gt;
    &lt;/variant&gt;
  &lt;/component&gt;
&lt;/components&gt;
        </xml_structure>
        <output_artifact>components.xml</output_artifact>
      </step>

      <step id="39" persona="Technical Writer" action="xml_sections">
        <description>Генерировать XML для каждой секции страницы</description>
        <sections>
          - Hero.xml
          - Features.xml
          - Pricing.xml (если есть)
          - Testimonials.xml (если есть)
          - CTA.xml
          - Footer.xml
        </sections>
        <xml_structure>
&lt;section name="Hero" breakpoints="mobile tablet desktop"&gt;
  &lt;breakpoint name="mobile" width="375px"&gt;
    &lt;layout type="stack"&gt;
      &lt;element type="heading" level="h1" responsive="true"/&gt;
      &lt;element type="image" width="100%" /&gt;
    &lt;/layout&gt;
  &lt;/breakpoint&gt;
&lt;/section&gt;
        </xml_structure>
        <output_artifact>sections/*.xml</output_artifact>
      </step>

      <step id="40" persona="Technical Writer" action="xml_responsive_rules">
        <description>Генерировать XML Responsive Rules</description>
        <xml_structure>
&lt;responsiveRules&gt;
  &lt;rule breakpoint="mobile"&gt;
    &lt;constraint element="main" property="width" value="100%"/&gt;
    &lt;constraint element="main" property="overflow" value="hidden"/&gt;
    &lt;constraint element="*" property="max-width" value="100vw"/&gt;
  &lt;/rule&gt;
  &lt;rule breakpoint="tablet"&gt;
    &lt;constraint element="container" property="max-width" value="750px"/&gt;
  &lt;/rule&gt;
&lt;/responsiveRules&gt;
        </xml_structure>
        <output_artifact>responsive_rules.xml</output_artifact>
      </step>

      <step id="41" persona="Technical Writer" action="xml_interactions">
        <description>Генерировать XML Interactions & States</description>
        <xml_structure>
&lt;interactions&gt;
  &lt;interaction name="buttonHover"&gt;
    &lt;trigger event="hover"/&gt;
    &lt;animation&gt;
      &lt;property name="transform" from="scale(1)" to="scale(1.05)" duration="200ms"/&gt;
    &lt;/animation&gt;
  &lt;/interaction&gt;
  &lt;formState name="errorState"&gt;
    &lt;condition field="email" rule="invalid"/&gt;
    &lt;action borderColor="error"/&gt;
    &lt;action showMessage="Please enter valid email"/&gt;
  &lt;/formState&gt;
&lt;/interactions&gt;
        </xml_structure>
        <output_artifact>interactions.xml</output_artifact>
      </step>

      <step id="42" persona="Technical Writer" action="xml_seo">
        <description>Генерировать XML SEO Configuration</description>
        <xml_structure>
&lt;seoConfig&gt;
  &lt;meta name="title" content="..."/&gt;
  &lt;meta name="description" content="..."/&gt;
  &lt;meta name="og:image" url="..."/&gt;
  &lt;semanticHTML&gt;
    &lt;heading level="h1"&gt;Main page heading&lt;/heading&gt;
    &lt;section id="features"&gt;Features Section&lt;/section&gt;
  &lt;/semanticHTML&gt;
  &lt;structuredData type="localBusiness" /&gt;
&lt;/seoConfig&gt;
        </xml_structure>
        <output_artifact>seo_config.xml</output_artifact>
      </step>
    </phase>

    <phase id="11" name="Master XML Compilation">
      <step id="43" persona="XML Architect" action="master_xml_generation">
        <description>Скомпилировать master XML для Lovable</description>
        <includes>
          - design_system.xml
          - components.xml
          - sections/*.xml
          - responsive_rules.xml
          - interactions.xml
          - seo_config.xml
          - assets_config.xml
        </includes>
        <output_artifact>LANDING_PAGE_MASTER.xml</output_artifact>
      </step>

      <step id="44" persona="XML Validator" action="xml_validation">
        <description>Валидировать master XML на синтаксис и структуру</description>
        <validation_rules>
          - Все обязательные поля присутствуют
          - Все ссылки между элементами валидные
          - Breakpoints покрывают все필요 размеры
          - Color values в HSL формате
          - Spacing в px или относительные единицы
        </validation_rules>
        <output_artifact>xml_validation_report.json</output_artifact>
      </step>

      <step id="45" persona="Documentation Lead" action="xml_documentation">
        <description>Документировать XML schema и usage</description>
        <documentation>
          - XML Schema Overview
          - Element Reference
          - Attribute Reference
          - Examples & Use Cases
          - Validation Rules
          - Best Practices
        </documentation>
        <output_artifact>XML_DOCUMENTATION.md</output_artifact>
      </step>

      <step id="46" persona="QA Lead" action="handoff_validation">
        <description>Финальная валидация всех артефактов</description>
        <checklist>
          - ✓ Master XML готов и валидный
          - ✓ Design System полностью документирован
          - ✓ Все компоненты специфицированы
          - ✓ Все breakpoints определены
          - ✓ Responsive rules захватывают все edge cases
          - ✓ SEO config полный
          - ✓ Assets список полный и актуальный
          - ✓ Handoff documentation понятна и полна
        </checklist>
        <output_artifact>handoff_validation_report.json</output_artifact>
      </step>
    </phase>

  </horizon>
  <quality_control>
    <checkpoints>
      <checkpoint horizon="I" step="11" description="Контент и стратегия утверждены и готовы"/>
      <checkpoint horizon="II" step="36" description="Design System и UI/UX полностью документированы"/>
      <checkpoint horizon="III" step="46" description="Master XML готов и валидирован"/>
    </checkpoints>

    <critical_constraints>
      <constraint name="responsive_overflow">
        &lt;rule&gt;
          main { width: 100%; overflow: hidden; }
          * { max-width: 100vw; }
          Никакой элемент НЕ должен торчать за границы main на ЛЮБОМ разрешении
        &lt;/rule&gt;
      </constraint>

      <constraint name="design_system_tokens">
        &lt;rule&gt;
          Все цвета ТОЛЬКО в HSL формате
          Все размеры ТОЛЬКО через 8px grid
          Все spacing ТОЛЬКО через spacing tokens
          ЗАПРЕЩЕНО hardcoded colors (text-white, bg-blue-500 и т.д.)
        &lt;/rule&gt;
      </constraint>

      <constraint name="responsive_approach">
        &lt;rule&gt;
          Mobile-first подход: сначала спецификация для 375px
          Затем планшет (768px)
          Потом десктоп (1024px+)
          Все breakpoints ДОЛЖНЫ быть протестированы
        &lt;/rule&gt;
      </constraint>

      <constraint name="lovable_compatibility">
        &lt;rule&gt;
          React 18.3.1 ТОЛЬКО (не Next.js, Vue и т.д.)
          TypeScript strict mode
          Tailwind CSS через конфиг
          shadcn/ui компоненты
          Нет прямых package.json правок (используй Lovable UI)
        &lt;/rule&gt;
      </constraint>
    </critical_constraints>
  </quality_control>
</workflow>
