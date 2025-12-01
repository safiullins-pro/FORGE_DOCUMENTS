<workflow name="lovable_landing_page_development" version="1.0" system="lovable_ai">
  
  <meta>
    <description>Создание production-ready Landing Page с mobile-first подходом</description>
    <total_phases>4</total_phases>
    <estimated_duration>1-3 дня (в зависимости от сложности)</estimated_duration>
    <execution_model>iterative_parallel</execution_model>
  </meta>

  <!-- КРИТИЧЕСКИЕ ОГРАНИЧЕНИЯ ПЛАТФОРМЫ -->
  <platform_constraints>
    <constraint type="technology_stack">
      <allowed>React 18.3, TypeScript, Tailwind CSS, Vite, shadcn/ui</allowed>
      <forbidden>Next.js, Vue, Angular, Svelte, прямое редактирование package.json</forbidden>
    </constraint>
    <constraint type="execution">
      <rule>Все операции выполняются мгновенно (hot-reload)</rule>
      <rule>Параллельные операции ОБЯЗАТЕЛЬНЫ для эффективности</rule>
      <rule>Нет временных лимитов на выполнение</rule>
    </constraint>
    <constraint type="backend">
      <rule>Нет прямого бэкенда - только Lovable Cloud (Supabase) или внешние API</rule>
      <rule>Для серверной логики требуется активация Cloud</rule>
    </constraint>
    <constraint type="design">
      <rule>ОБЯЗАТЕЛЬНО использование semantic tokens (HSL) в index.css</rule>
      <rule>ЗАПРЕЩЕНО hardcoded colors (text-white, bg-black и т.д.)</rule>
      <rule>Все стили через design system</rule>
    </constraint>
  </platform_constraints>

  <!-- HORIZON I: ПОДГОТОВКА И ДИЗАЙН-СИСТЕМА -->
  <horizon id="I" name="Фундамент" description="Design System и архитектура">
    
    <phase id="1" name="Briefing и анализ контекста">
      <step id="1" persona="Product Owner" action="requirements_gathering">
        <description>Определить цель Landing Page, целевую аудиторию, ключевое сообщение</description>
        <input_format>
          - Цель: [конверсия/лидген/информирование]
          - ЦА: [демография, боли, JTBD]
          - Уникальность: [УТП в 1-2 предложениях]
          - Референсы: [ссылки на примеры дизайна]
          - Обязательные секции: [hero/features/pricing/testimonials/CTA]
        </input_format>
        <lovable_action>Диалоговый сбор информации, уточняющие вопросы</lovable_action>
      </step>

      <step id="2" persona="UX Researcher" action="competitive_analysis">
        <description>Анализ 3-5 конкурентов или референсных лендингов</description>
        <lovable_action>
          - Использовать websearch для поиска лучших практик в нише
          - Использовать lov-fetch-website для скриншотов и анализа структуры
        </lovable_action>
        <output>Список паттернов: структура, CTA-placement, visual hierarchy</output>
      </step>
    </phase>

    <phase id="2" name="Design System Creation">
      <step id="3" persona="Design System Architect" action="color_palette_definition">
        <description>Создать цветовую палитру в index.css (ТОЛЬКО HSL)</description>
        <critical_rules>
          <rule>Все цвета ТОЛЬКО в формате HSL: hsl(220 70% 50%)</rule>
          <rule>Определить: primary, secondary, accent, background, foreground, muted</rule>
          <rule>Создать варианты для light/dark mode</rule>
          <rule>Добавить gradients как CSS-переменные</rule>
        </critical_rules>
        <lovable_action>Редактировать src/index.css</lovable_action>
        <example>
          --primary: 220 70% 50%;
          --primary-foreground: 0 0% 100%;
          --gradient-hero: linear-gradient(135deg, hsl(var(--primary)), hsl(var(--accent)));
        </example>
      </step>

      <step id="4" persona="Design System Architect" action="tailwind_config">
        <description>Расширить tailwind.config.ts с кастомными токенами</description>
        <lovable_action>Редактировать tailwind.config.ts</lovable_action>
        <elements>
          - Кастомные breakpoints (если нужно)
          - Typography scale
          - Spacing scale
          - Border radius tokens
          - Shadow tokens
          - Animation/transition tokens
        </elements>
      </step>

      <step id="5" persona="Component Architect" action="button_variants_creation">
        <description>Создать варианты Button в src/components/ui/button.tsx</description>
        <lovable_action>Расширить buttonVariants новыми вариантами</lovable_action>
        <required_variants>
          - hero (для главного CTA)
          - outline-light (для темного фона)
          - ghost (для вторичных действий)
        </required_variants>
      </step>

      <step id="6" persona="Visual Designer" action="image_assets_preparation">
        <description>Подготовить/сгенерировать визуальные ассеты</description>
        <lovable_actions>
          <action tool="imagegen--generate_image">Генерация hero-изображения (1920x1080, flux.dev)</action>
          <action tool="imagegen--generate_image">Генерация иконок/иллюстраций (512x512, flux.schnell)</action>
          <action tool="lov-download-to-repo">Скачивание внешних изображений в src/assets/</action>
        </lovable_actions>
        <critical_rule>ВСЕГДА импортировать из src/assets как ES6 модули</critical_rule>
      </step>
    </phase>
  </horizon>

  <!-- HORIZON II: РАЗРАБОТКА КОМПОНЕНТОВ (MOBILE-FIRST) -->
  <horizon id="II" name="Компонентная разработка" description="Создание переиспользуемых блоков">
    
    <phase id="3" name="Atomic Components">
      <step id="7" persona="Frontend Developer" action="section_components_creation">
        <description>Создать базовые компоненты секций (ПАРАЛЛЕЛЬНО)</description>
        <components>
          - src/components/landing/Hero.tsx
          - src/components/landing/Features.tsx
          - src/components/landing/Pricing.tsx
          - src/components/landing/Testimonials.tsx
          - src/components/landing/CTA.tsx
          - src/components/landing/Footer.tsx
        </components>
        <lovable_action>ПАРАЛЛЕЛЬНАЯ запись всех файлов через lov-write</lovable_action>
        <architecture_rules>
          <rule>Каждый компонент = отдельный файл</rule>
          <rule>Props с TypeScript интерфейсами</rule>
          <rule>Mobile-first: базовые стили для 375px, затем md: и lg:</rule>
          <rule>Использовать ТОЛЬКО semantic tokens из design system</rule>
        </architecture_rules>
      </step>

      <step id="8" persona="Frontend Developer" action="responsive_verification">
        <description>Проверить адаптивность на всех breakpoints</description>
        <lovable_action>sandbox_debug--screenshot для /</lovable_action>
        <breakpoints>375px (mobile) → 768px (tablet) → 1024px (desktop)</breakpoints>
      </step>
    </phase>

    <phase id="4" name="Page Composition">
      <step id="9" persona="Frontend Developer" action="index_page_assembly">
        <description>Собрать src/pages/Index.tsx из компонентов</description>
        <lovable_action>lov-line-replace в src/pages/Index.tsx</lovable_action>
        <structure>
          import Hero from '@/components/landing/Hero';
          import Features from '@/components/landing/Features';
          ...
          
          return (
            &lt;main&gt;
              &lt;Hero /&gt;
              &lt;Features /&gt;
              ...
            &lt;/main&gt;
          );
        </structure>
      </step>

      <step id="10" persona="SEO Specialist" action="seo_optimization">
        <description>Добавить SEO-метаданные</description>
        <lovable_actions>
          - Редактировать index.html (title, meta description, OG tags)
          - Добавить semantic HTML (header, main, section, article)
          - Alt-атрибуты для всех изображений
          - Structured data (JSON-LD) если нужно
        </lovable_actions>
      </step>
    </phase>
  </horizon>

  <!-- HORIZON III: ИНТЕРАКТИВНОСТЬ И ИНТЕГРАЦИИ -->
  <horizon id="III" name="Функциональность" description="Формы, анимации, интеграции">
    
    <phase id="5" name="Forms & Validation">
      <step id="11" persona="Frontend Developer" action="contact_form_creation">
        <description>Создать форму лидогенерации с валидацией</description>
        <lovable_actions>
          - Использовать react-hook-form + zod (уже установлены)
          - Создать src/components/landing/ContactForm.tsx
          - Toast-уведомления через useToast
        </lovable_actions>
      </step>

      <step id="12" persona="Backend Developer" action="form_submission_logic" condition="если_нужен_бэкенд">
        <description>Настроить обработку формы</description>
        <options>
          <option name="lovable_cloud">
            - Активировать Cloud через supabase--enable
            - Создать Edge Function для отправки email
            - Сохранять лиды в Supabase DB
          </option>
          <option name="external_service">
            - Интеграция с Mailchimp/SendGrid/Zapier через API
            - Использовать fetch в client-side
          </option>
        </options>
      </step>
    </phase>

    <phase id="6" name="Animations & Polish">
      <step id="13" persona="Motion Designer" action="animations_implementation">
        <description>Добавить микро-анимации</description>
        <lovable_actions>
          - Использовать tailwindcss-animate (уже установлен)
          - Добавить custom animations в tailwind.config.ts
          - Scroll-triggered animations (Intersection Observer)
        </lovable_actions>
      </step>
    </phase>

    <phase id="7" name="Analytics & Tracking" condition="опционально">
      <step id="14" persona="Analytics Engineer" action="tracking_setup">
        <description>Подключить аналитику</description>
        <options>
          - Google Analytics 4 (через React Helmet)
          - Plausible/Fathom (privacy-first)
          - Hotjar/Microsoft Clarity (heatmaps)
        </options>
      </step>
    </phase>
  </horizon>

  <!-- HORIZON IV: ТЕСТИРОВАНИЕ И ДЕПЛОЙ -->
  <horizon id="IV" name="QA & Запуск" description="Финальная проверка и публикация">
    
    <phase id="8" name="Quality Assurance">
      <step id="15" persona="QA Engineer" action="cross_device_testing">
        <description>Тестирование на реальных устройствах</description>
        <checklist>
          - ✓ iPhone SE (375px)
          - ✓ iPad (768px)
          - ✓ Desktop 1920px
          - ✓ Все CTA кликабельны
          - ✓ Формы работают
          - ✓ Нет console errors
        </checklist>
        <lovable_action>lov-read-console-logs для проверки ошибок</lovable_action>
      </step>

      <step id="16" persona="Performance Engineer" action="optimization">
        <description>Оптимизация загрузки</description>
        <checks>
          - Lazy loading для изображений
          - Оптимизация размера изображений (WebP)
          - Минификация (автоматически через Vite)
        </checks>
      </step>
    </phase>

    <phase id="9" name="Deployment">
      <step id="17" persona="DevOps Engineer" action="publish">
        <description>Публикация через Lovable</description>
        <lovable_actions>
          1. Нажать кнопку "Publish" в интерфейсе
          2. Получить URL: yoursite.lovable.app
          3. (Опционально) Подключить custom domain в Settings → Domains
        </lovable_actions>
      </step>
    </phase>

    <phase id="10" name="Post-Launch">
      <step id="18" persona="Product Manager" action="monitoring_setup">
        <description>Настроить мониторинг конверсий</description>
        <metrics>
          - Visitors → Leads (conversion rate)
          - Bounce rate
          - Average session duration
          - CTA click-through rate
        </metrics>
      </step>
    </phase>
  </horizon>

  <!-- ОПТИМАЛЬНЫЙ ФОРМАТ ПРОМПТА ДЛЯ LOVABLE -->
  <prompt_engineering>
    <principle name="Декомпозиция">
      Разбивайте задачу на фазы:
      "Создадим Landing Page в 3 этапа:
       1. Сначала создадим design system в index.css и tailwind.config.ts
       2. Затем создадим компоненты секций (Hero, Features, CTA)
       3. Соберем страницу и добавим форму"
    </principle>

    <principle name="Конкретность">
      ❌ "Сделай красивый hero"
      ✅ "Создай Hero секцию:
          - H1 с градиентом (gradient-hero из design system)
          - Подзаголовок (text-muted-foreground)
          - 2 кнопки: primary CTA + secondary outline
          - Background: gradient с subtle noise texture
          - Mobile: stack vertical, Desktop: 60/40 text/image split"
    </principle>

    <principle name="Референсы">
      Всегда давайте визуальные примеры:
      "Ориентируйся на стиль https://stripe.com/pricing
       <lovable_action: использует lov-fetch-website для screenshot>"
    </principle>

    <principle name="Ограничения">
      Явно указывайте что НЕ менять:
      "Обнови только цветовую схему в index.css, НЕ трогай компоненты"
    </principle>

    <principle name="Параллелизм">
      Просите создавать несколько файлов сразу:
      "Создай одновременно: Hero.tsx, Features.tsx, CTA.tsx"
      (Lovable выполнит параллельно → быстрее)
    </principle>

    <principle name="Итеративность">
      Работайте слоями:
      Итерация 1: Структура + базовые стили
      Итерация 2: Детали + анимации
      Итерация 3: Полировка + edge cases
    </principle>
  </prompt_engineering>

  <!-- АНТИПАТТЕРНЫ (чего НЕ делать) -->
  <antipatterns>
    <antipattern name="Монолитный промпт">
      ❌ "Создай полностью готовый лендинг с 10 секциями, формами, анимациями и интеграцией с Stripe"
      → Слишком сложно, высокий риск ошибок
    </antipattern>

    <antipattern name="Hardcoded стили">
      ❌ className="bg-blue-500 text-white"
      ✅ className="bg-primary text-primary-foreground"
    </antipattern>

    <antipattern name="Последовательные запросы">
      ❌ "Создай Hero.tsx" → ждем → "Создай Features.tsx" → ждем...
      ✅ "Создай Hero.tsx, Features.tsx, CTA.tsx одновременно"
    </antipattern>

    <antipattern name="Игнорирование mobile-first">
      ❌ Сначала desktop, потом "адаптировать под мобилки"
      ✅ Сначала мобильная версия (375px), затем md: и lg:
    </antipattern>

    <antipattern name="Неструктурированный контент">
      ❌ "Добавь текст про наши преимущества"
      ✅ Предоставить готовый контент в структурированном виде
    </antipattern>
  </antipatterns>

  <!-- ЧЕКЛИСТ ГОТОВНОСТИ К РАЗРАБОТКЕ -->
  <readiness_checklist>
    <item>✓ Цель лендинга определена (конверсия/информирование)</item>
    <item>✓ Структура секций утверждена</item>
    <item>✓ Контент подготовлен (тексты, изображения)</item>
    <item>✓ Цветовая палитра выбрана (brand colors)</item>
    <item>✓ Референсы дизайна собраны (2-3 примера)</item>
    <item>✓ Требования к формам определены (куда отправлять лиды)</item>
  </readiness_checklist>

  <!-- ПРИМЕР ИДЕАЛЬНОГО ПРОМПТА -->
  <example_prompt>
    <context>
      Создаем лендинг для HR-эксперта по подбору топ-менеджмента
      ЦА: Собственники бизнеса 10+ млн оборот
      Цель: Сбор заявок на консультацию
    </context>

    <prompt>
Создай Landing Page для HR-эксперта. Mobile-first подход.

**Этап 1: Design System**
Цвета (HSL в index.css):
- Primary: глубокий синий (профессионализм) - hsl(220 70% 45%)
- Accent: золотой (премиум) - hsl(45 90% 55%)
- Background: темный - hsl(220 15% 10%)

Создай градиент для hero: primary → accent, 135deg

**Этап 2: Компоненты (создай параллельно)**

1. **Hero** (src/components/landing/Hero.tsx):
   - H1: "Топ-менеджеры, которые вырастят ваш бизнес в 3 раза"
   - Подзаголовок: "Эксклюзивный подбор C-level за 21 день. Гарантия замены 1 год"
   - 2 кнопки: "Получить консультацию" (hero variant) + "Кейсы" (outline)
   - Справа: сгенерируй изображение "Professional executive team in modern office, cinematic lighting, 16:9" (1920x1080)

2. **Features** (src/components/landing/Features.tsx):
   - 4 карточки в grid (1 col mobile, 2 col md, 4 col lg)
   - Иконки из lucide-react
   - Заголовок + короткое описание
   - Hover: легкий lift эффект

3. **CTA** (src/components/landing/CTA.tsx):
   - Форма: имя, email, компания, должность
   - Валидация через react-hook-form + zod
   - Toast при успешной отправке
   - Background: gradient с blur backdrop

**Этап 3: SEO**
- Title: "Подбор топ-менеджеров | Эксклюзивный рекрутинг C-level"
- Meta description: макс 155 символов
- Alt для всех изображений

Референс стиля: https://www.mckinsey.com/capabilities
    </prompt>

    <expected_lovable_behavior>
      1. Создаст index.css с HSL-цветами
      2. Расширит tailwind.config.ts
      3. ПАРАЛЛЕЛЬНО создаст Hero.tsx, Features.tsx, CTA.tsx
      4. Сгенерирует изображение через imagegen--generate_image
      5. Обновит Index.tsx с импортами компонентов
      6. Обновит index.html с SEO-тегами
      7. Сделает screenshot для проверки
    </expected_lovable_behavior>
  </example_prompt>

  <!-- МЕТРИКИ ЭФФЕКТИВНОСТИ -->
  <efficiency_metrics>
    <metric name="Скорость разработки">
      Простой лендинг (5 секций): 30-60 минут
      Сложный (10+ секций, формы, анимации): 2-4 часа
    </metric>
    <metric name="Количество итераций">
      Оптимально: 3-5 итераций (design system → компоненты → полировка)
      Избегайте: 10+ мелких правок (признак плохого планирования)
    </metric>
    <metric name="Параллелизм">
      Создание 5 компонентов: 1 операция вместо 5 последовательных
      Экономия времени: ~80%
    </metric>
  </efficiency_metrics>

</workflow>
